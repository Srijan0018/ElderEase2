# Backend — FastAPI core, database and security

The server that everything else talks to.

| Path | What it does |
| --- | --- |
| `app/main.py` | Creates the FastAPI app, middleware, security headers; adds `Voice/` and `OCR_Mapping/` to the import path |
| `app/core/` | Settings (`.env`), JWT + password hashing, rate limiting, log redaction |
| `app/db/` | SQLite store and Supabase store (same interface) |
| `app/api/` | Router wiring, auth dependency, endpoints for auth, profile, tasks, providers, health |
| `app/schemas/`, `app/models/` | Pydantic request/response models and enums |
| `app/services/` | Sign-in, Google service-account tokens, demo seed data |
| `app/providers/base.py` | Provider interfaces shared by Voice and OCR_Mapping |
| `database/migrations/` | PostgreSQL/Supabase schema, row-level security, storage policies |
| `tests/` | Auth, profile, security tests + `conftest.py` with fixtures used by all modules |

Run (from this folder):
```bash
../.venv/Scripts/python -m uvicorn app.main:app --reload --port 8000      # Windows
../.venv/Scripts/python -m pytest -q tests ../Voice/tests ../OCR_Mapping/tests
```
Docs: [API.md](API.md) · [SECURITY.md](SECURITY.md) · [DEPLOYMENT.md](DEPLOYMENT.md) · [TEST-REPORT.md](TEST-REPORT.md)
