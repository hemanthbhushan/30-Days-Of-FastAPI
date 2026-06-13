<div align="center">
  <h1>30 Days Of FastAPI: Day 12 - Error Handling</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 11](../11_Day_Settings_and_Environment/11_settings.md) | [Day 13 >>](../13_Day_Middleware_and_CORS/13_middleware.md)

---

- [📘 Day 12](#-day-12)
  - [Why Error Handling Matters](#why-error-handling-matters)
  - [HTTPException — Quick Route Errors](#httpexception--quick-route-errors)
  - [422 vs 400 vs 502 — When to Use Which](#422-vs-400-vs-502--when-to-use-which)
  - [Automatic Validation Errors (422)](#automatic-validation-errors-422)
  - [Custom Domain Exceptions](#custom-domain-exceptions)
  - [LLMServiceError in Our Project](#llmserviceerror-in-our-project)
  - [Global exception_handler](#global-exception_handler)
  - [Layered Error Strategy](#layered-error-strategy)
  - [Consistent Error Response Shape](#consistent-error-response-shape)
  - [Raising Errors in Services vs Routers](#raising-errors-in-services-vs-routers)
  - [Handling Multiple Exception Types](#handling-multiple-exception-types)
  - [What Not to Expose to Clients](#what-not-to-expose-to-clients)
  - [💻 Exercises: Day 12](#-exercises-day-12)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 12

## Why Error Handling Matters

Clients — mobile apps, frontends, other APIs — need **predictable** error responses. Random stack traces, inconsistent JSON shapes, and wrong status codes break integrations.

A well-designed API:
- Returns the correct **HTTP status code**
- Returns a consistent **JSON body** (`{"detail": "..."}`)
- Logs full details **server-side** without leaking secrets to clients
- Separates **validation errors** from **business errors** from **upstream failures**

Our project implements all three layers by **Day 12**.

## HTTPException — Quick Route Errors

For errors that are directly tied to HTTP semantics, use **`HTTPException`**:

```python
from fastapi import HTTPException

@router.get("/users/{user_id}")
async def get_user(user_id: int):
    user = database.get(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

**Example: response**

```json
HTTP/1.1 404 Not Found

{"detail": "User not found"}
```

Common uses in routers:

| Situation | Status | Code |
|-----------|--------|------|
| Resource not found | 404 | `HTTPException(404, "Not found")` |
| Bad client input (business rule) | 400 | `HTTPException(400, "Missing user message")` |
| Not authenticated | 401 | `HTTPException(401, "Invalid token")` |
| Forbidden action | 403 | `HTTPException(403, "Admin only")` |

**Example: business rule in router**

```python
@router.post("/completions")
async def create_chat_completion(body: ChatRequest, ...):
    if not any(m.role == "user" for m in body.messages):
        raise HTTPException(
            status_code=400,
            detail="At least one message must have role 'user'",
        )
    return await service.chat(body.messages, ...)
```

Use `HTTPException` when the error is simple and HTTP-specific. Use custom exceptions when logic lives in services.

## 422 vs 400 vs 502 — When to Use Which

This is one of the most common interview questions for API developers.

| Code | Name | Who raises it | When |
|------|------|---------------|------|
| **422** | Unprocessable Entity | FastAPI + Pydantic (automatic) | JSON shape/types fail validation |
| **400** | Bad Request | Your route/service code | Valid JSON but business rule violated |
| **502** | Bad Gateway | Your exception handler | Upstream service failed (OpenAI, DB) |

### 422 — Pydantic validation (automatic)

You do **not** write this handler. FastAPI returns 422 when the body fails schema validation.

**Example: temperature out of range**

```json
POST /v1/chat/completions
{"messages": [{"role": "user", "content": "Hi"}], "temperature": 99}
```

```json
HTTP/1.1 422 Unprocessable Entity

{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "temperature"],
      "msg": "Input should be less than or equal to 2",
      "input": 99
    }
  ]
}
```

422 means: "I understood your JSON, but the **values** are invalid according to the schema."

### 400 — Business logic rejection

The request is **syntactically valid** but **semantically wrong** for your app.

**Example: no user message in conversation**

```json
{"messages": [{"role": "assistant", "content": "Hello!"}]}
```

Your code rejects this:

```python
raise HTTPException(status_code=400, detail="At least one user message required")
```

```json
HTTP/1.1 400 Bad Request

{"detail": "At least one user message required"}
```

400 means: "Valid JSON, valid types, but **your app rules** say no."

### 502 — Upstream / gateway failure

The client request was fine. **Your server** failed calling an external service.

**Example: OpenAI returns an error or times out**

Our service raises `LLMServiceError` → handler returns 502:

```json
HTTP/1.1 502 Bad Gateway

{"detail": "Incorrect API key provided"}
```

502 means: "We tried to fulfill your request but a **dependency** (LLM provider) failed."

**Decision flowchart:**

```text
Is the JSON/schema invalid?
  YES → 422 (automatic)
  NO → Is it a business rule violation in your app?
    YES → 400 (HTTPException in router/service)
    NO → Did an external service fail?
      YES → 502 (LLMServiceError handler)
      NO → 404/401/403/etc. as appropriate
```

## Automatic Validation Errors (422)

FastAPI registers Pydantic validation handlers automatically. You get:
- Field-level error locations (`loc`)
- Error types (`type`)
- Human-readable messages (`msg`)

**Example: missing required field**

```json
{"temperature": 0.7}
```

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "messages"],
      "msg": "Field required"
    }
  ]
}
```

**Example: wrong type**

```json
{"messages": "not a list", "temperature": 0.7}
```

422 with `type: "list_type"` at `loc: ["body", "messages"]`.

You never need:

```python
# UNNECESSARY — FastAPI already does this
@app.exception_handler(ValidationError)
async def validation_handler(...):
    ...
```

## Custom Domain Exceptions

**Domain exceptions** represent errors in your business logic — independent of HTTP.

```python
# app/exceptions.py

class LLMServiceError(Exception):
    """Raised when the LLM provider fails."""

    def __init__(self, message: str, status_code: int = 502) -> None:
        self.message = message
        self.status_code = status_code
        super().__init__(message)
```

Why not raise `HTTPException` in the service?

| Approach | Problem |
|----------|---------|
| `HTTPException` in service | Service layer knows about HTTP — bad separation |
| Domain exception in service | Service stays pure; main.py maps to HTTP |

Services raise **`LLMServiceError`**. The app factory maps it to JSON + status code.

You can add more domain exceptions:

```python
class RateLimitError(Exception):
    def __init__(self, message: str = "Rate limit exceeded") -> None:
        self.message = message
        self.status_code = 429
        super().__init__(message)
```

## LLMServiceError in Our Project

Raised in `app/services/llm.py` when OpenAI fails:

```python
try:
    response = await self._client.chat.completions.create(
        model=resolved_model,
        messages=[m.model_dump() for m in messages],
        temperature=temperature,
    )
except Exception as exc:
    raise LLMServiceError(str(exc)) from exc
```

**Example: trigger with bad API key**

`.env`:

```env
MOCK_LLM=false
OPENAI_API_KEY=sk-invalid-key-for-testing
```

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

```json
HTTP/1.1 502 Bad Gateway

{"detail": "Incorrect API key provided: sk-invalid..."}
```

The service catches the OpenAI SDK exception and wraps it in our domain error. The route does not need a try/except block.

## Global exception_handler

Register handlers in `create_app()`:

```python
# app/main.py

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

from app.exceptions import LLMServiceError


def create_app() -> FastAPI:
    app = FastAPI(...)

    @app.exception_handler(LLMServiceError)
    async def llm_error_handler(
        _request: Request,
        exc: LLMServiceError,
    ) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"detail": exc.message},
        )

    app.include_router(health.router)
    app.include_router(chat.router)
    return app
```

**Flow:**

```text
service.chat() → OpenAI fails
      ↓
raise LLMServiceError("...")
      ↓
llm_error_handler catches it
      ↓
JSONResponse(status_code=502, content={"detail": "..."})
      ↓
Client receives consistent JSON error
```

**Example: handler for RateLimitError**

```python
@app.exception_handler(RateLimitError)
async def rate_limit_handler(_request: Request, exc: RateLimitError) -> JSONResponse:
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.message},
    )
```

## Layered Error Strategy

| Layer | File | Responsibility |
|-------|------|----------------|
| **Schema** | `schemas/` | Type/shape validation → 422 (automatic) |
| **Router** | `routers/` | HTTP-specific errors → `HTTPException` (400, 404) |
| **Service** | `services/` | Domain failures → `LLMServiceError`, etc. |
| **Main** | `main.py` | Map domain exceptions → HTTP responses |

```text
Request
  ↓
Pydantic (422 if invalid)
  ↓
Router (400/404 via HTTPException)
  ↓
Service (LLMServiceError on upstream fail)
  ↓
exception_handler in main.py (502)
  ↓
Response
```

Each layer handles what it knows best. Routers stay thin. Services stay HTTP-agnostic.

## Consistent Error Response Shape

Stick to one format across your API:

**Simple errors:**

```json
{"detail": "Human-readable message"}
```

**Validation errors (422):**

```json
{
  "detail": [
    {
      "loc": ["body", "field_name"],
      "msg": "Error message",
      "type": "error_type"
    }
  ]
}
```

Clients can always check `response.json()["detail"]`.

**Example: frontend handling**

```javascript
const res = await fetch("/v1/chat/completions", { method: "POST", body: ... });
if (!res.ok) {
  const err = await res.json();
  const message = typeof err.detail === "string"
    ? err.detail
    : err.detail[0]?.msg;
  showError(message);
}
```

## Raising Errors in Services vs Routers

**In services** — upstream failures, domain rules:

```python
# services/llm.py
raise LLMServiceError("Provider timeout")

# services/users.py (future)
raise UserNotFoundError(user_id)  # mapped to 404 in main.py
```

**In routers** — HTTP context the service does not know:

```python
# routers/chat.py
if not authorized:
    raise HTTPException(status_code=403, detail="Forbidden")
```

**Never in services:**

```python
# BAD
from fastapi import HTTPException
raise HTTPException(status_code=502, detail="...")  # in llm.py
```

## Handling Multiple Exception Types

Register one handler per exception type:

```python
@app.exception_handler(LLMServiceError)
async def llm_error_handler(...) -> JSONResponse: ...

@app.exception_handler(RateLimitError)
async def rate_limit_handler(...) -> JSONResponse: ...

@app.exception_handler(Exception)
async def unhandled_handler(_request: Request, exc: Exception) -> JSONResponse:
    logger.exception("Unhandled error")
    return JSONResponse(
        status_code=500,
        content={"detail": "Internal server error"},
    )
```

The catch-all `Exception` handler prevents stack traces leaking to clients. Log the full exception server-side with `logger.exception()`.

**Order matters:** specific handlers first. The generic `Exception` handler is the safety net.

## What Not to Expose to Clients

| Do | Don't |
|----|-------|
| Return `"Internal server error"` for 500 | Return Python traceback |
| Log full exception server-side | Log API keys in error messages |
| Return OpenAI's safe error message | Return raw SDK exception objects |
| Use consistent `{"detail": ...}` | Return HTML error pages from API routes |

**Example: sanitized 500**

```python
@app.exception_handler(Exception)
async def unhandled_handler(_request: Request, exc: Exception) -> JSONResponse:
    logger.exception("Unhandled: %s", exc)
    return JSONResponse(status_code=500, content={"detail": "Internal server error"})
```

🌕 You have learned professional error handling — HTTPException, domain exceptions, global handlers, and when to use 422 vs 400 vs 502. Your API clients will thank you. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 12

### Exercises: Level 1

1. What status code does FastAPI return when Pydantic validation fails?
2. What is the difference between 422 and 400? Give one example of each for our chat API.
3. When should you use 502? What in our project triggers it?
4. Open `app/exceptions.py`. What attributes does `LLMServiceError` store?
5. Open `app/main.py`. Which exception type has a registered handler?
6. Raise `HTTPException(404, "Not found")` in a test route. What JSON shape returns?
7. Set `MOCK_LLM=false` and an invalid `OPENAI_API_KEY`. Call chat. What status code do you get?
8. Why should `app/services/llm.py` raise `LLMServiceError` instead of `HTTPException`?
9. What is the standard key for error messages in FastAPI's default responses?
10. Send invalid JSON body (wrong types) to chat. Is the response `detail` a string or a list?
11. What does `from exc` do in `raise LLMServiceError(str(exc)) from exc`?
12. Which layer should return 404 for "conversation not found" — router or service?
13. Copy the 422 response for `temperature: 99`. What is in the `loc` array?
14. What HTTP status would you use for "too many requests"? (Hint: 429)
15. Where is the OpenAI call wrapped in try/except in our codebase?

### Exercises: Level 2

1. Add `RateLimitError` to `exceptions.py` with status 429. Register a handler in `main.py`. Raise it from a test route.
2. Add a check in the chat router: if no message has `role == "user"`, return 400 with a clear `detail`.
3. Add a catch-all `@app.exception_handler(Exception)` that returns 500 without stack traces. Test by raising `RuntimeError` in a route.
4. Create a table with five error scenarios for our API: invalid temperature, empty messages, bad API key, missing auth (future), unknown route. Assign the correct status code and source (auto vs your code).
5. Compare error handling in a single-file app vs our layered approach. List three maintainability benefits.

🎉 CONGRATULATIONS ! 🎉

[<< Day 11](../11_Day_Settings_and_Environment/11_settings.md) | [Day 13 >>](../13_Day_Middleware_and_CORS/13_middleware.md)
