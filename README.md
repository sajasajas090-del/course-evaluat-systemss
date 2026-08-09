# Course Evaluation System

A full-stack course evaluation web app: students rate courses, teachers see
aggregated feedback for their own courses, and admins manage users and
courses.

- **Backend:** Node.js + Express + SQLite (`better-sqlite3`), JWT auth, bcrypt password hashing
- **Frontend:** React + React Router
- **Database:** SQLite — a single file, no separate DB server to install

Why this stack: Node/Express + React was chosen to match the project you
already had running (same languages, same folder shape — `backend/` and
`frontend/`), so it's a drop-in replacement rather than something requiring
new tooling. SQLite was chosen over Postgres/MySQL because it needs zero
setup or separate service to keep alive — one less thing that can crash or
need restarting, which matters for "run reliably, 24/7."

## Project structure
```
course-eval-system/
  backend/
    src/
      index.js         - Express app entry point
      db.js             - SQLite connection + schema (auto-created)
      seed.js            - creates the first admin account + sample data
      middleware/auth.js - JWT verification + role checks
      routes/             - auth, courses, evaluations, reports, admin
    .env.example
  frontend/
    src/
      App.js            - routes (same structure as the original app)
      context/AuthContext.js
      api/client.js      - fetch wrapper for the backend API
      pages/             - Login, Register, Student/Teacher/Admin pages
    .env.example
  DATABASE_SCHEMA.md
  API_DOCS.md
```

## Setup

### 1. Backend
```
cd backend
npm install
copy .env.example .env        (Windows)   /  cp .env.example .env   (Mac/Linux)
npm run seed                  # creates the first admin account
npm start                     # starts the API on http://localhost:4000
```
The seed script prints the admin email/password it created — **change that
password after your first login**, either from the Admin Dashboard's user
table (change role doesn't change password — use "Create User" to add a
new admin with your own password, then delete the seeded one) or by editing
`.env` and re-running `npm run seed`.

### 2. Frontend
In a second terminal:
```
cd frontend
npm install
copy .env.example .env        (Windows)   /  cp .env.example .env   (Mac/Linux)
npm start                     # opens http://localhost:3000
```

### 3. Log in
Go to `http://localhost:3000/login` and use the admin credentials printed
by `npm run seed` (default `admin@courseeval.local` / `Admin123!` unless you
changed `.env` first).

## Keeping it running 24/7
Since you mentioned your setup already uses a supervisor (the `.bob`
platform) that keeps backend/frontend processes alive and restarts them,
just point that supervisor at:
- Backend: `node backend/src/index.js` (working directory: `backend/`)
- Frontend: `npm start` in `frontend/` (or `npm run build` and serve the
  static `build/` folder for production instead of the dev server)

Make sure only **one** process is ever bound to port 4000 and one to port
3000 — running the supervisor and a second manual copy at the same time is
what caused the `EADDRINUSE` crashes in your previous setup.

## Notes
- Admin accounts can only be created via `npm run seed` (first one) or by an
  existing admin through the Admin Dashboard / `POST /admin/users` — the
  public registration form only allows `student` or `teacher`, so nobody can
  self-register as admin.
- Full API reference: see `API_DOCS.md`.
- Full schema reference: see `DATABASE_SCHEMA.md`.
