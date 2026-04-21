## Clone repository

Clone the project and enter the workspace:

```
git clone https://github.com/UH-Parsons-Project/parsons-code-lab.git
```

## Docker & Docker Compose

This project provides `Docker` and `docker compose` configurations for running the whole stack. Install Docker Engine and Docker Compose before using the Docker-based workflows.

Follow the official Docker install instructions for your OS: https://docs.docker.com/engine/install/

If you prefer Docker Desktop (macOS/Windows) that is also supported.

## Running the project
After installing Docker, run the following command:

```
docker compose --profile web up --build
```
