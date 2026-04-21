### Run all tests at once (recomemded no need for dependencies):

Run Pytest unittests and Playwright E2E-tests simultaneously.

You need .env file to define token exaple TEACHER_REGISTRATION_TOKEN=token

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