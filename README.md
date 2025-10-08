# Tournament Software API (FastAPI + uv + Uvicorn)

A minimal FastAPI backend for the Tournament Software platform. Use this API as the server counterpart to the Tournament Software UI.

## Quickstart

1. Install dependencies

```bash
uv sync
```

2. Run the dev server

```bash
uv run uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

3. Open the app

- Root: `http://127.0.0.1:8000/`
- Docs: `http://127.0.0.1:8000/docs`

## Project structure

```
app/
  main.py         # FastAPI app with hello-world endpoint
pyproject.toml    # Managed by uv (PEP 621)
```

## Notes
- Uses `fastapi` and `uvicorn[standard]`.
- Managed with `uv`. No virtualenv activation needed; use `uv run`.
