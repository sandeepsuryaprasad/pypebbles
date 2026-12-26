## Creating a Case-Insensitive Interface for Enum Members

Python's **`Enum`** provides a structured way to define named constants, but accessing its members is case-sensitive. By implementing **`__getattr__`**, we can create a simple wrapper that allows case-insensitive access to HTTP status codes while returning their corresponding integer values.

```python
from enum import Enum

class _HttpStatus(Enum):
    OK = 200
    NOT_FOUND = 404
    INTERNAL_SERVER_ERROR = 500


class HttpStatus:
    def __getattr__(self, name):
        status = getattr(_HttpStatus, name.upper(), None)
        if status is None:
            raise ValueError(f"Invalid HTTP status {name!r}")
        return status.value
```

```console
>>> status = HttpStatus()
>>> status.ok
200
>>> status.not_found
404
>>> status.OK
200
```
