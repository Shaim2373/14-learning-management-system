# LearnDeck — Learning Management System

A learning dashboard portfolio application with a Node.js REST API and SQLite persistence.

## Features
- Explore sample courses
- Enroll and track lesson progress in the browser interface
- REST API for course record CRUD and search
- SQLite persistence for API records
- Register/login interface with bearer-token storage
- Optional API authentication enforcement

## Run locally
Requirements: Node.js 20+ and npm.

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

## API
- `GET /api/health`
- `GET /api/courses?q=keyword`
- `GET /api/courses/:id`
- `POST /api/courses` — `{"title":"JavaScript Basics","category":"Programming","lessons":"12"}`
- `PATCH /api/courses/:id`
- `DELETE /api/courses/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`

## Authentication and storage
Authentication is optional by default. To require a valid bearer token for course API routes, set `AUTH_REQUIRED=true` and provide a random `SESSION_SECRET` of at least 32 characters.

Bash:
```bash
AUTH_REQUIRED=true SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars" npm start
```

PowerShell:
```powershell
$env:AUTH_REQUIRED="true"
$env:SESSION_SECRET="replace-with-a-random-secret-at-least-32-chars"
npm start
```

Course records use SQLite in `data/app.sqlite`; account hashes are stored in `data/users.json`.

## Scope
Authenticated accounts currently share the same application workspace; per-user tenant/record ownership isolation is not implemented. This is a learning management MVP, not a production LMS. Add instructor/student roles, enrollment ownership, lesson content delivery, HTTPS, backups and monitoring before public deployment.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
