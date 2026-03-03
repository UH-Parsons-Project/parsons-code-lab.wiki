# Backend Wiki

This wiki documents the architecture, data flow, and components of the Faded Parsons Problems backend — a FastAPI application backed by PostgreSQL (via SQLAlchemy async).

# Table of Contents

- [Overview](#overview)
- [Module Map](#module-map)
- [Database Models](#database-models)
- [Authentication](#authentication)
  - [Teacher Auth (JWT)](#teacher-auth-jwt)
  - [Student Auth (Session Cookie)](#student-auth-session-cookie)
- [API Endpoints](#all-api-endpoints)
  - [Page Routes](#page-routes)
  - [Auth Endpoints](#auth-endpoints)
  - [Task Endpoints](#task-endpoints)
  - [Problem Set Endpoints](#problem-set-endpoints)
  - [Student Endpoints](#student-endpoints)

## Overview

The backend is a **FastAPI** application that serves both HTML pages (for browser navigation) and a JSON REST API (for frontend JavaScript). It supports two types of users:

- **Teachers** — log in with a username/password, manage tasks and problem sets, and view student statistics.
- **Students** — access a problem set via a unique link (might change to login), choose a nickname, and complete Parsons problems.

All database access is asynchronous using **SQLAlchemy async** with **asyncpg** as the PostgreSQL driver.

---

## Module Map

```
backend/
├── __init__.py          # Makes backend a Python package
├── main.py              # FastAPI app, all routes, startup lifecycle
├── database.py          # Engine, session factory, Base, get_db dependency
├── models.py            # SQLAlchemy ORM models
├── auth.py              # Teacher JWT creation and verification
├── student_auth.py      # Student session creation and cookie management
├── ### Following only for testing/setup ###
├── migrate_tasks.py     # Parses YAML/Python task files → DB records
├── seed.py              # Dev seeding: default teacher, task list, exercises
└── reset_db.py          # Drops and recreates all tables (used in tests)
```

---

## Database Models

All models inherit from `Base` (defined in `database.py`).

| Model | Table | Purpose |
|---|---|---|
| `Teacher` | `teachers` | Teacher accounts with bcrypt-hashed passwords |
| `Parsons` | `parsons` | Individual Parsons problem tasks (code blocks, solution) |
| `TaskList` | `task_lists` | A named collection of tasks, identified by a `unique_link_code` |
| `TaskListItem` | `task_list_items` | Join table linking `TaskList` ↔ `Parsons` |
| `StudentSession` | `student_sessions` | A student's session, tied to a task list and nickname |
| `TaskAttempt` | `task_attempts` | One attempt record per task attempt by a student |
| `MoveEvent` | `move_events` | Individual drag-and-drop events within an attempt | ## NOT USED YET

### Relationships

```
Teacher ──< TaskList ──< TaskListItem >── Parsons
                  │
                  └──< StudentSession ──< TaskAttempt ──< MoveEvent
```

---

## Startup Flow For Testing

```mermaid
flowchart TD
    A[FastAPI app starts] --> B[lifespan context manager]
    B --> C[init_db: CREATE tables if not exist]
    C --> D[seed_db]
    D --> E{Default teacher exists?}
    E -- No --> F[Create teacher: mattiruotsalainen]
    E -- Yes --> G[Skip]
    F --> H[migrate_tasks]
    G --> H
    H --> I[Scan parsons_probs/ for .yaml + .py pairs]
    I --> J{Task already in DB?}
    J -- No --> K[Parse YAML + Python → insert Parsons row]
    J -- Yes --> L[Skip]
    K --> M[seed default TaskList: starter-list]
    L --> M
    M --> N{starter-list exists?}
    N -- No --> O[Create TaskList with unique_link_code=starter-list]
    N -- Yes --> P[Skip]
    O --> Q[Assign first 2 tasks to starter-list]
    P --> Q
    Q --> R[App ready to serve requests]
```

---

## Authentication

### Teacher Auth (JWT)

Teachers authenticate with a username and password. On success, the backend issues a **JWT access token** (HS256, 8-hour expiry) which is:

1. Returned in the JSON response body (`access_token`).
2. Also set as an **HTTP-only cookie** (`access_token`) for browser page navigation.

On protected routes, `get_current_user` checks the cookie first, then falls back to the `Authorization: Bearer` header.

```mermaid
flowchart LR
    A[POST /api/login/access-token] --> B[authenticate_user]
    B --> C{Valid credentials?}
    C -- No --> D[400 Incorrect username or password]
    C -- Yes --> E[create_access_token JWT]
    E --> F[Set HTTP-only cookie: access_token]
    E --> G[Return JSON: access_token + token_type]

    H[Protected route request] --> I[get_current_user]
    I --> J{Cookie present?}
    J -- Yes --> K[Decode JWT]
    J -- No --> L{Authorization header present?}
    L -- Yes --> K
    L -- No --> M[401 Unauthorized]
    K --> N{Valid + user active?}
    N -- Yes --> O[Return Teacher object]
    N -- No --> M
```

---

### Student Auth (Session Cookie)

Students do not have accounts. Instead, when they visit a problem set link and enter a nickname, a **UUID session** is created in the database and stored in an **HTTP-only cookie** (`student_session`, 8-hour expiry).

```mermaid
flowchart LR
    A[Student visits /set/code] --> B{student_session cookie valid?}
    B -- Yes --> C[Redirect to /set/code/tasks]
    B -- No --> D[Serve nickname.html]
    D --> E[Student submits nickname]
    E --> F[POST /api/validate-nickname]
    F --> G{TaskList exists?}
    G -- No --> H[404 Not Found]
    G -- Yes --> I[create_student_session in DB]
    I --> J[set_session_cookie UUID in response]
    J --> K[Return session_id to frontend]

    L[Request with cookie] --> M[get_student_session]
    M --> N{Session in DB?}
    N -- No --> O[Return None]
    N -- Yes --> P{Expired? last_activity > 8h ago}
    P -- Yes --> O
    P -- No --> Q[Update last_activity_at]
    Q --> R[Return StudentSession]
```
## All API Endpoints

### Page Routes

These routes serve HTML files.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | None | Main index page |
| GET | `/index.html` | None | Main index page |
| GET | `/register` | None | Teacher registration page |
| GET | `/exerciselist` | Teacher (cookie) | Exercise management page |
| GET | `/statics_view` | Teacher (cookie) | Student statistics page |
| GET | `/problem.html` | None | Problem viewer page |
| GET | `/student_start_page` | None | Student start page |
| GET | `/set/{code}` | None | Nickname entry page (redirects if session exists) |
| GET | `/set/{code}/tasks` | None | Task list page for a problem set |
| GET | `/set/{code}/tasks/{task_id}` | None | Student problem page |
| GET | `/set/{code}/tasks/{task_id}/description` | None | Task description page |
| GET | `/set/{code}/tasks/{task_id}/start` | None | Task start page |
---

### Auth Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/login/access-token` | None | Login with username + password, returns JWT + sets cookie |
| POST | `/api/logout` | None | Clears `access_token` cookie |
| GET | `/api/me` | Teacher JWT | Returns current teacher's username and email |
| POST | `/api/register` | None | Register a new teacher account |

---

### Task Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/tasks` | None | List all public tasks (no code blocks) |
| GET | `/api/tasks/{task_id}` | None | Get full task data including code blocks and solution |
| POST | `/api/tasks/{task_id}/submit-result` | Student session | Save a student's test result as a `TaskAttempt` |

---

### Problem Set Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/problemsets/{id}` | None | Get a problem set by integer ID |
| GET | `/api/problemsets/{code}/tasks` | None | Get tasks in a problem set by unique link code |
| GET | `/api/problemsets/{id}/tasks` | None | Get tasks in a problem set by integer ID |

---

### Student Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/validate-nickname` | None | Validate nickname, create student session, set cookie |

---

### Test/Utility Endpoint

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/test/reset-db` | `TEST_MODE=true` env var | Drops all tables, recreates schema, re-seeds data |

---