<div align="center">
  <h1>30 Days Of FastAPI: Day 8 - Project Structure & Routers</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 7](../07_Day_OpenAPI_and_Docs/07_openapi.md) | [Day 9 >>](../09_Day_Pydantic_Advanced/09_pydantic_advanced.md)

---

- [📘 Day 8](#-day-8)
  - [Why One File Is Not Enough](#why-one-file-is-not-enough)
  - [Production Project Layout](#production-project-layout)
  - [The App Factory Pattern](#the-app-factory-pattern)
  - [What is APIRouter?](#what-is-apirouter)
  - [Creating a Router Module](#creating-a-router-module)
  - [Registering Routers with include_router](#registering-routers-with-includerouter)
  - [Prefix and Tags](#prefix-and-tags)
  - [Thin Routers, Fat Services](#thin-routers-fat-services)
  - [Python Packages and __init__.py](#python-packages-and-__init__py)
  - [Tracing a Real Request](#tracing-a-real-request)
  - [Adding a New Router (Step by Step)](#adding-a-new-router-step-by-step)
  - [Scaling the Layout](#scaling-the-layout)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 8](#-exercises-day-8)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 8

## Why One File Is Not Enough

On **Day 2** you saw a small FastAPI app. As features grow, putting every route in `main.py` becomes hard to read, hard to test, and hard for teams to work on together.

**Example: the "everything in main.py" anti-pattern**

```python
# BAD — do not grow your app like this
app = FastAPI()

@app.get("/health")
async def health(): ...

@app.get("/ready")
async def ready(): ...

@app.post("/v1/chat/completions")
async def chat(): ...

@app.post("/v1/chat/completions/stream")
async def stream(): ...
# ... 50 more endpoints ...
```

Problems:
- One file with hundreds of lines
- Business logic mixed with HTTP details
- Merge conflicts when multiple developers edit the same file
- Tests cannot import a single feature in isolation

**The fix:** split the app into **layers** — routers, schemas, services, config.

## Production Project Layout

Our learning project mirrors a real AI backend:

```
fastapi learning/
├── app/
│   ├── main.py          # App factory, lifespan, global handlers
│   ├── config.py        # Settings from .env
│   ├── dependencies.py  # Shared dependency injection
│   ├── exceptions.py    # Custom domain errors
│   ├── routers/         # HTTP endpoints only — thin
│   │   ├── __init__.py
│   │   ├── health.py    # /health, /ready
│   │   └── chat.py      # /v1/chat/completions
│   ├── schemas/         # Pydantic request/response models
│   │   ├── __init__.py
│   │   └── chat.py      # ChatRequest, ChatResponse
│   └── services/        # Business logic + external APIs
│       ├── __init__.py
│       └── llm.py       # LLMService (OpenAI calls)
├── pyproject.toml
├── .env.example
└── 30_Days_Of_FastAPI/
```

| Folder / file | Responsibility | Imports FastAPI? |
|---------------|----------------|----------------|
| `main.py` | Create app, register routers, global handlers | Yes |
| `routers/` | Parse HTTP, call services, return responses | Yes (`APIRouter`) |
| `schemas/` | Validate JSON in/out | No |
| `services/` | Business rules, LLM calls, DB logic | No |
| `config.py` | Environment variables | No |
| `dependencies.py` | Wire settings and services into routes | Yes (`Depends`) |

**Golden rule:** Routers talk HTTP. Services talk business. Services never import `APIRouter`.

## The App Factory Pattern

Instead of creating the app at import time with scattered side effects, we use a **factory function**:

```python
# app/main.py

def create_app() -> FastAPI:
    settings = get_settings()

    app = FastAPI(
        title=settings.app_name,
        version="0.1.0",
        lifespan=lifespan,
        docs_url="/docs",
        redoc_url="/redoc",
    )

    app.include_router(health.router)
    app.include_router(chat.router)

    return app


app = create_app()   # uvicorn imports this
```

**Why a factory?**

| Benefit | Example |
|---------|---------|
| Testing | `app = create_app()` with dependency overrides |
| Multiple configs | Test app vs production app |
| Clear setup | All registration happens in one place |

**Example: uvicorn still uses the same command**

```bash
uv run uvicorn app.main:app --reload
```

## What is APIRouter?

`APIRouter` is a mini FastAPI app. You define routes on a router, then **mount** it on the main app.

Think of it like organizing Python functions into modules — same idea, but for HTTP endpoints.

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/items")
async def list_items():
    return [{"id": 1, "name": "book"}]
```

The router alone does not listen on a port. It must be included in `main.py`.

## Creating a Router Module

### Health router (no prefix)

```python
# app/routers/health.py

from fastapi import APIRouter, Depends

from app.config import Settings, get_settings
from app.dependencies import llm_service
from app.services.llm import LLMService

router = APIRouter(tags=["health"])


@router.get("/health")
async def health(settings: Settings = Depends(get_settings)) -> dict:
    return {
        "status": "ok",
        "app": settings.app_name,
        "mock_llm": settings.mock_llm,
    }


@router.get("/ready")
async def ready(service: LLMService = Depends(llm_service)) -> dict:
    return {
        "status": "ready",
        "llm_mode": "mock" if service.is_mock else "live",
    }
```

**Example: curl output for GET /health**

```bash
curl http://127.0.0.1:8000/health
```

```json
{
  "status": "ok",
  "app": "AI FastAPI",
  "mock_llm": true
}
```

### Chat router (with prefix)

```python
# app/routers/chat.py

from fastapi import APIRouter, Depends

from app.dependencies import llm_service
from app.schemas.chat import ChatRequest, ChatResponse
from app.services.llm import LLMService

router = APIRouter(prefix="/v1/chat", tags=["chat"])


@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    return await service.chat(
        body.messages,
        model=body.model,
        temperature=body.temperature,
    )
```

Notice: the route path is `/completions`, but the **full URL** is `/v1/chat/completions` because of the prefix.

## Registering Routers with include_router

In `create_app()`:

```python
from app.routers import chat, health

app.include_router(health.router)
app.include_router(chat.router)
```

`include_router` accepts extra options:

```python
# Optional: add a global prefix to ALL routes in this router
app.include_router(health.router, prefix="/api")

# Now /health becomes /api/health
```

**Example: router registration diagram**

```text
FastAPI app (main.py)
├── health.router  →  GET /health, GET /ready
└── chat.router    →  POST /v1/chat/completions
                      POST /v1/chat/completions/stream
```

## Prefix and Tags

### Prefix

A **prefix** is prepended to every route in that router.

```python
router = APIRouter(prefix="/v1/chat")

@router.post("/completions")   # full path: /v1/chat/completions
@router.post("/completions/stream")  # full path: /v1/chat/completions/stream
```

| Router | Prefix | Route decorator | Final URL |
|--------|--------|-----------------|-----------|
| `health` | none | `@router.get("/health")` | `/health` |
| `chat` | `/v1/chat` | `@router.post("/completions")` | `/v1/chat/completions` |

Prefixes help you version APIs (`/v1/`, `/v2/`) without repeating the version in every decorator.

### Tags

**Tags** group endpoints in Swagger UI and ReDoc:

```python
router = APIRouter(prefix="/v1/chat", tags=["chat"])
router = APIRouter(tags=["health"])
```

Open http://127.0.0.1:8000/docs — you will see collapsible sections **chat** and **health**.

Tags do not affect URLs. They are documentation and organization only.

## Thin Routers, Fat Services

A **thin router** does three things:
1. Receive validated input (Pydantic + FastAPI)
2. Call a service
3. Return the result

```python
# app/routers/chat.py — THIN (good)

@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    return await service.chat(body.messages, model=body.model, temperature=body.temperature)
```

A **fat router** puts business logic inside the route — avoid this:

```python
# FAT (bad) — logic belongs in services/llm.py

@router.post("/completions")
async def create_chat_completion(body: ChatRequest):
    if settings.mock_llm:
        await asyncio.sleep(0.3)
        return {"content": f"[mock] You said: {body.messages[-1].content}"}
    client = AsyncOpenAI(api_key=settings.openai_api_key)
    response = await client.chat.completions.create(...)
    # ... 40 more lines ...
```

**Example: where logic lives in our project**

```python
# app/services/llm.py — business logic

class LLMService:
    async def chat(self, messages, *, model=None, temperature=0.7) -> ChatResponse:
        if self.is_mock:
            await asyncio.sleep(0.3)
            return ChatResponse(model=resolved_model, content=f"[mock] You said: {last_user}", ...)
        response = await self._client.chat.completions.create(...)
        return ChatResponse(...)
```

The router never imports `AsyncOpenAI`. The service never imports `APIRouter`.

## Python Packages and __init__.py

Folders like `routers/`, `schemas/`, and `services/` are **Python packages** because they contain `__init__.py`.

```python
# app/routers/__init__.py
# (can be empty — it marks the folder as a package)
```

This enables clean imports:

```python
from app.routers import chat, health   # imports chat.py and health.py modules
```

Without `__init__.py` (in older Python) or proper package structure, `from app.routers import chat` would fail.

## Tracing a Real Request

Follow `POST /v1/chat/completions` through the codebase:

```text
1. Client sends JSON body
      ↓
2. uvicorn receives HTTP request
      ↓
3. FastAPI matches chat.router → create_chat_completion
      ↓
4. Pydantic validates body → ChatRequest (app/schemas/chat.py)
      ↓
5. Depends(llm_service) → get_llm_service() → LLMService (app/dependencies.py)
      ↓
6. await service.chat(...) (app/services/llm.py)
      ↓
7. ChatResponse serialized to JSON
      ↓
8. Client receives 200 OK
```

**Example: request body**

```json
{
  "messages": [{"role": "user", "content": "Hello"}],
  "temperature": 0.7
}
```

**Example: response**

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello",
  "usage_tokens": 42
}
```

Files touched: `routers/chat.py` → `schemas/chat.py` → `dependencies.py` → `services/llm.py` → `config.py` (inside LLMService).

## Adding a New Router (Step by Step)

Suppose you want `GET /info` returning the app name.

**Step 1 — Create the router file**

```python
# app/routers/info.py

from fastapi import APIRouter, Depends

from app.config import Settings, get_settings

router = APIRouter(tags=["info"])


@router.get("/info")
async def app_info(settings: Settings = Depends(get_settings)) -> dict:
    return {"app_name": settings.app_name, "version": "0.1.0"}
```

**Step 2 — Register in main.py**

```python
from app.routers import chat, health, info

def create_app() -> FastAPI:
    ...
    app.include_router(health.router)
    app.include_router(chat.router)
    app.include_router(info.router)
    return app
```

**Step 3 — Test in /docs**

Open Swagger → **info** tag → `GET /info` → Execute.

## Scaling the Layout

As the app grows, add files — not lines to existing files:

```
app/
├── routers/
│   ├── chat.py
│   ├── health.py
│   ├── users.py       # future
│   └── admin.py       # future
├── services/
│   ├── llm.py
│   └── users.py       # future
├── schemas/
│   ├── chat.py
│   └── users.py       # future
└── models/            # Day 24 — SQLAlchemy DB models
    └── user.py
```

Each feature gets a **vertical slice**: router + schema + service. Teams can own a slice without stepping on each other.

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Business logic in routers | Hard to test, duplicate code | Move to `services/` |
| Forgetting `include_router` | 404 Not Found | Register in `create_app()` |
| Wrong prefix | Route at unexpected URL | Check prefix + path |
| Circular imports | Import errors at startup | Services must not import routers |
| Giant `main.py` | Unmaintainable | One router file per feature area |

🌕 You have learned how real FastAPI projects are organized. Routers stay thin, services hold logic, and `include_router` wires everything together. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 8

### Exercises: Level 1

1. List the six main folders/files under `app/` and one sentence describing each role.
2. Open `app/main.py`. Which two routers are registered with `include_router`?
3. What is the full URL path for the chat completion endpoint? (prefix + route path)
4. Open `app/routers/chat.py`. What `tags` value is set on the router?
5. Open `app/routers/health.py`. Does it use a `prefix`? What URLs does it expose?
6. Why should `app/services/llm.py` never import `APIRouter`?
7. What does `create_app()` return, and why is it better than `app = FastAPI()` at module level only?
8. Trace the import chain: how does `main.py` import the chat router?
9. In Swagger UI (`/docs`), how many tag groups do you see? Name them.
10. What is the difference between a route **prefix** and a **tag**?
11. Copy this table from memory: which layer validates JSON — router, schema, or service?
12. Read `create_chat_completion` in `chat.py`. How many lines of business logic are in that function?
13. What file defines `ChatRequest` and `ChatResponse`?
14. Run `curl http://127.0.0.1:8000/ready`. What is the value of `llm_mode` with default settings?
15. What command starts the server, and which module:variable does uvicorn import?

### Exercises: Level 2

1. Create `app/routers/info.py` with `GET /info` returning `app_name` and `mock_llm` from settings. Register it in `main.py` and test in `/docs`.
2. Add `prefix="/api"` when including the health router only. Confirm `/health` returns 404 and `/api/health` works.
3. Draw a diagram (on paper or with ASCII) showing the request flow for `POST /v1/chat/completions` through all layers.
4. Refactor mentally: if you added user registration, which three new files would you create and why?
5. Compare our layout to a single-file tutorial app. List three advantages of the multi-file structure for a team of five developers.

🎉 CONGRATULATIONS ! 🎉

[<< Day 7](../07_Day_OpenAPI_and_Docs/07_openapi.md) | [Day 9 >>](../09_Day_Pydantic_Advanced/09_pydantic_advanced.md)
