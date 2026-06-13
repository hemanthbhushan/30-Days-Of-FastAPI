<div align="center">
  <h1>30 Days Of FastAPI: Day 28 - Docker & Deployment</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 27](../27_Day_RAG_Vector_Search/27_rag.md) | [Day 29 >>](../29_Day_Capstone/29_capstone.md)

---

- [📘 Day 28](#-day-28)
  - [Why Docker?](#why-docker)
  - [Containers vs Virtual Machines](#containers-vs-virtual-machines)
  - [Dockerfile Basics](#dockerfile-basics)
  - [Multi-Stage Dockerfile with uv](#multi-stage-dockerfile-with-uv)
  - [Building the Image](#building-the-image)
  - [Running the Container](#running-the-container)
  - [Environment Variables in Docker](#environment-variables-in-docker)
  - [docker-compose for Local Dev](#docker-compose-for-local-dev)
  - [Production uvicorn](#production-uvicorn)
  - [Gunicorn + Uvicorn Workers](#gunicorn--uvicorn-workers)
  - [Health Checks in Docker](#health-checks-in-docker)
  - [CI/CD Pipeline Sketch](#cicd-pipeline-sketch)
  - [Deployment Targets](#deployment-targets)
  - [Pre-Deploy Checklist](#pre-deploy-checklist)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 28](#-exercises-day-28)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 28

## Why Docker?

"It works on my machine" is not a deployment strategy.

**Docker** packages your app + dependencies into an **image** that runs identically on your laptop, CI server, and cloud.

```text
Without Docker:
  Dev: Python 3.12, uv, .env, local SQLite
  Prod: Python 3.11, pip, missing libpq, wrong env vars → 💥

With Docker:
  Same image everywhere → predictable behavior
```

Benefits for FastAPI AI APIs:

| Benefit | Why it matters |
|---------|----------------|
| Reproducible builds | Same uv.lock, same Python version |
| Isolated dependencies | No system Python conflicts |
| Easy scaling | Run N identical containers |
| CI/CD integration | Build → test → push → deploy |
| Multi-service stacks | API + Postgres + Redis in compose |

## Containers vs Virtual Machines

| | Virtual Machine | Container |
|---|-----------------|-----------|
| Isolation | Full OS | Process + filesystem |
| Startup | Minutes | Seconds |
| Size | GBs | MBs |
| Hypervisor | Required | Docker engine |

```text
VM:     [App] [App]     each with full Guest OS on Hypervisor on Host OS
Container: [App][App][App]  shared Host OS kernel, isolated namespaces
```

Containers share the host kernel — lighter and faster. Perfect for stateless API services.

## Dockerfile Basics

A **Dockerfile** is a recipe to build an image.

```dockerfile
FROM python:3.12-slim      # Base image
WORKDIR /app               # Working directory inside container
COPY app ./app             # Copy application code
RUN pip install fastapi    # Install dependencies
EXPOSE 8000                # Document port (informational)
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Key instructions

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image |
| `WORKDIR` | Set directory |
| `COPY` | Copy files into image |
| `RUN` | Execute at build time |
| `ENV` | Environment variables |
| `EXPOSE` | Port documentation |
| `USER` | Run as non-root |
| `CMD` | Default command at run time |

### .dockerignore

```
.venv/
__pycache__/
.git/
.env
*.md
tests/
.chroma_db/
```

Never copy `.env` or secrets into the image.

## Multi-Stage Dockerfile with uv

Multi-stage builds keep the final image **small** — build tools stay in the builder stage.

```dockerfile
# ── Stage 1: build dependencies ──
FROM python:3.12-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

WORKDIR /app
COPY pyproject.toml uv.lock ./

RUN uv sync --frozen --no-dev

# ── Stage 2: runtime ──
FROM python:3.12-slim

WORKDIR /app

COPY --from=builder /app/.venv /app/.venv
COPY app ./app

ENV PATH="/app/.venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

RUN useradd --create-home --shell /bin/bash appuser
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Why multi-stage?

```text
Builder stage: uv, compilers, download cache  (~500MB)
Runtime stage: .venv + app code only          (~150MB)
```

Smaller images = faster deploys, less attack surface.

## Building the Image

```bash
cd "/Users/h77/fastapi learning"
docker build -t ai-fastapi:latest .
```

**Output:**

```text
[+] Building 45.2s (12/12) FINISHED
 => exporting to image
 => => naming to docker.io/library/ai-fastapi:latest
```

### Tag for registry

```bash
docker tag ai-fastapi:latest ghcr.io/youruser/ai-fastapi:v1.0.0
docker push ghcr.io/youruser/ai-fastapi:v1.0.0
```

## Running the Container

```bash
docker run -d \
  --name ai-api \
  -p 8000:8000 \
  --env-file .env \
  ai-fastapi:latest
```

| Flag | Meaning |
|------|---------|
| `-d` | Detached (background) |
| `--name` | Container name |
| `-p 8000:8000` | Host port → container port |
| `--env-file .env` | Load environment variables |

### Verify

```bash
curl http://127.0.0.1:8000/health
```

```json
{"status": "ok"}
```

```bash
docker logs ai-api
```

```text
INFO:     Started server process [1]
INFO:     Uvicorn running on http://0.0.0.0:8000
```

### Shell into container (debugging)

```bash
docker exec -it ai-api /bin/bash
```

## Environment Variables in Docker

**Never bake secrets into the image.**

```dockerfile
# ❌ Never
ENV OPENAI_API_KEY=sk-proj-abc123

# ✅ Pass at runtime
docker run -e OPENAI_API_KEY=$OPENAI_API_KEY ...
```

### Required production env vars

```env
MOCK_LLM=false
OPENAI_API_KEY=sk-...
DATABASE_URL=postgresql+asyncpg://user:pass@db:5432/aifastapi
REDIS_URL=redis://redis:6379/0
LOG_JSON=true
CORS_ORIGINS=https://yourfrontend.com
```

Cloud platforms (Railway, Render, Fly.io, Cloud Run) set these in a dashboard — not in the Dockerfile.

## docker-compose for Local Dev

Run API + Postgres + Redis together:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env
    environment:
      DATABASE_URL: postgresql+asyncpg://postgres:postgres@db:5432/aifastapi
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"]
      interval: 30s
      timeout: 5s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: aifastapi
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

```bash
docker compose up --build
```

```bash
curl http://127.0.0.1:8000/ready
```

```json
{"status": "ready", "database": "ok", "redis": "ok"}
```

## Production uvicorn

Development:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Production:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

| Flag | Dev | Prod |
|------|-----|------|
| `--reload` | ✅ | ❌ |
| `--host 0.0.0.0` | optional | ✅ required in container |
| `--workers N` | 1 | CPU cores (often 2–4) |
| `--log-level` | debug | info or warning |

### Worker count guideline

```text
workers = (2 × CPU cores) + 1   # common starting point
```

Each worker is a separate process — they don't share in-memory cache. Use Redis for shared state.

## Gunicorn + Uvicorn Workers

For heavier production loads, **Gunicorn** manages multiple **UvicornWorker** processes:

```bash
uv add gunicorn
```

```bash
gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 120 \
  --graceful-timeout 30
```

```dockerfile
CMD ["gunicorn", "app.main:app", \
     "--workers", "4", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--bind", "0.0.0.0:8000", \
     "--timeout", "120"]
```

| Setting | Why |
|---------|-----|
| `--timeout 120` | LLM calls can be slow |
| `--graceful-timeout 30` | Finish in-flight requests on shutdown |
| UvicornWorker | ASGI support for FastAPI |

## Health Checks in Docker

Docker and Kubernetes use health checks to restart unhealthy containers.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"
```

```bash
docker ps
```

```text
CONTAINER ID   STATUS                    PORTS
abc123         Up 2 min (healthy)        0.0.0.0:8000->8000/tcp
```

| Probe | Endpoint | Checks |
|-------|----------|--------|
| Liveness | `/health` | Process alive |
| Readiness | `/ready` | DB + Redis connected |

Readiness failing → stop sending traffic (K8s removes from load balancer).

## CI/CD Pipeline Sketch

```yaml
# .github/workflows/deploy.yml
name: CI/CD

on:
  push:
    branches: [main]

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v4

      - name: Install dependencies
        run: uv sync

      - name: Run tests
        run: uv run pytest

      - name: Build Docker image
        run: docker build -t ai-fastapi:${{ github.sha }} .

      - name: Push to registry
        run: |
          echo "${{ secrets.REGISTRY_TOKEN }}" | docker login ghcr.io -u USER --password-stdin
          docker push ghcr.io/youruser/ai-fastapi:${{ github.sha }}

      - name: Deploy
        run: |
          # Platform-specific: fly deploy, railway up, kubectl set image, etc.
          echo "Deploy ${{ github.sha }}"
```

```text
git push → pytest → docker build → push image → deploy → smoke test /health
```

## Deployment Targets

| Platform | Good for | Notes |
|----------|----------|-------|
| **Railway** | Quick deploy, hobby | Git push deploy |
| **Render** | Simple prod | Free tier, auto HTTPS |
| **Fly.io** | Edge, global | `fly.toml` config |
| **AWS ECS / Fargate** | Enterprise AWS | Task definitions |
| **GCP Cloud Run** | Serverless containers | Scales to zero |
| **Kubernetes** | Full control | Helm, HPA, complex |

All accept a Docker image + environment variables. Your Dockerfile is portable.

## Pre-Deploy Checklist

### Security

- [ ] HTTPS terminated at load balancer
- [ ] Secrets in platform env — not in image or git
- [ ] API auth on `/v1/*` routes
- [ ] CORS locked to real frontend domain
- [ ] `/docs` disabled or auth-protected in prod

### Configuration

- [ ] `MOCK_LLM=false` with valid API key
- [ ] `DATABASE_URL` points to managed Postgres
- [ ] `LOG_JSON=true`
- [ ] `CORS_ORIGINS` set correctly

### Reliability

- [ ] `/health` liveness probe configured
- [ ] `/ready` checks DB and Redis
- [ ] Graceful shutdown in lifespan
- [ ] Timeouts on LLM calls (30–120s)

### Operations

- [ ] Alembic migrations run before traffic
- [ ] Metrics scraped from `/metrics`
- [ ] Alerts on 5xx rate and latency
- [ ] Backup strategy for database

## Common Mistakes

### Mistake 1 — Running as root

Container escape + root = host compromise. Use `USER appuser`.

### Mistake 2 — `--reload` in production

File watcher overhead, not stable, security risk.

### Mistake 3 — Copying `.env` into image

Secrets in image layers — permanent leak even if deleted later.

### Mistake 4 — Single worker with in-memory cache

Each worker has separate cache; rate limits wrong. Use Redis.

### Mistake 5 — No health check

Dead containers stay in rotation; users get 502s.

### Mistake 6 — Blocking startup on migrations

Run migrations as init job or CI step — not on every container start in parallel.

🌕 You have learned Docker, docker-compose, and production uvicorn. Tomorrow is capstone day — ship a complete feature. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 28

### Exercises: Level 1

1. What problem does Docker solve for deployment?
2. What is the difference between a Docker **image** and a **container**?
3. What does `FROM python:3.12-slim` do?
4. Why use a multi-stage Dockerfile?
5. What does `USER nobody` or `USER appuser` prevent?
6. Why must uvicorn bind to `0.0.0.0` inside a container?
7. Why is `--reload` wrong for production?
8. What flag maps host port 8000 to container port 8000?
9. Name two services you might add to docker-compose besides the API.
10. What endpoint should a Docker HEALTHCHECK call?
11. What is the difference between liveness and readiness probes?
12. Name two cloud platforms that accept Docker images.
13. Why never put `OPENAI_API_KEY` in the Dockerfile?
14. What worker class does Gunicorn use for FastAPI?
15. What should run in CI before `docker push`?

### Exercises: Level 2

1. Write a complete multi-stage `Dockerfile` for this project using uv. Include non-root user and HEALTHCHECK.
2. Build the image and run it locally. Hit `/health` and `/docs` from the host.
3. Create `docker-compose.yml` with API + Postgres. Verify `/ready` returns database OK.
4. Explain why in-memory rate limiting breaks with `--workers 4` and how Redis fixes it.
5. **Stretch:** Add a GitHub Actions workflow that runs pytest, builds the Docker image, and fails if the health check doesn't pass inside the built container.

🎉 CONGRATULATIONS ! 🎉

[<< Day 27](../27_Day_RAG_Vector_Search/27_rag.md) | [Day 29 >>](../29_Day_Capstone/29_capstone.md)
