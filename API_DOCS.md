# API Documentation

Base URL: `http://localhost:4000/api`

All authenticated endpoints require a header:
```
Authorization: Bearer <token>
```
The token is returned by `/auth/login` or `/auth/register`.

---

## Auth

### POST /auth/register
Public. Creates a `student` or `teacher` account (admin accounts cannot be
self-registered — see "Admin Access" below).

Body:
```json
{ "name": "Jane Doe", "email": "jane@example.com", "password": "secret123", "role": "student" }
```
Response `201`:
```json
{ "token": "...", "user": { "id": 1, "name": "Jane Doe", "email": "jane@example.com", "role": "student" } }
```

### POST /auth/login
Body: `{ "email": "...", "password": "..." }`
Response `200`: same shape as register.
Response `401`: `{ "error": "Invalid email or password." }`

### GET /auth/me
Requires auth. Returns the decoded token's user info.

---

## Courses

### GET /courses
Requires auth (any role). Returns all courses with instructor name.

### GET /courses/:id
Requires auth. Returns one course.

### POST /courses
Requires role `admin`.
Body: `{ "code": "CS101", "name": "...", "description": "...", "teacher_id": 2 }`

### PUT /courses/:id
Requires role `admin`. Same body as POST.

### DELETE /courses/:id
Requires role `admin`.

---

## Evaluations

### POST /evaluations/courses/:courseId
Requires role `student`. Auto-enrolls the student in the course if needed,
then creates or updates their evaluation for it (one evaluation per student
per course).

Body:
```json
{ "rating_overall": 5, "rating_content": 4, "rating_teaching": 5, "comments": "Great course!" }
```
Ratings must be integers 1–5.

### GET /evaluations/mine
Requires role `student`. Returns the logged-in student's evaluation history.

### GET /evaluations/course/:courseId
Requires role `teacher` (only for their own course) or `admin`. Returns all
evaluations submitted for that course.

---

## Reports

### GET /reports/teacher
Requires role `teacher`. Returns per-course average ratings and response
counts for the logged-in teacher's own courses.

---

## Admin

All endpoints below require role `admin`.

### GET /admin/overview
Returns user counts by role, total course count, total evaluation count.

### GET /admin/users
Returns all users (id, name, email, role, created_at).

### POST /admin/users
Creates a user of **any** role, including `admin`. This is the intended way
to create additional admin accounts after the first one exists.
Body: `{ "name": "...", "email": "...", "password": "...", "role": "admin" }`

### PATCH /admin/users/:id/role
Body: `{ "role": "teacher" }` — changes a user's role.

### DELETE /admin/users/:id
Deletes a user. An admin cannot delete their own currently-logged-in account.

---

## Admin Access

The very first admin account is created by running, from `backend/`:
```
npm run seed
```
This reads `ADMIN_EMAIL` / `ADMIN_PASSWORD` from your `.env` file (see
`.env.example`) and creates that admin account, plus a sample teacher,
student, and course for testing. Re-running `npm run seed` is safe — it
updates the same accounts rather than duplicating them.

Once you're logged in as that first admin, use `POST /admin/users` (via the
Admin Dashboard's "Create User" form) to create any further admin accounts.
