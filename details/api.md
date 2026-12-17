## API Layer

### app/api/__init__.py (new packages only)

```python
__all__ = []
```

### app/api/common.py

Only HTTP clients need `TIMEOUT_TO_REQUEST`, `MISSING_SESSION`, `FAILED_TO_CREATE_HTTP_SESSION` and `sanitize_headers()`.

```python
from enum import Enum


class Errc(Enum):
    UNKNOWN_ERROR = 'myapp::api::000'
    TIMEOUT_TO_REQUEST = 'myapp::api::001'

    MISSING_SESSION = 'myapp::api::100'

    FAILED_TO_REQUEST = 'myapp::api::300'
    FAILED_TO_CREATE_HTTP_SESSION = 'myapp::api::301'


# Remove credential headers before logging.
def sanitize_headers(headers: dict[str, str] | None) -> dict[str, str] | None:
    if headers is None:
        return None
    return {k: v for k, v in headers.items() if k.lower() not in ('cookie', 'set-cookie', 'authorization', 'proxy-authorization', 'x-api-key')}
```

### app/api/api.py (HTTP only)

Use the API table from `SKILL.md`. Construct clients without arguments; call `init(api_config=...)` on a running event loop before requests. Log method, status and duration, never bodies. For `params` and `payload`, log keys only.

```python
import json
import logging
import time
from typing import Any
from urllib.parse import urlsplit

import aiohttp

from app.common import (
    Errc as CommonErrc,
    Error,
    ErrorResponse,
    SuccessResponse,
)
from app.api.common import Errc as ApiErrc, sanitize_headers


class InternalApi:
    _logger: logging.Logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        self._api_config: dict[str, Any] | None = None
        self._session: aiohttp.ClientSession | None = None

    def init(self, api_config: dict[str, Any]) -> None:
        self._logger.info('ready to initialize API client')
        if self._api_config is not None:
            message = 'API client is already initialized or closed'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if not isinstance(api_config, dict):
            message = f'invalid api_config for not a dict with api_config={api_config!s}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        base_url = self._validate_base_url(api_config.get("base_url"))
        timeout_s = self._validate_timeout_s(api_config.get("timeout_s"))
        try:
            timeout = aiohttp.ClientTimeout(total=timeout_s)
            self._session = aiohttp.ClientSession(timeout=timeout)
        except Exception as e:
            message = f'failed to create HTTP session with base_url={base_url}, timeout_s={timeout_s}'
            self._logger.error(message)
            raise Error(ApiErrc.FAILED_TO_CREATE_HTTP_SESSION.value, message) from e
        self._api_config = api_config
        self._logger.info(f'succeeded to initialize API client with base_url={base_url}, timeout_s={timeout_s}')

    async def close(self) -> None:
        base_url = self._api_config.get("base_url") if self._api_config is not None else None
        session = self._session
        if session is None:
            self._logger.warning(f'API client is already closed with base_url={base_url}')
            return
        self._logger.info(f'ready to close API client with base_url={base_url}')
        self._session = None
        try:
            await session.close()
        except Exception:
            self._logger.exception(f'failed to close API session with base_url={base_url}')
            return
        self._logger.info(f'succeeded to close API client with base_url={base_url}')

    async def _request(
        self,
        method: str,
        sub_url: str,
        params: dict[str, Any] | None = None,
        payload: dict[str, Any] | None = None,
        headers: dict[str, str] | None = None,
    ) -> SuccessResponse:
        request_log_context = f'method={method}, sub_url={sub_url}, params={list(params) if params is not None else None}, payload={list(payload) if payload is not None else None}, headers={sanitize_headers(headers)}'
        if self._session is None or self._session.closed or self._api_config is None:
            message = f'missing session with {request_log_context}'
            self._logger.error(message)
            raise Error(ApiErrc.MISSING_SESSION.value, message)

        base_url = self._api_config["base_url"].rstrip('/')
        full_url = f'{base_url}{sub_url}'
        start_time = time.perf_counter()

        try:
            async with self._session.request(
                method=method,
                url=full_url,
                params=params,
                json=payload,
                headers=headers,
            ) as response:
                elapsed = time.perf_counter() - start_time
                if not (200 <= response.status < 300):
                    message = f'[{elapsed:.3f}s] failed to request with {request_log_context}, status={response.status}'
                    self._logger.error(message)
                    raise Error(ApiErrc.FAILED_TO_REQUEST.value, message)

                raw_body = await response.read()
                if raw_body:
                    json_body = json.loads(raw_body)
                    if (
                        not isinstance(json_body, dict)
                        or not isinstance(json_body.get("code"), str)
                        or type(json_body.get("timestamp")) is not int
                        or (json_body["code"] != '' and not isinstance(json_body.get("message"), str))
                        or (json_body["code"] == '' and "data" not in json_body)
                    ):
                        message = f'[{elapsed:.3f}s] failed to request with {request_log_context}'
                        self._logger.error(message)
                        raise Error(ApiErrc.FAILED_TO_REQUEST.value, message)
                    if json_body["code"] != '':
                        error_response = ErrorResponse.from_dict(json_body)
                        message = f'[{elapsed:.3f}s] failed to request with {request_log_context}, code={error_response.code}, message={error_response.message}, timestamp={error_response.timestamp}'
                        self._logger.error(message)
                        raise Error(error_response.code, message)
                    success_response = SuccessResponse.from_dict(json_body)
                elif response.status == 204:
                    success_response = SuccessResponse()
                else:
                    message = f'[{elapsed:.3f}s] failed to request for response body is empty with {request_log_context}, status={response.status}'
                    self._logger.error(message)
                    raise Error(ApiErrc.FAILED_TO_REQUEST.value, message)
                self._logger.debug(f'[{elapsed:.3f}s] succeeded to request with {request_log_context}, timestamp={success_response.timestamp}')
                return success_response

        except Error:
            raise

        except TimeoutError as e:
            elapsed = time.perf_counter() - start_time
            message = f'[{elapsed:.3f}s] timeout to request with {request_log_context}'
            self._logger.error(message)
            raise Error(ApiErrc.TIMEOUT_TO_REQUEST.value, message) from e

        except Exception as e:
            elapsed = time.perf_counter() - start_time
            message = f'[{elapsed:.3f}s] failed to request with {request_log_context}'
            self._logger.error(message)
            raise Error(ApiErrc.FAILED_TO_REQUEST.value, message) from e

    async def _get(
        self,
        sub_url: str,
        params: dict[str, Any] | None = None,
        headers: dict[str, str] | None = None,
    ) -> SuccessResponse:
        return await self._request('GET', sub_url, params=params, headers=headers)

    async def _post(
        self,
        sub_url: str,
        payload: dict[str, Any] | None = None,
        headers: dict[str, str] | None = None,
    ) -> SuccessResponse:
        return await self._request('POST', sub_url, payload=payload, headers=headers)

    async def _put(
        self,
        sub_url: str,
        payload: dict[str, Any] | None = None,
        headers: dict[str, str] | None = None,
    ) -> SuccessResponse:
        return await self._request('PUT', sub_url, payload=payload, headers=headers)

    async def _delete(
        self,
        sub_url: str,
        params: dict[str, Any] | None = None,
        headers: dict[str, str] | None = None,
    ) -> None:
        await self._request('DELETE', sub_url, params=params, headers=headers)

    def _validate_base_url(
        self,
        raw_base_url: Any,
        allow_none: bool = False,
    ) -> str | None:
        if raw_base_url is None:
            if allow_none:
                return None
            raise Error(CommonErrc.MISSING_CONFIG.value, 'missing base_url')
        if not isinstance(raw_base_url, str):
            reason = 'not a string'
        elif not raw_base_url:
            reason = 'blank'
        elif any(c.isspace() for c in raw_base_url):
            reason = 'contains whitespace'
        else:
            try:
                parts = urlsplit(raw_base_url)
                port = parts.port
            except ValueError as e:
                if allow_none:
                    return None
                message = f'invalid base_url for malformed URL or port with raw_base_url={raw_base_url}'
                raise Error(CommonErrc.INVALID_CONFIG.value, message) from e
            if parts.scheme not in ('http', 'https'):
                reason = 'expected http or https'
            elif not parts.hostname:
                reason = 'missing hostname'
            elif port == 0:
                reason = 'port less than 1'
            else:
                return raw_base_url
        if allow_none:
            return None
        message = f'invalid base_url for {reason} with raw_base_url={raw_base_url}'
        raise Error(CommonErrc.INVALID_CONFIG.value, message)

    def _validate_timeout_s(
        self,
        raw_timeout_s: Any,
        allow_none: bool = False,
    ) -> int | float | None:
        if raw_timeout_s is None:
            if allow_none:
                return None
            raise Error(CommonErrc.MISSING_CONFIG.value, 'missing timeout_s')
        if type(raw_timeout_s) not in (int, float):
            reason = 'not an integer or float'
        elif not 0 < raw_timeout_s < float('inf'):
            reason = 'expected a positive finite value'
        else:
            return raw_timeout_s
        if allow_none:
            return None
        message = f'invalid timeout_s for {reason} with raw_timeout_s={raw_timeout_s}'
        raise Error(CommonErrc.INVALID_CONFIG.value, message)
```

#### ExternalApi

Copy `InternalApi` as a separate `ExternalApi` class with these changes:

1. Rename `sub_url` to `full_url` in all five request methods. In `_request()`, remove the `base_url` and `full_url` assignments; keep aiohttp's `url=full_url`.
2. Replace `-> SuccessResponse` with `-> Any`. Keep `_delete()` returning `None`.
3. Replace everything after `raw_body = await response.read()` through `return success_response` with:

```python
                json_body = json.loads(raw_body) if raw_body else None
                self._logger.debug(f'[{elapsed:.3f}s] succeeded to request with {request_log_context}')
                return json_body
```

### app/api/{Name}Api.py

Order CRUD methods by `insert`, `update`, `delete`, `find`. Use `{action}_{entity}` or `{action}_{entity}_by_{field}`. For query-only external clients, use `fetch`.

#### UserApi

Read `.data` on success (`.data["id"]` after insertion). Requests raise `Error` on failure.

```python
from typing import Any

from app.api.api import InternalApi
from app.common import SuccessResponse


class UserApi(InternalApi):
    async def insert_user(
        self,
        role_id: int,
        username: str,
        password: str
    ) -> SuccessResponse:
        return await self._post('/users', {
            "role_id": role_id,
            "username": username,
            "password": password
        })

    async def update_user_by_id(
        self,
        id: int,
        params: dict[str, Any],
    ) -> SuccessResponse:
        return await self._put(f'/users/{id}', params)

    async def delete_user_by_id(self, id: int) -> None:
        await self._delete(f'/users/{id}')

    async def find_user_by_id(
        self,
        id: int,
        field_type: str = 'simple',
    ) -> SuccessResponse:
        return await self._get(f'/users/{id}', params={"field_type": field_type})

    async def find_user(
        self,
        params: dict[str, Any],
        orderby: str | None = None,
        field_type: str | None = None,
        page: int | None = None,
        page_size: int | None = None
    ) -> SuccessResponse:
        """Filter by role_id or username. Use simple/full fields, 1-based pages and orderby like 'id:desc,username:asc'."""
        query_dict = dict(params)
        if orderby is not None:
            query_dict["orderby"] = orderby
        if field_type is not None:
            query_dict["field_type"] = field_type
        if page is not None:
            query_dict["page"] = page
        if page_size is not None:
            query_dict["page_size"] = page_size
        return await self._get('/users', params=query_dict)
```

#### MyExternalApi

Validate third-party JSON before use; empty bodies return `None`.

```python
from typing import Any

from app.api.api import ExternalApi
from app.api.common import Errc as ApiErrc
from app.common import Error


class MyExternalApi(ExternalApi):
    async def fetch(self, params: dict[str, Any]) -> dict[str, Any] | None:
        if self._session is None or self._session.closed or self._api_config is None:
            message = f'missing session with params={list(params)}'
            self._logger.error(message)
            raise Error(ApiErrc.MISSING_SESSION.value, message)
        base_url = self._api_config["base_url"].rstrip('/')
        res_fetch = await self._get(f'{base_url}/data', params=params)
        if res_fetch is not None and not isinstance(res_fetch, dict):
            message = f'invalid response object for not a dict with params={list(params)}'
            self._logger.error(message)
            raise Error(ApiErrc.FAILED_TO_REQUEST.value, message)
        return res_fetch
```
