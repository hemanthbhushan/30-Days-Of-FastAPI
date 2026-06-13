<div align="center">
  <h1>30 Days Of FastAPI: Day 14 - Async Python</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 13](../13_Day_Middleware_and_CORS/13_middleware.md) | [Day 15 >>](../15_Day_Service_Layer/15_services.md)

---

- [📘 Day 14](#-day-14)
  - [Why Async Matters for FastAPI](#why-async-matters-for-fastapi)
  - [sync def vs async def Routes](#sync-def-vs-async-def-routes)
  - [The Event Loop](#the-event-loop)
  - [await — Waiting Without Blocking](#await--waiting-without-blocking)
  - [Blocking vs Non-Blocking I/O](#blocking-vs-non-blocking-io)
  - [Async in Our LLM Service](#async-in-our-llm-service)
  - [asyncio.sleep vs time.sleep](#asynciosleep-vs-timesleep)
  - [Async Generators and Streaming](#async-generators-and-streaming)
  - [Streaming SSE in the Chat Router](#streaming-sse-in-the-chat-router)
  - [Concurrent Requests with asyncio.gather](#concurrent-requests-with-asynciogather)
  - [CPU-Bound vs I/O-Bound Work](#cpu-bound-vs-io-bound-work)
  - [Common Async Mistakes](#common-async-mistakes)
  - [💻 Exercises: Day 14](#-exercises-day-14)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 14

## Why Async Matters for FastAPI

FastAPI is an **ASGI** framework — it runs on an **async event loop**. That design shines when your API waits on slow operations:

- LLM API calls (OpenAI — often 1–30 seconds)
- Database queries
- HTTP calls to other services
- File reads/writes (with async libraries)

While one request **awaits** a response from OpenAI, the server handles other requests. One process serves many concurrent clients efficiently.

Our AI chat API is **I/O-bound** — most time is spent waiting on network, not computing. Async is the right tool.

## sync def vs async def Routes

FastAPI supports both:

```python
@app.get("/sync")
def sync_route():
    return {"mode": "sync"}


@app.get("/async")
async def async_route():
    return {"mode": "async"}
```

| Route type | How FastAPI runs it |
|------------|---------------------|
| `def` (sync) | Thread pool — separate thread per request |
| `async def` | Event loop — cooperative concurrency |

**Our project uses `async def` everywhere** — all routes and services are async:

```python
# app/routers/chat.py
async def create_chat_completion(...) -> ChatResponse:
    return await service.chat(...)

# app/routers/health.py
async def health(...) -> dict:
    return {"status": "ok", ...}
```

**Rule:** If you `await` anything inside the route, the route must be `async def`.

**Example: OpenAPI does not show sync vs async**

Both appear identical in `/docs`. The difference is runtime behavior under load.

## The Event Loop

The **event loop** is a scheduler that runs async tasks on a **single thread** (per worker).

```text
Event Loop (single thread)
├── Task: Request A → await OpenAI...  (paused, waiting)
├── Task: Request B → await OpenAI...  (paused, waiting)
├── Task: Request C → processing mock response
└── Task: Request A ← OpenAI replied!  (resumed)
```

While Task A waits on network I/O, the loop runs Task B and C. No thread-per-request overhead.

**uvicorn** starts the event loop when you run:

```bash
uv run uvicorn app.main:app --reload
```

Each uvicorn **worker** is a separate process with its own event loop. Scale with `--workers 4` on production servers.

## await — Waiting Without Blocking

**`await`** pauses the current async function until a result is ready — but **does not block the event loop**.

```python
async def create_chat_completion(...) -> ChatResponse:
    return await service.chat(body.messages, ...)
```

```python
# app/services/llm.py

response = await self._client.chat.completions.create(
    model=resolved_model,
    messages=[m.model_dump() for m in messages],
    temperature=temperature,
)
```

**What happens:**
1. `await` sends request to OpenAI
2. Current task yields control to event loop
3. Other requests run while waiting
4. OpenAI responds → task resumes
5. `response` is assigned, function continues

You can only use `await` inside `async def` functions.

## Blocking vs Non-Blocking I/O

| Operation | Blocking (bad in async route) | Non-blocking (good) |
|-----------|----------------------------|---------------------|
| Sleep | `time.sleep(5)` | `await asyncio.sleep(5)` |
| HTTP call | `requests.get()` | `await httpx.AsyncClient().get()` |
| OpenAI | sync `OpenAI()` client | `await AsyncOpenAI()` client |
| File read | `open().read()` | `await aiofiles.open()` |

**Example: blocking sleep kills concurrency**

```python
# BAD — blocks entire event loop for ALL users
@router.get("/slow")
async def slow():
    import time
    time.sleep(5)
    return {"done": True}
```

While one user hits `/slow`, **every other request waits** — the loop cannot switch tasks.

**Example: non-blocking sleep**

```python
# GOOD — only this task pauses
@router.get("/slow")
async def slow():
    import asyncio
    await asyncio.sleep(5)
    return {"done": True}
```

Other requests continue during those 5 seconds.

Our mock LLM uses non-blocking sleep:

```python
# app/services/llm.py (mock mode)
await asyncio.sleep(0.3)  # simulate network latency
```

## Async in Our LLM Service

Full async flow for chat:

```python
class LLMService:
    async def chat(self, messages, *, model=None, temperature=0.7) -> ChatResponse:
        resolved_model = model or self._settings.default_model

        if self.is_mock:
            await asyncio.sleep(0.3)
            last_user = next(
                (m.content for m in reversed(messages) if m.role == "user"),
                "",
            )
            return ChatResponse(
                model=resolved_model,
                content=f"[mock] You said: {last_user}",
                usage_tokens=42,
            )

        assert self._client is not None
        try:
            response = await self._client.chat.completions.create(...)
        except Exception as exc:
            raise LLMServiceError(str(exc)) from exc

        return ChatResponse(
            model=resolved_model,
            content=choice.content or "",
            usage_tokens=usage,
        )
```

**Async keywords in this file:**
- `async def chat` — async method
- `async def stream_chat` — async generator method
- `await asyncio.sleep(0.3)` — mock latency
- `await self._client.chat.completions.create(...)` — real API call
- `async for chunk in stream` — streaming response

## asyncio.sleep vs time.sleep

```python
import asyncio
import time

# Blocking — freezes event loop
time.sleep(1)

# Non-blocking — yields to event loop
await asyncio.sleep(1)
```

**Example: demonstrate in mock mode**

Call chat twice quickly:

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"A"}]}'

curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"B"}]}'
```

Each mock response takes ~0.3s. With `asyncio.sleep`, concurrent requests overlap. With `time.sleep`, they would queue.

## Async Generators and Streaming

An **async generator** uses `async def` with `yield` — it produces values over time.

```python
from collections.abc import AsyncIterator

async def stream_chat(...) -> AsyncIterator[str]:
    if self.is_mock:
        text = f"[mock stream] Echo: {messages[-1].content}"
        for word in text.split():
            await asyncio.sleep(0.05)
            yield word + " "
        return

    stream = await self._client.chat.completions.create(..., stream=True)
    async for chunk in stream:
        delta = chunk.choices[0].delta.content
        if delta:
            yield delta
```

| Concept | Syntax |
|---------|--------|
| Regular generator | `def gen(): yield x` |
| Async generator | `async def gen(): yield x` |
| Iterate async gen | `async for item in gen():` |

Async generators are perfect for **token streaming** from LLMs — tokens arrive over seconds, not all at once.

## Streaming SSE in the Chat Router

The router wraps the async generator in **Server-Sent Events (SSE)**:

```python
# app/routers/chat.py

@router.post("/completions/stream")
async def stream_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> StreamingResponse:
    async def event_generator() -> AsyncIterator[str]:
        async for token in service.stream_chat(
            body.messages,
            model=body.model,
            temperature=body.temperature,
        ):
            yield f"data: {token}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
    )
```

**Flow:**

```text
Client POST /v1/chat/completions/stream
      ↓
event_generator() async for each token
      ↓
yield "data: Hello\n\n"
yield "data: world\n\n"
yield "data: [DONE]\n\n"
      ↓
Client receives chunked SSE stream
```

**Example: curl streaming**

```bash
curl -N -X POST http://127.0.0.1:8000/v1/chat/completions/stream \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello async"}]}'
```

```text
data: [mock stream] Echo: Hello async

data: [DONE]
```

The `-N` flag disables curl buffering so you see tokens as they arrive.

Full SSE patterns on **Day 18**.

## Concurrent Requests with asyncio.gather

Run multiple async tasks **in parallel**:

```python
import asyncio

async def fetch_completion(message: str) -> ChatResponse:
    return await service.chat(
        [ChatMessage(role="user", content=message)],
    )

results = await asyncio.gather(
    fetch_completion("Question 1"),
    fetch_completion("Question 2"),
    fetch_completion("Question 3"),
)
# All three run concurrently — total time ≈ one call, not three
```

**Example: compare sequential vs parallel**

```python
# Sequential — slow (0.3 + 0.3 = 0.6s in mock)
r1 = await fetch_completion("A")
r2 = await fetch_completion("B")

# Parallel — fast (~0.3s in mock)
r1, r2 = await asyncio.gather(
    fetch_completion("A"),
    fetch_completion("B"),
)
```

Use `asyncio.gather` when requests are independent. Do not parallelize when one depends on another's result.

## CPU-Bound vs I/O-Bound Work

| Work type | Example | Best approach |
|-----------|---------|---------------|
| **I/O-bound** | LLM API, DB, HTTP | `async def` + `await` |
| **CPU-bound** | ML inference, image processing, heavy math | `run_in_executor`, Celery, separate worker |

FastAPI async helps when the server **waits**. It does **not** make CPU-heavy code faster.

**Example: CPU work blocks the loop**

```python
# BAD in async route
def train_model():
    for i in range(10_000_000):
        ...

@router.post("/train")
async def train():
    train_model()  # blocks ALL requests for seconds
    return {"done": True}
```

**Fix: offload to thread pool**

```python
import asyncio

@router.post("/train")
async def train():
    loop = asyncio.get_event_loop()
    await loop.run_in_executor(None, train_model)
    return {"done": True}
```

For serious ML inference, use a dedicated service or background workers (**Day 23**).

Our chat API is I/O-bound — async OpenAI client is the correct choice.

## Common Async Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `time.sleep` in async route | All requests freeze | `await asyncio.sleep` |
| Sync DB driver in async route | Event loop blocked | Async driver (asyncpg) or sync `def` route |
| Forgetting `await` | Coroutine never runs | Always await async calls |
| `requests` library in async | Blocking HTTP | `httpx.AsyncClient` |
| CPU-heavy code in async | Slow for everyone | `run_in_executor` or worker |

**Example: forgotten await**

```python
# BUG — returns coroutine object, does not call API
return service.chat(messages)

# FIX
return await service.chat(messages)
```

FastAPI may warn or fail if you return an unawaited coroutine.

🌕 You have learned async Python for FastAPI — event loops, await, blocking vs non-blocking I/O, async generators, and streaming. These concepts power every LLM API you will build. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 14

### Exercises: Level 1

1. Why is FastAPI a good fit for LLM APIs specifically?
2. What is the difference between `def` and `async def` route handlers in FastAPI?
3. Find all `async def` functions in `app/routers/`. How many are there?
4. Find all `await` keywords in `app/services/llm.py`. List what each one awaits.
5. What happens if you use `time.sleep(5)` inside an `async def` route?
6. What does `await asyncio.sleep(0.3)` do in mock chat mode?
7. What is an event loop in one sentence?
8. Call the streaming endpoint with curl `-N`. What media type does the response use?
9. What does `async for token in service.stream_chat(...)` mean?
10. Why does our project use `AsyncOpenAI` instead of the sync `OpenAI` client?
11. Can you use `await` inside a regular `def` function? Why or why not?
12. What HTTP endpoint in our app returns `StreamingResponse`?
13. What yields `"data: [DONE]\n\n"` and why?
14. Is waiting for OpenAI I/O-bound or CPU-bound?
15. What command starts the ASGI server that runs the event loop?

### Exercises: Level 2

1. Temporarily replace `await asyncio.sleep(0.3)` with `time.sleep(0.3)` in mock chat. Send two concurrent requests (two terminal tabs). Describe the difference in behavior.
2. Use `asyncio.gather` to call mock chat twice in one new test route. Return both responses in a list. Measure total time vs sequential awaits.
3. Read `stream_chat_completion` in `chat.py`. Explain the nested `event_generator` function and why it is `async def`.
4. Add an async route that uses `httpx.AsyncClient` to call your own `/health` endpoint. Await the response and return it.
5. Research: when would you use `run_in_executor` vs Celery for CPU-heavy tasks? Write three sentences comparing them.

🎉 CONGRATULATIONS ! 🎉

[<< Day 13](../13_Day_Middleware_and_CORS/13_middleware.md) | [Day 15 >>](../15_Day_Service_Layer/15_services.md)
