# Backend Wiki

This wiki documents the architecture, data flow, and components of the Parsons Code Lab backend — a FastAPI application backed by PostgreSQL (using SQLAlchemy async + asyncpg).

# Table of Contents

- [Overview](#overview)
- [Module Map](#module-map)
- [Authentication](#authentication)
  - [Teacher Auth (JWT)](#teacher-auth-jwt)
  - [Student Auth (Session Cookie)](#student-auth-session-cookie)
- [API Endpoints](#all-api-endpoints)
  - [Page Routes](#page-routes)
  - [Auth & Profile Endpoints](#auth--profile-endpoints)
  - [Task & Problem Endpoints](#task--problem-endpoints)
  - [Task Set Endpoints](#task-set-endpoints)
  - [Student Endpoints](#student-endpoints)
  - [Admin Endpoints](#admin-endpoints)
  - [Statistics Endpoints](#statistics-endpoints)
  - [Developer & Test Endpoints](#developer--test-endpoints)

## Overview

The backend is a **FastAPI** application that serves both HTML pages (for browser navigation) and a JSON REST API (for frontend JavaScript). It supports two types of users:

- **Teachers** — log in with a username/password, manage tasks and problem sets, and view student statistics.
- **Students** — access a problem set via a unique link requires a login or registration, and complete Parsons problems.

All database access is asynchronous using **SQLAlchemy async** with **asyncpg** as the PostgreSQL driver.

---

## Module Map

```
backend/
├── __init__.py          # Makes backend a Python package
├── main.py              # FastAPI app, includes routers, startup lifespan
├── database.py          # Engine, async session factory, Base, get_db dependency
├── models.py            # SQLAlchemy ORM models (Teacher, Parsons, TaskSet, ...)
├── auth.py              # Teacher JWT creation and verification
├── student_auth.py      # Student session management (cookie-based)
├── config.py            # Application configuration / env flags
├── pydantic.py          # Pydantic request/response schemas
├── rate_limit.py        # Configures api rate limits
├── seed.py              # Dev seeding: default teacher, task sets, exercises
├── seed_boxplot_demo.py # Helper to insert additional test/demo statistics
├── migrate_tasks.py     # Parses YAML/Python task files → DB records
├── reset_db.py          # Drops and recreates schema (tests/dev)
├── utils/               # Helper utilities
│   ├── task.py
│   ├── taskset.py       # Helper functions to check task set access
│   ├── token_utils.py   # Handles teacher registration tokens
│   └── utils.py         # Common helper algorithms/tools
└── routes/              # API and page route routers grouped by feature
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

# Student Auth (Session Cookie)

Students must first **register** with a username, password, and email, then **login** with their credentials. On success, the backend issues a **session cookie** (`student_session`, HTTP-only, rolling 8-hour expiry) containing the student's database ID.

On protected routes, `get_current_student_session` checks the cookie, verifies the session hasn't expired, and refreshes the activity timestamp.

---

## Registration

```mermaid
flowchart LR
    A[POST /api/student_register] --> B{Username/email unique?}
    B -- No --> C[400 Username or email already exists]
    B -- Yes --> D{Valid constraints?}
    D -- No --> E[400 Invalid input]
    D -- Yes --> F[Create Student record + hash password]
    F --> G[Return 200 success]
```

---

## Login

```mermaid
flowchart LR
    A[GET /set/code] --> B{student_session cookie valid?}
    B -- Yes --> C[Redirect to /set/code/tasks]
    B -- No --> D[Serve nickname.html]
    D --> E[POST /api/student_login]
    E --> F[authenticate_student]
    F --> G{Valid credentials?}
    G -- No --> H[400 Incorrect username or password]
    G -- Yes --> I[Update last_activity_at]
    I --> J{unique_link_code provided?}
    J -- Yes --> K[Associate with TaskList]
    J -- No --> L[Keep existing task_list_id]
    K --> M[Set HTTP-only cookie: student_session]
    L --> M
    M --> N[Return JSON: student_id]
```

---

## Protected Route Validation

```mermaid
flowchart LR
    A[Protected route request] --> B[get_current_student_session]
    B --> C{Cookie present?}
    C -- No --> D[401 Unauthorized]
    C -- Yes --> E[Extract student ID]
    E --> F{Student in DB?}
    F -- No --> D
    F -- Yes --> G{last_activity_at > 8h ago?}
    G -- Yes --> D
    G -- No --> H[Update last_activity_at]
    H --> I[Return Student object]
```
## All API Endpoints

### Page Routes

These routes serve HTML pages (templates). Paths and access control are implemented in the `backend/routes/` modules.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | None | Main index page (`templates/index.html`) |
| GET | `/teacher-dashboard` | Teacher (cookie/JWT) | Teacher dashboard selector (`templates/teacher_dashboard.html`) |
| GET | `/teacher/profile` | Teacher (cookie/JWT) | Teacher profile page (`templates/teacher_profile.html`) |
| GET | `/teacher-register` | None | Teacher registration page (`templates/teacher_register.html`) |
| GET | `/instructions` | Teacher (cookie/JWT) | Teacher instructions page (`templates/instructions.html`) |
| GET | `/instructions/teacher-content` | Teacher (cookie/JWT) | Teacher instructions fragment (`templates/instructions_teacher_fragment.html`) |
| GET | `/task` | None | Problem viewer page (`templates/task.html`) |
| GET | `/demo` | None | Demo task page (`templates/demo.html`) |
| GET | `/student-start-task` | None | Student start page (`templates/student_start_task.html`) |
| GET | `/student-register` | None | Student registration page (`templates/student_register.html`) |
| GET | `/student/profile` | Student session required | Student profile page (`templates/student_profile.html`) |
| GET | `/{username}/set/{unique_link_code}` | None | Student entry page; redirects to tasks page if already enrolled |
| GET | `/{username}/set/{unique_link_code}/tasks` | Student session required | Task list page for a task set (`templates/task_set.html`) |
| GET | `/{username}/set/{unique_link_code}/tasks/{task_id}` | Student session required | Student problem page (`templates/student_problem.html`) |
| GET | `/{username}/set/{unique_link_code}/tasks/{task_id}/start` | Student session required | Task start page (`templates/student_start_task.html`) |
| GET | `/global-statistics` | Teacher (cookie/JWT) | Global statistics / exercise list (`templates/global_statistics.html`) |
| GET | `/create-task`<br>`/create-task.html` | Teacher (cookie/JWT) | Create task page (`templates/create_task.html`) |
| GET | `/create-task-editor`<br>`/create-task-editor.html` | Teacher (cookie/JWT) | Create task editor (`templates/create_task_editor.html`) |
| GET | `/task-set-overview` | Teacher (cookie/JWT) | Task set overview (`templates/task_set_overview.html`) |
| GET | `/create-task-set` | Teacher (cookie/JWT) | Create task set page (`templates/create_task_set.html`) |
| GET | `/heatmap` | Teacher (cookie/JWT) | Task set heatmap page (`templates/heatmap.html`) |
| GET | `/task-statistics` | Teacher (cookie/JWT) | Task statistics UI (`templates/task_statistics.html`) |
| GET | `/student-attempts` | Teacher (cookie/JWT) | Student attempts UI (`templates/student_attempts.html`) |
| GET | `/student-task-statistics` | Teacher (cookie/JWT) | Per-student task statistics UI (`templates/student_task_statistics.html`) |
| GET | `/all-tasksets` | Admin teacher only | Admin view of all task sets (`templates/all_tasksets.html`) |
| GET | `/admin-dashboard` | Admin teacher only | Admin dashboard (`templates/admin_dashboard.html`) |
| GET | `/all-users` | Admin teacher only | Admin view of all users (`templates/all_users.html`) |
| GET | `/admin/admins_teacher_view` | Admin teacher only | Admin view of a teacher's sets/tasks (`templates/admins_teacher_view.html`) |
| GET | `/privacy-policy` | None | Privacy policy page (`templates/privacy_policy.html`) |
| GET | `/data-retention-policy` | None | Data retention policy page (`templates/data_retention_policy.html`) |
| GET | `/contact` | None | Contact page (`templates/contact.html`) |
| GET | `/dev/db` | Development mode only | Dev DB management page (requires `DEVELOPMENT_MODE`) |
| GET | `/ohtuproj_logo.png` | None | Navbar logo image (served from project root) |
---

### Auth Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/login/access-token` | None | Teacher login (OAuth2 form). Returns JWT and sets `access_token` cookie |
| POST | `/api/logout` | None | Clears `access_token` cookie |
| GET | `/api/me` | Teacher JWT / cookie | Returns current teacher info (`id`, `username`, `email`, `is_admin_teacher`) |
| POST | `/api/teacher_register` | None | Register a new teacher (requires valid registration token) |

Additionally, student auth endpoints are defined under student routes (see Student API):

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/student_register` | None | Create a student account |
| POST | `/api/student_login` | None | Student login; sets `student_session` cookie |
| POST | `/api/student_logout` | None | Clears `student_session` cookie |
| GET | `/api/student/me` | Student session cookie | Returns current student username |

---

### Task Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/tasks` | None | List public tasks (summary view) |
| GET | `/api/tasks/{task_id}` | None | Get full task data including code blocks and solution |
| GET | `/api/my_tasks` | Teacher JWT / cookie | List tasks created by the authenticated teacher |
| POST | `/api/tasks/{task_id}/favorite` | Teacher JWT / cookie | Favorite a task |
| DELETE | `/api/tasks/{task_id}/favorite` | Teacher JWT / cookie | Unfavorite a task |
| POST | `/api/problems` | Teacher JWT / cookie | Create a new Parsons problem |
| GET | `/api/problems/{task_id}/editable` | Teacher JWT / cookie | Get editable task configuration data |
| PUT | `/api/problems/{task_id}` | Teacher JWT / cookie | Edit/update an existing task |
| DELETE | `/api/problems/{task_id}` | Teacher JWT / cookie | Delete a task (soft/hard depending on attempts) |

---

### Task Set Endpoints

These endpoints cover both teacher-facing task-set management and student-facing retrieval by unique code.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/my_sets` | Teacher JWT/cookie | List task sets accessible to the current teacher |
| GET | `/api/my_sets/{task_set_id}` | Teacher JWT/cookie | Detailed task set info (teacher view) |
| GET | `/api/my_sets/{code}/tasks` | Teacher JWT/cookie or public | Get tasks in a task set by unique link code or numeric id |
| GET | `/api/my_sets/{code}/info` | Teacher JWT/cookie or public | Get task set metadata by unique link code or numeric id |
| POST | `/api/create_task_set` | Teacher JWT/cookie | Create a new task set collection |
| PATCH | `/api/my_sets/{task_set_id}/expires_at` | Teacher JWT/cookie | Set expiration date for a task set |
| DELETE | `/api/my_sets/{task_set_id}` | Teacher JWT/cookie | Delete a task set |
| PATCH | `/api/my_sets/{task_set_id}/tasks/{task_id}/hidden` | Teacher JWT/cookie | Hide or unhide a task in a set |
| GET | `/api/my_sets/{task_set_id}/viewers` | Teacher JWT/cookie | List teachers who have shared viewing permissions |
| POST | `/api/my_sets/{task_set_id}/viewers` | Teacher JWT/cookie | Share task set view access with another teacher |
| DELETE | `/api/my_sets/{task_set_id}/viewers/{teacher_id}` | Teacher JWT/cookie | Revoke viewing access of a teacher |
| GET | `/api/my_sets/{task_set_id}/students` | Teacher JWT/cookie | List students enrolled in the task set |
| DELETE | `/api/my_sets/{task_set_id}/students/{student_username}` | Teacher JWT/cookie | Remove student from task set |
| GET | `/api/my_sets/{task_set_id}/heatmap` | Teacher JWT/cookie | Retrieve task completion heatmap statistics |


---

### Student Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/student_register` | None | Create a student account |
| POST | `/api/student_login` | None | Student login; sets `student_session` cookie. Optionally joins a task set if `unique_link_code` is provided |
| POST | `/api/student_logout` | None | Clears `student_session` cookie |
| GET | `/api/student/me` | Student session cookie | Returns current student username |
| GET | `/api/student/profile` | Student session cookie | Returns current student profile |
| POST | `/api/student/profile/email` | Student session cookie | Updates student email |
| POST | `/api/student/profile/password` | Student session cookie | Updates student password |
| POST | `/api/sets/{unique_link_code}/join` | Student session cookie | Enroll current student into the TaskSet |
| GET | `/api/sets/{unique_link_code}/is-enrolled` | Student session cookie optional | Returns enrollment status |
| GET | `/api/sets/{unique_link_code}/tasks/{task_id}` | Student session cookie | Fetch a single task for the task set (student view) |
| GET | `/api/sets/{unique_link_code}/tasks/{task_id}/has-started` | Student session cookie | Returns whether the student has started this task |
| GET | `/api/sets/{unique_link_code}/tasks/{task_id}/my-completion-status` | Student session cookie | Returns attempt and completion counts |
| POST | `/api/sets/{unique_link_code}/tasks/{task_id}/start` | Student session cookie | Start a task: creates `StudentTaskEnrollment` and `TaskSession` |
| POST | `/api/sets/{unique_link_code}/tasks/{task_id}/enter` | Student session cookie | Record entry and create `TaskSession` |
| POST | `/api/sets/{unique_link_code}/tasks/{task_id}/submit-result` | Student session cookie | Submit test results: creates `TaskAttempt` and associated events |
| POST | `/api/sets/{unique_link_code}/tasks/{task_id}/record-exit` | Student session cookie | Record exit for a `TaskSession` |
| GET | `/api/students/{student_username}/tasks/{task_id}/moves` | Teacher JWT/cookie | Teacher view of events (requires `set_id` query param) |

---

### Admin Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/admin/registration-tokens` | Admin teacher | Generate a teacher registration token |
| GET | `/api/admin/registration-tokens` | Admin teacher | List generated registration tokens |
| DELETE | `/api/admin/registration-tokens/{token_id}` | Admin teacher | Revoke/delete a registration token |
| GET | `/api/admin/statistics/user-activity` | Admin teacher | Retrieve statistics on user activity |
| GET | `/api/all-tasksets` | Admin teacher | Retrieve all system task sets |
| GET | `/api/admin/users` | Admin teacher | List all system users (teachers and students) |
| DELETE | `/api/admin/users/{role}/{user_id}` | Admin teacher | Delete a student or teacher from the database |
| POST | `/api/admin/users/teacher/{user_id}/make-admin` | Admin teacher | Promote a teacher to admin status |

---

### Statistics Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/students/{student_username}/attempts` | Teacher JWT/cookie | Get all attempts for a student |
| GET | `/api/students/{student_username}/tasks/{task_id}/statistics` | Teacher JWT/cookie | Get task-specific statistics for a student |
| GET | `/api/tasks/{task_id}/statistics` | Teacher JWT/cookie | Retrieve overall execution statistics for a specific task |

---

### Developer & Test Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/reset-db` | `config.DEVELOPMENT_MODE` | Reset DB schema from development UI |
| POST | `/api/seed-db` | `config.DEVELOPMENT_MODE` | Re-seed DB from development UI |
| POST | `/test/reset-db` | `config.TEST_MODE` | Reset and seed DB for automated tests |
