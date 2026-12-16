# LearnDeck — Course Management MVP

A course record management portfolio MVP with a browser interface, Node.js REST API and SQLite persistence.

## Implemented
- Create, edit, delete and search course records
- Title, category and lesson-count fields
- SQLite persistence for API records
- Register/login interface with bearer-token storage
- Optional API authentication enforcement
- Responsive interface and safe text rendering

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

## Authentication and data
Authentication is optional by default. Set `AUTH_REQUIRED=true` and a random `SESSION_SECRET` of at least 32 characters to protect course API routes. Courses use `data/app.sqlite`; password hashes use `data/users.json`.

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

## Not included yet
All authenticated users currently share the same dataset; per-user record ownership/isolation is not implemented. Student/instructor roles, enrollment, lesson content delivery, quizzes, progress tracking and per-user course permissions. This is a course CRUD MVP, not a complete LMS.

## Stack
HTML · CSS · Vanilla JavaScript · Node.js · SQLite · Node test runner

## License
MIT
