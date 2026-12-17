## Field: `app/feature/{name}/field.py`

Keep business logic out of dataclasses. Pass only validated data to `from_dict()`.
Use `UserField.to_dict()` for responses; `asdict()` exposes passwords even in nested dataclasses.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any


@dataclass
class RoleField:
    id: int | None = None
    name: str = ''

    @classmethod
    def from_dict(cls, role_dict: dict[str, Any] | None) -> RoleField | None:
        return None if role_dict is None else cls(**role_dict)

    def to_dict(self) -> dict[str, Any]:
        return {"id": self.id, "name": self.name}

    def __str__(self) -> str:
        return f'RoleField(id={self.id}, name={self.name})'


@dataclass
class UserField:
    id: int | None = None  # None until saved
    role_id: int = 0
    username: str = ''
    password: str = field(default='', repr=False)
    role: RoleField | None = None  # FULL queries only

    @classmethod
    def from_dict(cls, user_dict: dict[str, Any] | None) -> UserField | None:
        if user_dict is None:
            return None
        if user_dict.get("role") is not None:
            user_dict = {**user_dict, "role": RoleField.from_dict(user_dict["role"])}
        return cls(**user_dict)

    def to_dict(self) -> dict[str, Any]:
        user_dict: dict[str, Any] = {"id": self.id, "role_id": self.role_id, "username": self.username}
        if self.role:
            user_dict["role"] = self.role.to_dict()
        return user_dict

    def __str__(self) -> str:
        return f'UserField(id={self.id}, role_id={self.role_id}, username={self.username}, role={self.role})'
```
