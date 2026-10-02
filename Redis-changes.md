# Redis Change Deployment Guide

Use this guide whenever changes are made to Redis-related functionality in the application.

## Implement the Required Changes

Make the necessary Redis-related code changes.

Examples include:

- Adding a new view to use caching
- Modifying cache key structures
- Adding or changing TTL values
- Updating cache invalidation logic
- Optimizing Redis queries

Commit and push the changes to the repository.

---

## Verify the CI/CD Pipeline

Ensure that:

- All tests pass successfully
- The application builds successfully
- The Docker image is created successfully

Fix any issues before proceeding with deployment.

---

## Deploy the Changes to Staging

Update the staging deployment.

```bash
oc apply -f manifest/staging/deployment.yaml
```

Alternatively, follow the standard deployment process used by the project.

---

## Verify the Staging Deployment

Ensure that the rollout completes successfully.

```bash
oc rollout status deployment/faded-parsons-staging -n timed-parsons
```

---

## Check the Staging Logs

```bash
oc logs deployment/faded-parsons-staging -n timed-parsons --tail=100
```

Verify that no Redis-related errors appear, such as:

```text
ModuleNotFoundError: No module named 'redis'
ConnectionError
TimeoutError
```

---

## Test the Functionality in Staging

Open the view or feature affected by the Redis change.

Verify that:

- The page loads successfully.
- The expected data is displayed.
- No application errors occur.

---

## Confirm That Caching Works

Open the same view twice.

Expected behavior:

First request:

```text
Cache Miss
```

Second request:

```text
Cache Hit
```

If possible, verify that cache keys are being created in Redis.

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli --scan
```

---

## Validate Performance Improvements

Compare the response times of the first and second requests.

Expected result:

- The first request calculates or fetches the data.
- The second request retrieves the data from Redis.
- The second request is noticeably faster.

---

## Deploy the Changes to Production

After successful testing in staging, deploy the same changes to production.

```bash
oc apply -f manifest/production/deployment.yaml
```

---

## Verify the Production Deployment

```bash
oc rollout status deployment/faded-parsons-production -n timed-parsons
```

---

## Check the Production Logs

```bash
oc logs deployment/faded-parsons-production -n timed-parsons --tail=100
```

Verify that no Redis-related errors are present.

---

## Perform a Quick Production Validation

Ensure that:

- The application starts successfully.
- The cached view functions correctly.
- No errors appear in the logs.
- Redis connectivity is working as expected.

---

## Important Notes

> Making changes to Redis-related code is not enough on its own. The updated application must be deployed to OpenShift, tested in staging, and validated before being deployed to production.

> Always verify whether you are working in the staging or production environment before executing any deployment commands.

> Any change affecting cache keys, cache structure, or invalidation logic should be tested carefully to ensure that stale data is not served to users.