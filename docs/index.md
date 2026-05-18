# AuthForge

**AuthForge** is a framework-agnostic authentication library for Python — simple to use, secure by default, and extensible via plugins.

## Why AuthForge?

The Python ecosystem has authentication solutions, but none that feel like a single cohesive tool across frameworks. AuthForge changes that.

- **Framework-agnostic** — FastAPI today, Django and Flask coming soon
- **Secure by default** — Argon2 hashing, HTTP-only cookies, JWT rotation
- **Plugin system** — OAuth, 2FA, and more
- **Fully async** — built for modern Python

## Quick example

```python
from authforge import AuthForge
from authforge.adapters.database import sqlalchemy_adapter
from authforge.adapters.frameworks import fastapi_adapter
from authforge.plugins import oauth, two_factor

auth = AuthForge(
    database=sqlalchemy_adapter("postgresql+asyncpg://user:pass@localhost/db"),
    adapter=fastapi_adapter(),
    plugins=[
        oauth(providers=["google", "github"]),
        two_factor(),
    ],
    config={"secret_key": "your-secret-key"},
)

app.include_router(auth.router)
```

## Installation

```bash
pip install authforge
```

[Get started →](getting-started.md)
