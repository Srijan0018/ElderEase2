# OCR_Mapping — documents, OCR and form-field mapping

Reads details from uploaded documents and matches saved details to the fields on a form.

| Path | What it does |
| --- | --- |
| `app/providers/ocr_*.py` | OCR providers: Google Vision, Tesseract, demo |
| `app/services/ocr_service.py` | Runs OCR and turns text into reviewable fields |
| `app/services/document_service.py` | Upload validation, private storage, deletion |
| `app/services/mapping_rules.py` | Field catalogue + label rules (kn/en/hi), date/number parsing |
| `app/services/mapping_service.py` | Scores each form field and builds the proposal list |
| `app/services/pdf_service.py` | Builds the PDF review summary |
| `app/api/v1/ocr.py`, `documents.py`, `forms.py` | `/v1/ocr`, `/v1/documents`, `/v1/forms` endpoints |
| `app/schemas/documents.py`, `forms.py` | Document and form/proposal models |
| `tests/` | Mapping, OCR/documents and PDF tests |

This folder is part of the `app` Python package — run it from `Backend/` (see Backend/README.md).
