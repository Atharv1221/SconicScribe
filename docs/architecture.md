# Architecture

## Components

- **Frontend:** static HTML, CSS and JavaScript under `front/`. The API endpoint is chosen by `front/config.js`: localhost uses port 3000; other hosts use the configured Render endpoint.
- **Backend:** Express application in `back/index.js`, using MySQL for persistence, bcrypt for password hashing and JWT-based authentication middleware.
- **Transcription:** audio is submitted to a server endpoint that integrates with the OpenAI SDK.
- **Database:** the application references users, notes, reminders, events and journal tables. The committed journal SQL does not establish the entire database.

## Request flow

1. The browser sends a request to the API.
2. Protected routes validate authentication.
3. The API performs the requested database operation or transcription.
4. A response is returned to the browser.

## Engineering priorities

Extract domain-specific route and service modules incrementally; preserve endpoint contracts and deployment paths. Add integration tests with an isolated test database. Document migration order and authorization boundaries before expanding features.

This description reflects the current source structure, not a verified production architecture or availability guarantee.
