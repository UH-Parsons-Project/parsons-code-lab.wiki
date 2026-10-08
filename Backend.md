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
├── __init__.py               # Makes backend a Python package
├── main.py                   # FastAPI app, includes routers, startup lifespan
├── database.py               # Engine, async session factory, Base declarative class, get_db dependency
├── models.py                 # SQLAlchemy ORM models (Teacher, Student, TaskSet, Parsons, TaskAttempt, ...)
├── pydantic.py               # Pydantic request and response validation schemas
├── config.py                 # Application configuration and / env flags
├── teacher_auth.py           # Teacher JWT creation, verification, password hashing, and authentication dependencies
├── student_auth.py           # Student session management (signed rolling cookie), password hashing, auth checks
├── saml_auth.py              # SAML 2.0 service provider configuration and authentication helpers (Haka SSO)
├── rate_limit.py             # SlowAPI rate limiter setup and brute-force lockout tracking
├── seed.py                   # Database seeding: default teacher, task sets, and starter tasks
├── seed_boxplot_demo.py      # Generates simulated student attempt data for testing statistics & boxplots
├── migrate_tasks.py          # Scans and parses YAML/Python task files into database records
├── reset_db.py               # Database reset utility script for dev and testing
├── utils/                    # Shared backend helper utilities
│   ├── __init__.py
│   ├── task.py               # Task parsing and validation helpers
│   ├── taskset.py            # Helper functions to check task set viewing/editing access
│   ├── token_utils.py        # Token generation, hashing, and token cleanup utilities
│   └── utils.py              # Common algorithms, formatting, and data conversion helpers
└── routes/                   # Feature-grouped HTML page and REST API route modules
    ├── __init__.py
    ├── admin/
    │   ├── __init__.py
    │   ├── admin.py          # Admin HTML page routes (dashboard, all users, all task sets, student/teacher detail views)
    │   └── admin_api.py      # Admin REST API (registration tokens, user deletion, promote admin, password reset, stats)
    ├── statistic/
    │   ├── __init__.py
    │   ├── statistic.py      # Statistics HTML page routes (task stats, student attempts, student task statistics)
    │   └── statistic_api.py  # Statistics REST API (student attempts, boxplot metrics, per-task aggregates)
    ├── student/
    │   ├── __init__.py
    │   ├── student.py        # Student HTML page routes (task set entry, problem view, task start, demo, profile)
    │   └── student_api.py    # Student REST API (auth, profile, enrollment, problem actions, move/edit logging)
    ├── task/
    │   ├── __init__.py
    │   ├── task.py           # Task management HTML page routes (task/task set overview, create, editor)
    │   ├── task_api.py       # Task REST API (Parsons problems CRUD, model answers, favorites)
    │   └── task_set_api.py   # TaskSet REST API (task sets CRUD, permissions/viewers, student list, event export)
    ├── teacher/
    │   ├── __init__.py
    │   ├── teacher.py        # Teacher HTML page routes (dashboard, profile, instructions, index, SAML test)
    │   └── teacher_api.py    # Teacher REST API (login/logout, registration, profile updates, SAML SSO, teacher lookup)
    ├── test/
    │   ├── __init__.py
    │   └── test_api.py       # Test API endpoints (database reset for automated testing)
    └── utils/
        ├── __init__.py
        ├── commons.py        # Route helpers (template rendering, session enforcement, 404 validations)
        └── utils.py          # Miscellaneous routes (e.g., logo asset serving)
```

---

## Startup Flow For Testing

```mermaid
flowchart TD
    A[FastAPI App Starts] --> B[Lifespan Context Manager]
    B --> C{AUTO_INIT_DB == true?}
    C -- Yes --> D[init_db: CREATE tables if not exist]
    C -- No --> E{RUN_SEED_ON_STARTUP == true?}
    D --> E
    E -- No --> S[cleanup_old_registration_tokens]
    E -- Yes --> F[seed_db]
    F --> G{Default teacher exists?}
    G -- No --> H[Create Admin Teacher: mattiruotsalainen]
    G -- Yes --> I[Keep existing teacher]
    H --> J{TEACHER_REGISTRATION_TOKEN env set?}
    I --> J
    J -- Yes --> K[Seed registration token]
    J -- No --> L[migrate_tasks]
    K --> L
    L --> M[Scan parsons_probs/ for .yaml + .py pairs]
    M --> N{Task already in DB?}
    N -- No --> O[Parse YAML + Python → insert Parsons row]
    N -- Yes --> P[Skip]
    O --> Q[Seed default TaskSet: starter-list]
    P --> Q
    Q --> R{starter-list TaskSet exists?}
    R -- No --> T[Create TaskSet with unique_link_code=starter-list]
    R -- Yes --> U[Check exercises]
    T --> U
    U --> V[Ensure first 2 tasks assigned to starter-list]
    V --> S
    S --> W[App Ready to Serve Requests]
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

Students authenticate via email and password. On successful registration or login, the backend issues an **HTTP-only session cookie** (`student_session`, rolling 7-day / 168-hour expiry) holding an opaque random session token (`secrets.token_urlsafe(32)`).

Protected routes use `get_current_student_session` (or `require_student_session`) to validate the cookie token against the database, check the 168-hour activity window, and update the student's `last_activity_at` timestamp.

---

## Registration

```mermaid
flowchart LR
    A["POST /api/student_register"] --> B{"Valid input & constraints?"}
    B -- No --> C["400 Bad Request"]
    B -- Yes --> D{"Email unique?"}
    D -- No --> E["400 Email already registered"]
    D -- Yes --> F["Create Student record & hash password"]
    F --> G["Generate random session_token"]
    G --> H{"unique_link_code provided?"}
    H -- Yes --> I["Create StudentTaskSetEnrollment"]
    H -- No --> J["Skip enrollment"]
    I --> K["Set HTTP-only cookie: student_session"]
    J --> K
    K --> L["Return 200 JSON with student id"]
```

---


## Login Flow
```mermaid
flowchart LR
    A["GET /{username}/set/{code}"] --> B{"student_session cookie valid & enrolled?"}
    B -- Yes --> C["Redirect to /{username}/set/{code}/tasks"]
    B -- No --> D["Serve student/student-index.html"]
    D --> E["POST /api/student_login"]
    E --> F["authenticate_student"]
    F --> G{"Valid credentials?"}
    G -- No --> H["400 Incorrect email or password"]
    G -- Yes --> I["Generate session_token & update last_activity_at"]
    I --> J{"unique_link_code provided?"}
    J -- Yes --> K["Enroll in TaskSet if not enrolled"]
    J -- No --> L["Skip enrollment"]
    K --> M["Set HTTP-only cookie: student_session"]
    L --> M
    M --> N["Return JSON: student_id & username"]
```

---

## Protected Route Validation

```mermaid
flowchart LR
    A["Protected route request"] --> B["get_current_student_session"]
    B --> C{"student_session cookie present?"}
    C -- No --> D["401 Unauthorized / Return None"]
    C -- Yes --> E["Look up Student by session_token"]
    E --> F{"Student found in DB?"}
    F -- No --> D
    F -- Yes --> G{"last_activity_at > 168h ago?"}
    G -- Yes --> D
    G -- No --> H["Update last_activity_at = now"]
    H --> I["Return Student object"]
```
## All API Endpoints

### Page Routes

| Method | Path | Auth | Template File | Description |
|---|---|---|---|---|
| `GET` | `/` | None | `templates/teacher/index.html` | Public landing / home page |
| `GET` | `/teacher-dashboard` | Teacher (JWT/cookie) | `templates/teacher/teacher-dashboard.html` | Teacher dashboard selector |
| `GET` | `/teacher/profile` | Teacher (JWT/cookie) | `templates/teacher/teacher-profile.html` | Teacher profile page |
| `GET` | `/teacher-register` | None | `templates/teacher/teacher-registration.html` | Teacher registration page |
| `GET` | `/instructions` | None | `templates/teacher/instructions.html` | Teacher public instructions |
| `GET` | `/instructions/teacher-content` | Teacher (JWT/cookie) | `templates/teacher/instructions-teacher-fragment.html` | Authenticated instructions content fragment |
| `GET` | `/internal/saml-test` | SAML Enabled | `templates/teacher/saml-test.html` | Internal test page for SAML SSO integration |
| `GET` | `/task` | None | `templates/task/task.html` | Standalone problem viewer page |
| `GET` | `/task-details` | Teacher (JWT/cookie) | `templates/task/task-details.html` | Teacher task details view |
| `GET` | `/task-set-overview` | Teacher (JWT/cookie) | `templates/task/task-set-overview.html` | Task set management overview |
| `GET` | `/create-task`<br>`/create-task.html` | Teacher (JWT/cookie) | `templates/task/create-task.html` | Task creation wizard |
| `GET` | `/create-task-editor`<br>`/create-task-editor.html` | Teacher (JWT/cookie) | `templates/task/create-task-editor.html` | In-depth task editor UI |
| `GET` | `/create-task-set` | Teacher (JWT/cookie) | `templates/task/create-task-set.html` | Create task set page |
| `GET` | `/global-statistics` | Teacher (JWT/cookie) | `templates/statistic/global-statistics.html` | Global problem statistics and catalog |
| `GET` | `/task-statistics` | Teacher (JWT/cookie) | `templates/statistic/task-statistics.html` | Single task statistics & boxplots UI |
| `GET` | `/student-attempts` | Teacher (JWT/cookie) | `templates/statistic/student-attempts.html` | Student attempt browser UI |
| `GET` | `/student-task-statistics` | Teacher (JWT/cookie) | `templates/statistic/student-task-statistics.html` | Per-student task telemetry statistics UI |
| `GET` | `/student-start-task` | Student session | `templates/student/student-start-task.html` | Generic student task start page |
| `GET` | `/student-register` | None | `templates/student/student-registration.html` | Student registration page |
| `GET` | `/student/profile` | Student session | `templates/student/student-profile.html` | Student profile and joined sets page |
| `GET` | `/{username}/set/{unique_link_code}` | None | `templates/student/student-index.html` | Student entry page (redirects to `/tasks` if enrolled) |
| `GET` | `/{username}/set/{unique_link_code}/tasks` | Student session | `templates/task/task-set.html` | Task list page for an enrolled set |
| `GET` | `/{username}/set/{unique_link_code}/tasks/{task_id}` | Student session | `templates/student/student-problem.html` | Student problem solving interface |
| `GET` | `/{username}/set/{unique_link_code}/tasks/{task_id}/start` | Student session | `templates/student/student-start-task.html` | Task pre-start instruction page |
| `GET` | `/demo`<br>`/{username}/set/{unique_link_code}/tasks/demo`<br>`/{username}/set/{unique_link_code}/tasks/demo/start` | None | `templates/student/demo.html` | Interactive demo task |
| `GET` | `/all-tasksets` | Admin teacher | `templates/admin/all-tasksets.html` | Admin view of all task sets |
| `GET` | `/admin-dashboard` | Admin teacher | `templates/admin/admin-dashboard.html` | Admin dashboard |
| `GET` | `/all-users` | Admin teacher | `templates/admin/all-users.html` | Admin user management page |
| `GET` | `/admin/admins-teacher-view` | Admin teacher | `templates/admin/admins-teacher-view.html` | Admin view of a specific teacher's sets/tasks |
| `GET` | `/admin/admins-student-view` | Admin teacher | `templates/admin/admins-student-view.html` | Admin view of a student's sets and attempts |
| `GET` | `/privacy-policy` | None | `templates/common/privacy-policy.html` | Privacy policy page |
| `GET` | `/contact` | None | `templates/common/contact.html` | Contact page |
| `GET` | `/ohtuproj_logo.png` | None | N/A | Serves the project logo image asset |

---

### Teacher & Authentication Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/login/access-token` | None | Teacher login (OAuth2 form). Returns JWT and sets `access_token` cookie |
| `POST` | `/api/logout` | None | Clears the `access_token` cookie |
| `GET` | `/api/me` | Teacher (JWT/cookie) | Returns authenticated teacher info (`id`, `username`, `email`, `is_admin_teacher`, `role`) |
| `POST` | `/api/teacher_register` | None | Register a teacher account (requires valid registration token) |
| `GET` | `/api/teacher/profile` | Teacher (JWT/cookie) | Returns teacher profile information (`username`, `email`, `created_at`) |
| `POST` | `/api/teacher/profile/email` | Teacher (JWT/cookie) | Updates teacher email (verifies current password) |
| `POST` | `/api/teacher/profile/password` | Teacher (JWT/cookie) | Updates teacher password (verifies current password) |
| `GET` | `/api/teachers/lookup` | Teacher (JWT/cookie) | Lookup active teacher by username or email |
| `GET` | `/auth/saml/login` | None | Initiates SAML 2.0 SSO authentication redirect |
| `GET` | `/auth/saml/metadata` | None | Serves SAML Service Provider metadata XML |
| `POST` | `/auth/saml/acs` | None | SAML Assertion Consumer Service (handles IdP response, provisions user, sets cookie) |

---

### Student Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/student_register` | None | Register a student account (sets `student_session` cookie and optional auto-enrollment) |
| `POST` | `/api/student_login` | None | Student login with email & password (sets `student_session` cookie, optional auto-enrollment) |
| `POST` | `/api/student_logout` | Student session | Invalidates session token in DB and clears `student_session` cookie |
| `GET` | `/api/student/me` | Student session | Returns current student username |
| `GET` | `/api/student/profile` | Student session | Returns joined task sets and completion status |
| `POST` | `/api/student/profile/email` | Student session | Updates student email (verifies current password) |
| `POST` | `/api/student/profile/password` | Student session | Updates student password (verifies current password) |
| `GET` | `/api/sets/{unique_link_code}/info` | Student session / Public | Returns task set metadata |
| `POST` | `/api/sets/{unique_link_code}/join` | Student session | Enrolls authenticated student into the task set |
| `GET` | `/api/sets/{unique_link_code}/is-enrolled` | Student session (optional) | Returns `{ "enrolled": bool }` status |
| `GET` | `/api/sets/{unique_link_code}/tasks-status` | Student session | Batch returns completion and start status for all tasks in the set |
| `GET` | `/api/sets/{unique_link_code}/tasks/{task_id}` | Student session | Fetches student-safe problem configuration for a task in a set |
| `GET` | `/api/sets/{unique_link_code}/tasks/{task_id}/has-started` | Student session | Checks if the student has started this task |
| `GET` | `/api/sets/{unique_link_code}/tasks/{task_id}/my-completion-status` | Student session | Returns attempts count and completion status |
| `POST` | `/api/sets/{unique_link_code}/tasks/{task_id}/start` | Student session | Starts task session and creates `StudentTaskEnrollment` |
| `POST` | `/api/sets/{unique_link_code}/tasks/{task_id}/enter` | Student session | Records task entry event |
| `POST` | `/api/sets/{unique_link_code}/tasks/{task_id}/submit-result` | Student session | Submits attempt, test execution result, move and edit telemetry |
| `POST` | `/api/sets/{unique_link_code}/tasks/{task_id}/record-exit` | Student session | Records exit event for active task session |
| `GET` | `/api/students/{student_id}/tasks/{task_id}/moves` | Teacher (JWT/cookie) | Teacher view of student move and edit events (requires `set_id` query param) |

---

### Task & Problem Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/tasks` | None | List public tasks (summary view) |
| `GET` | `/api/tasks/{task_id}` | None | Get full task data (including code blocks and solution) |
| `GET` | `/api/my_tasks` | Teacher (JWT/cookie) | List tasks created by the authenticated teacher |
| `POST` | `/api/tasks/{task_id}/favorite` | Teacher (JWT/cookie) | Mark a task as favorite |
| `DELETE` | `/api/tasks/{task_id}/favorite` | Teacher (JWT/cookie) | Remove task from favorites |
| `POST` | `/api/problems` | Teacher (JWT/cookie) | Create a new Parsons problem |
| `GET` | `/api/problems/{task_id}/editable` | Teacher (JWT/cookie) | Get editable problem configuration data |
| `PUT` | `/api/problems/{task_id}` | Teacher (JWT/cookie) | Update an existing problem |
| `DELETE` | `/api/problems/{task_id}` | Teacher (JWT/cookie) | Delete a problem (soft or hard delete based on existing attempts) |
| `GET` | `/api/problems/{task_id}/model-answer` | Teacher (JWT/cookie) | Get model answer details for a problem |
| `PUT` | `/api/problems/{task_id}/model-answer` | Teacher (JWT/cookie) | Update or set model answer for a problem |

---

### Task Set Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/my_sets` | Teacher (JWT/cookie) | List all task sets owned by or shared with the teacher |
| `GET` | `/api/my_sets/{task_set_id}` | Teacher (JWT/cookie) | Get detailed task set information |
| `GET` | `/api/my_sets/{code}/tasks` | Teacher / Public | Get list of tasks in a task set by unique code or numeric ID |
| `GET` | `/api/my_sets/{code}/info` | Teacher / Public | Get task set metadata |
| `POST` | `/api/create_task_set` | Teacher (JWT/cookie) | Create a new task set |
| `PATCH` | `/api/my_sets/{task_set_id}/opens_at` | Teacher (JWT/cookie) | Set scheduled opening timestamp for a task set |
| `PATCH` | `/api/my_sets/{task_set_id}/expires_at` | Teacher (JWT/cookie) | Set scheduled closing/expiration timestamp for a task set |
| `DELETE` | `/api/my_sets/{task_set_id}` | Teacher (JWT/cookie) | Delete a task set |
| `PATCH` | `/api/my_sets/{task_set_id}/tasks/{task_id}/hidden` | Teacher (JWT/cookie) | Toggle hidden visibility status of a task in a set |
| `PUT` | `/api/my_sets/{task_set_id}/tasks` | Teacher (JWT/cookie) | Bulk update / reorder tasks in a task set |
| `POST` | `/api/my_sets/{task_set_id}/tasks` | Teacher (JWT/cookie) | Add an existing task to a task set |
| `GET` | `/api/my_sets/{task_set_id}/viewers` | Teacher (JWT/cookie) | List teachers with shared view access to the task set |
| `POST` | `/api/my_sets/{task_set_id}/viewers` | Teacher (JWT/cookie) | Share task set view access with another teacher |
| `DELETE` | `/api/my_sets/{task_set_id}/viewers/{teacher_id}` | Teacher (JWT/cookie) | Revoke view access from a teacher |
| `GET` | `/api/my_sets/{task_set_id}/students` | Teacher (JWT/cookie) | List enrolled students and completion progress |
| `DELETE` | `/api/my_sets/{task_set_id}/students/{student_id}` | Teacher (JWT/cookie) | Remove an enrolled student from the task set |
| `GET` | `/api/my_sets/{task_set_id}/heatmap` | Teacher (JWT/cookie) | Retrieve task completion heatmap statistics |
| `POST` | `/api/my_sets/{task_set_id}/initial-events-export` | Teacher (JWT/cookie) | Export student attempt and movement telemetry logs |

---

### Admin Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/admin/registration-tokens` | Admin teacher | Generate a new teacher registration token |
| `GET` | `/api/admin/registration-tokens` | Admin teacher | List active registration tokens |
| `DELETE` | `/api/admin/registration-tokens/{token_id}` | Admin teacher | Revoke / delete a registration token |
| `GET` | `/api/admin/statistics/user-activity` | Admin teacher | Retrieve active user metrics (7-day daily breakdown, 6-month monthly average) |
| `GET` | `/api/all-tasksets` | Admin teacher | List all task sets in the system across all teachers |
| `GET` | `/api/admin/users` | Admin teacher | List all teachers and students in the system |
| `DELETE` | `/api/admin/users/{role}/{user_id}` | Admin teacher | Delete a student or teacher account (requires admin password) |
| `POST` | `/api/admin/users/teacher/{user_id}/make-admin` | Admin teacher | Permanently promote a teacher to admin (requires admin password) |
| `POST` | `/api/admin/users/{role}/{user_id}/reset-password` | Admin teacher | Reset student/teacher password to a new temporary token (requires admin password) |
| `GET` | `/api/admin/students/{student_id}` | Admin teacher | Get detailed student information, enrolled task sets, and task attempts |

---

### Statistics Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/students/{student_id}/attempts` | Teacher (JWT/cookie) | Get all task attempts for a specific student |
| `GET` | `/api/students/{student_id}/tasks/{task_id}/statistics` | Teacher (JWT/cookie) | Get detailed statistics for a specific student and task |
| `GET` | `/api/tasksets/{task_set_code}/tasks/statistics` | Teacher (JWT/cookie) | Get aggregated completion statistics for all tasks in a set |
| `GET` | `/api/tasks/{task_id}/statistics` | Teacher (JWT/cookie) | Get global execution statistics & boxplot metrics for a task |

---

### Developer & Test Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/test/reset-db` | `config.TEST_MODE == true` | Drop tables, reinitialize schema, and seed default test data |
