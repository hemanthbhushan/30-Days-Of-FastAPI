<div align="center">
  <h1>30 Days Of FastAPI: Day 11 - Settings & Environment</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 10](../10_Day_Dependency_Injection/10_dependencies.md) | [Day 12 >>](../12_Day_Error_Handling/12_errors.md)

---

- [📘 Day 11](#-day-11)
  - [Never Hardcode Secrets](#never-hardcode-secrets)
  - [What is pydantic-settings?](#what-is-pydantic-settings)
  - [Our Settings Class](#our-settings-class)
  - [The .env File](#the-env-file)
  - [Environment Variable Mapping](#environment-variable-mapping)
  - [mock_llm — Learn Without an API Key](#mock_llm--learn-without-an-api-key)
  - [get_settings and lru_cache](#get_settings-and-lru_cache)
  - [extra=ignore vs extra=forbid](#extraignore-vs-extraforbid)
  - [Secrets and Production Rules](#secrets-and-production-rules)
  - [Multiple Environments](#multiple-environments)
  - [Settings in Lifespan and Services](#settings-in-lifespan-and-services)
  - [Debugging Configuration](#debugging-configuration)
  - [💻 Exercises: Day 11](#-exercises-day-11)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 11

## Never Hardcode Secrets

**Bad code** — secrets in source files get committed to git:

```python
# NEVER DO THIS
OPENAI_API_KEY = "sk-proj-abc123secret"
DATABASE_URL = "postgresql://admin:password@prod/db"
```

Anyone with repo access sees your keys. Bots scan GitHub for leaked `sk-` keys within minutes.

**Good code** — read from environment:

```python
# app/config.py
openai_api_key: str | None = None   # loaded from OPENAI_API_KEY env var
```

| Approach | Development | Production |
|----------|-------------|------------|
| Hardcoded | Dangerous | Catastrophic |
| `.env` file | Convenient | Never commit `.env` |
| Platform env vars | Optional | Railway, Fly.io, K8s secrets |

## What is pydantic-settings?

**pydantic-settings** extends Pydantic to load configuration from:
- Environment variables
- `.env` files
- Default values in the class

It gives you **validation** for config — wrong types fail at startup, not mid-request.

```bash
# Already in pyproject.toml
pydantic-settings>=2.14.1
```

Install is handled by `uv sync` from **Day 2**.

**Example: invalid bool in .env**

```env
DEBUG=not_a_bool
```

**Example: startup error**

```text
ValidationError: 1 validation error for Settings
debug
  Input should be a valid boolean ...
```

Fail fast at startup — better than mysterious runtime bugs.

## Our Settings Class

Full `app/config.py`:

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Load config from environment / .env file."""

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    app_name: str = "AI FastAPI"
    debug: bool = False

    # OpenAI (or any OpenAI-compatible API)
    openai_api_key: str | None = None
    openai_base_url: str = "https://api.openai.com/v1"
    default_model: str = "gpt-4o-mini"

    # When True, return fake responses — useful for learning without an API key
    mock_llm: bool = True


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

| Field | Default | Purpose |
|-------|---------|---------|
| `app_name` | `"AI FastAPI"` | Title in docs and `/health` |
| `debug` | `False` | Verbose mode (future use) |
| `openai_api_key` | `None` | API key for live LLM |
| `openai_base_url` | OpenAI URL | Compatible APIs (Ollama, Azure) |
| `default_model` | `gpt-4o-mini` | Fallback model name |
| `mock_llm` | `True` | Fake responses for learning |

## The .env File

Copy the template:

```bash
cp .env.example .env
```

`.env.example` in our project:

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
1. `.env` is for **local development only**
2. Add `.env` to `.gitignore` — never commit it
3. Share `.env.example` with placeholder values — safe for git
4. Restart the server after changing `.env` (settings are cached)

**Example: customize app name**

```env
APP_NAME=H77 AI Backend
```

Restart uvicorn, then:

```bash
curl http://127.0.0.1:8000/health
```

```json
{"status": "ok", "app": "H77 AI Backend", "mock_llm": true}
```

## Environment Variable Mapping

pydantic-settings maps field names to env vars automatically:

| Python field | Environment variable |
|--------------|---------------------|
| `app_name` | `APP_NAME` |
| `debug` | `DEBUG` |
| `openai_api_key` | `OPENAI_API_KEY` |
| `openai_base_url` | `OPENAI_BASE_URL` |
| `default_model` | `DEFAULT_MODEL` |
| `mock_llm` | `MOCK_LLM` |

Conversion rule: **lowercase → UPPERCASE**

Override mapping explicitly if needed:

```python
from pydantic import Field

openai_api_key: str | None = Field(default=None, validation_alias="MY_CUSTOM_KEY")
```

**Priority order** (highest wins):
1. Actual environment variables (shell, Docker, cloud platform)
2. `.env` file values
3. Default values in the `Settings` class

**Example: shell overrides .env**

```bash
APP_NAME=FromShell uv run uvicorn app.main:app --reload
```

`/health` returns `"app": "FromShell"` even if `.env` says something else.

## mock_llm — Learn Without an API Key

Our project defaults to **mock mode** so you can learn without spending money or registering for OpenAI.

Logic in `app/services/llm.py`:

```python
def __init__(self, settings: Settings) -> None:
    self._settings = settings
    self._client: AsyncOpenAI | None = None

    if settings.openai_api_key and not settings.mock_llm:
        self._client = AsyncOpenAI(
            api_key=settings.openai_api_key,
            base_url=settings.openai_base_url,
        )

@property
def is_mock(self) -> bool:
    return self._client is None
```

| MOCK_LLM | OPENAI_API_KEY | Result |
|----------|----------------|--------|
| `true` | empty | Mock responses |
| `true` | set | Mock (key ignored) |
| `false` | set | Live OpenAI calls |
| `false` | empty | Mock (no client created) |

**Example: mock chat response**

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello",
  "usage_tokens": 42
}
```

Mock mode also simulates latency: `await asyncio.sleep(0.3)` — realistic for testing loading states.

## get_settings and lru_cache

```python
@lru_cache
def get_settings() -> Settings:
    return Settings()
```

**Why cache settings?**
- Reading `.env` and parsing on every request is wasteful
- Settings do not change during a process lifetime (in production)
- One shared `Settings` object across all dependencies

**Important:** After changing `.env`, you must **restart** the server. `@lru_cache` keeps the old settings until the process exits.

Used as a FastAPI dependency:

```python
@router.get("/health")
async def health(settings: Settings = Depends(get_settings)) -> dict:
    return {"app": settings.app_name, "mock_llm": settings.mock_llm}
```

Also called directly in `create_app()` and `lifespan`:

```python
# app/main.py

@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    logger.info("Starting %s (mock_llm=%s)", settings.app_name, settings.mock_llm)
    yield
    logger.info("Shutting down %s", settings.app_name)
```

## extra=ignore vs extra=forbid

Our Settings use:

```python
model_config = SettingsConfigDict(extra="ignore", ...)
```

| Setting | Behavior |
|---------|----------|
| `extra="ignore"` | Unknown env vars silently skipped |
| `extra="forbid"` | Unknown env vars cause ValidationError |

**Why ignore for Settings?**

Production environments often have dozens of unrelated variables:

```env
PATH=/usr/bin
HOME=/root
RAILWAY_ENVIRONMENT=production
OPENAI_API_KEY=sk-...
OUR_APP_NAME=AI FastAPI
```

With `extra="forbid"`, `PATH` and `HOME` would crash your app. With `extra="ignore"`, only recognized fields load.

Use `extra="forbid"` on **API request models** (Day 9) — not on settings.

## Secrets and Production Rules

**Golden rules:**

1. **Never commit `.env`** — use `.env.example` as a template
2. **Never log secrets** — `logger.info(settings.openai_api_key)` is forbidden
3. **Use platform secret managers** in production (AWS Secrets Manager, GCP Secret Manager, Railway variables)
4. **Rotate keys** if accidentally exposed
5. **Type as optional** until required — `str | None = None`

**Example: safe logging**

```python
logger.info("LLM mode: %s", "mock" if settings.mock_llm else "live")
# NOT: logger.info("API key: %s", settings.openai_api_key)
```

**Example: checking key without exposing it**

```python
has_key = settings.openai_api_key is not None
return {"configured": has_key}  # never return the key itself
```

## Multiple Environments

Extend Settings for dev/staging/prod:

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    environment: str = "development"
    debug: bool = False
    app_name: str = "AI FastAPI"
    mock_llm: bool = True

    @property
    def is_prod(self) -> bool:
        return self.environment == "production"

    @property
    def is_dev(self) -> bool:
        return self.environment == "development"
```

**Example: disable docs in production**

```python
def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(
        title=settings.app_name,
        docs_url="/docs" if not settings.is_prod else None,
        redoc_url="/redoc" if not settings.is_prod else None,
    )
    ...
```

Different `.env` files per environment:

```python
model_config = SettingsConfigDict(
    env_file=f".env.{os.getenv('ENVIRONMENT', 'development')}",
    extra="ignore",
)
```

## Settings in Lifespan and Services

Settings flow through the app:

```text
.env / environment variables
        ↓
   Settings (Pydantic)
        ↓
   get_settings() [@lru_cache]
        ↓
   ┌─────┴─────┬─────────────┐
   ↓           ↓             ↓
lifespan    health route   LLMService
```

`LLMService` receives settings at construction:

```python
@lru_cache
def get_llm_service() -> LLMService:
    return LLMService(get_settings())
```

Changing `MOCK_LLM` or `OPENAI_API_KEY` requires server restart because `get_llm_service` is also cached.

## Debugging Configuration

**Problem:** Changed `.env` but app behaves the same.

**Fix:** Restart uvicorn. `@lru_cache` holds old values.

**Problem:** Settings not loading from `.env`.

**Checklist:**
1. Is `.env` in the project root (same level as `pyproject.toml`)?
2. Did you restart the server?
3. Is a shell env var overriding `.env`? Run `echo $APP_NAME`
4. Typo in variable name? Must be `MOCK_LLM` not `MOCKLLM`

**Quick debug route (remove before production):**

```python
@router.get("/debug-config")
async def debug_config(settings: Settings = Depends(get_settings)):
    return {
        "app_name": settings.app_name,
        "mock_llm": settings.mock_llm,
        "has_api_key": settings.openai_api_key is not None,
    }
```

Never return the actual API key.

🌕 You have learned to configure FastAPI apps the professional way — pydantic-settings, .env files, mock mode, cached get_settings, and secret hygiene. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 11

### Exercises: Level 1

1. Why should you never hardcode `OPENAI_API_KEY` in Python source files?
2. Copy `.env.example` to `.env`. Change `APP_NAME` to your name. Restart and verify `/health`.
3. What Python package loads settings from environment variables in our project?
4. Map these fields to env var names: `mock_llm`, `default_model`, `openai_base_url`.
5. What is the default value of `mock_llm` if `.env` is missing?
6. What does `@lru_cache` on `get_settings()` accomplish?
7. Why must you restart the server after editing `.env`?
8. What happens if you set `MOCK_LLM=false` but leave `OPENAI_API_KEY` empty?
9. Open `app/services/llm.py`. Under what two conditions is the OpenAI client created?
10. What is the difference between `.env` and `.env.example`?
11. Why does Settings use `extra="ignore"` instead of `extra="forbid"`?
12. What curl command checks the current `app_name` from settings?
13. List three secrets that must never appear in git history.
14. What priority wins: shell `export APP_NAME=X` or `.env` with `APP_NAME=Y`?
15. Where is `get_settings()` called in `app/main.py`?

### Exercises: Level 2

1. Add `log_level: str = "INFO"` to Settings. Log it in the lifespan startup message. Set `LOG_LEVEL=DEBUG` in `.env` and confirm.
2. Add an `environment: str = "development"` field and an `is_prod` property. Conditionally disable `/docs` when `ENVIRONMENT=production`.
3. Set `MOCK_LLM=false` with a fake invalid API key. Call chat. What error do you get? (Preview of Day 12.)
4. Configure `OPENAI_BASE_URL` to point to a local Ollama instance (if available). Document what changes in `.env`.
5. Write a short "secrets checklist" for deploying this app to Railway or Fly.io — five bullet points.

🎉 CONGRATULATIONS ! 🎉

[<< Day 10](../10_Day_Dependency_Injection/10_dependencies.md) | [Day 12 >>](../12_Day_Error_Handling/12_errors.md)
