# SconicScribe

**A full-stack productivity workspace for notes, journals, reminders, events and voice transcription.**

[Live application](https://sconic-scribe.vercel.app) · [Architecture](docs/architecture.md) · [Local setup](docs/setup.md) · [API overview](docs/api.md)

## Overview

SconicScribe brings everyday personal organization into a single browser-based workspace. Its JavaScript frontend communicates with an Express REST API backed by MySQL.

## Capabilities

| Area | Implementation |
| --- | --- |
| Accounts | Registration, login and JWT-based protected routes |
| Journaling | Create, view, update and delete journal entries |
| Notes | Create and manage personal notes |
| Planning | Reminders, calendar events and schedule retrieval |
| Voice | Audio transcription endpoint using the OpenAI SDK |

## Technical stack

JavaScript · HTML · CSS · Node.js · Express · MySQL · JWT · bcrypt · OpenAI SDK

## Architecture

```mermaid
flowchart LR
  U[User] --> F[Browser frontend]
  F -->|HTTP / JSON| A[Express API]
  A --> M[Authentication middleware]
  M --> D[(MySQL)]
  A --> T[Transcription service]
```

See [architecture notes](docs/architecture.md) for component responsibilities and limitations.

## Repository layout

```text
front/                 Browser UI, scripts and animation assets
back/                  Express server and dependencies
  middleware/          Authentication middleware
  journal-schema.sql   Journal database schema
  .env.example         Environment configuration template
docs/                  Setup, architecture and API reference
```

## Getting started

Use [the setup guide](docs/setup.md). Local execution requires Node.js, a configured MySQL database and application environment variables. The included SQL file covers journaling; review the remaining database requirements before starting the backend.

## Quality and roadmap

- [ ] Complete reproducible database initialization
- [ ] Add integration tests for authentication and CRUD
- [ ] Modularize backend routes and services
- [ ] Verify accessibility and error handling
- [ ] Document deployment and security assumptions

No automated end-to-end results or security certification are claimed here.

## Security

Never commit real environment variables, database credentials or API keys. See [security notes](SECURITY.md).

## Maintainer

[Atharv Mane](https://github.com/Atharv1221) · [LinkedIn](https://www.linkedin.com/in/mane-atharv)

This repository does not currently declare a repository-level open-source license.
