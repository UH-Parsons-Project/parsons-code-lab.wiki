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
The production pipeline follows the same flow but is triggered by **creating a release** instead of pushing to main.

## Pipeline Stages

1. **Code Push** - Developer pushes code to main (staging) or creates a release (production)
2. **CI Testing** - GitHub Actions runs automated tests
3. **Image Build** - Docker image is built from passing code
4. **Registry Push** - Image is pushed to quay.io container registry
5. **Deployment** - OpenShift detects new image and automatically deploys to cluster
6. **Live** - Application is available online

## Environments

| Environment | Trigger | Deployment Target |
|-------------|---------|-------------------|
| Staging | Push to `main` | Staging cluster |
| Production | Create Release | Production cluster |
