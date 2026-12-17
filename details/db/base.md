### Step 9: Create Database Layer

This step is optional for both CLI and Web. Only execute when the user chose a database in Step 1. Skip if None was chosen.

#### Database Configuration

Add only the selected database section to `config/config.toml.tpl`.

**SQLite**

```toml
# Database configuration
[app.db.sqlitedb]
db_path = "./data/main.db"  # SQLite database file path
timeout_s = 5.0  # Database operation timeout (seconds)
```

**DolphinDB**

```toml
# Database configuration
[app.db.dolphindb]
db_path = "myapp"
host = "localhost"
port = 8848
userid = ""
password = ""
reconnect_count = 0
read_timeout_s = 5
write_timeout_s = 5
```

#### 9.1 Create `app/db/__init__.py`

```python
from app.db.DB import DB

__all__ = ['DB']
```

#### 9.2 Create `app/db/DB.py`

```python
from abc import ABC, abstractmethod
from typing import Any


class DB(ABC):
    """Database abstract base class"""

    def __init__(self) -> None:
        """Set default configuration and connection state."""
        self._config: dict[str, Any] = {}
        self._connection: Any = None
        self._closed = False

    @abstractmethod
    def init(self, config: dict[str, Any]) -> None:
        """Validate and store configuration before connecting."""
        pass

    def is_connected(self) -> bool:
        """Whether database is connected"""
        return not self._closed and self._connection is not None

    @abstractmethod
    async def connect(self) -> None:
        """Connect to database"""
        pass

    @abstractmethod
    async def close(self) -> None:
        """Close database connection"""
        pass

    @abstractmethod
    async def exec(
        self,
        script: str,
        params: tuple[Any, ...] | None = None
    ) -> Any:
        """Execute script

        Args:
            script: Script to execute
            params: Parameter tuple (semantics are backend-specific)

        Returns:
            Execution result, or None if no return value
        """
        pass

    @abstractmethod
    async def batch_exec(
        self,
        scripts: list[str],
        params_list: list[tuple[Any, ...] | None] | None = None
    ) -> list[Any]:
        """Batch execute scripts

        Args:
            scripts: Script list to execute
            params_list: Parameter tuple list, default None (treated as empty list)

        Returns:
            Execution result list, one entry per script (in order)
        """
        pass
```

#### 9.3 Create `app/db/common.py`

```python
from enum import Enum


class Errc(Enum):
    """Database error code enum"""

    UNKNOWN_ERROR = 'myapp::db::000'

    NOT_CONNECTED = 'myapp::db::001'

    MISSING_DB_PATH = 'myapp::db::100'
    MISSING_SCRIPT = 'myapp::db::101'
    MISSING_HOST = 'myapp::db::102'
    MISSING_PORT = 'myapp::db::103'
    MISSING_USERID = 'myapp::db::104'
    MISSING_PASSWORD = 'myapp::db::105'
    MISSING_DB = 'myapp::db::106'

    INVALID_VALUE_TYPE = 'myapp::db::200'
    INVALID_ORDERBY = 'myapp::db::201'

    FAILED_TO_CONNECT = 'myapp::db::300'
    FAILED_TO_DISCONNECT = 'myapp::db::301'
    FAILED_TO_MK_DB_DIR = 'myapp::db::302'
    FAILED_TO_EXEC = 'myapp::db::303'
    FAILED_TO_FIND_INSERTED_ID = 'myapp::db::304'
```

#### 9.4 Create `app/db/{Name}DB.py` (Optional)

Only execute this step if the user selected a database in Step 1 (user chose SQLite/DolphinDB).

Based on the database type selected by the user, create the corresponding database implementation class following the steps in the matching doc:
- **SQLite**: `details/db/create-sqlite-database.md` → `SqliteDB.py`
- **DolphinDB**: `details/db/create-dolphindb-database.md` → `DolphinDB.py`
