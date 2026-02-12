# Continuous Deployment Pipeline

## Overview
This project uses an automated CI/CD pipeline to deploy changes to staging and production environments.

## Pipeline Flow

### Staging Environment
```mermaid
flowchart TD
    A[Push to Main] --> B[GitHub Actions CI]
    B -->|Tests Pass| C[Build Docker Image]
    B -->|Tests Fail| Z[Fix Issues]
    Z -.->|New Push| A
    C --> D[Push image to quay.io]
    D --> E{New Image Available?}
    E -->|Yes| F[OpenShift Pulls Image]
    F --> G[Deploy to Staging Cluster]
    E -->|No| H[No Action]
    G --> I[Available on Staging]
```

### Production Environment
The production pipeline follows the same flow but deploys to the **production cluster** and is triggered by **creating a release** instead of pushing to main.

## Pipeline Stages

1. **Code Push** - Developer pushes code to main (staging) or creates a release (production)
2. **CI Testing** - GitHub Actions runs automated tests
3. **Image Build** - Docker image is built from passing code
4. **Registry Push** - Image is pushed to quay.io container registry
5. **Deployment** - OpenShift detects new image and automatically deploys to cluster
6. **Live** - Application is available online

## Manual Deployment
OpenShift checks quay.io every ~15 minutes. For quicker deployment or if it does not trigger as expected, you can manually force OpenShift to pull the latest image from the registry. When logged in to OpenShift run this command:
```
oc import-image ohtu-faded-parsons:<tag> -n timed-parsons
```
And if the rollout does not trigger automatically, it can be forced by:
```
oc rollout restart deployment/faded-parsons-<tag> -n timed-parsons
```
Replace `<tag>` with `staging` or `production` depending on the target environment.

## Environments

| Environment | Trigger | Deployment Target |
|-------------|---------|-------------------|
| Staging | Push to `main` | Staging cluster |
| Production | Create Release | Production cluster |
