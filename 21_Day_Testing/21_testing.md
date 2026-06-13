<div align="center">
  <h1>30 Days Of FastAPI: Day 21 - Testing</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 20](../20_Day_Authentication/20_auth.md) | [Day 22 >>](../22_Day_LLM_Integration/22_llm.md)

---

- [📘 Day 21](#-day-21)
  - [Why Test FastAPI Apps?](#why-test-fastapi-apps)
  - [pytest — Our Test Runner](#pytest--our-test-runner)
  - [Project Test Layout](#project-test-layout)
  - [TestClient — Sync HTTP Tests](#testclient--sync-http-tests)
  - [Testing /health and /ready](#testing-health-and-ready)
  - [Testing Chat Completions](#testing-chat-completions)
  - [Testing Validation Errors](#testing-validation-errors)
  - [httpx AsyncClient — Async Tests](#httpx-asyncclient--async-tests)
  - [pytest-asyncio](#pytest-asyncio)
  - [Dependency Overrides](#dependency-overrides)
  - [Mocking LLMService](#mocking-llmservice)
  - [Testing Streaming Endpoints](#testing-streaming-endpoints)
  - [Fixtures and conftest.py](#fixtures-and-conftestpy)
  - [What to Test vs What to Skip](#what-to-test-vs-what-to-skip)
  - [Running Tests in CI](#running-tests-in-ci)
  - [Testing Checklist for Our App](#testing-checklist-for-our-app)
  - [💻 Exercises: Day 21](#-exercises-day-21)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 21

## Why Test FastAPI Apps?

AI APIs break silently when you change:

- Pydantic schemas (**Day 4**)
- Service layer logic (**Day 15**)
- Environment settings (**Day 11**)
- Auth dependencies (**Day 20**)

Tests catch regressions **before** users burn OpenAI credits on broken deploys.

| Test type | Tool | Speed | What it covers |
|-----------|------|-------|----------------|
| Unit | pytest + service | Fastest | `LLMService.chat()` |
| Integration | TestClient | Fast | Full HTTP + routing |
| Async integration | httpx AsyncClient | Fast | Async routes, streaming |

Our project is designed for testing: mock LLM mode, DI, thin routers.

## pytest — Our Test Runner

Add dev dependencies to `pyproject.toml`:

```toml
[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-asyncio>=0.24",
]
```

Install:

```bash
uv sync --extra dev
```

Run all tests:

```bash
uv run pytest
```

Run with output:

```bash
uv run pytest -v
```

Run one file:

```bash
uv run pytest tests/test_health.py -v
```

pytest discovers functions named `test_*` in files named `test_*.py`.

## Project Test Layout

Recommended structure:

```text
ai-fastapi/
├── app/
│   ├── main.py
│   ├── routers/
│   └── services/
└── tests/
    ├── conftest.py          # shared fixtures
    ├── test_health.py
    ├── test_chat.py
    └── test_llm_service.py
```

Keep tests **outside** `app/` — clear separation like Asabeneh's Python exercises: production code vs test code.

## TestClient — Sync HTTP Tests

FastAPI wraps Starlette's test client:

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_health_returns_ok():
    response = client.get("/health")
    assert response.status_code == 200
    data = response.json()
    assert data["status"] == "ok"
    assert "app" in data
```

**What TestClient does:**

1. Runs ASGI app in-process (no real network port)
2. Executes lifespan startup/shutdown (**Day 16**)
3. Returns a `Response` with `.json()`, `.text`, `.status_code`

**Example failure output:**

```text
AssertionError: assert 404 == 200
```

Fix the route or the test path — fast feedback loop.

## Testing /health and /ready

`tests/test_health.py`:

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_liveness():
    response = client.get("/health")
    assert response.status_code == 200
    body = response.json()
    assert body["status"] == "ok"
    assert isinstance(body["mock_llm"], bool)


def test_readiness():
    response = client.get("/ready")
    assert response.status_code == 200
    body = response.json()
    assert body["status"] == "ready"
    assert body["llm_mode"] in ("mock", "live")
```

These tests use real settings from `.env` — `mock_llm` reflects your local config.

**Example success:**

```text
tests/test_health.py::test_liveness PASSED
tests/test_health.py::test_readiness PASSED
```

## Testing Chat Completions

With default mock LLM:

```python
def test_chat_completion_mock():
    payload = {
        "messages": [{"role": "user", "content": "Hello pytest"}],
        "temperature": 0.7,
    }
    response = client.post("/v1/chat/completions", json=payload)
    assert response.status_code == 200
    data = response.json()
    assert data["model"]  # default from settings
    assert "Hello pytest" in data["content"]
    assert data["usage_tokens"] == 42
```

No OpenAI key required — mock mode (**Day 22**) makes CI cheap and deterministic.

**Example response under test:**

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello pytest",
  "usage_tokens": 42
}
```

## Testing Validation Errors

Pydantic validation returns **422**:

```python
def test_chat_rejects_empty_messages():
    response = client.post(
        "/v1/chat/completions",
        json={"messages": []},
    )
    assert response.status_code == 422


def test_chat_rejects_bad_temperature():
    response = client.post(
        "/v1/chat/completions",
        json={
            "messages": [{"role": "user", "content": "Hi"}],
            "temperature": 99,
        },
    )
    assert response.status_code == 422
```

Inspect error shape:

```python
def test_validation_detail_structure():
    response = client.post("/v1/chat/completions", json={"messages": []})
    detail = response.json()["detail"]
    assert isinstance(detail, list)
    assert detail[0]["loc"] == ["body", "messages"]
```

FastAPI guarantees consistent 422 format — assert on it once, trust it everywhere.

## httpx AsyncClient — Async Tests

For `async def` routes and streaming, use httpx with ASGI transport:

```python
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app


@pytest.mark.asyncio
async def test_health_async():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        response = await ac.get("/health")
        assert response.status_code == 200
```

Why async client?

| Scenario | TestClient | AsyncClient |
|----------|------------|-------------|
| Simple GET/POST | ✓ Fine | ✓ Fine |
| Streaming SSE | Limited | ✓ `aiter_lines()` |
| Async dependencies | Works | Closer to production |

Our app is fully async — AsyncClient is the long-term default.

## pytest-asyncio

Mark async tests:

```python
@pytest.mark.asyncio
async def test_chat_async():
    ...
```

Configure in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```

With `asyncio_mode = "auto"`, pytest-asyncio detects async tests without manual markers.

## Dependency Overrides

Override dependencies without changing production code:

```python
from app.dependencies import get_llm_service
from app.main import app


class FakeLLMService:
    async def chat(self, messages, *, model=None, temperature=0.7):
        from app.schemas.chat import ChatResponse
        return ChatResponse(model="fake", content="test response", usage_tokens=1)


def test_chat_with_override():
    app.dependency_overrides[get_llm_service] = lambda: FakeLLMService()
    try:
        client = TestClient(app)
        response = client.post(
            "/v1/chat/completions",
            json={"messages": [{"role": "user", "content": "x"}]},
        )
        assert response.json()["content"] == "test response"
    finally:
        app.dependency_overrides.clear()
```

**Critical:** Always `clear()` overrides after test — prevents leaking into other tests.

Override chain works for:

- `get_settings` — force `mock_llm=True`
- `require_api_key` (**Day 20**) — bypass auth
- `get_llm_service` — fake LLM

## Mocking LLMService

Two strategies:

**Strategy A — Use real mock mode** (simplest):

```python
# .env or monkeypatch settings
MOCK_LLM=true
```

**Strategy B — Fake service class** (full control):

```python
@pytest.fixture
def fake_service():
    class FailService:
        async def chat(self, *args, **kwargs):
            raise LLMServiceError("boom")
    return FailService()


def test_llm_error_returns_502(fake_service):
    app.dependency_overrides[get_llm_service] = lambda: fake_service()
    try:
        client = TestClient(app)
        response = client.post("/v1/chat/completions", json={...})
        assert response.status_code == 502
        assert response.json()["detail"] == "boom"
    finally:
        app.dependency_overrides.clear()
```

Tests `LLMServiceError` handler in `main.py` (**Day 12**).

## Testing Streaming Endpoints

```python
@pytest.mark.asyncio
async def test_stream_returns_sse():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        async with ac.stream(
            "POST",
            "/v1/chat/completions/stream",
            json={"messages": [{"role": "user", "content": "Hi"}]},
        ) as response:
            assert response.status_code == 200
            assert "text/event-stream" in response.headers["content-type"]
            chunks = []
            async for line in response.aiter_lines():
                if line.startswith("data: "):
                    chunks.append(line[6:])
            assert "[DONE]" in chunks
            assert any("mock" in c.lower() or "Echo" in c for c in chunks)
```

Streaming tests verify:

1. Status 200
2. Correct media type
3. SSE lines present
4. Terminator `[DONE]`

## Fixtures and conftest.py

`tests/conftest.py`:

```python
import pytest
from fastapi.testclient import TestClient
from app.main import app


@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c


@pytest.fixture(autouse=True)
def clear_overrides():
    yield
    app.dependency_overrides.clear()
```

Use in tests:

```python
def test_health(client):
    assert client.get("/health").status_code == 200
```

`autouse=True` on `clear_overrides` prevents override leaks — defensive testing hygiene.

## What to Test vs What to Skip

**Do test:**

| Area | Example |
|------|---------|
| Happy path | Mock chat returns echo |
| Validation | 422 on bad input |
| Error handler | 502 on LLMServiceError |
| Health | /health, /ready shape |
| Auth | 401 without key (when enabled) |

**Skip or mark optional:**

| Area | Reason |
|------|--------|
| Live OpenAI calls | Cost, flaky, slow |
| Exact token text from GPT | Non-deterministic |
| uvicorn startup | Test app object, not CLI |

Mark live tests:

```python
@pytest.mark.live
@pytest.mark.skip(reason="requires OPENAI_API_KEY")
async def test_live_openai():
    ...
```

Run default: `pytest -m "not live"`

## Running Tests in CI

GitHub Actions example:

```yaml
- name: Run tests
  run: |
    uv sync --extra dev
    uv run pytest -v
  env:
    MOCK_LLM: "true"
```

CI should **never** depend on secrets for default pipeline. Live LLM tests run manually or nightly.

**Example CI output:**

```text
======================== 12 passed in 0.45s ========================
```

Fast tests → developers run them before every commit.

## Testing Checklist for Our App

Minimum suite before deploy:

- [ ] `GET /health` → 200, keys present
- [ ] `GET /ready` → 200, `llm_mode` valid
- [ ] `POST /v1/chat/completions` → 200 mock echo
- [ ] Empty messages → 422
- [ ] Bad temperature → 422
- [ ] `LLMServiceError` → 502 JSON detail
- [ ] Stream endpoint → SSE + `[DONE]`
- [ ] Unit test `LLMService.chat` in isolation

Add file upload tests when you implement **Day 19** router.

🌕 You have learned testing FastAPI — pytest, TestClient, httpx AsyncClient, and dependency overrides for mocking LLMService. Reliable tests let you refactor the service layer without fear. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 21

### Exercises: Level 1

1. What command runs pytest in our project with uv?
2. What status code does FastAPI return for Pydantic validation failure?
3. What class provides in-process HTTP testing without a real port?
4. Why do we use `MOCK_LLM=true` in CI?
5. What dict key holds validation errors in a 422 response?
6. Write one assertion for `GET /health` status code.
7. What method sends JSON POST body with TestClient?
8. What is `app.dependency_overrides` used for?
9. Why must you call `dependency_overrides.clear()` after tests?
10. What pytest marker enables async test functions?
11. What transport connects httpx AsyncClient to FastAPI?
12. What content-type header does the stream endpoint return?
13. Name two things you should test in our chat API.
14. Name one thing you should NOT test against live OpenAI in CI.
15. Where should shared pytest fixtures live?

### Exercises: Level 2

1. Create `tests/test_health.py` and `tests/test_chat.py` with at least four tests total. Run `uv run pytest -v` and ensure all pass.
2. Add `conftest.py` with a `client` fixture and `autouse` override cleanup.
3. Write a test that overrides `get_llm_service` to return a service raising `LLMServiceError`. Assert 502 response.
4. Write an async test that reads SSE lines from `/v1/chat/completions/stream` until `[DONE]`.
5. Add a `@pytest.mark.live` test (skipped by default) that calls real OpenAI when env vars set. Document how to run it.

🎉 CONGRATULATIONS ! 🎉

[<< Day 20](../20_Day_Authentication/20_auth.md) | [Day 22 >>](../22_Day_LLM_Integration/22_llm.md)
