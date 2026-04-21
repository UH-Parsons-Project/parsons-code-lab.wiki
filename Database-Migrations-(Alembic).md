## Database migrations

This project uses [Alembic](https://alembic.sqlalchemy.org/en/latest/) for schema migrations.

### Developer workflow for modifying the database

1. Update schema.md in the project root (this file is **reference only**)
2. Update SQLAlchemy models in `backend/models.py`
3. Generate a migration:

```bash
docker compose exec -w /usr/src/app web alembic revision --autogenerate -m "description"
```
Replace `description` with a proper description of the change.

4. Review the generated file under `alembic/versions/`.
5. Apply migrations locally:

```bash
docker compose exec -w /usr/src/app web alembic upgrade head
```

5. Commit everything.

### OpenShift-native automatic migrations

In staging and production, each new pod runs Alembic migrations before the app starts.

You can see the container startup command that runs alembic in the following files:
- `manifest/staging/deployment.yaml`
- `manifest/production/deployment.yaml`

```bash
alembic upgrade head && uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Note that the files in the manifest folder do not automatically get applied to OpenShift. Insteand, you need to:

1. Login to openshift with the login token and command found in the web panel
2. Navigate to the relevant folder matching whether you are making changes to prod or staging, for example `manifest/staging/'.
3. Apply any modifications made to the file (for example deployment.yaml) by running:

```bash
oc apply -f deployment.yaml[text](url)
```