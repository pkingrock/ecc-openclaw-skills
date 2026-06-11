---
name: ecc-python-rules
description: Python specific coding conventions covering PEP 8, type annotations, immutability with frozen dataclasses, and formatting tools.
user-invocable: false
tags: [python, pep8, type-hints, formatting]
---

# Python Coding Style

Extends common coding rules with Python specific content.

## Standards

- Follow **PEP 8** conventions
- Use **type annotations** on all function signatures

## Immutability

Prefer immutable data structures:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    name: str
    email: str

from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float
```

## Formatting

- **black** for code formatting
- **isort** for import sorting
- **ruff** for linting

## Error Handling

```python
# Good: Catch specific exceptions
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e

# Bad: Bare except
try:
    risky_operation()
except:
    pass  # Silent failure!
```

## Type Hints

```python
# Modern Python 3.9+ - Use built-in types
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}
```

## Import Conventions

```python
# Good: Import order - stdlib, third-party, local
import os
import sys
from pathlib import Path

import requests
from fastapi import FastAPI

from mypackage.models import User
from mypackage.utils import format_name
```

## Anti-Patterns to Avoid

- Mutable default arguments (`def f(items=[])`)
- Bare `except` blocks
- `from module import *`
- Comparing to None with `==` (use `is`)
- Using `type()` instead of `isinstance()`

## Reference

See skill `ecc-python-patterns` for comprehensive Python idioms and patterns.
