# Local setup

## Prerequisites

- Node.js and npm
- A MySQL instance and database
- Python 3 (optional, for serving static frontend files)
- Optional service credentials for OAuth and transcription features

## Backend

From the repository root:

```bash
cd back
npm ci
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

Populate your local `.env` with database connection settings and appropriate secrets. Do not commit this file. Review `journal-schema.sql` and database queries in `index.js`: the committed schema is partial, so all referenced tables must exist before the app can run fully. Do not point local tests at a production database.

```bash
npm start
```

The frontend expects localhost port 3000 by default.

## Frontend

From the repository root:

```bash
python -m http.server 8080 --directory front
```

Open http://localhost:8080. Adjust the local API and allowed-origin environment settings if needed.

## Configuration

Use `back/.env.example` as the source of variable names. It includes database, JWT/session, OAuth, OpenAI and frontend/backend URL configuration. Real values belong only in local or deployment secrets.

## Validation

Run `node --check back/index.js` from the repository root for a syntax check. A successful check does not establish database connectivity, authentication correctness or feature availability.
