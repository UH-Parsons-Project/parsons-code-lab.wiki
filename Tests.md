### Run all tests at once (recommended, no need for dependencies):

Run Pytest unittests and Playwright E2E-tests simultaneously.

You need .env file to define token. Example: TEACHER_REGISTRATION_TOKEN=token

```
./scripts/run-all-tests.sh
```


### Running tests with Pytest:

Install the test dependencies (in a virtual environment if you prefer):

```
pip install -r requirements.txt
```

Run tests with code coverage:

```
pytest tests/unit/ --cov=backend --cov-report=html --cov-report=term
```

After running tests with coverage, open the HTML report:

```
xdg-open htmlcov/index.html
```

### Running tests with Playwright:

Tests use Playwright's global setup to reset the database before running each test.

```
docker compose --profile test up --build --abort-on-container-exit --exit-code-from test
```

### Playwright test coverage

#### Frontend & UI (`frontpage.spec.js`)
- Logo visibility and branding
- Login form visibility and validation
- Access control (hiding buttons when logged out)
- Form validation (required fields)

#### Teacher Authentication & Registration (`teacher-auth.spec.js`)
- Account registration with email validation
- Login/logout workflows
- Error handling for duplicate usernames
- Invalid registration token detection
- Authentication error messages (wrong password)

#### Teacher Task Set Management (`teacher-tasklist.spec.js`)
- Create new task set
- Add tasks to task set
- Share task set with other teachers

#### Teacher Statistics Viewing (`teacher-statistics.spec.js`)
- View student submissions in task set statistics
- Monitor progress of students

#### Student Authentication & Registration (`student-auth.spec.js`)
- Registration and login from task set page
- Invalid credential rejection
- Enrollment to task set

#### Student Features (`student-task.spec.js`)
- Submit incorrect and correct solutions
- View in-progress status

#### Admin Features (`admin-dashboard.spec.js`)
- Dashboard statistics overview
- Create registration token