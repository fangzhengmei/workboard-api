# Workboard API

Workboard API is a small self-hosted service for keeping team action items in one place. It provides account registration, JWT login, per-user task ownership, and a compact REST surface that can be run with a local SQLite database.

## Features

- User registration and password-based login
- JWT bearer authentication
- User-scoped task creation, listing, update, and deletion
- SQLite storage with automatic table creation at service startup
- Alembic migration files for schema review
- Pytest coverage for auth and task workflows

## Quick Start

```bash
docker build -t workboard-api .
docker run --rm -p 8000:8000 workboard-api
```

The API will be available at `http://127.0.0.1:8000`. Open `http://127.0.0.1:8000/docs` to create a user, log in, and exercise the task endpoints from Swagger UI.

## Local Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Run the tests with:

```bash
pytest -q
```

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:////tmp/workboard-api.db` | SQLAlchemy database URL for runtime data. |
| `SECRET_KEY` | `dev-secret-key-change-in-production` | Signing key for JWT access tokens. |
| `ALGORITHM` | `HS256` | JWT signing algorithm. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Access token lifetime in minutes. |

## API Overview

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Basic service health check. |
| `POST` | `/auth/register` | Create a user account. |
| `POST` | `/auth/login` | Exchange email and password for a bearer token. |
| `POST` | `/tasks` | Create a task for the authenticated user. |
| `GET` | `/tasks` | List the authenticated user's tasks. |
| `GET` | `/tasks/{id}` | Read one owned task. |
| `PATCH` | `/tasks/{id}` | Update one owned task. |
| `DELETE` | `/tasks/{id}` | Delete one owned task. |

## Project Layout

```text
app/
  main.py       FastAPI routes and startup hook
  models.py     SQLAlchemy models
  schemas.py    Pydantic request and response schemas
  auth.py       Password hashing and JWT helpers
  crud.py       Database operations
  deps.py       Request dependencies
  db.py         Engine and session setup
tests/
  test_auth.py
  test_tasks.py
```

## Security Notes

Set a strong `SECRET_KEY` before using this service outside a local sandbox. The default SQLite database is stored outside the repository path so runtime writes do not modify the application source tree.

