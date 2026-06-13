<div align="center">
  <h1>30 Days Of FastAPI: Day 17 - Health Checks</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 16](../16_Day_Lifespan_Events/16_lifespan.md) | [Day 18 >>](../18_Day_Streaming_SSE/18_streaming.md)

---

- [📘 Day 17](#-day-17)
  - [Why Health Checks Matter](#why-health-checks-matter)
  - [Liveness vs Readiness](#liveness-vs-readiness)
  - [Our /health Endpoint — Liveness](#our-health-endpoint--liveness)
  - [Reading app/routers/health.py](#reading-approutershealthpy)
  - [Our /ready Endpoint — Readiness](#our-ready-endpoint--readiness)
  - [LLM Mode in Readiness](#llm-mode-in-readiness)
  - [Calling Health Endpoints with curl](#calling-health-endpoints-with-curl)
  - [HTTP Status Codes for Probes](#http-status-codes-for-probes)
  - [Kubernetes Liveness and Readiness Probes](#kubernetes-liveness-and-readiness-probes)
  - [Example Kubernetes Manifest](#example-kubernetes-manifest)
  - [Docker and Load Balancer Health Checks](#docker-and-load-balancer-health-checks)
  - [What to Check in Readiness](#what-to-check-in-readiness)
  - [What NOT to Put in Liveness](#what-not-to-put-in-liveness)
  - [Health Checks and Dependency Injection](#health-checks-and-dependency-injection)
  - [Deep Health Checks](#deep-health-checks)
  - [Monitoring and Alerting](#monitoring-and-alerting)
  - [💻 Exercises: Day 17](#-exercises-day-17)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 17

## Why Health Checks Matter

When you deploy an API to production, orchestrators need to answer two questions:

1. **Is the process alive?** → restart if dead
2. **Can this instance serve traffic?** → route requests only when ready

Without health checks, a load balancer might send users to a crashed pod or a server still starting up.

```text
Load Balancer
    │
    ├── Pod A  /health → 200 OK   ✓ receives traffic
    ├── Pod B  /health → 200 OK   ✓ receives traffic
    └── Pod C  (starting...)      ✗ removed until /ready passes
```

Our AI FastAPI project exposes two endpoints in `app/routers/health.py`:

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Liveness — app process is running |
| `GET /ready` | Readiness — app can handle chat requests |

These are industry-standard paths. Many teams use `/healthz` and `/readyz` — same idea.

## Liveness vs Readiness

| Probe | Question | Fail action | Should be fast? |
|-------|----------|-------------|-----------------|
| **Liveness** | Is the app stuck or dead? | Restart the container | Yes — milliseconds |
| **Readiness** | Can it serve requests now? | Remove from load balancer | Can be slightly slower |

**Analogy:** Liveness = "Is the chef breathing?" Readiness = "Is the kitchen stocked and ready to cook?"

A pod can be **alive but not ready**:

- Still connecting to database on startup
- Waiting for migration to finish
- LLM provider temporarily unreachable (optional — depends on policy)

A pod should **not** fail liveness** because OpenAI is down — otherwise Kubernetes restarts healthy pods in a loop.

## Our /health Endpoint — Liveness

```python
# app/routers/health.py
@router.get("/health")
async def health(settings: Settings = Depends(get_settings)) -> dict:
    return {
        "status": "ok",
        "app": settings.app_name,
        "mock_llm": settings.mock_llm,
    }
```

**Design choices:**

| Field | Purpose |
|-------|---------|
| `status: "ok"` | Simple pass/fail signal for scripts |
| `app` | Confirms which service responded (useful with multiple microservices) |
| `mock_llm` | Operators see config without reading `.env` |

This endpoint does **not** call OpenAI. It only reads cached settings. Perfect for liveness — fast and reliable.

**Example response:**

```bash
curl -s http://127.0.0.1:8000/health
```

```json
{
  "status": "ok",
  "app": "AI FastAPI",
  "mock_llm": true
}
```

Status code: **200 OK** always (when process runs).

## Reading app/routers/health.py

Full file structure:

```python
from fastapi import APIRouter, Depends

from app.config import Settings, get_settings
from app.dependencies import llm_service
from app.services.llm import LLMService

router = APIRouter(tags=["health"])
```

Note: **no prefix** on the router — endpoints are `/health` and `/ready`, not `/health/health`.

Registered in `main.py`:

```python
app.include_router(health.router)
app.include_router(chat.router)
```

Open `/docs` and find the **health** tag — both endpoints appear with try-it-out buttons.

## Our /ready Endpoint — Readiness

```python
@router.get("/ready")
async def ready(service: LLMService = Depends(llm_service)) -> dict:
    return {
        "status": "ready",
        "llm_mode": "mock" if service.is_mock else "live",
    }
```

Readiness checks **deeper state**:

- `LLMService` was constructed successfully
- Dependency injection chain works
- Service reports mock vs live mode

Still no external network call to OpenAI — that would make readiness flaky. Production teams often add optional "deep" checks separately.

**Example response (mock mode):**

```json
{
  "status": "ready",
  "llm_mode": "mock"
}
```

**Example response (live mode, with API key):**

```json
{
  "status": "ready",
  "llm_mode": "live"
}
```

## LLM Mode in Readiness

The `llm_mode` field comes from `LLMService.is_mock`:

```python
# app/services/llm.py
@property
def is_mock(self) -> bool:
    return self._client is None
```

```text
MOCK_LLM=true   →  llm_mode: "mock"
MOCK_LLM=false + OPENAI_API_KEY set  →  llm_mode: "live"
MOCK_LLM=false + no key  →  still mock (_client is None)
```

Operators hitting `/ready` during deploy know whether real LLM calls will happen.

**Example: deploy checklist**

```text
1. curl /health     → status ok
2. curl /ready      → llm_mode matches expectation
3. curl POST /v1/chat/completions  → smoke test
```

## Calling Health Endpoints with curl

**Liveness:**

```bash
curl -i http://127.0.0.1:8000/health
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"status":"ok","app":"AI FastAPI","mock_llm":true}
```

**Readiness:**

```bash
curl -i http://127.0.0.1:8000/ready
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"status":"ready","llm_mode":"mock"}
```

**Pretty print with jq:**

```bash
curl -s http://127.0.0.1:8000/health | jq
```

**Watch health during reload:**

```bash
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/health; sleep 1; done
```

You should see `200` even when `--reload` restarts the worker (brief gaps possible).

## HTTP Status Codes for Probes

| Situation | Status | Probe result |
|-----------|--------|--------------|
| App running, healthy | `200` | Pass |
| App starting, not ready | `503` | Readiness fail (stay out of rotation) |
| App broken beyond recovery | `503` or connection refused | Liveness fail → restart |

Our endpoints always return `200` today. You can evolve readiness:

```python
@router.get("/ready")
async def ready(service: LLMService = Depends(llm_service)) -> dict:
    if some_dependency_down:
        raise HTTPException(status_code=503, detail="Database unavailable")
    return {"status": "ready", "llm_mode": "..."}
```

Kubernetes treats **any 2xx** as success for HTTP probes by default.

## Kubernetes Liveness and Readiness Probes

In a Pod spec:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  initialDelaySeconds: 3
  periodSeconds: 5
  failureThreshold: 2
```

**Timeline for a new pod:**

```text
0s   Container starts, uvicorn booting
3s   readinessProbe first check → maybe fail until startup complete
5s   livenessProbe first check → /health should pass
10s  readinessProbe passes → pod added to Service endpoints
     Traffic flows to POST /v1/chat/completions
```

**initialDelaySeconds:** Wait before first probe — avoids killing slow-starting AI apps.

**periodSeconds:** How often to probe.

**failureThreshold:** Consecutive failures before action (restart or unready).

## Example Kubernetes Manifest

Minimal Deployment snippet for our app:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-fastapi
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ai-fastapi
  template:
    metadata:
      labels:
        app: ai-fastapi
    spec:
      containers:
        - name: api
          image: ai-fastapi:0.1.0
          ports:
            - containerPort: 8000
          env:
            - name: MOCK_LLM
              value: "false"
            - name: OPENAI_API_KEY
              valueFrom:
                secretKeyRef:
                  name: openai-secret
                  key: api-key
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
```

Full Docker + K8s deployment is **Day 28**.

## Docker and Load Balancer Health Checks

**Docker Compose:**

```yaml
services:
  api:
    build: .
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
```

**AWS ALB / GCP Load Balancer:** Point health check path to `/health` or `/ready` depending on whether you want instances removed when dependencies fail.

Rule of thumb:

- ALB target health → often **readiness** (`/ready`)
- Process restart → **liveness** (`/health`)

## What to Check in Readiness

Good readiness checks for AI APIs:

| Check | Include? | Notes |
|-------|----------|-------|
| Settings loaded | ✓ | Already implicit if app started |
| DB connection ping | ✓ (Day 24) | `SELECT 1` |
| Redis ping | ✓ (Day 25) | Optional |
| LLMService constructed | ✓ | Our `llm_mode` field |
| OpenAI API ping | ⚠ Optional | Slow, rate limits, costs |
| Disk space | ✓ | File upload apps (Day 19) |

Our `/ready` is intentionally lightweight — suitable for learning and many production setups.

## What NOT to Put in Liveness

Avoid in `/health`:

| Bad check | Why |
|-----------|-----|
| Call OpenAI on every probe | Rate limits, cost, flaky liveness |
| Heavy database analytics query | Slow probe → false restarts |
| Depends on third-party uptime | Restarts won't fix external outage |
| Returns 503 when LLM down | Wrong probe type — use readiness |

**Example failure loop:**

```text
OpenAI down → /health returns 503 → K8s restarts pod → OpenAI still down → restart loop
```

Keep liveness **dumb and fast**. Keep dependency checks in readiness or a separate `/health/deep` admin endpoint.

## Health Checks and Dependency Injection

Both endpoints use FastAPI dependencies:

```python
# /health
settings: Settings = Depends(get_settings)

# /ready
service: LLMService = Depends(llm_service)
```

This proves the DI container works — if `get_llm_service()` crashes at first request, readiness fails early.

**Dependency chain for /ready:**

```text
ready() → llm_service → get_llm_service → LLMService(get_settings())
```

Same instances as chat routes — consistent behavior.

## Deep Health Checks

Some teams add a third endpoint for operators:

```python
@router.get("/health/deep")
async def deep_health(service: LLMService = Depends(llm_service)) -> dict:
    checks = {"api": "ok", "llm_configured": not service.is_mock}
    # Future: await db.execute("SELECT 1")
    return {"status": "ok", "checks": checks}
```

Protect with auth (**Day 20**) — don't expose internals publicly.

**Example deep response:**

```json
{
  "status": "ok",
  "checks": {
    "api": "ok",
    "llm_configured": false
  }
}
```

## Monitoring and Alerting

Health endpoints integrate with monitoring (**Day 26**):

```text
Prometheus / Datadog / Uptime Robot
    │
    └── Poll GET /health every 60s
            │
            └── Alert if non-200 for 5 minutes
```

Log correlation: startup log from lifespan (**Day 16**) + `/ready` `llm_mode` tells the full story during incidents.

**Example on-call runbook:**

1. Alert: `/health` failing on `ai-fastapi` pods
2. Check pod logs for lifespan startup errors
3. If `/health` OK but errors on chat → check `/ready` and OpenAI status
4. Scale replicas if CPU high — not a health check failure

🌕 You have learned liveness and readiness — /health for "is the process up", /ready for "can we serve chat", and how Kubernetes probes use them. These endpoints are required for every production AI API. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 17

### Exercises: Level 1

1. What is the difference between liveness and readiness in one sentence each?
2. Which endpoint in our app is best for a Kubernetes **liveness** probe?
3. Which endpoint is best for a Kubernetes **readiness** probe?
4. curl `GET /health`. What three keys are in the JSON response?
5. curl `GET /ready`. What is `llm_mode` when `MOCK_LLM=true`?
6. Does `/health` call the OpenAI API? Explain.
7. Where is the health router registered in `app/main.py`?
8. What HTTP status code do our health endpoints return today?
9. Why should liveness checks be fast?
10. What happens if a readiness probe fails repeatedly?
11. What property on `LLMService` determines `llm_mode`?
12. Open `/docs` and run the `/health` endpoint from the browser. Paste the response.
13. What tag groups our health endpoints in OpenAPI?
14. Name one check that belongs in readiness but NOT liveness.
15. What file contains the `/health` and `/ready` route definitions?

### Exercises: Level 2

1. Modify `/ready` to return HTTP `503` with `{"status": "not_ready"}` when a new env flag `FORCE_NOT_READY=true`. Document the behavior.
2. Write a bash one-liner that curls both `/health` and `/ready` and prints PASS/FAIL for each.
3. Draft a complete `livenessProbe` and `readinessProbe` YAML for our app with justified `initialDelaySeconds` values.
4. Add a `version` field to `/health` that reads from FastAPI app metadata. Hint: inject `Request` and use `request.app.version`.
5. Explain the "restart loop" danger when OpenAI is down and `/health` checks OpenAI. Write four sentences with a suggested fix.

🎉 CONGRATULATIONS ! 🎉

[<< Day 16](../16_Day_Lifespan_Events/16_lifespan.md) | [Day 18 >>](../18_Day_Streaming_SSE/18_streaming.md)
