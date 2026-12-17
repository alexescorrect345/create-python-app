## DAO: `app/feature/{name}/dao.py`

Persist data only. Execute database scripts or helper calls, return raw persistence results and raise only database errors. Leave business logic, parameter validation and business errors to the Service.

See `check-python-code-style`:

- `naming.md`: operation names across layers and container names.
- `typing.md`: member order.
- `logic.md`: string quotes, initialization and dependency checks.
- `exception.md`: error codes and propagation.
- `log.md`: error logging.

### Operation Order

`init_table` → `insert`/`batch_insert` → `upsert`/`upsert_*` → `update`/`update_*` → `delete`/`delete_*` → `find`/`find_*` (e.g. `find_by_id`, `find_by_username`, `find`).

Skip operations the database does not need. Upserts (e.g. `upsert_by_id`) are optional and DolphinDB-specific.

### Database Scripts

Apply `logic.md` string quotes to scripts and concatenated fragments in both databases. Use `'''` for multiline scripts. The examples use SQLite SQL and placeholders; use DolphinDB scripts or DFS/table helpers instead for DolphinDB.

```python
# Correct: Use three single quotes for multi-line database scripts
script = f'''
CREATE TABLE IF NOT EXISTS {self._TABLE_NAME} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL
)
'''

# Incorrect: Use three double quotes for a multi-line script
script = f"""
CREATE TABLE IF NOT EXISTS {self._TABLE_NAME} (
    id INTEGER PRIMARY KEY AUTOINCREMENT
)
"""
```

### Database Field Names

In both databases, match variable names to record fields unless names conflict (e.g. `id` for `t_user.id`).

```python
# Correct: Use variable name matching the database field
script = f'SELECT id, username, password FROM {self._TABLE_NAME} WHERE id = ?'
row_list = await self._db.exec(script=script, params=(id,))

# Incorrect: Use user_id instead of id
script = f'SELECT id, username, password FROM {self._TABLE_NAME} WHERE id = ?'
row_list = await self._db.exec(script=script, params=(user_id,))  # Should use id
```

### Script Construction Lists

Use these local names in both SQLite and DolphinDB:

| Variable | Purpose |
|----------|---------|
| `update_clause_list` | Update assignment fragments |
| `script_param_list` | Bound parameters for write scripts |
| `condition_list` | Query condition fragments |
| `value_list` | Bound parameters for data queries |
| `order_part_list` | Sorting fragments |
| `count_value_list` | Bound parameters for count queries |

### Sorting Field Whitelist

- Validate sort field names against a whitelist before interpolating them into database scripts.
- When API sort field names match database column names and only membership checks are needed, use a `set` named `_ORDER_FIELD_SET`. Do not use a dictionary with identical keys and values for this purpose.
- Use a `dict` when a real mapping is needed, such as translating API field names to different database column names or predefined expressions.
- Log invalid fields or directions and raise `Error(DbErrc.INVALID_ORDERBY.value, message)`.

### Dependency Injection Pattern

Call `set_db(db)` after construction. DolphinDB then requires `init(config)` with its configuration table. SQLite needs neither configuration nor `init()`.

### DAO Initialization Example

```python
from app.feature.user import UserDao

# Initialize in main.py
user_dao = UserDao()
user_dao.set_db(db=db)
# DolphinDB DAO only:
# user_dao.init(config=config["app"]["db"]["dolphindb"])
```

### Complete UserDao Template (SQLite Example)

> The following example is a `SqliteDB`-specific DAO template. When using `DolphinDB`, create a database-specific DAO implementation with DolphinDB table initialization, write helpers, query scripts, result mapping, and ID handling.
>
> `_INIT_SEQ` is the first ID generated for a new table. Initialize `sqlite_sequence`
> to `_INIT_SEQ - 1`, and never lower an existing sequence during startup.

```python
import logging
import sys
from typing import Any

from app.common import Error, Pagination
from app.db import DB
from app.db.common import Errc as DbErrc
from app.feature.user.common import FieldType
from app.feature.user.field import RoleField, UserField


class UserDao:
    """User Data Access Object"""

    _TABLE_NAME = 't_user'
    _INIT_SEQ = 1000000
    _ORDER_FIELD_SET = {'id', 'username', 'role_id'}
    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        """Set default dependency state."""
        self._db: DB | None = None

    def set_db(self, db: DB) -> None:
        """Set database instance

        Args:
            db: Database instance
        """
        self._db = db

    async def init_table(self) -> None:
        """Initialize data table

        Create t_user table, skip if table already exists (idempotent operation).
        This template assumes there is also a `t_role` table with `id` and `name`.

        Raises:
            Error: Thrown when database operation fails
        """
        if self._db is None:
            message = f'missing db with table={self._TABLE_NAME}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        create_table_script = f'''
        CREATE TABLE IF NOT EXISTS {self._TABLE_NAME} (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT NOT NULL UNIQUE,
            password TEXT NOT NULL,
            role_id INTEGER
        );
        '''

        init_seq_script = f'''
        INSERT INTO sqlite_sequence (name, seq)
        SELECT '{self._TABLE_NAME}', {self._INIT_SEQ - 1}
        WHERE NOT EXISTS (
            SELECT 1
            FROM sqlite_sequence
            WHERE name = '{self._TABLE_NAME}'
        );
        '''

        ensure_seq_script = f'''
        UPDATE sqlite_sequence
        SET seq = {self._INIT_SEQ - 1}
        WHERE name = '{self._TABLE_NAME}'
          AND seq < {self._INIT_SEQ - 1};
        '''

        await self._db.batch_exec(
            scripts=[
                create_table_script,
                init_seq_script,
                ensure_seq_script,
            ]
        )
        self._logger.info(f'succeeded to initialize {self._TABLE_NAME} table')

    async def insert(self, user_field: UserField) -> int:
        """Insert user

        Args:
            user_field: User field object

        Returns:
            User ID
        """
        if self._db is None:
            message = 'missing db'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        insert_script = f'INSERT INTO {self._TABLE_NAME} (username, password, role_id) VALUES (?, ?, ?)'
        query_script = 'SELECT last_insert_rowid()'
        result_list = await self._db.batch_exec(
            scripts=[insert_script, query_script],
            params_list=[(user_field.username, user_field.password, user_field.role_id), None]
        )
        row_list = result_list[1]
        if not row_list or row_list[0][0] is None:
            message = 'failed to find inserted user id'
            self._logger.error(message)
            raise Error(DbErrc.FAILED_TO_FIND_INSERTED_ID.value, message)
        id = int(row_list[0][0])
        self._logger.debug(f'succeeded to insert user with id={id}')
        return id

    async def update_by_id(
        self,
        id: int,
        params: dict[str, Any],
    ) -> None:
        """Update user by ID

        Args:
            id: User ID
            params: Update parameter dictionary, supported keys:
                - username: Username (optional)
                - password: Password (optional)
                - role_id: Role ID (optional)

        Raises:
            Error: Thrown when update fails
        """
        if self._db is None:
            message = f'missing db with id={id}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        update_clause_list = []
        script_param_list = []

        if "username" in params:
            update_clause_list.append('username = ?')
            script_param_list.append(params["username"])
        if "password" in params:
            update_clause_list.append('password = ?')
            script_param_list.append(params["password"])
        if "role_id" in params:
            update_clause_list.append('role_id = ?')
            script_param_list.append(params["role_id"])

        if not update_clause_list:
            return

        script_param_list.append(id)
        script = f'UPDATE {self._TABLE_NAME} SET {", ".join(update_clause_list)} WHERE id = ?'
        await self._db.exec(script=script, params=tuple(script_param_list))
        self._logger.debug(f'succeeded to update user with id={id}')

    async def delete_by_id(self, id: int) -> None:
        """Delete user by ID

        Args:
            id: User ID

        Raises:
            Error: Thrown when deletion fails
        """
        if self._db is None:
            message = f'missing db with id={id}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        script = f'DELETE FROM {self._TABLE_NAME} WHERE id = ?'
        await self._db.exec(script=script, params=(id,))
        self._logger.debug(f'succeeded to delete user with id={id}')

    async def find_by_id(
        self,
        id: int,
        field_type: FieldType = FieldType.SIMPLE,
    ) -> UserField | None:
        """Find user by ID

        Args:
            id: User ID
            field_type: Query type (FieldType.SIMPLE or FieldType.FULL)

        Returns:
            User field object, returns None if not found
        """
        if self._db is None:
            message = f'missing db with id={id}, field_type={field_type}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        if field_type == FieldType.FULL:
            script = f'''
            SELECT u.id, u.username, u.password, u.role_id, r.id, r.name
            FROM {self._TABLE_NAME} u
            LEFT JOIN t_role r ON u.role_id = r.id
            WHERE u.id = ?
            '''
        else:
            script = f'''
            SELECT id, username, password, role_id
            FROM {self._TABLE_NAME}
            WHERE id = ?
            '''

        row_list = await self._db.exec(script=script, params=(id,))
        if not row_list:
            self._logger.debug(f'succeeded to find user by id with id={id}, result=None')
            return None
        user_field = self._map_to_field(row_list[0], field_type)
        self._logger.debug(f'succeeded to find user by id with id={id}')
        return user_field

    async def find(
        self,
        params: dict[str, Any] | None = None,
        orderby: list[tuple[str, str]] | None = None,
        field_type: FieldType = FieldType.SIMPLE,
        page: int = 1,
        page_size: int = sys.maxsize,
    ) -> tuple[list[UserField], Pagination]:
        """Find users

        Args:
            params: Query parameter dictionary, supported keys:
                - username: Username (optional)
                - password: Password (optional)
                - role_id: Role ID (optional)
            orderby: Order spec list, each item is a (field_name, direction) tuple;
                direction must be 'asc' or 'desc'; order follows list order,
                defaults to [('id', 'desc')] when None or empty
            field_type: Query type (FieldType.SIMPLE or FieldType.FULL)
            page: Page number (starting from 1)
            page_size: Number of items per page

        Returns:
            User field object list with pagination info
        """
        if self._db is None:
            message = f'missing db with field_type={field_type}, page={page}, page_size={page_size}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        params = params or {}
        condition_list = []
        value_list: list[Any] = []

        if params.get("username") is not None:
            condition_list.append('u.username = ?')
            value_list.append(params["username"])

        if params.get("password") is not None:
            condition_list.append('u.password = ?')
            value_list.append(params["password"])

        if params.get("role_id") is not None:
            condition_list.append('u.role_id = ?')
            value_list.append(params["role_id"])

        order_part_list = []
        for field, direction in (orderby or [('id', 'desc')]):
            if direction not in ('asc', 'desc'):
                message = f'invalid order direction with field={field}, direction={direction}'
                self._logger.error(message)
                raise Error(DbErrc.INVALID_ORDERBY.value, message)
            if field not in self._ORDER_FIELD_SET:
                message = f'invalid order field with field={field}'
                self._logger.error(message)
                raise Error(DbErrc.INVALID_ORDERBY.value, message)
            order_part_list.append(f'u.{field} {direction.upper()}')

        where_clause = ('WHERE ' + ' AND '.join(condition_list)) if condition_list else ''
        order_clause = 'ORDER BY ' + ', '.join(order_part_list)

        if field_type == FieldType.FULL:
            script = f'''
            SELECT u.id, u.username, u.password, u.role_id, r.id, r.name
            FROM {self._TABLE_NAME} u
            LEFT JOIN t_role r ON u.role_id = r.id
            {where_clause}
            {order_clause}
            LIMIT ? OFFSET ?
            '''
        else:
            script = f'''
            SELECT id, username, password, role_id
            FROM {self._TABLE_NAME} u
            {where_clause}
            {order_clause}
            LIMIT ? OFFSET ?
            '''

        count_script = f'SELECT COUNT(*) FROM {self._TABLE_NAME} u {where_clause}'

        offset = (page - 1) * page_size
        value_list.extend([page_size, offset])
        # exclude pagination params (page_size, offset) for count query
        count_value_list = value_list[:-2]

        result_list = await self._db.batch_exec(
            scripts=[script, count_script],
            params_list=[tuple(value_list), tuple(count_value_list) if count_value_list else None]
        )
        count_row_list = result_list[1]

        total = count_row_list[0][0] if count_row_list else 0
        total_pages = (total + page_size - 1) // page_size if total > 0 else 0
        pagination = Pagination(
            page=page,
            page_size=page_size,
            total=total,
            total_pages=total_pages,
            has_next=page < total_pages if total_pages > 0 else False,
            has_prev=page > 1 and total > 0
        )
        row_list = result_list[0]
        user_field_list = [self._map_to_field(result, field_type) for result in (row_list if row_list else [])]
        self._logger.debug(f'succeeded to find users with field_type={field_type}, page={page}, page_size={page_size}, total={total}')
        return user_field_list, pagination

    def _map_to_field(
        self,
        result: tuple[Any, ...],
        field_type: FieldType = FieldType.SIMPLE,
    ) -> UserField:
        if field_type == FieldType.FULL:
            return UserField(
                id=result[0],
                username=result[1],
                password=result[2],
                role_id=result[3],
                role=RoleField(
                    id=result[4],
                    name=result[5]
                )
            )
        else:
            return UserField(
                id=result[0],
                username=result[1],
                password=result[2],
                role_id=result[3]
            )
```

### Complete UserDao Template (DolphinDB Example)

> This example uses DolphinDB scripts executed through `exec` and `batch_exec`. Assume a single writer for ID allocation. Because DolphinDB has no SQLite-style auto-increment, `insert` generates IDs internally via `max(id) + 1` (starting from `_INIT_SEQ` for an empty table) and returns the generated ID — matching the SQLite DAO contract. Upsert uses `upsert!`, and query operations load DFS tables with DolphinDB scripts. For `append!` and `upsert!`, keep the input table columns aligned with the target DFS table schema, including the actual `id` type.

```python
import logging
import sys
from typing import Any

import pandas as pd

from app.common import (
    Errc as CommonErrc,
    Error,
    Pagination,
)
from app.db import DB
from app.db.common import Errc as DbErrc
from app.db.DolphinDB import DolphinDB
from app.feature.user.common import FieldType
from app.feature.user.field import RoleField, UserField


class UserDao:
    """User Data Access Object"""

    _TABLE_NAME = 't_user'
    _INIT_SEQ = 1000000
    _ORDER_FIELD_SET = {'id', 'username', 'role_id'}
    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        """Set default configuration and dependency state."""
        self._config: dict[str, Any] = {}
        self._db: DB | None = None

    def set_db(self, db: DB) -> None:
        """Set database instance

        Args:
            db: Database instance
        """
        self._db = db

    def init(self, config: dict[str, Any]) -> None:
        """Validate and store the DolphinDB configuration table."""
        self._logger.info('ready to initialize user DAO')
        if self._config:
            message = 'user DAO is already initialized'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if self._db is None:
            message = 'missing db'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)
        if not isinstance(config, dict):
            message = 'invalid DolphinDB DAO configuration with reason=expected_dict'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if not isinstance(config.get("db_path"), str) or not config["db_path"].strip():
            message = 'invalid DolphinDB DAO configuration with key=db_path'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        self._config = config
        self._logger.info('succeeded to initialize user DAO')

    async def init_table(self) -> None:
        """Initialize DFS table

        Create t_user table when it does not exist in the configured DolphinDB database.
        This template assumes there is also a `t_role` table with `id` and `name`.

        Raises:
            Error: Thrown when database operation fails
        """
        if self._db is None:
            message = f'missing db with table={self._TABLE_NAME}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        create_table_script = f'''
        if (!existsTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")) {{
            create table "dfs://{self._config["db_path"]}"."{self._TABLE_NAME}"(
                id INT,
                username STRING,
                password STRING,
                role_id INT
            )
            partitioned by id,
            primaryKey=`id
        }}
        '''

        await self._db.exec(create_table_script)
        self._logger.info(f'succeeded to initialize {self._TABLE_NAME} table in dfs://{self._config["db_path"]}')

    async def insert(self, user_field: UserField) -> int:
        """Insert user

        Note:
            DolphinDB has no SQLite-style auto-increment. This method generates
            the ID internally via `max(id) + 1` (starting from `_INIT_SEQ`
            for empty tables) so that the DAO contract matches the SQLite DAO:
            the caller passes a UserField without an ID and receives the
            generated ID back. It is a thin wrapper over `batch_insert`.

        Args:
            user_field: User field object

        Returns:
            Generated user ID

        Raises:
            Error: Thrown when database operation fails
        """
        id_list = await self.batch_insert([user_field])
        return id_list[0]

    async def batch_insert(self, user_list: list[UserField]) -> list[int]:
        """Insert a batch of users

        Note:
            DolphinDB has no SQLite-style auto-increment. This method generates
            IDs internally via `max(id) + 1, max(id) + 2, ...` (starting from
            `_INIT_SEQ` for empty tables) so that the DAO contract matches the
            SQLite DAO: the caller passes UserFields without IDs and receives
            the generated IDs back. The single-row `insert` is a thin wrapper
            around this method.

            NOTE: For high-concurrency scenarios that require strict
            serializability, replace this max+1 approach with a dedicated
            sequence table to avoid race conditions.

        Args:
            user_list: List of user field objects

        Returns:
            List of generated user IDs, in the same order as the input

        Raises:
            Error: Thrown when database operation fails
        """
        if not user_list:
            self._logger.debug(f'skip dolphindb batch_insert because user_list is empty with table={self._TABLE_NAME}')
            return []

        if self._db is None:
            message = 'missing db'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        # Generate sequential IDs starting from max(id) + 1 (or _INIT_SEQ for empty tables).
        max_id_script = f'select max(id) as max_id from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")'
        max_id_df = await self._db.exec(max_id_script)
        val = max_id_df.iloc[0]["max_id"] if (max_id_df is not None and not max_id_df.empty) else None
        base_id = self._INIT_SEQ - 1 if (val is None or pd.isna(val)) else int(val)

        id_list = [base_id + i for i in range(1, len(user_list) + 1)]
        for item, id in zip(user_list, id_list):
            item.id = id

        await self._db.exec(
            script=f'append!{{loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")}}',
            params=(pd.DataFrame(
                    [(item.id, item.username, item.password, item.role_id) for item in user_list],
                    columns=['id', 'username', 'password', 'role_id'],
                ),),
        )
        self._logger.debug(f'succeeded to insert user with id_list={id_list}, user_count={len(user_list)}')
        return id_list

    async def upsert(self, user_field: UserField | list[UserField]) -> None:
        """Upsert user

        Note:
            This template uses DolphinDB `upsert!` with `id` as the key column.
            Do not use this method for pure inserts, because its performance is
            significantly worse than `insert`. Accepts either a single
            UserField or a list of UserField.

        Args:
            user_field: User field object or list of user field objects
        """
        if self._db is None:
            message = 'missing db'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        user_list = user_field if isinstance(user_field, list) else [user_field]
        if not user_list:
            self._logger.debug(f'skip dolphindb upsert because user_list is empty with table={self._TABLE_NAME}')
            return None

        await self._db.exec(
            script=f'upsert!{{loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")}}',
            # ignoreNull=False means NULL values in newData will also overwrite existing values.
            params=(pd.DataFrame(
                    [(item.id, item.username, item.password, item.role_id) for item in user_list],
                    columns=['id', 'username', 'password', 'role_id'],
                ), False, 'id'),
        )
        self._logger.debug(f'succeeded to upsert user with user_count={len(user_list)}')
        return None

    async def update_by_id(
        self,
        id: int,
        params: dict[str, Any],
    ) -> None:
        """Update user by ID

        Args:
            id: User ID
            params: Update parameter dictionary, supported keys:
                - username: Username (optional)
                - password: Password (optional)
                - role_id: Role ID (optional)

        Raises:
            Error: Thrown when update fails
        """
        if self._db is None:
            message = f'missing db with id={id}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        update_clause_list = []

        if "username" in params:
            update_clause_list.append(f'username = {DolphinDB.to_literal(params["username"])}')
        if "password" in params:
            update_clause_list.append(f'password = {DolphinDB.to_literal(params["password"])}')
        if "role_id" in params:
            update_clause_list.append(f'role_id = {DolphinDB.to_literal(params["role_id"])}')

        if not update_clause_list:
            return

        script = f'''
        update loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")
        set {", ".join(update_clause_list)}
        where id = {DolphinDB.to_literal(id)}
        '''

        await self._db.exec(script)
        self._logger.debug(f'succeeded to update user with id={id}')

    async def delete_by_id(self, id: int) -> None:
        """Delete user by ID

        Args:
            id: User ID

        Raises:
            Error: Thrown when deletion fails
        """
        if self._db is None:
            message = f'missing db with id={id}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        script = f'''
        delete from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")
        where id = {DolphinDB.to_literal(id)}
        '''

        await self._db.exec(script)
        self._logger.debug(f'succeeded to delete user with id={id}')

    async def find_by_id(
        self,
        id: int,
        field_type: FieldType = FieldType.SIMPLE,
    ) -> UserField | None:
        """Find user by ID

        Args:
            id: User ID
            field_type: Query type (FieldType.SIMPLE or FieldType.FULL)

        Returns:
            User field object, returns None if not found
        """
        if self._db is None:
            message = f'missing db with id={id}, field_type={field_type}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        if field_type == FieldType.FULL:
            script = f'''
            t_user = select id, username, password, role_id from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}") where id = {DolphinDB.to_literal(id)}
            t_role = loadTable("dfs://{self._config["db_path"]}", "t_role")
            select t_user.id, t_user.username, t_user.password, t_user.role_id, t_role.id as t_role_id, t_role.name as role_name from lj(t_user, t_role, `role_id, `id)
            '''
        else:
            script = f'''
            select id, username, password, role_id from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}") where id = {DolphinDB.to_literal(id)}
            '''

        row_list = await self._db.exec(script)
        if row_list is None or row_list.empty:
            self._logger.debug(f'succeeded to find user by id with id={id}, result=None')
            return None

        user_field = self._map_to_field(row_list.iloc[0], field_type)
        self._logger.debug(f'succeeded to find user by id with id={id}')
        return user_field

    async def find(
        self,
        params: dict[str, Any] | None = None,
        orderby: list[tuple[str, str]] | None = None,
        field_type: FieldType = FieldType.SIMPLE,
        page: int = 1,
        page_size: int = sys.maxsize,
    ) -> tuple[list[UserField], Pagination]:
        """Find users

        Args:
            params: Query parameter dictionary, supported keys:
                - username: Username (optional)
                - password: Password (optional)
                - role_id: Role ID (optional)
            orderby: Order spec list, each item is a (field_name, direction) tuple;
                direction must be 'asc' or 'desc'; order follows list order,
                defaults to [('id', 'desc')] when None or empty
            field_type: Query type (FieldType.SIMPLE or FieldType.FULL)
            page: Page number (starting from 1)
            page_size: Number of items per page

        Returns:
            User field object list with pagination info
        """
        if self._db is None:
            message = f'missing db with field_type={field_type}, page={page}, page_size={page_size}'
            self._logger.error(message)
            raise Error(DbErrc.MISSING_DB.value, message)

        params = params or {}
        condition_list = []

        if params.get("username") is not None:
            condition_list.append(f'username = {DolphinDB.to_literal(params["username"])}')
        if params.get("password") is not None:
            condition_list.append(f'password = {DolphinDB.to_literal(params["password"])}')
        if params.get("role_id") is not None:
            condition_list.append(f'role_id = {DolphinDB.to_literal(params["role_id"])}')

        order_part_list = []
        for field, direction in (orderby or [('id', 'desc')]):
            if direction not in ('asc', 'desc'):
                message = f'invalid order direction with field={field}, direction={direction}'
                self._logger.error(message)
                raise Error(DbErrc.INVALID_ORDERBY.value, message)
            if field not in self._ORDER_FIELD_SET:
                message = f'invalid order field with field={field}'
                self._logger.error(message)
                raise Error(DbErrc.INVALID_ORDERBY.value, message)
            order_part_list.append(f'{field} {direction}')

        where_clause = ('where ' + ' and '.join(condition_list)) if condition_list else ''
        order_clause = 'order by ' + ', '.join(order_part_list)
        offset = (page - 1) * page_size

        if field_type == FieldType.FULL:
            query_script = f'''
            t_user = select id, username, password, role_id from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}") {where_clause} {order_clause} limit {offset}, {page_size}
            t_role = loadTable("dfs://{self._config["db_path"]}", "t_role")
            select t_user.id, t_user.username, t_user.password, t_user.role_id, t_role.id as t_role_id, t_role.name as role_name from lj(t_user, t_role, `role_id, `id)
            '''
        else:
            query_script = f'''
            select id, username, password, role_id from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}") {where_clause} {order_clause} limit {offset}, {page_size}
            '''

        count_script = f'''
        select count(*) as total
        from loadTable("dfs://{self._config["db_path"]}", "{self._TABLE_NAME}")
        {where_clause}
        '''

        result_list = await self._db.batch_exec(
            scripts=[
                query_script,
                count_script,
            ]
        )
        count_df = result_list[1] if result_list[1] is not None else pd.DataFrame()

        total = int(count_df.iloc[0]["total"]) if not count_df.empty else 0
        total_pages = (total + page_size - 1) // page_size if total > 0 else 0
        pagination = Pagination(
            page=page,
            page_size=page_size,
            total=total,
            total_pages=total_pages,
            has_next=page < total_pages if total_pages > 0 else False,
            has_prev=page > 1 and total > 0,
        )
        user_df = result_list[0] if result_list[0] is not None else pd.DataFrame()
        user_field_list = [self._map_to_field(row, field_type) for _, row in user_df.iterrows()]
        self._logger.debug(f'succeeded to find users with field_type={field_type}, page={page}, page_size={page_size}, total={total}')
        return user_field_list, pagination

    def _map_to_field(
        self,
        row: pd.Series,
        field_type: FieldType,
    ) -> UserField:
        if field_type == FieldType.FULL:
            return UserField(
                id=int(row["id"]),
                username=str(row["username"]),
                password=str(row["password"]),
                role_id=int(row["role_id"]),
                role=RoleField(
                    id=int(row["t_role_id"]),
                    name=str(row["role_name"]),
                ) if pd.notna(row["t_role_id"]) else None,
            )
        return UserField(
            id=int(row["id"]),
            username=str(row["username"]),
            password=str(row["password"]),
            role_id=int(row["role_id"]),
        )
```
