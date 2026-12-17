## Prerequisites

- Python 3.11+
- Project Error exception class
- DB abstract base class
- Errc error code enum
- SQLite 3.35+ for scripts using `RETURNING`
- `sqlite3` (standard library), `aiosqlite`, `aiofiles`

## Implementation

`SqliteDB` inherits the default-only constructor from `DB`. Call `db.init(config)` to validate configuration before `await db.connect()`.

This adapter uses worker threads through `aiosqlite` and `aiofiles` and requires explicit developer approval.

```python
import logging
from pathlib import Path
from typing import Any

import aiofiles.os
import aiosqlite

from app.common import Errc as CommonErrc, Error
from app.db import DB
from app.db.common import Errc as DbErrc


class SqliteDB(DB):
    """SQLite database implementation (async version)

    Async SQLite database operations based on aiosqlite library.

    Configuration:
        - db_path (str|Path): Database file path, supports relative and absolute paths
        - check_same_thread (bool, optional): Restrict the connection to its creating thread, default True
        - timeout_s (float, optional): Connection timeout in seconds, default 5.0
        - isolation_level (str|None, optional): Isolation level, default None (auto-commit)

    Attributes:
        - is_connected: Read-only connection state (determined by whether _connection is None)
    """

    _logger = logging.getLogger(__name__)

    def init(self, config: dict[str, Any]) -> None:
        """Validate and store SQLite configuration without opening a connection."""
        self._logger.info('ready to initialize database')
        if self._closed or self._config:
            message = 'database is already initialized or closed'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if not isinstance(config, dict):
            message = 'invalid SQLite configuration table'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if "db_path" not in config:
            message = 'missing SQLite configuration with key=db_path'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB_PATH.value, message)
        timeout_s = config.get("timeout_s", 5.0)
        isolation_level = config.get("isolation_level")
        if (
            not isinstance(config["db_path"], (str, Path)) or not str(config["db_path"]).strip()
            or type(timeout_s) not in (int, float) or not 0 <= timeout_s < float('inf')
            or ("check_same_thread" in config and type(config["check_same_thread"]) is not bool)
            or (isolation_level is not None and (
                not isinstance(isolation_level, str)
                or isolation_level.upper() not in ('', 'DEFERRED', 'IMMEDIATE', 'EXCLUSIVE')
            ))
        ):
            message = 'invalid database configuration'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        self._config = config
        self._logger.info('succeeded to initialize database')

    async def connect(self) -> None:
        """Async connect to SQLite database

        Behavior:
        1. Require configuration initialized by init()
        2. For in-memory database (:memory:), create memory connection directly
        3. For file database:
           - If file exists, load existing database
           - If file doesn't exist, create new database file
           - Auto-create parent directory if path specified and directory doesn't exist

        Raises:
            Error:
                - Configuration not initialized: CommonErrc.MISSING_CONFIG
                - Failed to create directory: DbErrc.FAILED_TO_MK_DB_DIR
                - Connection failed: DbErrc.FAILED_TO_CONNECT
        """
        self._logger.info('ready to connect to database')
        if self._closed or self.is_connected():
            message = 'database is already connected or closed'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_CONNECT.value, message)
        if not self._config:
            message = 'missing SQLite configuration; call init() before connect()'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_CONFIG.value, message)

        db_path = self._config["db_path"]

        try:
            if db_path != ':memory:':
                db_path_obj = Path(db_path)
                if db_path_obj.parent and str(db_path_obj.parent) != '.':
                    await aiofiles.os.makedirs(str(db_path_obj.parent), exist_ok=True)
                    self._logger.info(f'succeeded to create directory for database with db_path={db_path}')
        except Exception as e:
            message = f'failed to create directory for database with db_path={db_path}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_MK_DB_DIR.value, message) from e

        check_same_thread = self._config.get("check_same_thread", True)
        timeout_s = self._config.get("timeout_s", 5.0)
        isolation_level = self._config.get("isolation_level", None)
        try:
            self._connection = await aiosqlite.connect(
                database=db_path,
                check_same_thread=check_same_thread,
                timeout=timeout_s,
                isolation_level=isolation_level
            )

            self._logger.info(f'succeeded to connect to sqlite database with db_path={db_path}')

        except Exception as e:
            self._connection = None
            message = f'failed to connect to sqlite database with db_path={db_path}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_CONNECT.value, message) from e

    async def close(self) -> None:
        if self._closed:
            self._logger.info('database is already closed')
            return
        self._logger.info('ready to close database')
        self._closed = True
        connection = self._connection
        self._connection = None
        if connection is not None:
            try:
                await connection.commit()
            except Exception:
                self._logger.exception('failed to commit pending transactions')
            try:
                await connection.close()
            except Exception:
                self._logger.exception('failed to close database')
                return
        self._logger.info('succeeded to close database')

    async def exec(
        self,
        script: str,
        params: tuple[Any, ...] | None = None
    ) -> list[tuple[Any, ...]] | None:
        """Async execute script

        Supported operations:
        - SELECT/PRAGMA: Returns query result list
        - INSERT/UPDATE/DELETE: Returns None, or result list if contains RETURNING clause
        - CREATE/DROP: Returns None

        Args:
            script: Script string to execute, can be SQL statement
            params: SQL parameter tuple for parameterized queries, can be None

        Returns:
            Query result list, or None if no return value

        Raises:
            Error:
                - Empty script: DbErrc.MISSING_SCRIPT
                - Not connected: DbErrc.NOT_CONNECTED
                - Execution failed: DbErrc.FAILED_TO_EXEC
        """
        if not script.strip():
            message = 'missing script'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_SCRIPT.value, message)

        if not self.is_connected():
            message = 'did not connect to database'
            self._logger.error(message)
            raise Error(DbErrc.NOT_CONNECTED.value, message)

        cursor: aiosqlite.Cursor | None = None

        try:
            cursor = await self._connection.cursor()

            result = await self._exec_once(cursor, script, params)

            if self._config.get("isolation_level") is not None:
                await self._connection.commit()
                self._logger.debug(f'succeeded to commit transaction with db_path={self._config["db_path"]}')

            return result

        except Exception as e:
            if self._config.get("isolation_level") is not None:
                try:
                    await self._connection.rollback()
                except Exception:
                    self._logger.exception(f'failed to rollback transaction with db_path={self._config["db_path"]}')

            message = f'failed to execute script with db_path={self._config["db_path"]}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_EXEC.value, message) from e

        finally:
            if cursor is not None:
                try:
                    await cursor.close()
                    self._logger.debug(f'succeeded to close cursor with db_path={self._config["db_path"]}')
                except Exception:
                    self._logger.exception(f'failed to close cursor with db_path={self._config["db_path"]}')

    async def batch_exec(
        self,
        scripts: list[str],
        params_list: list[tuple[Any, ...] | None] | None = None
    ) -> list[list[tuple[Any, ...]]]:
        """Async batch execute multiple scripts

        Supported operations:
        - SELECT/PRAGMA: Returns query result list for each query
        - INSERT/UPDATE/DELETE: Returns result list if contains RETURNING clause, otherwise an empty list
        - CREATE/DROP: Empty list per statement

        Args:
            scripts: Script string list, each element is a SQL statement to execute
            params_list: SQL parameter tuple list corresponding to scripts, each element can be None, default empty list

        Returns:
            One result list per script, in input order; empty for statements without rows.

        Raises:
            Error:
                - Empty scripts: DbErrc.MISSING_SCRIPT
                - Not connected: DbErrc.NOT_CONNECTED
                - Execution failed: DbErrc.FAILED_TO_EXEC
        """
        if not scripts:
            message = 'missing scripts'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_SCRIPT.value, message)

        if not self.is_connected():
            message = 'did not connect to database'
            self._logger.error(message)
            raise Error(DbErrc.NOT_CONNECTED.value, message)

        params_list = params_list or []
        cursor: aiosqlite.Cursor | None = None
        try:
            cursor = await self._connection.cursor()

            script_count = len(scripts)
            self._logger.debug(f'batch executing {script_count} scripts with db_path={self._config["db_path"]}')

            result_list: list[list[tuple[Any, ...]]] = []
            for i, script in enumerate(scripts):
                params = params_list[i] if i < len(params_list) else None

                result = await self._exec_once(cursor, script, params)
                result_list.append(result if result is not None else [])

            if self._config.get("isolation_level") is not None:
                await self._connection.commit()
                self._logger.debug(f'succeeded to commit transaction with db_path={self._config["db_path"]}')

            self._logger.debug(f'succeeded to batch execute {script_count} scripts with db_path={self._config["db_path"]}')

            return result_list

        except Exception as e:
            if self._config.get("isolation_level") is not None:
                try:
                    await self._connection.rollback()
                except Exception:
                    self._logger.exception(f'failed to rollback transaction with db_path={self._config["db_path"]}')

            message = f'failed to batch execute scripts with db_path={self._config["db_path"]}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_EXEC.value, message) from e

        finally:
            if cursor is not None:
                try:
                    await cursor.close()
                    self._logger.debug(f'succeeded to close cursor with db_path={self._config["db_path"]}')
                except Exception:
                    self._logger.exception(f'failed to close cursor with db_path={self._config["db_path"]}')

    async def _exec_once(
        self,
        cursor: aiosqlite.Cursor,
        script: str,
        params: tuple[Any, ...] | None = None
    ) -> list[tuple[Any, ...]] | None:
        """Execute a single script on the given cursor (no transaction management).

        Args:
            cursor: Database cursor
            script: SQL script to execute
            params: SQL parameter tuple, can be None

        Returns:
            Query result list for SELECT/PRAGMA/RETURNING, None for non-query
        """
        self._logger.debug('ready to execute script')

        if params is None:
            await cursor.execute(script)
        else:
            await cursor.execute(script, params)

        if cursor.description is not None:
            row_list = list(await cursor.fetchall())
            row_count = len(row_list)
            self._logger.debug(f'succeeded to execute query with db_path={self._config["db_path"]}, row_count={row_count}')
            return row_list

        self._logger.debug(f'succeeded to execute non-query script with db_path={self._config["db_path"]}')
        return None
```
