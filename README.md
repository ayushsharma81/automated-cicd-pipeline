# Automated CI/CD Pipeline with GitHub Actions, Docker and AWS EC2

![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/OS-Ubuntu%20Linux-E95420?logo=ubuntu&logoColor=white)

A fully automated pipeline that **builds, tests and deploys** an application to an **AWS EC2** instance on every push to GitHub. Tests run inside Docker containers, so a failing build never reaches production, and a post-deployment health check confirms the release is live.

> **Result:** deployment time reduced from about **15 minutes (manual)** to about **5 minutes (automated)**.

---

## Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Project Structure](#project-structure)
5. [How the Pipeline Works](#how-the-pipeline-works)
6. [Prerequisites](#prerequisites)
7. [Setup Guide](#setup-guide)
8. [GitHub Actions Workflow](#github-actions-workflow)
9. [Docker Setup](#docker-setup)
10. [Health Check](#health-check)
11. [Best Practices Used](#best-practices-used)
12. [Troubleshooting](#troubleshooting)
13. [Future Improvements](#future-improvements)
14. [What I Learned](#what-i-learned)
15. [Author](#author)

---

## Features

- **Automatic trigger:** the pipeline runs on every push and pull request to `main`.
- **Containerised testing:** tests run inside a Docker container, so the test environment matches production.
- **Quality gate:** the deploy job depends on the test job, so failed builds never get deployed.
- **Automated deployment:** the app is deployed to AWS EC2 over SSH with no manual steps.
- **Post-deployment health check:** the pipeline calls the live app and fails the run if it does not respond.
- **Secure secrets handling:** no keys or passwords in the code; everything is stored in GitHub Secrets.
- **Faster releases:** about 15 minutes down to about 5 minutes.

---

## Architecture

![CI/CD Pipeline Architecture](docs/architecture.svg)

**Flow:** a push to GitHub triggers the workflow. The CI job builds the Docker image and runs the tests inside a container. If tests pass (and the branch is `main`), the CD job connects to EC2 over SSH using GitHub Secrets, restarts the app with Docker Compose, then calls `/health` to confirm the release is live. If tests fail, the pipeline stops and nothing is deployed.

---

## Tech Stack

| Area | Tools |
|---|---|
| Version control | Git, GitHub |
| CI/CD | GitHub Actions |
| Containers | Docker, Docker Compose |
| Cloud | AWS EC2 |
| Operating system | Linux (Ubuntu) |
| Scripting | Bash |
| Application | Sample web app (replace with your own) |

---

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── ci-cd.yml          # GitHub Actions pipeline
├── app/
│   ├── app.py                 # Application code
│   └── requirements.txt       # Python dependencies
├── tests/
│   └── test_app.py            # Automated tests
├── docs/
│   └── architecture.svg       # Architecture diagram (used in this README)
├── scripts/
│   ├── deploy.sh              # Runs on EC2 to pull and restart the app
│   └── health_check.sh        # Checks the app is live after deploy
├── Dockerfile                 # Multi-stage build (test and production)
├── docker-compose.yml         # Runs the app container on EC2
├── .dockerignore              # Keeps the build context small
├── .gitignore
└── README.md
```

> Adjust file names to match your repository.

---

## How the Pipeline Works

| Stage | Job | What happens |
|---|---|---|
| 1. Trigger | n/a | A push or pull request to `main` starts the workflow. |
| 2. Build | `test` | The code is checked out and the Docker image is built. |
| 3. Test | `test` | Automated tests run inside the container. A failure stops the pipeline. |
| 4. Deploy | `deploy` | Runs only on `main` and only if tests passed. Connects to EC2 over SSH and restarts the app. |
| 5. Verify | `deploy` | A health check calls the app. A failed check fails the run. |

---

## Prerequisites

- A GitHub account and repository
- An AWS account with an EC2 instance (Ubuntu 22.04 or later)
- An SSH key pair for the instance
- Basic knowledge of Git, Docker and Linux

---

## Setup Guide

### 1. Prepare the EC2 instance

Launch an Ubuntu EC2 instance, then connect and install Docker:

```bash
ssh -i my-key.pem ubuntu@<EC2_PUBLIC_IP>

sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 git curl
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu     # run docker without sudo (log out and in again)
```

### 2. Configure the Security Group

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | Your IP, or the deploy source | Deployment access |
| HTTP | 80 | 0.0.0.0/0 | Public access to the app |

> Restrict SSH to the narrowest range you can. Never leave port 22 open to the whole internet without a reason.

### 3. Add GitHub Secrets

Go to **Repository > Settings > Secrets and variables > Actions** and add:

| Secret | Description |
|---|---|
| `EC2_HOST` | Public IP or DNS of the EC2 instance |
| `EC2_USER` | SSH user, for example `ubuntu` |
| `EC2_SSH_KEY` | Contents of the private key (`.pem`) |

### 4. Push your code

```bash
git add .
git commit -m "Add CI/CD pipeline"
git push origin main
```

Open the **Actions** tab in GitHub to watch the pipeline run.

---

## GitHub Actions Workflow

`.github/workflows/ci-cd.yml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Cancel an older run when a newer commit arrives on the same branch
concurrency:
  group: ci-cd-${{ github.ref }}
  cancel-in-progress: true

# Least-privilege token permissions
permissions:
  contents: read

jobs:
  test:
    name: Build and Test
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build test image
        uses: docker/build-push-action@v5
        with:
          context: .
          target: test
          load: true
          tags: myapp:test
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Run tests in container
        run: docker run --rm myapp:test

  deploy:
    name: Deploy to EC2
    runs-on: ubuntu-latest
    needs: test                                   # quality gate
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    timeout-minutes: 10
    environment: production

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e
            cd ~/app
            git pull origin main
            docker compose up -d --build
            docker image prune -f

      - name: Health check
        run: |
          for i in {1..10}; do
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://${{ secrets.EC2_HOST }}/health || true)
            echo "Attempt $i: HTTP $STATUS"
            if [ "$STATUS" = "200" ]; then
              echo "Application is healthy"
              exit 0
            fi
            sleep 6
          done
          echo "Health check failed"
          exit 1
```

### Why this workflow is good practice

| Feature | Why it matters |
|---|---|
| `needs: test` | Deploy cannot start unless tests pass. |
| `if: github.ref == 'refs/heads/main'` | Pull requests run tests only and never deploy. |
| `concurrency` with `cancel-in-progress` | Saves runner time and avoids two deployments running at once. |
| `permissions: contents: read` | The workflow token gets only the access it needs. |
| `timeout-minutes` | A stuck job cannot run forever. |
| Layer caching (`type=gha`) | Repeat builds are much faster. |
| Pinned action versions (`@v4`, `@v3`) | Builds are predictable and safer than `@main`. |
| `environment: production` | Allows protection rules and required reviewers for deploys. |
| `set -e` in the deploy script | Stops at the first failing command instead of continuing. |
| Health check with retries | Confirms the app is actually live, and gives it time to start. |
| Secrets in GitHub Secrets | No keys or passwords in the code or logs. |

---

## Docker Setup

### Dockerfile (multi-stage)

```dockerfile
# ---------- Base ----------
FROM python:3.11-slim AS base
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---------- Test stage ----------
FROM base AS test
RUN pip install --no-cache-dir pytest
COPY app/ ./app/
COPY tests/ ./tests/
CMD ["pytest", "-v"]

# ---------- Production stage ----------
FROM base AS production
COPY app/ ./app/
# Run as a non-root user
RUN useradd --create-home appuser
USER appuser
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1
CMD ["python", "app/app.py"]
```

### docker-compose.yml

```yaml
services:
  web:
    build:
      context: .
      target: production
    container_name: myapp
    ports:
      - "80:5000"
    restart: unless-stopped
    environment:
      - APP_ENV=production
```

### .dockerignore

```
.git
.github
__pycache__
*.pyc
.env
tests/
README.md
```

### Why this Docker setup is good practice

| Practice | Benefit |
|---|---|
| **Multi-stage build** | One Dockerfile gives a test image and a small production image. |
| **Slim base image** (`python:3.11-slim`) | Smaller image, faster pulls and fewer vulnerabilities. |
| **Dependencies copied first** | Docker caches the install layer, so rebuilds are quick when only code changes. |
| **`--no-cache-dir`** | Keeps the image small. |
| **Non-root user** | Reduces damage if the container is compromised. |
| **`HEALTHCHECK`** | Docker marks an unhealthy container, which makes problems visible. |
| **`.dockerignore`** | Smaller build context and no secrets or junk copied into the image. |
| **`restart: unless-stopped`** | The app comes back after a crash or server reboot. |
| **Tests inside a container** | The same environment everywhere, so no "works on my machine" problems. |

---

## Health Check

The app exposes a `/health` endpoint that returns `200 OK`. Example (Flask):

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from the CI/CD pipeline"

@app.route("/health")
def health():
    return {"status": "ok"}, 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

After every deployment the pipeline calls this endpoint with retries. If it never returns `200`, the run fails and the team is alerted.

---

## Best Practices Used

- **Fail fast:** tests run first, and deployment is blocked on failure.
- **Automation over manual work:** no one logs in to the server to deploy.
- **Immutable, reproducible builds:** the app always runs from a Docker image built from the same Dockerfile.
- **Least privilege:** limited token permissions and a restricted security group.
- **Secrets management:** credentials only in GitHub Secrets.
- **Verification after release:** a health check proves the deployment worked.
- **Clean infrastructure:** old Docker images are pruned after each deploy.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Wrong key, wrong user or bad key format | Check `EC2_SSH_KEY` includes the full key with header and footer lines, and `EC2_USER` is correct (`ubuntu` or `ec2-user`). |
| `Connection timed out` on deploy | Security group blocks port 22 | Allow SSH from the runner or a suitable range, and confirm the instance is running. |
| `docker: permission denied` | User not in the docker group | Run `sudo usermod -aG docker ubuntu`, then log out and in again. |
| Health check fails | App not started, wrong port or port 80 closed | Run `docker logs myapp`, check the port mapping and the security group. |
| Tests pass locally but fail in CI | Environment differences | Run the same `docker run` command locally and compare. |
| Build is slow | No cache | Keep `COPY requirements.txt` before `COPY . .` and use the Buildx cache. |

Useful commands on EC2:

```bash
docker ps                  # running containers
docker logs -f myapp       # live logs
docker compose ps          # compose status
df -h                      # disk space
```

---

## Future Improvements

- [ ] Push images to a registry (GitHub Container Registry or Amazon ECR) and deploy by image tag instead of building on the server
- [ ] Automatic **rollback** to the previous image if the health check fails
- [ ] Add a **vulnerability scan** step (for example Trivy) for Docker images
- [ ] Use **OIDC with an IAM role** instead of long-lived keys
- [ ] Add **Slack or email notifications** for pipeline results
- [ ] Provision the EC2 instance with **Terraform**
- [ ] Add **monitoring** with CloudWatch or Prometheus and Grafana
- [ ] Add **staging and production** environments with manual approval

---

## What I Learned

- Designing a CI/CD pipeline from commit to production
- Writing GitHub Actions workflows with jobs, dependencies, secrets and caching
- Building efficient, secure multi-stage Docker images
- Automating deployment to AWS EC2 over SSH
- Using health checks to verify releases
- Debugging pipeline and server issues using logs

---

## Author

**Ayush**
Final-year B.Tech CSE, MIET Meerut | AWS Certified (Solutions Architect Associate, Cloud Practitioner, AI Practitioner)

- GitHub: [github.com/ayushsharma81](https://github.com/ayushsharma81)
- LinkedIn: [linkedin.com/in/ayushsharma81](https://linkedin.com/in/ayushsharma81)
- Email: ayushsharma7dev@gmail.com
