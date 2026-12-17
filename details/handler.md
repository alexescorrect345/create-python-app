## Handler: `app/feature/{name}/handler.py`

Handle HTTP only. Delegate business logic and field validation to the Service (`service.md`); let business errors propagate to `error_middleware`. Use the same Handler for SQLite and DolphinDB.

See `check-python-code-style`:

- `naming.md`: operation names across layers.
- `typing.md`: member order.
- `logic.md`: initialization and dependency checks.
- `exception.md`: error conversion, chaining and propagation.
- `log.md`: error logging and missing-resource messages.

### Method and Route Order

- Define `register_routes` immediately after the setters.
- Define public operations and register routes in this order: `insert`/`insert_*` → `update`/`update_*` → `delete`/`delete_*` → `find`/`find_*`.

### Request and Service Rules

- Match Service signatures and use exact parameter names for local arguments. Correct: `id=id`. Incorrect: `id=user_id`.
- Parse path parameters in the Handler using the Service's ID type (`int` here, possibly `str`). Catch conversion failures locally with `except Exception as e` and use the matching `CommonErrc` (e.g. `INVALID_ID`).
- Use `read_json_object` from `app.common` for JSON object bodies. Never duplicate parsing or shape checks. Malformed JSON and non-object bodies raise `Error` with `CommonErrc.INVALID_JSON.value`. Pass fields unchanged.
- Never convert or validate query values here, even numeric strings. For lists, pass `payload: dict[str, str] = dict(request.query)` as `payload=payload`. For single-resource queries supporting `field_type`, pass `request.query.get("field_type", 'simple')` as `raw_field_type`.
- Check for `None` before each Service call. For `CommonErrc.MISSING_SERVICE`, log the path ID if available, otherwise `payload_keys` for body or list requests. Never log payload values.

### Query Rules (Service)

- For `find_by_id` and `find`, normalize `field_type` to lowercase: `simple` (default) or `full`.
- List filters are optional. Convert `role_id` from an integer string. Ignore invalid `role_id` and blank or invalid `username` values.
- List controls: `orderby` takes comma-separated `field:direction` pairs (`asc` or `desc`, e.g. `id:desc,username:asc`), default `id:desc`. `page` and `page_size` are positive integers. Explicit `page` requires `page_size`. Size alone selects page 1; omit both for all items.
- Raise `Error` for invalid controls, including `field_type`. Apply defaults only when omitted.

### Responses

Use `SuccessResponse` with its default timestamp. Serialize only public fields via `to_dict()`.

| Operation | HTTP | `data` |
|---|---|---|
| `insert` | 201 | `{"id": id}` |
| `update_by_id`, `delete_by_id` | 200 | `{}` |
| `find_by_id` | 200 | Object or `null` if absent |
| `find` | 200 | `{"items": [...], "pagination": {...}}` |

### `main.py`

Inject the Service before registering routes. Omit `init()` when no configuration is needed.

```python
from app.feature.user import UserHandler

user_handler = UserHandler()
user_handler.set_user_service(user_service=user_service)
user_handler.register_routes(app)
```

### `app/feature/user/handler.py`

```python
import logging

from aiohttp import web

from app.common import (
    Errc as CommonErrc,
    Error,
    SuccessResponse,
    read_json_object,
)
from app.feature.user.service import UserService


class UserHandler:
    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        self._user_service: UserService | None = None

    def set_user_service(self, user_service: UserService) -> None:
        self._user_service = user_service

    def register_routes(self, app: web.Application) -> None:
        app.router.add_post('/users', self.insert)
        app.router.add_put('/users/{id}', self.update_by_id)
        app.router.add_delete('/users/{id}', self.delete_by_id)
        app.router.add_get('/users/{id}', self.find_by_id)
        app.router.add_get('/users', self.find)
        self._logger.info('user routes registered')

    async def insert(self, request: web.Request) -> web.Response:
        payload = await read_json_object(request=request)
        if self._user_service is None:
            message = f'missing user_service with payload_keys={list(payload)}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        id = await self._user_service.insert(payload=payload)
        return web.json_response(SuccessResponse(data={"id": id}).to_dict(), status=201)

    async def update_by_id(self, request: web.Request) -> web.Response:
        raw_id = request.match_info["id"]
        try:
            id = int(raw_id)
        except Exception as e:
            message = f'failed to parse id for not an integer with raw_id={raw_id}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_ID.value, message) from e

        payload = await read_json_object(request=request)
        if self._user_service is None:
            message = f'missing user_service with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        await self._user_service.update_by_id(id=id, payload=payload)
        return web.json_response(SuccessResponse().to_dict())

    async def delete_by_id(self, request: web.Request) -> web.Response:
        raw_id = request.match_info["id"]
        try:
            id = int(raw_id)
        except Exception as e:
            message = f'failed to parse id for not an integer with raw_id={raw_id}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_ID.value, message) from e

        if self._user_service is None:
            message = f'missing user_service with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        await self._user_service.delete_by_id(id=id)
        return web.json_response(SuccessResponse().to_dict())

    async def find_by_id(self, request: web.Request) -> web.Response:
        raw_id = request.match_info["id"]
        try:
            id = int(raw_id)
        except Exception as e:
            message = f'failed to parse id for not an integer with raw_id={raw_id}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_ID.value, message) from e

        if self._user_service is None:
            message = f'missing user_service with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        raw_field_type = request.query.get("field_type", 'simple')
        user_field = await self._user_service.find_by_id(id=id, raw_field_type=raw_field_type)
        data = user_field.to_dict() if user_field is not None else None
        return web.json_response(SuccessResponse(data=data).to_dict())

    async def find(self, request: web.Request) -> web.Response:
        payload: dict[str, str] = dict(request.query)
        if self._user_service is None:
            message = f'missing user_service with payload_keys={list(payload)}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        user_field_list, pagination = await self._user_service.find(payload=payload)
        data = {
            "items": [user_field.to_dict() for user_field in user_field_list],
            "pagination": pagination.to_dict(),
        }
        return web.json_response(SuccessResponse(data=data).to_dict())
```
