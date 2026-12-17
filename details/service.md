## Service: `app/feature/{name}/service.py`

Validate inputs, enforce business rules, build and return Field objects.

See `check-python-code-style`:

- `naming.md`: file splitting, instance names and `FieldType` values.
- `typing.md`: method order.
- `log.md`: logger placement and error logging.
- `logic.md`: initialization, dependency checks, field validation and the integer parsing example.

### File and Class Layout

- Export all Services from the feature's `__init__.py`, including split classes.
- Start each class with a docstring.
- Business method order (skip absent groups): `insert`/`insert_*`/`batch_insert` → `upsert`/`upsert_*` → `update`/`update_*` → `delete`/`delete_*` → `find_by_id` → `find` → other queries.

### DAO Contract

- One Service for both databases. Only the DAO accesses the database, binds parameters, runs SQL/scripts and generates IDs (SQLite `AUTOINCREMENT`; DolphinDB `max(id) + 1`, `_INIT_SEQ` if empty).
- Match DAO ID types (`int` here, possibly `str`). Skip unsupported operations; mirror optional `batch_insert` and `upsert` signatures (DolphinDB, `dao.md`).
- Match DAO parameter names exactly for corresponding parameters, locals and results. Correct: `find_by_id(id)`. Incorrect: `find_by_id(user_id)`.
- Check DAO at each public operation's entry; private validators rely on it. Use `CommonErrc.MISSING_DAO` and include the ID when available.
- No database: access the source directly; omit DAO imports, attributes, setters, injection and checks.

### Field Validation

- Set `check_exist=True` for usernames only on insert/update. Public operations decide whether a matching `UserField` conflicts.
- Pass `payload.get("field")` without membership checks. Optional update fields and filters: set `allow_none=True`, omit `None` from DAO parameters.
- Normalize integers before business checks or DAO calls; catch `Exception as e` for integer parsing.
- Strip usernames; reject blanks. Passwords: non-empty strings, whitespace preserved.

### User Operations

| Method | Contract |
|---|---|
| `insert` | Require `role_id`, `username`, `password`. Any username match raises `USERNAME_ALREADY_EXISTS`. Omit `id` on creation; return DAO-generated ID. |
| `update_by_id` | All three optional. Empty payload: return immediately. Otherwise load record or raise `MISSING_USER_FIELD`. Only another ID's username conflicts. Write valid changes only; skip empty writes. Return `None`. |
| `delete_by_id` | Delete by ID; return `None`. |
| `find_by_id` | `UserField` or `None` if absent. |
| `find` | `(list[UserField], Pagination)`. Ignore invalid `role_id` and blank/invalid `username` filters. No uniqueness check. |

### Query Processing

- Web Handlers parse path IDs, pass raw `field_type` as `raw_field_type` to `find_by_id`, and pass `payload = dict(request.query)` to `find(payload=payload)` for both filters and controls.
- Both queries use `_validate_field_type` for case-insensitive conversion (default `simple`, error `INVALID_FIELD_TYPE`).
- Use `app.common` helpers `validate_orderby`, `validate_page`, `validate_page_size`. Set `allow_none=True` only for omitted optional controls; malformed or empty strings raise matching common `INVALID_*` errors.
- Explicit `page` (even `1`) requires `page_size`; otherwise raise `MISSING_PAGE_SIZE`.
- Common validators cap each value at `2**63 - 1`. Reject offsets above that limit with `INVALID_PAGE` before calling the DAO.
- `orderby`: comma-separated `field:direction` pairs (`asc`/`desc`); pass `None` if omitted for DAO default `id:desc`. `page`, `page_size`: positive integers or integer strings; defaults 1 and unlimited (`sys.maxsize`).

### `main.py`

Inject the DAO before use. This Service needs no configuration or `init()`.

```python
from app.feature.user import UserService

user_service = UserService()
user_service.set_user_dao(user_dao=user_dao)
```

### `app/feature/user/service.py`

```python
import logging
import sys
from typing import Any

from app.common import (
    Errc as CommonErrc,
    Error,
    Pagination,
    validate_orderby,
    validate_page,
    validate_page_size,
)
from app.feature.user.common import Errc as UserErrc, FieldType
from app.feature.user.dao import UserDao
from app.feature.user.field import UserField


class UserService:
    """User Service"""

    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        self._user_dao: UserDao | None = None

    def set_user_dao(self, user_dao: UserDao) -> None:
        self._user_dao = user_dao

    async def insert(self, payload: dict[str, Any]) -> int:
        if self._user_dao is None:
            message = 'missing user_dao'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_DAO.value, message)

        role_id = self._validate_role_id(payload.get("role_id"))
        user_field = await self._validate_username(payload.get("username"), check_exist=True)
        if isinstance(user_field, UserField):
            message = f'username already exists with username={user_field.username}, existing_user_id={user_field.id}'
            self._logger.error(message)
            raise Error(UserErrc.USERNAME_ALREADY_EXISTS.value, message)
        password = self._validate_password(payload.get("password"))
        new_user_field = UserField(role_id=role_id, username=user_field, password=password)
        id = await self._user_dao.insert(new_user_field)
        self._logger.info(f'succeeded to insert user with id={id}, user_field={new_user_field}')
        return id

    async def update_by_id(
        self,
        id: int,
        payload: dict[str, Any],
    ) -> None:
        if self._user_dao is None:
            message = f'missing user_dao with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_DAO.value, message)
        if not payload:
            self._logger.warning(f'empty payload for update user with id={id}')
            return
        current_user_field = await self._user_dao.find_by_id(id)
        if not current_user_field:
            message = f'missing user_field with id={id}'
            self._logger.error(message)
            raise Error(UserErrc.MISSING_USER_FIELD.value, message)

        role_id = self._validate_role_id(payload.get("role_id"), allow_none=True)
        params: dict[str, Any] = {}
        if role_id is not None and role_id != current_user_field.role_id:
            params["role_id"] = role_id

        user_field = await self._validate_username(payload.get("username"), check_exist=True, allow_none=True)
        if isinstance(user_field, UserField):
            if user_field.id != id:
                message = f'username already exists with id={id}, existing_user_id={user_field.id}'
                self._logger.error(message)
                raise Error(UserErrc.USERNAME_ALREADY_EXISTS.value, message)
            username = user_field.username
        else:
            username = user_field
        if username is not None and username != current_user_field.username:
            params["username"] = username

        password = self._validate_password(payload.get("password"), allow_none=True)
        if password is not None and password != current_user_field.password:
            params["password"] = password
        if not params:
            self._logger.info(f'no user fields changed with id={id}')
            return
        await self._user_dao.update_by_id(id, params=params)
        self._logger.info(f'succeeded to update user with id={id}')

    async def delete_by_id(self, id: int) -> None:
        if self._user_dao is None:
            message = f'missing user_dao with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_DAO.value, message)
        await self._user_dao.delete_by_id(id)
        self._logger.info(f'succeeded to delete user with id={id}')

    async def find_by_id(
        self,
        id: int,
        raw_field_type: str = 'simple',
    ) -> UserField | None:
        if self._user_dao is None:
            message = f'missing user_dao with id={id}'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_DAO.value, message)
        field_type = self._validate_field_type(raw_field_type)
        return await self._user_dao.find_by_id(id, field_type)

    async def find(self, payload: dict[str, Any]) -> tuple[list[UserField], Pagination]:
        if self._user_dao is None:
            message = 'missing user_dao'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_DAO.value, message)

        field_type = self._validate_field_type(payload.get("field_type", 'simple'))
        raw_orderby = payload.get("orderby")
        orderby = validate_orderby(raw_orderby, allow_none=raw_orderby is None)
        raw_page = payload.get("page")
        page = validate_page(raw_page, allow_none=raw_page is None) or 1
        raw_page_size = payload.get("page_size")
        page_size = validate_page_size(raw_page_size, allow_none=raw_page is None and raw_page_size is None) or sys.maxsize
        if (page - 1) * page_size > 2**63 - 1:
            message = f'invalid page for offset exceeding the signed 64-bit limit with page={page}, page_size={page_size}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_PAGE.value, message)

        role_id = self._validate_role_id(payload.get("role_id"), allow_none=True)
        params: dict[str, Any] = {}
        if role_id is not None:
            params["role_id"] = role_id
        user_field = await self._validate_username(payload.get("username"), allow_none=True)
        if user_field is not None:
            params["username"] = user_field
        return await self._user_dao.find(
            params=params,
            orderby=orderby,
            page=page,
            page_size=page_size,
            field_type=field_type,
        )

    def _validate_field_type(
        self,
        raw_field_type: Any,
        allow_none: bool = False,
    ) -> FieldType | None:
        if not isinstance(raw_field_type, str):
            if allow_none:
                return None
            message = f'invalid field_type for not a string with raw_field_type={raw_field_type}'
            raise Error(CommonErrc.INVALID_FIELD_TYPE.value, message)
        try:
            return FieldType(raw_field_type.lower())
        except ValueError as e:
            if allow_none:
                return None
            message = f'invalid field_type for not "simple" or "full" with raw_field_type={raw_field_type}'
            raise Error(CommonErrc.INVALID_FIELD_TYPE.value, message) from e

    def _validate_role_id(
        self,
        raw_role_id: Any,
        allow_none: bool = False,
    ) -> int | None:
        if raw_role_id is None:
            if allow_none:
                return None
            message = f'missing role_id with raw_role_id={raw_role_id}'
            raise Error(UserErrc.MISSING_ROLE_ID.value, message)
        if isinstance(raw_role_id, int) and not isinstance(raw_role_id, bool):
            return raw_role_id
        if not isinstance(raw_role_id, str):
            if allow_none:
                return None
            message = f'invalid role_id for not an integer or string with raw_role_id={raw_role_id}'
            raise Error(UserErrc.INVALID_ROLE_ID.value, message)
        try:
            return int(raw_role_id)
        except Exception as e:
            if allow_none:
                return None
            message = f'invalid role_id for not an integer with raw_role_id={raw_role_id}'
            raise Error(UserErrc.INVALID_ROLE_ID.value, message) from e

    async def _validate_username(
        self,
        raw_username: Any,
        check_exist: bool = False,
        allow_none: bool = False,
    ) -> str | UserField | None:
        if raw_username is None:
            if allow_none:
                return None
            message = f'missing username with raw_username={raw_username}'
            raise Error(UserErrc.MISSING_USERNAME.value, message)
        if not isinstance(raw_username, str):
            if allow_none:
                return None
            message = f'invalid username for not a string with raw_username={raw_username}'
            raise Error(UserErrc.INVALID_USERNAME.value, message)
        username = raw_username.strip()
        if not username:
            if allow_none:
                return None
            message = f'invalid username for blank with raw_username={raw_username}'
            raise Error(UserErrc.INVALID_USERNAME.value, message)
        if check_exist:
            user_list, _ = await self._user_dao.find({"username": username})
            if user_list:
                return user_list[0]
        return username

    def _validate_password(
        self,
        raw_password: Any,
        allow_none: bool = False,
    ) -> str | None:
        if raw_password is None:
            if allow_none:
                return None
            raise Error(UserErrc.MISSING_PASSWORD.value, 'missing password')
        if not isinstance(raw_password, str):
            reason = 'not a string'
        elif not raw_password:
            reason = 'blank'
        else:
            return raw_password
        if allow_none:
            return None
        raise Error(UserErrc.INVALID_PASSWORD.value, f'invalid password for {reason}')
```
