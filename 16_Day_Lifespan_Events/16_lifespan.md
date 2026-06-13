<div align="center">
  <h1>30 Days Of FastAPI: Day 16 - Lifespan Events</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 15](../15_Day_Service_Layer/15_services.md) | [Day 17 >>](../17_Day_Health_Checks/17_health.md)

---

- [📘 Day 16](#-day-16)
  - [Startup and Shutdown in Production](#startup-and-shutdown-in-production)
  - [The Old Way: on_event (Deprecated)](#the-old-way-on_event-deprecated)
  - [The Modern Way: lifespan](#the-modern-way-lifespan)
  - [asynccontextmanager Explained](#asynccontextmanager-explained)
  - [Our lifespan in app/main.py](#our-lifespan-in-appmainpy)
  - [Code Before yield — Startup](#code-before-yield--startup)
  - [Code After yield — Shutdown](#code-after-yield--shutdown)
  - [Connecting lifespan to FastAPI](#connecting-lifespan-to-fastapi)
  - [Logging on Startup and Shutdown](#logging-on-startup-and-shutdown)
  - [What to Initialize at Startup](#what-to-initialize-at-startup)
  - [Graceful Shutdown](#graceful-shutdown)
  - [Lifespan vs Middleware vs Dependencies](#lifespan-vs-middleware-vs-dependencies)
  - [Testing with Lifespan](#testing-with-lifespan)
  - [Common Lifespan Patterns](#common-lifespan-patterns)
  - [Lifespan Pitfalls](#lifespan-pitfalls)
  - [💻 Exercises: Day 16](#-exercises-day-16)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 16

## Startup and Shutdown in Production

When uvicorn starts your app, some things must happen **once before** any request is served:

- Load and validate settings
- Open database connection pools
- Warm up ML models or caches
- Log which mode the app runs in (mock vs live LLM)

When the server stops, you need **cleanup**:

- Close database connections
- Flush logs and metrics
- Release file handles

These are **lifespan events** — not tied to a single HTTP request.

```text
Process start
    │
    ▼
 STARTUP  ──►  app accepts requests  ──►  SHUTDOWN
    │                    │                    │
    │                    │                    └── close pools, log goodbye
    │                    └── GET /health, POST /v1/chat/completions, ...
    └── log app name, connect DB, load models
```

Our project uses lifespan in `app/main.py` to log startup and shutdown messages.

## The Old Way: on_event (Deprecated)

FastAPI previously supported:

```python
# OLD — do not use in new code
@app.on_event("startup")
async def startup():
    print("Starting...")

@app.on_event("shutdown")
async def shutdown():
    print("Shutting down...")
```

Problems:

| Issue | Detail |
|-------|--------|
| Deprecated | Removed in favor of ASGI lifespan |
| No shared state | Hard to pass resources from startup to shutdown |
| Multiple decorators | Order and dependencies unclear |
| Not ASGI-native | Middleware and other ASGI apps use lifespan |

Starlette and FastAPI now recommend the **`lifespan` parameter** on `FastAPI()`.

## The Modern Way: lifespan

The lifespan is an **async context manager** passed to the app factory:

```python
app = FastAPI(lifespan=lifespan)
```

Everything **before** `yield` runs at startup. Everything **after** `yield` runs at shutdown. Code between startup and shutdown is the running application.

```text
async with lifespan(app):
    # ← startup
    yield
    # ← shutdown (when server stops)
```

This matches Python's `@asynccontextmanager` pattern — same idea as `async with` for files or database sessions.

## asynccontextmanager Explained

From Python's `contextlib`:

```python
from contextlib import asynccontextmanager
from collections.abc import AsyncIterator

@asynccontextmanager
async def my_resource() -> AsyncIterator[None]:
    print("Acquire resource")
    yield
    print("Release resource")
```

Usage:

```python
async with my_resource():
    print("Using resource")
```

Output:

```text
Acquire resource
Using resource
Release resource
```

**Rules:**

1. Function must be `async def`
2. Must `yield` exactly once
3. Code before `yield` = enter / startup
4. Code after `yield` = exit / shutdown (even if an error occurred)

Our `lifespan` follows this pattern exactly.

## Our lifespan in app/main.py

Open `app/main.py`. The full lifespan function:

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    logger.info("Starting %s (mock_llm=%s)", settings.app_name, settings.mock_llm)
    yield
    logger.info("Shutting down %s", settings.app_name)
```

Simple but production-ready: log app name and LLM mode on start, log shutdown on stop.

The `app: FastAPI` parameter lets you attach state later:

```python
app.state.db = await connect_db()  # example for Day 24
```

## Code Before yield — Startup

Startup runs **once per worker process**:

```python
settings = get_settings()
logger.info("Starting %s (mock_llm=%s)", settings.app_name, settings.mock_llm)
```

**What happens here:**

| Step | Effect |
|------|--------|
| `get_settings()` | Loads `.env`, caches `Settings` |
| `logger.info(...)` | Writes to console / log aggregator |
| `mock_llm=%s` | Operators see mode without calling `/ready` |

**Example console output when you run:**

```bash
uv run uvicorn app.main:app --reload
```

```text
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:app.main:Starting AI FastAPI (mock_llm=True)
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000
```

If you change `.env` to `MOCK_LLM=false`, startup log reflects it immediately.

## Code After yield — Shutdown

When you press `Ctrl+C` or Kubernetes sends SIGTERM:

```python
logger.info("Shutting down %s", settings.app_name)
```

**Example console output:**

```text
INFO:     Shutting down
INFO:app.main:Shutting down AI FastAPI
INFO:     Application shutdown complete.
INFO:     Finished server process [12345]
```

Shutdown code should:

- Be **idempotent** — safe if called twice
- **Not block long** — K8s gives ~30 seconds then kills the pod
- **Close resources** in reverse order of opening

Our current shutdown only logs. You will add pool cleanup on **Day 24** (databases).

## Connecting lifespan to FastAPI

The `create_app()` factory wires everything:

```python
def create_app() -> FastAPI:
    settings = get_settings()

    app = FastAPI(
        title=settings.app_name,
        version="0.1.0",
        lifespan=lifespan,
        docs_url="/docs",
        redoc_url="/redoc",
    )

    @app.exception_handler(LLMServiceError)
    async def llm_error_handler(...) -> JSONResponse:
        ...

    app.include_router(health.router)
    app.include_router(chat.router)

    return app


app = create_app()
```

**Order of execution when a request arrives:**

```text
1. Lifespan already completed startup (before first request)
2. Middleware (if any — Day 13)
3. Route handler
4. Response
```

Lifespan does **not** run per request — only once per process lifetime.

## Logging on Startup and Shutdown

We use Python's standard logging:

```python
import logging
logger = logging.getLogger(__name__)
```

Why log at lifespan instead of module import time?

| Import time | Lifespan startup |
|-------------|------------------|
| Runs when Python loads module | Runs when ASGI server is ready |
| May run twice with `--reload` | Clear "application started" signal |
| No access to fully configured app | Can read settings, connect DB |

**Example: structured log line for operators**

```text
Starting AI FastAPI (mock_llm=True)
```

In production you might add version, environment, worker id:

```python
logger.info(
    "Starting %s v%s env=%s mock_llm=%s",
    settings.app_name,
    "0.1.0",
    os.getenv("ENV", "dev"),
    settings.mock_llm,
)
```

Full observability comes on **Day 26**.

## What to Initialize at Startup

Common startup tasks in AI backends:

| Resource | Startup action | Shutdown action |
|----------|----------------|-----------------|
| Database pool | `create_pool()` | `await pool.close()` |
| Redis client | `Redis.from_url()` | `await redis.close()` |
| HTTP client | Shared `httpx.AsyncClient()` | `await client.aclose()` |
| ML model | Load weights to GPU/CPU | Free memory |
| Feature flags | Fetch remote config | None |

**Example pattern with app.state:**

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    app.state.http = httpx.AsyncClient()
    yield
    await app.state.http.aclose()
```

Routes access `request.app.state.http`. Our project uses `@lru_cache` on dependencies instead — both patterns are valid.

## Graceful Shutdown

Production servers receive **SIGTERM** when:

- Kubernetes rolls out a new deployment
- Docker Compose restarts a container
- Platform scales down

Graceful shutdown flow:

```text
SIGTERM received
    │
    ▼
Stop accepting new connections
    │
    ▼
Wait for in-flight requests to finish (up to timeout)
    │
    ▼
Run lifespan shutdown (after yield)
    │
    ▼
Process exits
```

**Why it matters for LLM APIs:** A chat request may take 30 seconds. Killing mid-stream returns a broken response to the user.

Uvicorn handles most of this. Your job is to **release resources** in shutdown code.

## Lifespan vs Middleware vs Dependencies

| Mechanism | When it runs | Use for |
|-----------|--------------|---------|
| **Lifespan** | Once at start/stop | DB pools, shared clients, startup logs |
| **Middleware** | Every request/response | CORS, timing, request IDs (Day 13) |
| **Dependencies** | Per route (cached optional) | `LLMService`, `Settings`, auth (Day 10) |

Do not open a new database connection in a dependency on every request — use lifespan + pool.

Do not put CORS in lifespan — use middleware.

## Testing with Lifespan

`TestClient` runs lifespan automatically:

```python
from fastapi.testclient import TestClient
from app.main import app

with TestClient(app) as client:
    response = client.get("/health")
    assert response.status_code == 200
```

The `with` block triggers startup before tests and shutdown after.

For **httpx AsyncClient** (**Day 21**):

```python
from httpx import ASGITransport, AsyncClient

async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as ac:
    response = await ac.get("/health")
```

Lifespan runs inside ASGI transport — same as production.

## Common Lifespan Patterns

**Pattern 1: Yield a resource dict**

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[dict]:
    db = await connect()
    yield {"db": db}
    await db.disconnect()
```

**Pattern 2: Multiple cleanup steps**

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    pool = await create_pool()
    cache = await connect_redis()
    try:
        app.state.pool = pool
        app.state.cache = cache
        yield
    finally:
        await pool.close()
        await cache.close()
```

**Pattern 3: Fail fast on bad config**

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    if not settings.mock_llm and not settings.openai_api_key:
        raise RuntimeError("OPENAI_API_KEY required when MOCK_LLM=false")
    yield
```

Our app allows missing keys in mock mode — good for learning.

## Lifespan Pitfalls

| Pitfall | Consequence | Fix |
|---------|-------------|-----|
| Heavy work before `yield` | Slow cold start | Lazy init or background warm-up |
| Forgetting shutdown cleanup | Connection leaks | Always close in code after `yield` |
| Storing request data in lifespan | Wrong scope | Use dependencies per request |
| Sync blocking in startup | Worker hangs | Use `await` for I/O |
| Assuming one global process | Multiple workers = multiple startups | Design idempotent startup |

**Example: `--reload` double startup**

In development, uvicorn reload spawns a child process. You may see startup logs twice — normal behavior.

**Example: multiple workers**

```bash
uv run uvicorn app.main:app --workers 4
```

Each worker runs lifespan independently — four pools, four log lines. Plan connection limits accordingly.

🌕 You have learned lifespan events — asynccontextmanager, startup before yield, shutdown after yield, and how our app logs mock_llm mode at boot. Production apps depend on this hook for pools, clients, and graceful teardown. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 16

### Exercises: Level 1

1. What runs first in a lifespan function — code before or after `yield`?
2. What decorator marks our `lifespan` function in `app/main.py`?
3. Start the server with uvicorn. What log line mentions `mock_llm`?
4. Stop the server with `Ctrl+C`. What shutdown log line appears?
5. Why is `@app.on_event("startup")` deprecated?
6. Where is `lifespan=` passed in our project?
7. What module provides `asynccontextmanager`?
8. Does lifespan run on every HTTP request? Yes or no?
9. Name one thing you should initialize at startup and clean up at shutdown.
10. What is the difference between lifespan and middleware?
11. What function loads settings inside our lifespan?
12. What ASGI server command starts our app?
13. Can you access the `FastAPI` app instance inside lifespan? How?
14. What happens if startup code before `yield` raises an exception?
15. Open `app/main.py` and count how many routers are included after the exception handler.

### Exercises: Level 2

1. Add a startup log line that prints `default_model` from settings. Restart the server and verify output.
2. Add shutdown code that logs `"Cleanup complete"` after the existing shutdown message.
3. Write a failing-fast check: if `MOCK_LLM=false` and `OPENAI_API_KEY` is empty, raise `RuntimeError` before `yield`. Test both `.env` configurations.
4. Store `settings.app_name` on `app.state.app_name` at startup. Add a temporary route `GET /debug/name` that returns it via `request.app.state`.
5. Research Kubernetes **terminationGracePeriodSeconds**. Write three sentences explaining how it relates to lifespan shutdown code.

🎉 CONGRATULATIONS ! 🎉

[<< Day 15](../15_Day_Service_Layer/15_services.md) | [Day 17 >>](../17_Day_Health_Checks/17_health.md)
