## Task: `app/feature/{name}/task.py`

Optional for CLI and Web, with or without a database. Delegate scheduled, recurring or one-time work to the Service.

See `check-python-code-style`:

- `naming.md`: Task file splitting.
- `logic.md`: initialization, dependency checks and field validation.
- `exception.md`: absorb mode during scheduled execution and `close()`. Startup `init()` propagates `Error` to the caller.
- `log.md`: lifecycle and exception logging.

### Recurring Tasks

- Inject the Service before `await init(config)`. Start only if `get_state()` returns `READY`.
- In `_run_once`, wait for `_close_event` or the configured interval after each attempt, even on failure, so retries never spin and shutdown wakes the loop.
- Call `close()` and await the task before closing Service dependencies.

```toml
# config/config.toml.tpl
[app]
task_interval_s = 60
```

### `main.py`

```python
import asyncio

from app.common import Errc as CommonErrc, Error
from app.feature.user import UserTask
from app.task import Task

user_task = UserTask()
user_task.set_user_service(user_service=user_service)
await user_task.init(config=config["app"])
state = user_task.get_state()
if state != Task.State.READY:
    message = f'failed to initialize user task with state={state.value}'
    logger.error(message)
    raise Error(CommonErrc.FAILED_TO_INIT_TASK.value, message)
task_handle = asyncio.create_task(user_task.run_in_loop())

# On shutdown:
user_task.close()
await task_handle
```

### `app/task.py`

```python
import asyncio
import logging
from abc import ABC, abstractmethod
from enum import Enum
from typing import Any

from app.common import Error


class Task(ABC):
    """Background task base class"""

    class State(Enum):
        """Task lifecycle state"""
        INIT = 'INIT'
        READY = 'READY'
        RUNNING = 'RUNNING'
        CLOSING = 'CLOSING'
        CLOSED = 'CLOSED'

    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        self._config: dict[str, Any] = {}
        self._state = Task.State.INIT
        self._close_event = asyncio.Event()

    def get_state(self) -> State:
        return self._state

    @abstractmethod
    async def init(self, config: dict[str, Any]) -> None:
        """Set READY only after successful initialization."""

    async def run_in_loop(self) -> None:
        if self._state != Task.State.READY:
            self._logger.error(f'invalid task state for startup with state={self._state.value}')
            return
        self._state = Task.State.RUNNING
        try:
            while self._state == Task.State.RUNNING:
                await self._run_once()
        except Error as e:
            self._logger.exception(f'failed to run task loop with code={e.code}, message={e.message}')
        except Exception:
            self._logger.exception('failed to run task loop')
        finally:
            self._state = Task.State.CLOSING
            try:
                await self._finalize()
            except Exception:
                self._logger.exception('failed to finalize task')
            else:
                self._logger.info('succeeded to close task')
            finally:
                self._state = Task.State.CLOSED

    def close(self) -> None:
        if self._state == Task.State.CLOSING:
            self._logger.info('task is closing')
            return
        if self._state == Task.State.CLOSED:
            self._logger.info('task is already closed')
            return
        self._logger.info('ready to close task')
        self._close_event.set()
        if self._state == Task.State.RUNNING:
            self._state = Task.State.CLOSING
            return
        self._state = Task.State.CLOSED
        self._logger.info('succeeded to close task')

    @abstractmethod
    async def _run_once(self) -> None:
        """Execute one iteration and wait for the next interval."""

    async def _finalize(self) -> None:
        """Override only to release resources acquired by the loop."""
```

### `app/common.py`

Add once for tasks using `task_interval_s`:

```python
def validate_task_interval_s(
    raw_task_interval_s: Any,
    allow_none: bool = False,
) -> int | float | None:
    if raw_task_interval_s is None:
        if allow_none:
            return None
        raise Error(Errc.MISSING_TASK_INTERVAL_S.value, 'missing task_interval_s')
    if type(raw_task_interval_s) not in (int, float) or not 0 < raw_task_interval_s < float('inf'):
        if allow_none:
            return None
        message = f'invalid task_interval_s for not a finite positive number with raw_task_interval_s={raw_task_interval_s}'
        raise Error(Errc.INVALID_TASK_INTERVAL_S.value, message)
    return raw_task_interval_s
```

### `app/feature/user/task.py`

```python
import asyncio
import logging
from typing import Any

from app.common import Errc as CommonErrc, Error, validate_task_interval_s
from app.feature.user.service import UserService
from app.task import Task


class UserTask(Task):
    """User background task"""
    _logger = logging.getLogger(__name__)

    def __init__(self) -> None:
        super().__init__()
        self._user_service: UserService | None = None

    def set_user_service(self, user_service: UserService) -> None:
        self._user_service = user_service

    async def init(self, config: dict[str, Any]) -> None:
        self._logger.info('ready to initialize user task')
        if self._state != Task.State.INIT:
            message = f'failed to initialize user task with state={self._state.value}'
            self._logger.error(message)
            raise Error(CommonErrc.FAILED_TO_INIT_TASK.value, message)
        if not isinstance(config, dict):
            message = f'invalid task config for not a dictionary with type={type(config).__name__}'
            self._logger.error(message)
            raise Error(CommonErrc.INVALID_CONFIG.value, message)
        if self._user_service is None:
            message = 'missing user_service'
            self._logger.error(message)
            raise Error(CommonErrc.MISSING_SERVICE.value, message)
        validate_task_interval_s(raw_task_interval_s=config.get("task_interval_s"))
        self._config = config
        self._state = Task.State.READY
        self._logger.info('succeeded to initialize user task')

    async def _run_once(self) -> None:
        try:
            user_field_list, _ = await self._user_service.find(payload={"field_type": 'simple'})
        except Error as e:
            self._logger.exception(f'failed to check users with code={e.code}, message={e.message}')
        else:
            for user_field in user_field_list:
                self._logger.debug(f'checking user with id={user_field.id}')
            self._logger.info(f'succeeded to check users with count={len(user_field_list)}')
        try:
            await asyncio.wait_for(self._close_event.wait(), timeout=self._config["task_interval_s"])
        except TimeoutError:
            return
```
