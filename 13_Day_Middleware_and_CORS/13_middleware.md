<div align="center">
  <h1>30 Days Of FastAPI: Day 13 - Middleware & CORS</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 12](../12_Day_Error_Handling/12_errors.md) | [Day 14 >>](../14_Day_Async_Python/14_async.md)

---

- [📘 Day 13](#-day-13)
  - [What is Middleware?](#what-is-middleware)
  - [The Request-Response Pipeline](#the-request-response-pipeline)
  - [CORSMiddleware — Cross-Origin Requests](#corsmiddleware--cross-origin-requests)
  - [Adding CORS to Our App](#adding-cors-to-our-app)
  - [BaseHTTPMiddleware — Custom Logic](#basehttpmiddleware--custom-logic)
  - [Timing Middleware Example](#timing-middleware-example)
  - [Request ID Middleware](#request-id-middleware)
  - [Logging Middleware](#logging-middleware)
  - [Middleware Order — First In, Last Out](#middleware-order--first-in-last-out)
  - [CORS vs curl vs Postman](#cors-vs-curl-vs-postman)
  - [Production CORS Checklist](#production-cors-checklist)
  - [Middleware vs Dependencies](#middleware-vs-dependencies)
  - [💻 Exercises: Day 13](#-exercises-day-13)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 13

## What is Middleware?

**Middleware** is code that runs on **every request** — before and after your route handler. It wraps the entire application like layers of an onion.

Use middleware when you need cross-cutting behavior:
- CORS headers for browser frontends
- Request timing and performance headers
- Request ID for log tracing
- Security headers
- Rate limiting (preview **Day 25**)

Middleware does **not** replace routes. It observes and modifies requests/responses globally.

## The Request-Response Pipeline

```text
Client
  │
  ▼
┌─────────────────────────────────────┐
│  Middleware layer 1 (outermost)     │
│  ┌───────────────────────────────┐  │
│  │  Middleware layer 2           │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │  Route handler          │  │  │
│  │  │  (your endpoint)        │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
  │
  ▼
Client receives response
```

**On the way in:** outer middleware → inner middleware → route

**On the way out:** route → inner middleware → outer middleware → client

If middleware raises an exception, the route may never run. If the route raises, middleware can still catch or log on the way out.

## CORSMiddleware — Cross-Origin Requests

**CORS** (Cross-Origin Resource Sharing) is a **browser security rule**.

A React app at `http://localhost:3000` calling an API at `http://localhost:8000` is a **cross-origin** request (different port = different origin).

Browsers block the response unless the API sends permissive CORS headers.

```text
Frontend (localhost:3000)  ──fetch──►  API (localhost:8000)
                                              │
Browser checks: "Does response include        │
  Access-Control-Allow-Origin?"               │
  NO → blocked (CORS error in DevTools)         │
  YES → JavaScript can read response ◄──────────┘
```

**Example: browser console error without CORS**

```text
Access to fetch at 'http://127.0.0.1:8000/v1/chat/completions'
from origin 'http://localhost:3000' has been blocked by CORS policy
```

**curl is NOT affected** — CORS is enforced by browsers only, not by HTTP clients.

## Adding CORS to Our App

FastAPI includes Starlette's CORS middleware:

```python
# app/main.py — add inside create_app()

from fastapi.middleware.cors import CORSMiddleware


def create_app() -> FastAPI:
    settings = get_settings()

    app = FastAPI(
        title=settings.app_name,
        version="0.1.0",
        lifespan=lifespan,
        docs_url="/docs",
        redoc_url="/redoc",
    )

    app.add_middleware(
        CORSMiddleware,
        allow_origins=[
            "http://localhost:3000",   # Create React App
            "http://localhost:5173",   # Vite default
        ],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    # ... exception handlers and routers ...
    return app
```

| Parameter | Meaning |
|-----------|---------|
| `allow_origins` | List of frontend URLs allowed to call the API |
| `allow_credentials` | Allow cookies / auth headers |
| `allow_methods` | HTTP methods allowed (`["*"]` = all) |
| `allow_headers` | Request headers allowed (`["*"]` = all) |

**Example: successful preflight response headers**

```text
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: DELETE, GET, HEAD, OPTIONS, PATCH, POST, PUT
Access-Control-Allow-Credentials: true
```

Browsers send an **OPTIONS** preflight request before POST with custom headers. CORSMiddleware handles it automatically.

## BaseHTTPMiddleware — Custom Logic

For custom behavior, subclass **`BaseHTTPMiddleware`** from Starlette:

```python
import time
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class TimingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        start = time.perf_counter()
        response = await call_next(request)
        duration = time.perf_counter() - start
        response.headers["X-Process-Time"] = f"{duration:.4f}"
        return response
```

Register it:

```python
app.add_middleware(TimingMiddleware)
```

**Pattern:**
1. Code **before** `call_next(request)` — runs on the way in
2. `response = await call_next(request)` — runs the route (and inner middleware)
3. Code **after** `call_next` — runs on the way out, can modify response headers

## Timing Middleware Example

**Full integration in create_app():**

```python
app.add_middleware(TimingMiddleware)
app.add_middleware(CORSMiddleware, ...)
```

**Example: curl with timing header**

```bash
curl -i http://127.0.0.1:8000/health
```

```text
HTTP/1.1 200 OK
content-type: application/json
x-process-time: 0.0023
...

{"status": "ok", "app": "AI FastAPI", "mock_llm": true}
```

Mock LLM chat will show higher `X-Process-Time` (~0.3s) due to simulated latency.

Useful for debugging slow endpoints before proper observability (**Day 26**).

## Request ID Middleware

Every request gets a unique ID for **log correlation** — essential in production.

```python
import uuid

from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

**Behavior:**
- Client sends `X-Request-ID: abc-123` → echo it back
- Client sends nothing → generate UUID

**Example: request with custom ID**

```bash
curl -i -H "X-Request-ID: my-trace-42" http://127.0.0.1:8000/health
```

```text
X-Request-ID: my-trace-42
```

Later on **Day 26**, you will include `request_id` in every log line:

```python
logger.info("Chat completion", extra={"request_id": request_id})
```

## Logging Middleware

Log every request method and path:

```python
import logging

logger = logging.getLogger(__name__)


class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        logger.info("%s %s", request.method, request.url.path)
        response = await call_next(request)
        logger.info(
            "%s %s → %s",
            request.method,
            request.url.path,
            response.status_code,
        )
        return response
```

**Example: terminal output**

```text
INFO: GET /health
INFO: GET /health → 200
INFO: POST /v1/chat/completions
INFO: POST /v1/chat/completions → 200
```

Skip logging for noisy paths in production:

```python
if request.url.path not in ("/health", "/ready"):
    logger.info(...)
```

## Middleware Order — First In, Last Out

Middleware is a **stack**. The **first** `add_middleware` call is the **outermost** layer.

```python
app.add_middleware(RequestIDMiddleware)      # outer — runs first on way in
app.add_middleware(TimingMiddleware)         # middle
app.add_middleware(CORSMiddleware, ...)    # inner — closest to routes
```

**Request flow:**

```text
RequestID → Timing → CORS → Route → CORS → Timing → RequestID → Response
```

**Recommended order (outer → inner):**

| Order | Middleware | Why |
|-------|------------|-----|
| 1 (outer) | Request ID | ID available for all inner logs |
| 2 | Logging / Timing | Measure full request including CORS |
| 3 (inner) | CORS | Close to routes; handles OPTIONS |
| — | Auth (Day 20) | After CORS, before routes |

**Rule of thumb:** Add CORS **before** auth middleware so preflight OPTIONS requests are not blocked by auth.

## CORS vs curl vs Postman

| Client | CORS enforced? |
|--------|----------------|
| Browser JavaScript (fetch, axios) | **Yes** |
| curl | No |
| Postman | No |
| Python httpx / requests | No |
| Mobile native apps | No |

If curl works but the browser fails → CORS issue, not an API bug.

**Example: curl always works without CORS middleware**

```bash
curl http://127.0.0.1:8000/health
# Works fine — no Origin header check
```

## Production CORS Checklist

| Dev | Production |
|-----|------------|
| `allow_origins=["http://localhost:5173"]` | Explicit list of real domains |
| `allow_methods=["*"]` | Only methods you actually use |
| `allow_headers=["*"]` | Only required headers |

**Never in production with credentials:**

```python
# DANGEROUS with allow_credentials=True
allow_origins=["*"]
```

Browsers reject `*` origin when credentials are enabled. List exact domains:

```python
allow_origins=[
    "https://app.mycompany.com",
    "https://staging.mycompany.com",
]
```

Load origins from settings:

```python
class Settings(BaseSettings):
    cors_origins: list[str] = ["http://localhost:5173"]

# In create_app:
app.add_middleware(CORSMiddleware, allow_origins=settings.cors_origins, ...)
```

## Middleware vs Dependencies

Both run "before" your route, but they serve different purposes:

| Feature | Middleware | Depends() |
|---------|------------|-----------|
| Scope | Every request (or path patterns) | Per-route opt-in |
| Access to route | No — generic | Yes — typed injection |
| Modify response headers | Easy | Harder |
| Testing | App-level setup | `dependency_overrides` |
| Use for | CORS, logging, timing | DB, auth, services |

**Use middleware for:** cross-cutting HTTP concerns (CORS, request ID, security headers)

**Use Depends for:** business dependencies (LLMService, Settings, current user)

They complement each other — our project uses both patterns.

🌕 You have learned middleware and CORS — how requests flow through layers, how browsers differ from curl, and how to add timing and request IDs. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 13

### Exercises: Level 1

1. What is middleware in one sentence?
2. Does middleware run before or after the route handler (on the way in)?
3. Why does a React app on port 5173 need CORS to call an API on port 8000?
4. Why does curl work even without CORSMiddleware?
5. What HTTP method do browsers use for CORS preflight checks?
6. Add CORSMiddleware with `allow_origins=["http://localhost:5173"]`. Confirm headers with `curl -i -H "Origin: http://localhost:5173"`.
7. What class do you subclass to write custom middleware in Starlette/FastAPI?
8. What does `await call_next(request)` do inside middleware?
9. Create TimingMiddleware. What value appears in `X-Process-Time` for `/health`?
10. What header name is commonly used for distributed tracing request IDs?
11. If you call `add_middleware(A)` then `add_middleware(B)`, which runs first on incoming requests?
12. Why should CORS middleware be added before auth middleware?
13. Is it safe to use `allow_origins=["*"]` with `allow_credentials=True`? Why?
14. What is the difference between middleware and `Depends(get_settings)`?
15. Name two headers TimingMiddleware and RequestIDMiddleware add to responses.

### Exercises: Level 2

1. Add CORSMiddleware, TimingMiddleware, and RequestIDMiddleware to `create_app()` in the recommended order. Test all three headers with one curl command.
2. Add LoggingMiddleware that logs method, path, and status code. Hit `/health` and `/v1/chat/completions`. Paste log output.
3. Load `cors_origins` from a new Settings field `cors_origins: list[str]`. Parse comma-separated env var or use a default list.
4. Write middleware that rejects requests without a `User-Agent` header with 400. Test with curl with and without the header.
5. Explain to a frontend developer why their fetch fails with a CORS error but Postman works. Include what the backend must send.

🎉 CONGRATULATIONS ! 🎉

[<< Day 12](../12_Day_Error_Handling/12_errors.md) | [Day 14 >>](../14_Day_Async_Python/14_async.md)
