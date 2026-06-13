<div align="center">
  <h1>30 Days Of FastAPI: Day 10 - Dependency Injection</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 9](../09_Day_Pydantic_Advanced/09_pydantic_advanced.md) | [Day 11 >>](../11_Day_Settings_and_Environment/11_settings.md)

---

- [📘 Day 10](#-day-10)
  - [The Problem Depends Solves](#the-problem-depends-solves)
  - [What is Dependency Injection?](#what-is-dependency-injection)
  - [Depends in Route Signatures](#depends-in-route-signatures)
  - [get_settings as a Dependency](#get_settings-as-a-dependency)
  - [get_llm_service and LLMService](#get_llm_service-and-llmservice)
  - [lru_cache — One Instance Per Process](#lru_cache--one-instance-per-process)
  - [Sub-Dependencies and Dependency Graphs](#sub-dependencies-and-dependency-graphs)
  - [The llm_service Wrapper Pattern](#the-llm_service-wrapper-pattern)
  - [dependency_overrides for Testing](#dependency_overrides-for-testing)
  - [Yield Dependencies Preview](#yield-dependencies-preview)
  - [Annotated Style (Modern Python)](#annotated-style-modern-python)
  - [DI in Our Project — Full Trace](#di-in-our-project--full-trace)
  - [💻 Exercises: Day 10](#-exercises-day-10)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 10

## The Problem Depends Solves

Without dependency injection, routes create their own dependencies:

```python
# BAD — hard to test, duplicates setup everywhere

@router.post("/completions")
async def create_chat_completion(body: ChatRequest):
    settings = Settings()
    service = LLMService(settings)
    return await service.chat(body.messages)
```

Every route repeats `Settings()` and `LLMService(...)`. Tests cannot swap in a fake LLM. Changing constructor arguments means editing every route.

**FastAPI's answer:** declare what you need in the function signature. FastAPI **injects** it.

## What is Dependency Injection?

**Dependency Injection (DI)** means: the framework provides objects your function needs instead of your function creating them.

```python
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    return await service.chat(body.messages, ...)
```

| Concept | Meaning |
|---------|---------|
| **Dependency** | Something the route needs (settings, DB, service) |
| **Provider** | Callable that creates/returns the dependency |
| **Depends()** | Tells FastAPI to call the provider before the route |

FastAPI resolves dependencies **before** your route runs, caches them per request when needed, and supports nested dependencies automatically.

## Depends in Route Signatures

`Depends` comes from FastAPI:

```python
from fastapi import Depends

@router.get("/health")
async def health(settings: Settings = Depends(get_settings)) -> dict:
    return {"app": settings.app_name}
```

**Syntax breakdown:**

```python
settings: Settings = Depends(get_settings)
#   ↑ type hint    ↑ default = injection rule
```

- `get_settings` is a plain Python function (no need to inherit from a base class)
- FastAPI calls `get_settings()` and passes the result as `settings`
- The type hint `Settings` is for editors and docs — FastAPI does not enforce it at runtime

**Example: multiple dependencies**

```python
async def ready(
    settings: Settings = Depends(get_settings),
    service: LLMService = Depends(llm_service),
) -> dict:
    return {
        "app": settings.app_name,
        "llm_mode": "mock" if service.is_mock else "live",
    }
```

FastAPI resolves both before the route body executes.

## get_settings as a Dependency

Our settings live in `app/config.py`:

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    app_name: str = "AI FastAPI"
    debug: bool = False
    openai_api_key: str | None = None
    openai_base_url: str = "https://api.openai.com/v1"
    default_model: str = "gpt-4o-mini"
    mock_llm: bool = True


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Used in the health router:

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

**Example: curl**

```bash
curl http://127.0.0.1:8000/health
```

```json
{"status": "ok", "app": "AI FastAPI", "mock_llm": true}
```

The route never calls `Settings()` directly — it receives settings via DI.

## get_llm_service and LLMService

The LLM service wraps OpenAI and mock logic (`app/services/llm.py`). Routes should not construct it manually.

Our dependency module wires it up:

```python
# app/dependencies.py

from functools import lru_cache

from fastapi import Depends

from app.config import Settings, get_settings
from app.services.llm import LLMService


@lru_cache
def get_llm_service() -> LLMService:
    return LLMService(get_settings())


def llm_service(
    service: LLMService = Depends(get_llm_service),
) -> LLMService:
    return service
```

**Why two functions?**

| Function | Role |
|----------|------|
| `get_llm_service` | Factory — creates `LLMService` (cached) |
| `llm_service` | Injectable alias — what routes use in `Depends()` |

Routes import `llm_service`:

```python
# app/routers/chat.py

from app.dependencies import llm_service

@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    return await service.chat(body.messages, model=body.model, temperature=body.temperature)
```

## lru_cache — One Instance Per Process

Both `get_settings` and `get_llm_service` use **`@lru_cache`** from `functools`:

```python
@lru_cache
def get_settings() -> Settings:
    return Settings()

@lru_cache
def get_llm_service() -> LLMService:
    return LLMService(get_settings())
```

**What `@lru_cache` does:**
- First call → runs the function, stores the result
- Later calls → returns the same object (no re-read of `.env`, no new HTTP client)

**Example: identity check**

```python
assert get_settings() is get_settings()       # True — same object
assert get_llm_service() is get_llm_service() # True — same object
```

**When NOT to use `@lru_cache`:**
- Per-request data (current user, DB session, request ID)
- Objects that must be fresh every request

You will use **yield dependencies** for per-request resources on **Day 24** (database sessions).

## Sub-Dependencies and Dependency Graphs

Dependencies can depend on other dependencies. FastAPI builds a **graph** and resolves it in the correct order.

```text
create_chat_completion
    └── Depends(llm_service)
            └── Depends(get_llm_service)
                    └── get_settings()  (called inside get_llm_service)
                            └── Settings()  (first time only, then cached)
```

**Example: resolution order**

```text
1. FastAPI sees Depends(llm_service)
2. llm_service needs Depends(get_llm_service)
3. get_llm_service() calls get_settings() internally
4. All values ready → route runs
```

Draw this graph on paper — it appears in interviews and debugging.

## The llm_service Wrapper Pattern

Why not use `Depends(get_llm_service)` directly in routes?

```python
# Works fine:
service: LLMService = Depends(get_llm_service)

# Our pattern:
service: LLMService = Depends(llm_service)
```

The wrapper `llm_service` allows:
- Adding middleware-style logic later (logging, metrics)
- Swapping the provider in tests via `dependency_overrides[llm_service]`
- Consistent import name across the codebase

If you add request-scoped behavior later, you change `llm_service` — not every route.

## dependency_overrides for Testing

FastAPI lets you **replace** any dependency for tests:

```python
# tests/test_chat.py (preview — full testing on Day 21)

from fastapi.testclient import TestClient

from app.main import create_app
from app.dependencies import get_llm_service
from app.schemas.chat import ChatResponse


class FakeLLMService:
    is_mock = True

    async def chat(self, messages, *, model=None, temperature=0.7) -> ChatResponse:
        return ChatResponse(model="fake", content="test response", usage_tokens=1)


app = create_app()
app.dependency_overrides[get_llm_service] = lambda: FakeLLMService()

client = TestClient(app)
response = client.post("/v1/chat/completions", json={
    "messages": [{"role": "user", "content": "Hi"}]
})
assert response.json()["content"] == "test response"
```

| Piece | Purpose |
|-------|---------|
| `dependency_overrides` | Dict mapping provider → replacement |
| `lambda: FakeLLMService()` | Returns fake instead of real service |
| No API key needed | Tests run offline and fast |

Always call `app.dependency_overrides.clear()` after tests to avoid leaking overrides.

## Yield Dependencies Preview

Some dependencies need **setup** before the route and **cleanup** after. Use **`yield`**:

```python
def get_db():
    db = SessionLocal()
    try:
        yield db          # route runs here
    finally:
        db.close()        # cleanup always runs


@router.get("/users")
async def list_users(db=Depends(get_db)):
    return db.query(User).all()
```

**Lifecycle:**

```text
1. get_db() runs until yield → db session opened
2. Route handler runs
3. Code after yield runs → db.close()
```

Even if the route raises an exception, `finally` still closes the DB.

**Other yield use cases:**
- Acquire/release locks
- Transaction commit/rollback
- Temporary file cleanup

Full database integration comes on **Day 24**.

## Annotated Style (Modern Python)

Python 3.9+ `Annotated` keeps route signatures clean:

```python
from typing import Annotated

from fastapi import Depends

LLMServiceDep = Annotated[LLMService, Depends(llm_service)]
SettingsDep = Annotated[Settings, Depends(get_settings)]


@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMServiceDep,
) -> ChatResponse:
    return await service.chat(body.messages, ...)
```

Benefits:
- Shorter route signatures
- Reuse `LLMServiceDep` across dozens of routes
- Change dependency wiring in one place

Our project uses the classic `= Depends(...)` style for clarity while learning — both are valid.

## DI in Our Project — Full Trace

Request: `POST /v1/chat/completions`

```text
┌─────────────────────────────────────────────────────────────┐
│ 1. FastAPI parses body → ChatRequest (Pydantic)             │
├─────────────────────────────────────────────────────────────┤
│ 2. Resolve Depends(llm_service)                             │
│    → Depends(get_llm_service)                               │
│    → get_llm_service() [@lru_cache]                         │
│       → LLMService(get_settings())                          │
│          → get_settings() [@lru_cache] → Settings from .env │
├─────────────────────────────────────────────────────────────┤
│ 3. Route calls await service.chat(...)                      │
├─────────────────────────────────────────────────────────────┤
│ 4. Return ChatResponse → JSON                               │
└─────────────────────────────────────────────────────────────┘
```

Files involved:
- `routers/chat.py` — declares `Depends(llm_service)`
- `dependencies.py` — wires providers
- `config.py` — `get_settings`
- `services/llm.py` — actual chat logic

**Production benefits summary:**

| Benefit | How DI helps |
|---------|--------------|
| Testing | Override `get_llm_service` with fake |
| Reuse | Same auth/db/service on many routes |
| Clarity | Signature documents requirements |
| Performance | `@lru_cache` for expensive singletons |

🌕 You understand dependency injection — the pattern that makes FastAPI apps testable and scalable. Depends, lru_cache, overrides, and yield deps are tools you will use every day. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 10

### Exercises: Level 1

1. What does `Depends` do in a route function signature?
2. Open `app/dependencies.py`. Name the two cached provider functions.
3. Why is `@lru_cache` appropriate for `get_settings` but not for a per-request user object?
4. Trace the path from `create_chat_completion` to `LLMService` — list every function called.
5. Open `app/routers/health.py`. Which dependencies does `/ready` use?
6. What is the difference between `get_llm_service` and `llm_service` in our codebase?
7. Where is `get_settings` defined? What type does it return?
8. Explain why routes should not call `Settings()` directly inside the function body.
9. What FastAPI feature lets tests replace `get_llm_service` with a fake?
10. Does FastAPI call dependency providers before or after the route body runs?
11. Draw the dependency graph: route → llm_service → get_llm_service → get_settings.
12. Open `app/services/llm.py`. How does `LLMService` receive settings in its constructor?
13. Can a route have zero dependencies besides the request body? Give an example.
14. What module do routes import when they need `llm_service`?
15. What problem does dependency injection solve compared to creating `LLMService()` inside every route?

### Exercises: Level 2

1. Add a dependency `get_request_id()` that returns a new UUID string each call (no cache). Inject it into a test route and return it in JSON.
2. Write a `FakeLLMService` class and use `dependency_overrides` in a small script with `TestClient`. Assert the fake response content.
3. Refactor one route to use `Annotated[LLMService, Depends(llm_service)]`. Confirm `/docs` still works.
4. Explain when you would use a yield dependency instead of `@lru_cache`. Give a database session example.
5. Add logging inside `llm_service` wrapper that prints `"Providing LLMService"` — hit `/v1/chat/completions` twice. How many times does it print? Why?

🎉 CONGRATULATIONS ! 🎉

[<< Day 9](../09_Day_Pydantic_Advanced/09_pydantic_advanced.md) | [Day 11 >>](../11_Day_Settings_and_Environment/11_settings.md)
