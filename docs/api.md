# API overview

This is a route inventory from the current Express application, not a complete OpenAPI contract. Consult `back/index.js` for request bodies, authentication and response details.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | / | Service root |
| POST | /register | Account registration |
| POST | /login | Login |
| GET | /me | Current account |
| GET | /profile | Profile |
| GET / POST | /journal-entries | List / create entries |
| GET / PUT / DELETE | /journal-entries/:id | Read / update / delete entry |
| GET / POST | /notes | List / create notes |
| PUT / DELETE | /notes/:id | Update / delete note |
| GET / POST | /reminders | List / create reminders |
| PUT / DELETE | /reminders/:id | Update / delete reminder |
| GET / POST | /events | List / create events |
| PUT / DELETE | /events/:id | Update / delete event |
| GET | /schedule | Retrieve schedule |
| POST | /transcribe | Audio transcription |

Do not use real personal data or production credentials when testing endpoints.
