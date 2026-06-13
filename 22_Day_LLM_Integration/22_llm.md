<div align="center">
  <h1>30 Days Of FastAPI: Day 22 - LLM Integration</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 21](../21_Day_Testing/21_testing.md) | [Day 23 >>](../23_Day_Background_Tasks/23_background.md)

---

- [📘 Day 22](#-day-22)
  - [OpenAI-Compatible APIs](#openai-compatible-apis)
  - [Environment Configuration](#environment-configuration)
  - [Settings in app/config.py](#settings-in-appconfigpy)
  - [The .env File](#the-env-file)
  - [Mock vs Live Mode](#mock-vs-live-mode)
  - [AsyncOpenAI Client](#asyncopenai-client)
  - [Inside app/services/llm.py](#inside-appservicesllmpy)
  - [Non-Streaming chat()](#non-streaming-chat)
  - [Streaming stream_chat()](#streaming-stream_chat)
  - [Message Format for the API](#message-format-for-the-api)
  - [Calling Live Mode from curl](#calling-live-mode-from-curl)
  - [Error Handling and 502 Responses](#error-handling-and-502-responses)
  - [Compatible Providers](#compatible-providers)
  - [Cost and Safety Practices](#cost-and-safety-practices)
  - [Switching Modes for Development](#switching-modes-for-development)
  - [End-to-End Integration Flow](#end-to-end-integration-flow)
  - [💻 Exercises: Day 22](#-exercises-day-22)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 22

## OpenAI-Compatible APIs

Most LLM providers expose an **OpenAI-compatible** HTTP API — same paths, similar JSON:

```text
POST /v1/chat/completions
```

Our project uses the official **`openai`** Python package with **`AsyncOpenAI`**. The same code works with:

- OpenAI (GPT-4o, gpt-4o-mini)
- Azure OpenAI (different `base_url`)
- Local models (Ollama, LM Studio, vLLM)
- Groq, Together, Fireworks (compatible gateways)

Change `OPENAI_BASE_URL` and `OPENAI_API_KEY` — **`LLMService` code stays the same**.

```text
FastAPI  →  LLMService  →  AsyncOpenAI  →  Provider HTTP API
```

This is why we wrap the SDK in a service layer (**Day 15**) instead of scattering API calls in routers.

## Environment Configuration

Secrets and toggles live in environment variables — not in source code.

Copy the example file:

```bash
cp .env.example .env
```

`.env.example` in our repo:

```env
# Copy to .env and fill in values
APP_NAME=AI FastAPI
DEBUG=false

# Set MOCK_LLM=false and add your key to call a real model
MOCK_LLM=true
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
DEFAULT_MODEL=gpt-4o-mini
```

**Rules:**

| Rule | Reason |
|------|--------|
| Never commit `.env` | Keys in git are permanent leaks |
| Commit `.env.example` | Documents required variables |
| Use `MOCK_LLM=true` while learning | Zero cost, deterministic tests |

`.gitignore` should list `.env`.

## Settings in app/config.py

Pydantic Settings loads `.env` automatically:

```python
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

**Environment variable names** map from field names:

| Field | Env var |
|-------|---------|
| `mock_llm` | `MOCK_LLM` |
| `openai_api_key` | `OPENAI_API_KEY` |
| `openai_base_url` | `OPENAI_BASE_URL` |
| `default_model` | `DEFAULT_MODEL` |
| `app_name` | `APP_NAME` |

Pydantic accepts `true`/`false` strings for booleans.

## The .env File

Your local `.env` for **mock mode** (default):

```env
APP_NAME=AI FastAPI
MOCK_LLM=true
OPENAI_API_KEY=
DEFAULT_MODEL=gpt-4o-mini
```

Your `.env` for **live OpenAI**:

```env
APP_NAME=AI FastAPI
MOCK_LLM=false
OPENAI_API_KEY=sk-proj-your-key-here
OPENAI_BASE_URL=https://api.openai.com/v1
DEFAULT_MODEL=gpt-4o-mini
```

Restart uvicorn after changing `.env` — settings are cached with `@lru_cache`.

**Verify mode without opening files:**

```bash
curl -s http://127.0.0.1:8000/ready | jq
```

```json
{"status": "ready", "llm_mode": "live"}
```

## Mock vs Live Mode

Decision logic in `LLMService.__init__`:

```python
if settings.openai_api_key and not settings.mock_llm:
    self._client = AsyncOpenAI(
        api_key=settings.openai_api_key,
        base_url=settings.openai_base_url,
    )
else:
    self._client = None  # mock path
```

| MOCK_LLM | OPENAI_API_KEY | Result |
|----------|----------------|--------|
| true | (any) | Mock — no network |
| false | set | Live — real API calls |
| false | empty | Mock — safe fallback |

**Mock chat response:**

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Explain JWT",
  "usage_tokens": 42
}
```

**Live chat response** (example):

```json
{
  "model": "gpt-4o-mini",
  "content": "JWT stands for JSON Web Token...",
  "usage_tokens": 156
}
```

Use mock for **Days 1–21 exercises**, CI (**Day 21**), and local dev. Enable live when you want real model behavior.

## AsyncOpenAI Client

From `openai` package — async-first for FastAPI (**Day 14**):

```python
from openai import AsyncOpenAI

client = AsyncOpenAI(
    api_key=settings.openai_api_key,
    base_url=settings.openai_base_url,
)
```

**Non-streaming call:**

```python
response = await client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello"}],
    temperature=0.7,
)
text = response.choices[0].message.content
tokens = response.usage.total_tokens
```

**Streaming call:**

```python
stream = await client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello"}],
    stream=True,
)
async for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="")
```

`LLMService` wraps both patterns — routers never touch `AsyncOpenAI`.

## Inside app/services/llm.py

Full integration responsibilities:

```python
class LLMService:
    def __init__(self, settings: Settings) -> None:
        ...

    @property
    def is_mock(self) -> bool:
        return self._client is None

    async def chat(...) -> ChatResponse:
        ...

    async def stream_chat(...) -> AsyncIterator[str]:
        ...
```

File imports:

```python
import asyncio
from collections.abc import AsyncIterator
from openai import AsyncOpenAI
from app.config import Settings
from app.exceptions import LLMServiceError
from app.schemas.chat import ChatMessage, ChatResponse
```

No FastAPI — testable unit (**Day 15**, **Day 21**).

## Non-Streaming chat()

Flow for live mode:

```python
response = await self._client.chat.completions.create(
    model=resolved_model,
    messages=[m.model_dump() for m in messages],
    temperature=temperature,
)
choice = response.choices[0].message
usage = response.usage.total_tokens if response.usage else None
return ChatResponse(
    model=resolved_model,
    content=choice.content or "",
    usage_tokens=usage,
)
```

**Example HTTP call through our API:**

```bash
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "What is FastAPI in one sentence?"}
    ],
    "temperature": 0.3
  }'
```

Mock mode returns instantly with echo. Live mode calls OpenAI — latency 1–10+ seconds.

## Streaming stream_chat()

Live streaming in service:

```python
stream = await self._client.chat.completions.create(
    model=resolved_model,
    messages=[m.model_dump() for m in messages],
    temperature=temperature,
    stream=True,
)
async for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        yield delta
```

Router wraps in SSE (**Day 18**):

```bash
curl -N http://127.0.0.1:8000/v1/chat/completions/stream \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Count to 5"}]}'
```

Live stream shows model tokens as they arrive. Mock stream shows word-by-word echo.

## Message Format for the API

Our Pydantic schema (`app/schemas/chat.py`):

```python
class ChatMessage(BaseModel):
    role: str = Field(..., examples=["user", "assistant", "system"])
    content: str = Field(..., min_length=1, max_length=32_000)
```

Converted to OpenAI format via `model_dump()`:

```json
[
  {"role": "system", "content": "You are concise."},
  {"role": "user", "content": "Hello"}
]
```

**Roles:**

| Role | Purpose |
|------|---------|
| `system` | Instructions to the model |
| `user` | End user message |
| `assistant` | Previous model replies in multi-turn chat |

**Example multi-turn:**

```json
{
  "messages": [
    {"role": "user", "content": "My name is Ada."},
    {"role": "assistant", "content": "Nice to meet you, Ada!"},
    {"role": "user", "content": "What is my name?"}
  ]
}
```

## Calling Live Mode from curl

**Step 1:** Set `.env`:

```env
MOCK_LLM=false
OPENAI_API_KEY=sk-proj-...
```

**Step 2:** Restart server:

```bash
uv run uvicorn app.main:app --reload
```

**Step 3:** Confirm readiness:

```bash
curl -s http://127.0.0.1:8000/ready
```

Expect `"llm_mode": "live"`.

**Step 4:** Chat:

```bash
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Say hi in Finnish"}]}'
```

**Example live output:**

```json
{
  "model": "gpt-4o-mini",
  "content": "Hei!",
  "usage_tokens": 23
}
```

Watch OpenAI usage dashboard — each call spends tokens.

## Error Handling and 502 Responses

Provider failures become `LLMServiceError`:

```python
except Exception as exc:
    raise LLMServiceError(str(exc)) from exc
```

Global handler in `app/main.py`:

```python
@app.exception_handler(LLMServiceError)
async def llm_error_handler(_request: Request, exc: LLMServiceError) -> JSONResponse:
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.message},
    )
```

**Example: invalid API key**

```text
HTTP/1.1 502 Bad Gateway
{"detail": "Error code: 401 - Incorrect API key provided"}
```

502 signals **upstream** failure — appropriate for LLM provider errors. Auth to **your** API uses 401 (**Day 20**).

Common errors:

| Cause | Typical message |
|-------|-----------------|
| Bad key | 401 from provider |
| Rate limit | 429 from provider |
| Model not found | 404 from provider |
| Network timeout | Connection error |

## Compatible Providers

Point `OPENAI_BASE_URL` at compatible servers:

**Ollama (local):**

```env
MOCK_LLM=false
OPENAI_API_KEY=ollama
OPENAI_BASE_URL=http://localhost:11434/v1
DEFAULT_MODEL=llama3.2
```

**Azure OpenAI:**

```env
OPENAI_BASE_URL=https://YOUR-RESOURCE.openai.azure.com/openai/deployments/YOUR-DEPLOYMENT
OPENAI_API_KEY=your-azure-key
DEFAULT_MODEL=gpt-4o
```

Same `LLMService` — only env changes. Verify with `/ready` and a short prompt.

## Cost and Safety Practices

| Practice | How |
|----------|-----|
| Default mock | `MOCK_LLM=true` in `.env.example` |
| Cheaper model | `DEFAULT_MODEL=gpt-4o-mini` |
| Max tokens | Add to service later |
| Auth on routes | **Day 20** |
| Rate limits | **Day 25** |
| Logging without prompt content | **Day 26** |

**Never** log full `OPENAI_API_KEY`. Lifespan logs `mock_llm` boolean only (**Day 16**).

Set billing alerts in OpenAI dashboard before live experiments.

## Switching Modes for Development

Quick toggle workflow:

```bash
# Mock — free, fast, offline
export MOCK_LLM=true
uv run uvicorn app.main:app --reload

# Live — one real call
export MOCK_LLM=false
export OPENAI_API_KEY=sk-...
uv run uvicorn app.main:app --reload
```

Run pytest always with mock:

```bash
MOCK_LLM=true uv run pytest -v
```

Optional live integration test (**Day 21** Level 2) — manual only.

**Startup log confirms mode:**

```text
INFO:app.main:Starting AI FastAPI (mock_llm=False)
```

## End-to-End Integration Flow

Complete path for one live chat message:

```text
1. Client POST /v1/chat/completions + JSON body
2. FastAPI validates ChatRequest (Pydantic)
3. Depends(llm_service) → LLMService with AsyncOpenAI client
4. service.chat() calls OpenAI chat.completions.create
5. OpenAI returns choices + usage
6. LLMService builds ChatResponse
7. FastAPI serializes JSON to client
```

Streaming path replaces step 4–7 with `stream_chat` + SSE (**Day 18**).

You now have a **production-shaped** AI backend:

- Config from `.env` (**Day 11**)
- Service layer (**Day 15**)
- Async OpenAI (**Day 14**)
- Health checks (**Day 17**)
- Tests with mock (**Day 21**)

Next: **Day 23** background tasks for work that should not block the response.

🌕 You have learned LLM integration — AsyncOpenAI, mock vs live mode, app/services/llm.py, and .env configuration. You can now switch between free local development and real model calls safely. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 22

### Exercises: Level 1

1. What Python class wraps the OpenAI HTTP API in our service?
2. What env var forces mock mode even if a key is present?
3. What env var holds the provider secret?
4. What does `curl /ready` show when live mode is active?
5. What method converts `ChatMessage` to dict for OpenAI?
6. What is the default model in our Settings?
7. Where is `OPENAI_BASE_URL` defined — file and env name?
8. What exception does the service raise when OpenAI fails?
9. What HTTP status does `LLMServiceError` return by default?
10. What package provides `AsyncOpenAI`?
11. Why use async client instead of sync `OpenAI`?
12. Paste a mock mode chat response `content` field from curl.
13. Name one OpenAI-compatible provider besides OpenAI itself.
14. Should `.env` be committed to git? Why?
15. What field in chat response shows token usage?

### Exercises: Level 2

1. Configure Ollama or another local compatible server. Set `OPENAI_BASE_URL` and model name. Send one live curl request and paste the response.
2. Add optional `max_tokens` to `ChatRequest` and pass it to `chat.completions.create`. Test with a short limit.
3. Log `usage_tokens` from live responses in lifespan or a middleware hook (no prompt text). Explain privacy benefit.
4. Write a unit test that asserts `is_mock` is True when `Settings(mock_llm=True)`.
5. Compare mock vs live latency with `time curl ...` for both `/completions` and `/completions/stream`. Report numbers in a short table.

🎉 CONGRATULATIONS ! 🎉

[<< Day 21](../21_Day_Testing/21_testing.md) | [Day 23 >>](../23_Day_Background_Tasks/23_background.md)
