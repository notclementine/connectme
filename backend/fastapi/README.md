# FastAPI Backend

FastAPI (Python) service for the SIWES Connect platform.

## Requirements

- Python 3.11+

## Setup

From `backend/fastapi/`:

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows (PowerShell/cmd)
source .venv/bin/activate     # macOS/Linux
pip install -r requirements.txt
```

## Run

```bash
uvicorn app.main:app --reload --port 8000
```

Or:

```bash
python -m app.main
```

The server runs at <http://127.0.0.1:8000>.

- `GET /` – API name
- `GET /api/health` – health check
- `/docs` – interactive Swagger UI

## Configuration

Copy `.env.example` to `.env` and adjust as needed (the app loads it automatically), or set environment variables directly:

| Variable       | Default     | Description                          |
| -------------- | ----------- | ------------------------------------ |
| `CORS_ORIGINS` | `*`         | Comma-separated allowed origins      |
| `HOST`         | `127.0.0.1` | Bind host used by `python -m app.main` |
| `PORT`         | `8000`      | Port used by `python -m app.main`      |
