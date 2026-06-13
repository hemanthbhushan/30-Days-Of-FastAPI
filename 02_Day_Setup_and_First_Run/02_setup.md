<div align="center">
  <h1>30 Days Of FastAPI: Day 2 - Setup & First Run</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 1](../01_Day_Introduction/01_introduction.md) | [Day 3 >>](../03_Day_Routing_and_Path_Params/03_routing.md)

---

- [📘 Day 2](#-day-2)
  - [Prerequisites](#prerequisites)
  - [Project Structure](#project-structure)
  - [Installing Dependencies with uv](#installing-dependencies-with-uv)
  - [Running the Server with uvicorn](#running-the-server-with-uvicorn)
  - [Understanding app.main:app](#understanding-appmainapp)
  - [Interactive API Docs — Swagger UI](#interactive-api-docs--swagger-ui)
  - [ReDoc Documentation](#redoc-documentation)
  - [Testing with curl](#testing-with-curl)
  - [The App Factory Pattern](#the-app-factory-pattern)
  - [Mock LLM Mode](#mock-llm-mode)
  - [💻 Exercises: Day 2](#-exercises-day-2)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 2

## Prerequisites

Before starting, make sure you have:

| Tool | Version | Check |
|------|---------|-------|
| Python | 3.12+ | `python3 --version` |
| uv | latest | `uv --version` |

Install uv if needed:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Basic Python knowledge from [30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python) is enough.

## Project Structure

This learning project is organized as a real production app:

```
fastapi learning/
├── app/
│   ├── main.py          # Application entry point
│   ├── config.py        # Environment settings
│   ├── dependencies.py  # Dependency injection
│   ├── exceptions.py    # Custom errors
│   ├── routers/         # HTTP endpoints
│   ├── schemas/         # Pydantic models
│   └── services/        # Business logic
├── pyproject.toml       # Dependencies
├── .env.example         # Environment template
└── 30_Days_Of_FastAPI/  # This curriculum
```

## Installing Dependencies with uv

**uv** is a fast Python package manager. It replaces `pip` + `venv` with one tool.

```bash
cd "fastapi learning"
uv sync
```

What `uv sync` does:
1. Creates `.venv` if it does not exist
2. Reads `pyproject.toml`
3. Installs all dependencies into `.venv`

**Example: dependencies in pyproject.toml**

```toml
dependencies = [
    "fastapi>=0.136.3",
    "uvicorn[standard]>=0.49.0",
    "pydantic-settings>=2.14.1",
    "openai>=2.41.1",
    "httpx>=0.28.1",
]
```

| Package | Purpose |
|---------|---------|
| `fastapi` | The web framework |
| `uvicorn` | ASGI server to run the app |
| `pydantic-settings` | Load config from `.env` |
| `openai` | OpenAI-compatible LLM client |
| `httpx` | HTTP client for testing |

## Running the Server with uvicorn

```bash
uv run uvicorn app.main:app --reload
```

| Flag / argument | Meaning |
|-----------------|---------|
| `uv run` | Run inside the project's virtual environment |
| `app.main:app` | Import `app` from `app/main.py` |
| `--reload` | Auto-restart when code changes (development only) |

**Example: expected terminal output**

```text
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

Open http://127.0.0.1:8000/docs in your browser.

## Understanding app.main:app

The syntax `module:variable` tells uvicorn where your FastAPI app lives.

```python
# app/main.py

def create_app() -> FastAPI:
    app = FastAPI(title="AI FastAPI", ...)
    app.include_router(health.router)
    app.include_router(chat.router)
    return app

app = create_app()   # ← this is what uvicorn imports
```

- `app.main` → the file `app/main.py`
- `:app` → the variable named `app` at the bottom of that file

## Interactive API Docs — Swagger UI

FastAPI auto-generates **OpenAPI** documentation. Visit:

**http://127.0.0.1:8000/docs**

Swagger UI lets you:
1. See all endpoints grouped by tags
2. Read request/response schemas
3. Click **Try it out** → fill parameters → **Execute**
4. See the real response from your running server

**Try this now:**

1. Expand `GET /health`
2. Click **Try it out**
3. Click **Execute**
4. Read the response body

```json
{
  "status": "ok",
  "app": "AI FastAPI",
  "mock_llm": true
}
```

## ReDoc Documentation

Alternative documentation UI:

**http://127.0.0.1:8000/redoc**

ReDoc is better for **reading** long API reference docs. Swagger is better for **testing**.

Raw OpenAPI JSON (used by tools):

**http://127.0.0.1:8000/openapi.json**

## Testing with curl

`curl` sends HTTP requests from the terminal.

**Health check:**

```bash
curl http://127.0.0.1:8000/health
```

```json
{"status":"ok","app":"AI FastAPI","mock_llm":true}
```

**Chat completion (mock mode):**

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Hello FastAPI!"}]
  }'
```

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello FastAPI!",
  "usage_tokens": 42
}
```

| curl flag | Purpose |
|-----------|---------|
| `-X POST` | Use POST method |
| `-H "Content-Type: application/json"` | Tell server body is JSON |
| `-d '{...}'` | Request body data |

## The App Factory Pattern

Production apps use a **factory function** instead of a bare global app:

```python
def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(title=settings.app_name, version="0.1.0", lifespan=lifespan)
    app.include_router(health.router)
    app.include_router(chat.router)
    return app
```

Why?
- **Testing** — create a fresh app per test
- **Configuration** — pass different settings per environment
- **Clarity** — all setup in one place

## Mock LLM Mode

This project works **without an API key**. Copy the example env file:

```bash
cp .env.example .env
```

```env
MOCK_LLM=true
OPENAI_API_KEY=
```

When `MOCK_LLM=true`, the LLM service returns fake responses. You learn FastAPI without spending money on API tokens.

🌕 Your server is running. You have completed Day 2 and you are 2 steps ahead on your way to greatness. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 2

### Exercises: Level 1

1. Run `uv sync` in the project root. What folder was created?
2. Start the server with `uv run uvicorn app.main:app --reload`.
3. Open `/docs` and call `GET /health`. What is the value of `mock_llm`?
4. Open `/redoc` and find the `ChatRequest` schema.
5. Call `POST /v1/chat/completions` from Swagger with message `"Hello"`. What is in `content`?
6. Stop the server with `Ctrl+C`. Start it again. Does it still work?
7. Run the health check with `curl`. Paste the JSON output.
8. Run the chat curl command from this lesson. Paste the response.
9. What does `--reload` do? Should you use it in production?
10. What file contains the `app` object that uvicorn imports?
11. List three packages installed from `pyproject.toml` and what each does.
12. What URL returns raw OpenAPI JSON?
13. Copy `.env.example` to `.env`. Change `APP_NAME` to your name. Restart server. Check `/health`.
14. Find `create_app()` in `app/main.py`. Which routers does it register?
15. What port does uvicorn use by default?

### Exercises: Level 2

1. Add a temporary route to `app/main.py`:

   ```python
   @app.get("/hello")
   async def hello():
       return {"greeting": "Day 2"}
   ```

   **Note:** add it inside `create_app()` before `return app`. Test in `/docs`.

2. Add the same route using a variable for the greeting:

   ```python
   async def hello():
       name = "FastAPI Learner"
       return {"greeting": f"Hello, {name}!"}
   ```

3. Explain why `app.main:app` uses a colon `:` between module and variable.
4. Without an API key, why does chat still work? Trace the code path through `app/services/llm.py`.
5. Compare Swagger UI and ReDoc. When would you share ReDoc with a frontend team?

🎉 CONGRATULATIONS ! 🎉

[<< Day 1](../01_Day_Introduction/01_introduction.md) | [Day 3 >>](../03_Day_Routing_and_Path_Params/03_routing.md)
