## Prerequisites

- Python 3.11+
- Project Error exception class
- DB abstract base class
- Errc error code enum
- DolphinDB Python API (`dolphindb`)

## Implementation

`DolphinDB` inherits the default-only constructor from `DB`. Call `db.init(config)` to validate configuration before `await db.connect()`.

This adapter uses `asyncio.to_thread()` and requires explicit developer approval.

```python
import asyncio
import logging
from typing import Any

import dolphindb as ddb

from app.common import Errc as CommonErrc, Error
from app.db import DB
from app.db.common import Errc as DbErrc


class DolphinDB(DB):
    """DolphinDB database implementation (async version)

    Async DolphinDB database operations based on dolphindb Session. The
    synchronous dolphindb Python API is wrapped with asyncio.to_thread.

    Configuration:
        - host (str): DolphinDB server host address
        - port (int): DolphinDB server port number
        - userid (str): Username for login
        - password (str): Password for login
        - reconnect_count (int, optional): Number of reconnection attempts, auto reconnection is enabled when greater than 0, default 0
        - read_timeout_s (int, optional): Read timeout in seconds, default None
        - write_timeout_s (int, optional): Write timeout in seconds, default None

    Attributes:
        - is_connected: Read-only connection state (determined by whether _connection is None)
    """

    _logger = logging.getLogger(__name__)

    @classmethod
    def to_literal(cls, value: Any) -> str:
        """Convert a Python value to a DolphinDB literal string.

        Args:
            value: Value to convert (None/bool/int/float/str)

        Returns:
            DolphinDB literal string

        Raises:
            Error: Unsupported value type with DbErrc.INVALID_VALUE_TYPE
        """
        if value is None:
            # DolphinDB NULL literal
            return 'NULL'

        # bool must be checked before int: in Python bool is a subclass of int
        # (isinstance(True, int) is True), otherwise True/False would become '1'/'0'.
        if isinstance(value, bool):
            return 'true' if value else 'false'

        if isinstance(value, int):
            return str(value)

        if isinstance(value, float):
            # repr keeps full precision (e.g. 0.1) better than str
            return repr(value)

        if isinstance(value, str):
            # wrap in double quotes; escape backslash, double quote and control chars
            escaped_value = (
                value
                .replace('\\', '\\\\')
                .replace('"', '\\"')
                .replace('\n', '\\n')
                .replace('\r', '\\r')
                .replace('\t', '\\t')
            )
            return f'"{escaped_value}"'

        message = f'invalid value_type with type={type(value).__name__}, value={value}'
        cls._logger.error(message)
        raise Error(DbErrc.INVALID_VALUE_TYPE.value, message)

    def init(self, config: dict[str, Any]) -> None:
        """Validate and store DolphinDB configuration without opening a connection."""
        self._logger.info('ready to initialize database')
        if self._closed or self._config:
            message = 'database is already initialized or closed'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if not isinstance(config, dict):
            message = 'invalid DolphinDB configuration table'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)

        for key, errc in (
            ('host', DbErrc.MISSING_HOST),
            ('port', DbErrc.MISSING_PORT),
            ('userid', DbErrc.MISSING_USERID),
            ('password', DbErrc.MISSING_PASSWORD),
        ):
            if key not in config:
                message = f'missing DolphinDB configuration with key={key}'
                self._logger.error(message)
                raise Error(errc.value, message)
        if (
            any(not isinstance(config[key], str) or not config[key].strip() for key in ('host', 'userid', 'password'))
            or type(config["port"]) is not int or not 1 <= config["port"] <= 65535
            or type(config.get("reconnect_count", 0)) is not int or config.get("reconnect_count", 0) < 0
            or any(
                config.get(key) is not None and (type(config[key]) is not int or config[key] <= 0)
                for key in ('read_timeout_s', 'write_timeout_s')
            )
        ):
            message = 'invalid database configuration'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        self._config = config
        self._logger.info('succeeded to initialize database')

    async def connect(self) -> None:
        """Async connect to DolphinDB database

        Behavior:
        1. Require configuration initialized by init()
        2. Create a DolphinDB session
        3. Connect with reconnect and timeout settings

        Raises:
            Error:
                - Configuration not initialized: CommonErrc.MISSING_CONFIG
                - Connection failed: DbErrc.FAILED_TO_CONNECT
        """
        self._logger.info('ready to connect to database')
        if self._closed or self.is_connected():
            message = 'database is already connected or closed'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_CONNECT.value, message)
        if not self._config:
            message = 'missing DolphinDB configuration; call init() before connect()'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_CONFIG.value, message)

        host = self._config["host"]
        port = self._config["port"]
        userid = self._config["userid"]
        password = self._config["password"]
        reconnect_count = self._config.get("reconnect_count", 0)
        read_timeout_s = self._config.get("read_timeout_s")
        write_timeout_s = self._config.get("write_timeout_s")

        connected = False
        connection_error: Exception | None = None
        try:
            self._connection = ddb.Session()
            connected = await asyncio.to_thread(
                self._connection.connect,
                host=host,
                port=port,
                userid=userid,
                password=password,
                reconnect=reconnect_count > 0,
                tryReconnectNums=reconnect_count if reconnect_count > 0 else None,
                readTimeout=read_timeout_s,
                writeTimeout=write_timeout_s,
            )
        except Exception as e:
            connection_error = e

        if not connected:
            if self._connection is not None:
                try:
                    await asyncio.to_thread(self._connection.close)
                except Exception:
                    self._logger.exception('failed to close rejected connection')
            self._connection = None
            message = f'failed to connect to dolphindb database with host={host}, port={port}, userid={userid}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_CONNECT.value, message) from connection_error
        self._logger.info(f'succeeded to connect to dolphindb database with host={host}, port={port}, userid={userid}')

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
                await asyncio.to_thread(connection.close)
            except Exception:
                self._logger.exception('failed to close database')
                return
        self._logger.info('succeeded to close database')

    async def exec(
        self,
        script: str,
        params: tuple[Any, ...] | None = None
    ) -> Any:
        """Async execute script

        Supported operations:
        - Query/function/script execution: Returns DolphinDB execution result
        - Scripts without a return value: Returns None

        Args:
            script: Script string or function name to execute
            params: Positional arguments passed to Session.run, can be None

        Returns:
            Execution result, or None if no return value

        Raises:
            Error:
                - Empty script: DbErrc.MISSING_SCRIPT
                - Execution failed: DbErrc.FAILED_TO_EXEC
        """
        if not self.is_connected():
            message = 'database is not connected'
            self._logger.error(message)
            raise Error(DbErrc.NOT_CONNECTED.value, message)
        if not script.strip():
            message = f'missing script with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_SCRIPT.value, message)

        try:
            result = await self._exec_once(script, params)
            return result

        except Exception as e:
            message = f'failed to execute script with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_EXEC.value, message) from e

    async def batch_exec(
        self,
        scripts: list[str],
        params_list: list[tuple[Any, ...] | None] | None = None
    ) -> list[Any]:
        """Async batch execute multiple scripts

        Supported operations:
        - Query/function/script execution: Returns one result per script, in order
        - Scripts without a return value: Returns None for that script

        Args:
            scripts: Script string list, each element is a DolphinDB script to execute
            params_list: Positional argument tuple list corresponding to scripts, each element can be None, default empty list

        Returns:
            Execution result list in script order (None preserved for non-returning scripts)

        Raises:
            Error:
                - Empty scripts: DbErrc.MISSING_SCRIPT
                - Execution failed: DbErrc.FAILED_TO_EXEC
        """
        if not self.is_connected():
            message = 'database is not connected'
            self._logger.error(message)
            raise Error(DbErrc.NOT_CONNECTED.value, message)
        if not scripts:
            message = f'missing scripts with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_SCRIPT.value, message)

        params_list = params_list or []
        try:
            script_count = len(scripts)
            self._logger.debug(f'batch executing {script_count} scripts with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}')

            result_list: list[Any] = []
            for i, script in enumerate(scripts):
                params = params_list[i] if i < len(params_list) else None
                result = await self._exec_once(script, params)
                result_list.append(result)

            self._logger.debug(f'succeeded to batch execute {script_count} scripts with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}')

            return result_list

        except Exception as e:
            message = f'failed to batch execute scripts with host={self._config["host"]}, port={self._config["port"]}, userid={self._config["userid"]}'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_EXEC.value, message) from e

    async def _exec_once(
        self,
        script: str,
        params: tuple[Any, ...] | None = None
    ) -> Any:
        """Execute a single DolphinDB script on the current session (no connection/empty validation, no transaction management).

        Args:
            script: DolphinDB script or function name to execute
            params: Positional arguments tuple passed to Session.run, can be None

        Returns:
            DolphinDB execution result, or None if no return value
        """
        self._logger.debug('ready to execute script')

        if params is None:
            result = await asyncio.to_thread(self._connection.run, script)
        else:
            result = await asyncio.to_thread(self._connection.run, script, *params)

        self._logger.debug('succeeded to execute script')
        return result
```
