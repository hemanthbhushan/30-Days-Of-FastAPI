<div align="center">
  <h1>30 Days Of FastAPI: Day 15 - Service Layer</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 14](../14_Day_Async_Python/14_async.md) | [Day 16 >>](../16_Day_Lifespan_Events/16_lifespan.md)

---

- [📘 Day 15](#-day-15)
  - [Why a Service Layer?](#why-a-service-layer)
  - [The Request Flow in Our Project](#the-request-flow-in-our-project)
  - [Thin Routers, Fat Services](#thin-routers-fat-services)
  - [What Belongs in Routers vs Services](#what-belongs-in-routers-vs-services)
  - [Our Folder Structure](#our-folder-structure)
  - [Introducing LLMService](#introducing-llmservice)
  - [Constructor: Settings and AsyncOpenAI](#constructor-settings-and-asyncopenai)
  - [The is_mock Property](#the-is_mock-property)
  - [The chat() Method — Non-Streaming](#the-chat-method--non-streaming)
  - [Mock Mode in chat()](#mock-mode-in-chat)
  - [Live Mode in chat()](#live-mode-in-chat)
  - [The stream_chat() Method](#the-stream_chat-method)
  - [Error Translation with LLMServiceError](#error-translation-with-llmserviceerror)
  - [Wiring Services with Dependency Injection](#wiring-services-with-dependency-injection)
  - [Why Services Have No FastAPI Imports](#why-services-have-no-fastapi-imports)
  - [Testing Services Without HTTP](#testing-services-without-http)
  - [Service Layer Anti-Patterns](#service-layer-anti-patterns)
  - [Scaling the Pattern](#scaling-the-pattern)
  - [💻 Exercises: Day 15](#-exercises-day-15)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 15

## Why a Service Layer?

On **Day 8** you split routes into routers. On **Day 10** you learned dependency injection. Today you add one more layer: the **service layer** — where **business logic** lives.

Without a service layer, route handlers grow into monsters:

```python
# BAD — everything in the router
@router.post("/completions")
async def create_chat_completion(body: ChatRequest):
    client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY"))
    try:
        response = await client.chat.completions.create(...)
    except Exception as exc:
        raise HTTPException(status_code=502, detail=str(exc))
    return ChatResponse(...)
```

Problems with this approach:

| Problem | Why it hurts |
|---------|--------------|
| Hard to test | You need HTTP to test OpenAI logic |
| Duplicated code | Streaming and non-streaming repeat setup |
| Mixed concerns | HTTP + OpenAI + error mapping in one function |
| Tight coupling | Changing provider means editing every route |

The **service layer** fixes this by moving logic into plain Python classes.

## The Request Flow in Our Project

Every chat request follows the same path:

```text
HTTP Client
    │
    ▼
app/routers/chat.py        ← parse JSON, call service, return response
    │
    ▼
app/dependencies.py        ← inject LLMService instance
    │
    ▼
app/services/llm.py        ← mock or live OpenAI, map errors
    │
    ▼
OpenAI API (or mock delay)
```

The router never imports `AsyncOpenAI`. The service never imports `APIRouter`. Each layer has one job.

**Example: POST /v1/chat/completions**

```text
Request:
  POST /v1/chat/completions
  Content-Type: application/json
  {"messages": [{"role": "user", "content": "Hello"}], "temperature": 0.7}

Response:
  HTTP/1.1 200 OK
  {"model": "gpt-4o-mini", "content": "[mock] You said: Hello", "usage_tokens": 42}
```

## Thin Routers, Fat Services

**Thin router** — only HTTP concerns:

```python
# app/routers/chat.py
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

Count the responsibilities: parse body, get service, call one method, return result. **Four lines of logic.**

**Fat service** — everything about LLM behavior:

```python
# app/services/llm.py (simplified)
class LLMService:
    async def chat(self, messages, *, model=None, temperature=0.7) -> ChatResponse:
        resolved_model = model or self._settings.default_model
        if self.is_mock:
            await asyncio.sleep(0.3)
            return ChatResponse(model=resolved_model, content="[mock] ...", ...)
        response = await self._client.chat.completions.create(...)
        return ChatResponse(...)
```

The service knows about models, mock mode, latency simulation, token usage, and provider errors.

## What Belongs in Routers vs Services

| Layer | Responsibility | Examples in our project |
|-------|----------------|-------------------------|
| **Router** | HTTP in/out | `ChatRequest` body, `StreamingResponse`, status codes |
| **Service** | Business rules | Default model, mock vs live, retry logic |
| **Schema** | Data shape | `ChatMessage`, `ChatResponse` |
| **Config** | Environment | `Settings`, `.env` values |
| **Dependencies** | Wiring | `get_llm_service()`, `llm_service()` |

**Router should NOT:**

- Import `AsyncOpenAI`
- Read environment variables directly
- Contain prompt engineering logic
- Catch provider exceptions (service raises domain errors)

**Service should NOT:**

- Know about URL paths or HTTP methods
- Return `StreamingResponse` (router wraps stream)
- Use `Depends()` or `APIRouter`

## Our Folder Structure

```text
app/
├── main.py              # App factory, lifespan, exception handlers
├── config.py            # Settings from .env
├── dependencies.py      # get_llm_service(), llm_service()
├── exceptions.py        # LLMServiceError
├── routers/
│   ├── chat.py          # Thin HTTP handlers
│   └── health.py
├── schemas/
│   └── chat.py          # Pydantic models
└── services/
    └── llm.py           # LLMService — today's focus
```

Services are **plain Python modules**. You could import `LLMService` in a CLI script, a Celery worker, or a Jupyter notebook without starting FastAPI.

## Introducing LLMService

Open `app/services/llm.py`. The class docstring states the design goal:

```python
class LLMService:
    """Wraps OpenAI-compatible APIs. Business logic lives here, not in routes."""
```

This single class handles:

1. Non-streaming chat (`chat`)
2. Streaming chat (`stream_chat`)
3. Mock mode for learning without API keys
4. Live mode with `AsyncOpenAI`
5. Mapping provider failures to `LLMServiceError`

One service, two router endpoints — no duplicated OpenAI setup.

## Constructor: Settings and AsyncOpenAI

The service receives **settings**, not raw environment variables:

```python
def __init__(self, settings: Settings) -> None:
    self._settings = settings
    self._client: AsyncOpenAI | None = None

    if settings.openai_api_key and not settings.mock_llm:
        self._client = AsyncOpenAI(
            api_key=settings.openai_api_key,
            base_url=settings.openai_base_url,
        )
```

**Decision tree at startup:**

```text
mock_llm=True  ──────────────────►  _client = None  (mock mode)
mock_llm=False, no API key  ─────►  _client = None  (still mock)
mock_llm=False, API key set  ────►  _client = AsyncOpenAI(...)
```

This keeps credential logic in one place. Routers never check `if settings.mock_llm`.

**Example: dependency creates one cached instance**

```python
# app/dependencies.py
@lru_cache
def get_llm_service() -> LLMService:
    return LLMService(get_settings())
```

`@lru_cache` means one `LLMService` per process — efficient for connection reuse.

## The is_mock Property

```python
@property
def is_mock(self) -> bool:
    return self._client is None
```

Simple and reliable: no client means mock mode. The readiness endpoint uses this:

```python
# app/routers/health.py
@router.get("/ready")
async def ready(service: LLMService = Depends(llm_service)) -> dict:
    return {
        "status": "ready",
        "llm_mode": "mock" if service.is_mock else "live",
    }
```

**Example output:**

```json
{"status": "ready", "llm_mode": "mock"}
```

When you set `MOCK_LLM=false` and add `OPENAI_API_KEY`, the same endpoint returns `"llm_mode": "live"`.

## The chat() Method — Non-Streaming

Signature:

```python
async def chat(
    self,
    messages: list[ChatMessage],
    *,
    model: str | None = None,
    temperature: float = 0.7,
) -> ChatResponse:
```

Note the `*` — `model` and `temperature` are **keyword-only**. Callers must write:

```python
await service.chat(messages, model="gpt-4o-mini", temperature=0.5)
```

This prevents accidental argument order bugs.

The method resolves the model:

```python
resolved_model = model or self._settings.default_model
```

Request body can omit `model`; settings default (`gpt-4o-mini`) applies.

## Mock Mode in chat()

When `is_mock` is True:

```python
if self.is_mock:
    await asyncio.sleep(0.3)  # simulate network latency
    last_user = next(
        (m.content for m in reversed(messages) if m.role == "user"),
        "",
    )
    return ChatResponse(
        model=resolved_model,
        content=f"[mock] You said: {last_user}",
        usage_tokens=42,
    )
```

**Why `asyncio.sleep(0.3)`?** Mock mode still behaves like a real API — you wait for a response. This helps you test loading states and concurrent requests realistically.

**Example:**

```python
messages = [ChatMessage(role="user", content="What is FastAPI?")]
response = await service.chat(messages)
print(response.content)
# [mock] You said: What is FastAPI?
```

Run the server and try it:

```bash
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

```json
{"model":"gpt-4o-mini","content":"[mock] You said: Hello","usage_tokens":42}
```

## Live Mode in chat()

When a real client exists:

```python
assert self._client is not None
try:
    response = await self._client.chat.completions.create(
        model=resolved_model,
        messages=[m.model_dump() for m in messages],
        temperature=temperature,
    )
except Exception as exc:
    raise LLMServiceError(str(exc)) from exc

choice = response.choices[0].message
usage = response.usage.total_tokens if response.usage else None
return ChatResponse(
    model=resolved_model,
    content=choice.content or "",
    usage_tokens=usage,
)
```

Key details:

| Line | Purpose |
|------|---------|
| `m.model_dump()` | Convert Pydantic models to dicts OpenAI expects |
| `try/except` | Catch all provider errors in one place |
| `LLMServiceError` | Domain error — mapped to HTTP 502 in `main.py` |
| `choice.content or ""` | Handle empty model output safely |

**Example live response** (shape varies by provider):

```json
{
  "model": "gpt-4o-mini",
  "content": "FastAPI is a modern Python web framework for building APIs.",
  "usage_tokens": 87
}
```

## The stream_chat() Method

Streaming logic also lives in the service:

```python
async def stream_chat(
    self,
    messages: list[ChatMessage],
    *,
    model: str | None = None,
    temperature: float = 0.7,
) -> AsyncIterator[str]:
```

Mock streaming yields word by word:

```python
if self.is_mock:
    text = f"[mock stream] Echo: {messages[-1].content}"
    for word in text.split():
        await asyncio.sleep(0.05)
        yield word + " "
    return
```

Live streaming uses OpenAI's async iterator:

```python
stream = await self._client.chat.completions.create(..., stream=True)
async for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        yield delta
```

The **router** wraps tokens in SSE format (**Day 18**). The service yields **raw text tokens** only — clean separation.

## Error Translation with LLMServiceError

Services raise **domain exceptions**, not HTTP exceptions:

```python
# app/exceptions.py
class LLMServiceError(Exception):
    def __init__(self, message: str, status_code: int = 502) -> None:
        self.message = message
        self.status_code = status_code
        super().__init__(message)
```

`main.py` converts them to JSON responses:

```python
@app.exception_handler(LLMServiceError)
async def llm_error_handler(_request: Request, exc: LLMServiceError) -> JSONResponse:
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.message},
    )
```

**Example error response:**

```text
HTTP/1.1 502 Bad Gateway
Content-Type: application/json

{"detail": "Connection error."}
```

Why not `HTTPException` in the service? Because services should work outside HTTP — tests, scripts, background jobs.

## Wiring Services with Dependency Injection

Full chain from HTTP to service:

```python
# 1. Settings (Day 11)
@lru_cache
def get_settings() -> Settings:
    return Settings()

# 2. Service factory
@lru_cache
def get_llm_service() -> LLMService:
    return LLMService(get_settings())

# 3. Route dependency
def llm_service(service: LLMService = Depends(get_llm_service)) -> LLMService:
    return service
```

FastAPI resolves: `create_chat_completion` → `llm_service` → `get_llm_service` → `get_settings`.

You can **override** `get_llm_service` in tests (**Day 21**) without touching router code.

## Why Services Have No FastAPI Imports

Look at the imports in `app/services/llm.py`:

```python
import asyncio
from collections.abc import AsyncIterator
from openai import AsyncOpenAI
from app.config import Settings
from app.exceptions import LLMServiceError
from app.schemas.chat import ChatMessage, ChatResponse
```

No `fastapi`, no `APIRouter`, no `Depends`. Benefits:

1. **Unit tests** — `pytest` + `LLMService` directly
2. **Reusability** — same service in FastAPI, CLI, workers
3. **Clear boundaries** — business logic is framework-agnostic
4. **Easier refactors** — swap FastAPI for another ASGI app later

This is the same principle Asabeneh teaches in Python: **separate concerns**, keep functions focused.

## Testing Services Without HTTP

Example unit test (you will write full tests on **Day 21**):

```python
import pytest
from app.config import Settings
from app.schemas.chat import ChatMessage
from app.services.llm import LLMService


@pytest.mark.asyncio
async def test_mock_chat_echoes_user_message():
    settings = Settings(mock_llm=True, openai_api_key=None)
    service = LLMService(settings)
    messages = [ChatMessage(role="user", content="Hi")]
    response = await service.chat(messages)
    assert "[mock] You said: Hi" in response.content
    assert response.usage_tokens == 42
```

No `TestClient`, no server, no port 8000. Fast and isolated.

Compare to testing through HTTP:

```python
# Slower, tests router + service + serialization together
response = client.post("/v1/chat/completions", json={...})
```

Both styles matter — unit test the service, integration test the router.

## Service Layer Anti-Patterns

| Anti-pattern | Better approach |
|--------------|-----------------|
| OpenAI calls in router | Move to `LLMService` |
| `HTTPException` in service | Raise `LLMServiceError` |
| God service with 50 methods | Split into `LLMService`, `UserService`, etc. |
| Service reading `Request` object | Pass only the data it needs |
| Duplicate mock logic in two routes | One `is_mock` branch in service |
| Global `client = AsyncOpenAI()` | Inject via constructor + settings |

**Example: fat router smell**

If your router function is longer than 15 lines and imports third-party SDKs, extract a service.

## Scaling the Pattern

As the AI FastAPI project grows, add more services:

```text
app/services/
├── llm.py           # Chat completions (today)
├── embeddings.py    # Vector embeddings (Day 27)
├── rag.py           # Retrieval logic (Day 27)
└── cache.py         # Redis wrapper (Day 25)
```

Each service:

- Takes `Settings` or specific config in `__init__`
- Exposes async methods
- Raises domain exceptions
- Has zero FastAPI imports

Routers stay thin forever.

🌕 You have learned the service layer pattern — thin routers, fat services, LLMService, dependency injection, and error translation. Your chat API is now structured like production AI backends. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 15

### Exercises: Level 1

1. In one sentence, what is the **service layer**?
2. Draw or write the flow: Client → Router → Service → OpenAI.
3. Open `app/routers/chat.py`. How many lines are in `create_chat_completion` (excluding docstring)?
4. Does `app/services/llm.py` import anything from `fastapi`? Check and report.
5. What does `service.is_mock` return when `MOCK_LLM=true` in `.env`?
6. Why does mock `chat()` use `await asyncio.sleep(0.3)`?
7. What exception does the service raise when OpenAI fails?
8. What HTTP status code does `LLMServiceError` use by default?
9. Where is `LLMServiceError` converted to a JSON HTTP response?
10. What function in `dependencies.py` creates the `LLMService` instance?
11. Why is `@lru_cache` used on `get_llm_service()`?
12. What does `m.model_dump()` do before sending messages to OpenAI?
13. Name two things that belong in a **router** but not a **service**.
14. Name two things that belong in a **service** but not a **router**.
15. Call `POST /v1/chat/completions` with curl. Paste the `content` field from the mock response.

### Exercises: Level 2

1. Add a method `async def count_messages(self, messages: list[ChatMessage]) -> int` to `LLMService`. Add a `GET /v1/chat/stats` route that accepts messages as JSON and returns the count. Keep the router thin.
2. Refactor: extract the "find last user message" logic from `chat()` into a private method `_last_user_content()`. Show before and after.
3. Write a pytest unit test for `stream_chat()` in mock mode that collects all yielded tokens into one string.
4. Explain why raising `HTTPException` inside `LLMService` would make unit testing harder. Write a short paragraph.
5. Design a second service class `EmbeddingService` (on paper) with constructor, one async method, and list which files would import it. Do not implement unless you want extra practice.

🎉 CONGRATULATIONS ! 🎉

[<< Day 14](../14_Day_Async_Python/14_async.md) | [Day 16 >>](../16_Day_Lifespan_Events/16_lifespan.md)
