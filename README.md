# SIWES Connect

SIWES Connect is a web-based platform for the Students Industrial Work Experience Scheme (SIWES). It connects students, employers, and supervisors in one place.

## Project Structure

```text
connectme/
├── frontend/
│   └── src/
├── backend/
│   ├── express/
│   └── fastapi/
├── database/
│   ├── supabase/
│   └── mongodb/
└── README.md
```

## Directory Purpose

- **frontend/** – The React + TypeScript application for the user interface. The source code lives in `frontend/src/`.
- **backend/** – The server-side services. It holds two separate backends:
  - `backend/express/` – The Express.js (Node.js) service.
  - `backend/fastapi/` – The FastAPI (Python) service.
- **database/** – The database setup and schema files. It holds two separate database technologies:
  - `database/supabase/` – Supabase (PostgreSQL) files.
  - `database/mongodb/` – MongoDB files.

## Status

This repository currently contains only the initial folder structure. Application code, dependencies, and configuration files are not added yet.
