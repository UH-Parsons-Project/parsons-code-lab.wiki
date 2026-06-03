# Parsons Code Lab

> [!NOTE]
> This wiki is intended for developers. For general usage instructions, see the [live site](https://parsonscodelab.web.helsinki.fi/).

Parsons Code Lab is a web tool for practicing programming through **Faded Parsons Problems** — exercises where students rearrange code blocks and fill in blanks to build working programs. Teachers get a dashboard with extensive statistics to follow student progress.

There are two separate flows: teachers and students. To register as a teacher you need a registration token issued by an admin. For the student flow you need a task-set link from a teacher; after visiting the link you can register as a student if you do not already have an account.

A software engineering project by students from the University of Helsinki

---

## Wiki Pages

- [Setup & Installation](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Setup)
- [Admin and Token Usage](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Admin-and-Token)
- [Backend](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Backend)
- [Database Migration](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Database-Migrations-(Alembic))
- [Database Instructions](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Database-instructions)
- [Database Tables](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Database-tables)
- [Deployment to OpenShift](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Deployment-to-OpenShift)
- [Tests](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Tests)
- [Screenshots](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Screenshots)
- [Quality Checks](https://github.com/UH-Parsons-Project/parsons-code-lab/wiki/Quality-Checks)

---

## Key Concepts

| Term | Description |
|------|-------------|
| Faded Parsons Problem | An exercise where students arrange code blocks and fill in missing parts |
| Task Set | A collection of exercises shared with students via a unique URL |
| Token | A one-time registration code issued by an admin to create teacher accounts |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, FastAPI, Uvicorn |
| Database | PostgreSQL (asyncpg + SQLAlchemy), Alembic (migrations) |
| Schemas | Pydantic (request/response schemas) |
| Auth | PyJWT, bcrypt |
| Frontend | JavaScript, HTML, CSS, jQuery |
| Frontend build/tooling | Node, NPM, Rollup (build) |
| Containerization | Docker, Docker Compose; multiple Dockerfiles (prod/staging/test/unittest) |
| Linting & Formatting | pylint (Python); ESLint, Prettier (JS) |
| Testing | Pytest, Playwright (E2E), coverage.py |
| CI/CD | GitHub Actions |