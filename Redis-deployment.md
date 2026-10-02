# Redis Deployment and Validation Guide

> ⚠️ Always verify whether you are working in the **staging** or **production** environment before performing any actions.

## Log in to OpenShift

Log in to the correct OpenShift cluster using the appropriate environment token.

---

## Select the Project

```bash
oc project timed-parsons
```

---

## Deploy Redis

### Staging

```bash
oc apply -f manifest/staging/redis.yaml
```

### Production

```bash
oc apply -f manifest/production/redis.yaml
```

---

## Verify Redis Deployment

Ensure the deployment rollout completes successfully.

### Staging

```bash
oc rollout status deployment/faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc rollout status deployment/faded-parsons-redis -n timed-parsons
```

---

## Verify Redis Pods

Check that the Redis pod is running correctly.

### Staging

```bash
oc get pods -l app=faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc get pods -l app=faded-parsons-redis -n timed-parsons
```

Expected pod status:

```text
Running
```

---

## Test Redis Connectivity

Verify that Redis is responding correctly.

Expected response:

```text
PONG
```

### Staging

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli ping
```

### Production

```bash
oc exec deployment/faded-parsons-redis -n timed-parsons -- redis-cli ping
```

---

## Verify Redis Service

Confirm that the Redis service has been created successfully.

### Staging

```bash
oc get service faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc get service faded-parsons-redis -n timed-parsons
```

---

## Deploy the Application

Once Redis is running, deploy the application.

### Staging

```bash
oc apply -f manifest/staging/deployment.yaml
```

### Production

```bash
oc apply -f manifest/production/deployment.yaml
```

---

## Verify Application Deployment

Check that the application deployment rollout completes successfully using the appropriate deployment name.

Example:

```bash
oc rollout status deployment/<deployment-name> -n timed-parsons
```

---

## Verify Application Pods

Ensure that the new application pod starts successfully and reaches the `Running` state without errors.

Example:

```bash
oc get pods -n timed-parsons
```

---

## Check Application Logs

Verify that the application starts correctly and can connect to Redis.

### Staging

```bash
oc logs deployment/faded-parsons-staging -n timed-parsons --tail=100
```

### Production

```bash
oc logs deployment/faded-parsons-production -n timed-parsons --tail=100
```

The logs should not contain errors such as:

```text
ModuleNotFoundError: No module named 'redis'
ConnectionError
TimeoutError
```

---

## Validate Caching Functionality

Open the application and navigate to a Redis-enabled statistics page.

### Test Steps

- Log in as a teacher.
- Open a Task Set statistics page.
- Wait for the statistics to finish loading.
- Refresh the page.

### First Request

Expected behavior:

```text
Cache Miss
Statistics are calculated
Result is stored in Redis
```

### Second Request

Expected behavior:

```text
Cache Hit
Cached result is returned from Redis
```

---

## Verify Redis Keys

Confirm that cache keys are being created in Redis.

### Staging

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli --scan --pattern 'stats:*'
```

### Production

```bash
oc exec deployment/faded-parsons-redis -n timed-parsons -- redis-cli --scan --pattern 'stats:*'
```

Example keys:

```text
stats:task:1:set:1:v1
stats:taskset:aggregate:1:v1
stats:student:4:task:1:set:1:v1
```

---

## Validate Performance Improvements

To confirm that caching provides a measurable benefit, compare response times with and without cached data.

### Clear Redis

Clear Redis before starting the test.

### Test Procedure

- Open the statistics page for the first time.
- Measure the request duration using the browser DevTools Network tab.
- Refresh the page.
- Measure the same request again.

### Expected Results

```text
First request  = Cache Miss
Second request = Cache 