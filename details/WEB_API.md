Generate `doc/WEB_API.md` from `# HTTP API` onward. Replace placeholders, adapt examples per route and omit unused sections.

- Document each registered method/path, including health checks. Use Handler path types, Service query/body types, required fields, defaults, validation, ignored inputs and filters, and DAO sort fields.
- Match each Handler's HTTP status and `data`. Examples: insert → 201 `{"id":1}`; update/delete → 200 `{}`; lookup → 200 object or `null` if absent; list → 200 `items` and `pagination`. Show only public `to_dict()` fields for each `field_type`.
- List applicable errors by HTTP status, `Errc` name, exact value and cause. Follow `error_middleware`: `Error` → 400; HTTP exceptions retain their status; unexpected exceptions → 500. The latter two use `INTERNAL_SERVER_ERROR`.

# HTTP API

- **Base URL**: `http://<host>:<port>` (port from config file)
- **Content-Type**: `application/json` unless noted

## Responses

Business responses (except health checks):

```json
{"code": "", "data": {}, "timestamp": 1741407495123}
```

```json
{"code": "<project>::<module>::<code>", "message": "<error description>", "timestamp": 1741407495123}
```

| Field | Type | Meaning |
|---|---|---|
| `code` | string | `""` on success; `project::module::code` on error |
| `data` | any | Endpoint payload (success only) |
| `message` | string | Error description (errors only) |
| `timestamp` | int | UTC epoch milliseconds |

## Endpoints

### GET /hello

Health check: 200 `hello` (`text/plain`).

### `<METHOD> /<path>`

<Purpose and behavior>.

**Path Parameters**
| Name | Type | Description |
|---|---|---|
| `id` | `<ID type>` | Resource ID |

**Query Parameters** (`GET /users`)

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `role_id` | int | No | - | Exact match; ignore non-integers |
| `username` | str | No | - | Exact match after trimming; ignore blanks |
| `field_type` | str | No | simple | `simple` or `full`, case-insensitive |
| `orderby` | str | No | id:desc | Comma-separated `field:direction`; no empty entries. Fields: `id`, `username`, `role_id` (case-sensitive). Directions: `asc`, `desc` (case-insensitive) |
| `page` | int | No | 1 | Positive page number |
| `page_size` | int | With `page` | Unlimited | Positive items per page |

Omit both pagination parameters for all items. A valid `page` without `page_size` returns HTTP 400 (`MISSING_PAGE_SIZE`). Empty or invalid `field_type`, `orderby`, `page` or `page_size` returns HTTP 400.

Maximum for `page`, `page_size` and offset `(page - 1) * page_size`: `9223372036854775807`. Exceeding it returns HTTP 400 (`INVALID_PAGE_SIZE` for size, `INVALID_PAGE` for page or offset).

**Request Body** (`POST /users`, JSON object):
```json
{"role_id":1,"username":"alex","password":"example-only"}
```

**Success** (`GET /users?page_size=20`, HTTP 200):
```json
{
  "code": "",
  "data": {
    "items": [],
    "pagination": {"page": 1, "page_size": 20, "total": 0, "total_pages": 0, "has_next": false, "has_prev": false}
  },
  "timestamp": 1741407495123
}
```

**Error** (`GET /users?page=1`, HTTP 400):
```json
{"code":"myapp::common::108","message":"missing page_size","timestamp":1741407495123}
```
