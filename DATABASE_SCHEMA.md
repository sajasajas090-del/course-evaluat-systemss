# Database Schema

Engine: **SQLite** (file-based, no separate DB server needed — chosen so the
app has zero extra setup/services to keep running 24/7). The file lives at
`backend/data/course_eval.db` and is created automatically on first run.

## users
| Column        | Type    | Notes                                      |
|---------------|---------|---------------------------------------------|
| id            | INTEGER | Primary key, autoincrement                 |
| name          | TEXT    | Required                                    |
| email         | TEXT    | Required, unique                            |
| password_hash | TEXT    | bcrypt hash, never the plain password       |
| role          | TEXT    | One of `student`, `teacher`, `admin`        |
| created_at    | TEXT    | ISO timestamp, defaults to now              |

## courses
| Column      | Type    | Notes                                  |
|-------------|---------|------------------------------------------|
| id          | INTEGER | Primary key                              |
| code        | TEXT    | Unique course code, e.g. `CS101`         |
| name        | TEXT    | Course title                             |
| description | TEXT    | Optional                                 |
| teacher_id  | INTEGER | FK -> users.id (nullable)                |
| created_at  | TEXT    | ISO timestamp                            |

## enrollments
| Column     | Type    | Notes                                          |
|------------|---------|-------------------------------------------------|
| id         | INTEGER | Primary key                                     |
| student_id | INTEGER | FK -> users.id                                  |
| course_id  | INTEGER | FK -> courses.id                                |
| created_at | TEXT    | ISO timestamp                                   |

Unique constraint on `(student_id, course_id)` — a student is only enrolled
in a given course once. Enrollment is created automatically the first time
a student submits an evaluation for a course.

## evaluations
| Column          | Type    | Notes                                    |
|-----------------|---------|--------------------------------------------|
| id              | INTEGER | Primary key                                |
| enrollment_id   | INTEGER | FK -> enrollments.id, unique (one eval per enrollment) |
| rating_overall  | INTEGER | 1–5                                        |
| rating_content  | INTEGER | 1–5                                        |
| rating_teaching | INTEGER | 1–5                                        |
| comments        | TEXT    | Optional free text                         |
| submitted_at    | TEXT    | ISO timestamp, updates on resubmission     |

## Relationships
```
users (teacher) 1---* courses
users (student) 1---* enrollments *---1 courses
enrollments 1---1 evaluations
```

## Where the schema is defined
`backend/src/db.js` — runs `CREATE TABLE IF NOT EXISTS` on startup, so the
schema is created automatically the first time the backend runs.
