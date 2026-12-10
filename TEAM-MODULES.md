# Team modules — who owns what

| Member | Folder(s) | Area |
| --- | --- | --- |
| 1 | `Backend/` + project root files (`README.md`, `package.json`, `.gitignore`, `Dockerfile`, `.github/`, `shared/`, `docs/`, `scripts/`) | FastAPI core, database, auth, security, Docker, CI |
| 2 | `Voice/` | Speech-to-text, TTS, Groq conversation, intent, translations |
| 3 | `OCR_Mapping/` | OCR, documents, form-field mapping, PDF summary |
| 4 | `Web_App/` | Website (React) |
| 5 | `Extension/` + `Practice_Form/` | Chrome extension and the practice form it fills |

Each module folder has its own README describing its files.

## Shared rules
- `shared/contracts/index.ts` mirrors the Pydantic schemas — change both together.
- `Backend/database/migrations/` — never edit an applied migration; add a new one.
- `Backend/tests/conftest.py` holds fixtures used by Voice and OCR_Mapping tests too.

## Checks before pushing
- Backend tests (from `Backend/`): `python -m pytest -q tests ../Voice/tests ../OCR_Mapping/tests`
- Frontend (from root): `npm run typecheck`, `npm run build`
