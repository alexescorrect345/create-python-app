## CLI Program Specifics

This document contains CLI-specific code and configuration that differs from the shared content in `SKILL.md`.

---

### Step 11: app/main.py (CLI)

Create `app/main.py` with the following content:

```python
import asyncio
import logging
import os
import tomllib

from app.common import Error

# Optional: Only import if the user chose a database in Step 1
# from app.db.SqliteDB import SqliteDB


async def main() -> None:
    # Load configuration file
    env = os.getenv('APP_ENV')
    if not env or not env.strip():
        raise SystemExit('APP_ENV must be set and nonempty')
    config_path = f'config/config.{env}.toml'

    try:
        with open(config_path, 'rb') as f:
            config = tomllib.load(f)
    except Exception as e:
        raise SystemExit(f'failed to load configuration with env={env}, config_path={config_path}, error={e}') from e

    try:
        logging.basicConfig(
            level=config["log"]["main"],
            format='%(asctime)s.%(msecs)03d [%(process)d][%(name)-10s:%(lineno)4d][%(levelname)-7s] - %(message)s',
            datefmt='%Y-%m-%d %H:%M:%S'
        )
    except Exception as e:
        raise SystemExit(f'failed to initialize logging with env={env}, config_path={config_path}, error={e}') from e

    # Initialize logger (after logging.basicConfig)
    logger = logging.getLogger(__name__)

    # sqlite_db = SqliteDB()
    try:

        # Optional: Database initialization (only if user chose a database in Step 1)
        # sqlite_db.init(config=config["app"]["db"]["sqlitedb"])
        # await sqlite_db.connect()

        logger.info(f'succeeded to start application with env={env}')

    except Error as e:
        logger.exception(f'failed to handle with env={env}, code={e.code}, message={e.message}')
        raise SystemExit(1) from e

    except Exception as e:
        logger.exception(f'failed to run application with env={env}')
        raise SystemExit(1) from e
    # finally:
    #     await sqlite_db.close()


if __name__ == '__main__':
    asyncio.run(main())
```

Add a `finally` block only if `main()` owns resources that need cleanup, such as a database connection or an API session.

---

## Feature Creation Process (CLI)

### Step 4: Define Error Codes (common.py) (CLI)

Define `Errc` in `app/feature/{name}/common.py` using the approved numbering scheme from `SKILL.md` Step 5.

### Step 5: Initialize Feature in app/main.py (CLI)

Initialize feature modules in `app/main.py` following the dependency pattern: **DAO** → **Service**. Only create DAO if a database is configured.

---

## API Class Creation Process (CLI)

### Step 6: Initialize API Class in app/main.py (CLI)

Initialize the API class in `app/main.py`, modify at the following locations:

#### 1. Import Section (top of file)

```python
# Optional: Only import if the user chose a database in Step 1
# from app.db.SqliteDB import SqliteDB
# === Add API-related imports ===
from app.api import {Name}Api
```

#### 2. Initialization Section (inside main function, after logging initialization)

Construct before `try`, then initialize inside it after database setup:

```python
    {name}_api = {Name}Api()
    try:
        # Connect the optional database first.
        {name}_api.init(api_config=config["app"]["api"]["{name}"])
        # Run application logic here.
    finally:
        await {name}_api.close()
        # Close the optional database last.
```

#### 3. Cleanup Section (inside the finally block)

If a one-shot client owns its connection within the request method, it does not need a `close()` call in `main()`. Call its `init(...)` only if it requires initialization outside the request method.

#### 4. Use in Service (optional)

If the API client needs to be used by a feature's service, inject it during feature initialization:

```python
        # === Initialize feature and inject API client ===
        my_service = MyService()
        my_service.set_{name}_api(api={name}_api)  # Inject API client
```

If the service needs configuration, pass it to a separate `init(...)` method, not to the constructor.
