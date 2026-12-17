## Web Service

### Append to config/config.toml.tpl

```toml
[web]
host = "0.0.0.0"  # Listen on all IPv4 interfaces
port = 4002
body_limit = 10485760  # Request body limit in bytes
cors = false
```

### app/middleware.py

```python
import logging
import time
from collections.abc import Awaitable, Callable

from aiohttp import web

from app.common import (
    Errc,
    Error,
    ErrorResponse,
)

logger = logging.getLogger(__name__)


@web.middleware
async def error_middleware(
    request: web.Request,
    handler: Callable[[web.Request], Awaitable[web.StreamResponse]],
) -> web.StreamResponse:
    try:
        return await handler(request)
    except Error as e:
        logger.exception(f'failed to handle with path={request.path}, code={e.code}, message={e.message}')
        return web.json_response(ErrorResponse(code=e.code, message=e.message).to_dict(), status=400)
    except web.HTTPException as e:
        message = f'failed to handle http exception with path={request.path}, status={e.status}'
        logger.exception(message)
        return web.json_response(
            ErrorResponse(code=Errc.INTERNAL_SERVER_ERROR.value, message=message).to_dict(),
            status=e.status
        )
    except Exception:
        logger.exception(f'failed to handle request with path={request.path}')
        return web.json_response(
            ErrorResponse(code=Errc.INTERNAL_SERVER_ERROR.value, message='internal server error').to_dict(),
            status=500
        )


@web.middleware
async def logging_middleware(
    request: web.Request,
    handler: Callable[[web.Request], Awaitable[web.StreamResponse]],
) -> web.StreamResponse:
    start_time = time.perf_counter()
    logger.debug(f'{request.method} {request.path}')
    response = await handler(request)
    elapsed_s = time.perf_counter() - start_time
    logger.info(f'[{elapsed_s:.3f}s] {request.method} {request.path} - {response.status}')

    return response


@web.middleware
async def cors_middleware(
    request: web.Request,
    handler: Callable[[web.Request], Awaitable[web.StreamResponse]],
) -> web.StreamResponse:
    if request.method == 'OPTIONS':
        response = web.Response(status=200)
        response.headers["Access-Control-Max-Age"] = '86400'
    else:
        response = await handler(request)

    response.headers["Access-Control-Allow-Origin"] = '*'
    response.headers["Access-Control-Allow-Methods"] = 'GET, POST, PUT, DELETE, OPTIONS, PATCH'
    response.headers["Access-Control-Allow-Headers"] = 'Content-Type, Authorization'

    return response
```

### app/main.py

Uncomment SQLite lines if selected. For DolphinDB, adapt the class, config, keys and hooks. Omit database code otherwise.

```python
import logging
import os
import tomllib

from aiohttp import web

# from app.db.SqliteDB import SqliteDB
from app.middleware import (
    cors_middleware,
    error_middleware,
    logging_middleware,
)


def main() -> None:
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

    host = config["web"]["host"]
    port = config["web"]["port"]

    async def hello(request: web.Request) -> web.Response:
        """Health check endpoint"""
        return web.Response(text='hello')

    async def on_startup(app: web.Application) -> None:
        """Initialize async resources."""
        logger.info(f'ready to start application with env={env}, host={host}, port={port}')

        try:
            sqlite_db = app.get("sqlite_db")
            if sqlite_db is not None:
                await sqlite_db.connect()
        except BaseException:
            logger.exception(f'failed to start application with env={env}, host={host}, port={port}')
            await on_cleanup(app)
            raise

        logger.info(f'succeeded to start application with env={env}, host={host}, port={port}')

    async def on_cleanup(app: web.Application) -> None:
        """Release resources after shutdown or partial startup."""
        logger.info(f'ready to cleanup application with env={env}, host={host}, port={port}')

        sqlite_db = app.get("sqlite_db")
        if sqlite_db is not None:
            await sqlite_db.close()

        logger.info(f'succeeded to cleanup application with env={env}, host={host}, port={port}')

    # sqlite_db = SqliteDB()
    # sqlite_db.init(config=config["app"]["db"]["sqlitedb"])

    cors_enabled = config["web"]["cors"]
    middlewares = [logging_middleware, error_middleware]
    if cors_enabled:
        middlewares.insert(1, cors_middleware)
    app = web.Application(middlewares=middlewares, client_max_size=config["web"]["body_limit"])
    logger.info(f'CORS middleware {"enabled" if cors_enabled else "disabled"} with env={env}, cors_enabled={cors_enabled}')

    # app["sqlite_db"] = sqlite_db

    app.router.add_get('/hello', hello)
    app.on_startup.append(on_startup)
    app.on_cleanup.append(on_cleanup)

    logger.info(f'ready to run application with env={env}, host={host}, port={port}')
    web.run_app(app, host=host, port=port)


if __name__ == '__main__':
    main()
```

## Optional wiring in app/main.py

Use `SKILL.md` for feature `common.py`. Select feature and API lines independently. Include DAO code only for database-backed features and `init_table()` only when needed.

### Imports

```python
from app.api import {Name}Api
from app.common import Errc, Error
from app.feature.user import (
    # UserDao,
    UserHandler,
    UserService,
)
```

### In main(), after database initialization and before web.Application

```python
    {name}_api = {Name}Api()

    # user_dao = UserDao()
    # user_dao.set_db(db=sqlite_db)
    # DolphinDB only, after set_db():
    # user_dao.init(config=config["app"]["db"]["dolphindb"])

    user_service = UserService()
    # user_service.set_user_dao(user_dao=user_dao)
    # user_service.set_{name}_api(api={name}_api)  # If needed

    user_handler = UserHandler()
    user_handler.set_user_service(user_service=user_service)
```

### After existing routes, before hook registration

```python
    app["{name}_api"] = {name}_api
    # app["user_dao"] = user_dao  # For table initialization
    user_handler.register_routes(app)
```

### Inside the on_startup try block, after database connection

```python
            user_dao = app.get("user_dao")
            if user_dao is None:
                message = 'missing dao with name=user_dao'
                logger.error(message)
                raise Error(Errc.MISSING_DAO.value, message)
            await user_dao.init_table()

            {name}_api = app["{name}_api"]
            {name}_api.init(api_config=config["app"]["api"]["{name}"])
```

### In on_cleanup, replace the database close block

Without a database, keep only the `try` body, unindented.

```python
        try:
            {name}_api = app.get("{name}_api")
            if {name}_api is None:
                message = 'missing api with name={name}_api'
                logger.error(message)
                raise Error(Errc.MISSING_API.value, message)
            await {name}_api.close()
        finally:
            sqlite_db = app.get("sqlite_db")
            if sqlite_db is not None:
                await sqlite_db.close()
```
