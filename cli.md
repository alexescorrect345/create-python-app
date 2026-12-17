## CLI Program

### app/main.py

Uncomment SQLite lines only if selected. Adapt the class and config for other databases.

```python
import asyncio
import logging
import os
import tomllib

from app.common import Error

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

## Feature initialization

Use `SKILL.md` for feature `common.py`. In `app/main.py`, initialize the DAO (database-backed features only) before the service.

## API clients in app/main.py

### Imports

```python
from app.api import {Name}Api
```

### Initialization and cleanup

After logging setup, construct the client before the application `try` block. Initialize it inside the block after database setup:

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

### One-shot clients

If a one-shot client owns its connection within the request method, it does not need a `close()` call in `main()`. Call its `init(...)` only if it requires initialization outside the request method.

### Optional service injection

If the API client needs to be used by a feature's service, inject it during feature initialization:

```python
        # === Initialize feature and inject API client ===
        my_service = MyService()
        my_service.set_{name}_api(api={name}_api)  # Inject API client
```

If the service needs configuration, pass it to a separate `init(...)` method, not to the constructor.
