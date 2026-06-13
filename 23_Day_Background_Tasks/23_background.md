<div align="center">
  <h1>30 Days Of FastAPI: Day 23 - Background Tasks & Job Queues</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 22](../22_Day_LLM_Integration/22_llm.md) | [Day 24 >>](../24_Day_Databases/24_databases.md)

---

- [📘 Day 23](#-day-23)
  - [Why Not Block the Response?](#why-not-block-the-response)
  - [What Are Background Tasks?](#what-are-background-tasks)
  - [FastAPI BackgroundTasks Basics](#fastapi-backgroundtasks-basics)
  - [Adding BackgroundTasks to a Route](#adding-backgroundtasks-to-a-route)
  - [Sync vs Async Background Functions](#sync-vs-async-background-functions)
  - [When BackgroundTasks Is Enough](#when-backgroundtasks-is-enough)
  - [When BackgroundTasks Is Not Enough](#when-backgroundtasks-is-not-enough)
  - [Job Queue Concepts](#job-queue-concepts)
  - [ARQ — Async Redis Queue (Sketch)](#arq--async-redis-queue-sketch)
  - [Celery — The Classic Python Worker (Sketch)](#celery--the-classic-python-worker-sketch)
  - [Long-Running AI Jobs Pattern](#long-running-ai-jobs-pattern)
  - [Job Status API Design](#job-status-api-design)
  - [Background Tasks in This Repo](#background-tasks-in-this-repo)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 23](#-exercises-day-23)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 23

## Why Not Block the Response?

When a user sends a chat message, they expect a reply **fast**. But your server might also need to:

- Write an analytics event
- Send a notification email
- Update a search index
- Log token usage to a file

If you do all of that **before** returning the HTTP response, the user waits longer — even for work they don't care about immediately.

```text
SLOW (everything in the request):

Client ──POST /chat──► Route ──► LLM call (2s)
                              ──► Write log (50ms)
                              ──► Send email (800ms)
                              ──► Update cache (100ms)
         ◄── response (2.95s total) ──

FAST (background work after response):

Client ──POST /chat──► Route ──► LLM call (2s)
         ◄── response (2s) ──
                              ──► log + email + cache (runs after)
```

**Rule of thumb:** Return the response as soon as the user-facing work is done. Defer everything else.

## What Are Background Tasks?

**Background tasks** are functions that run **after** FastAPI sends the HTTP response to the client. They still run in the **same process** as your API server — not on a separate machine.

| Property | BackgroundTasks | Real job queue (ARQ/Celery) |
|----------|-----------------|-----------------------------|
| Runs after response | ✅ | ✅ (worker picks up job) |
| Survives server restart | ❌ | ✅ |
| Retries on failure | ❌ | ✅ |
| Separate worker process | ❌ | ✅ |
| Good for quick side effects | ✅ | Overkill |
| Good for 5-minute ML jobs | ❌ | ✅ |

FastAPI's `BackgroundTasks` comes from **Starlette**. It is built in — no extra package required.

## FastAPI BackgroundTasks Basics

### Import and inject

```python
from fastapi import BackgroundTasks, APIRouter

router = APIRouter()
```

`BackgroundTasks` is injected like any other dependency — FastAPI creates it for each request.

### Register a task

```python
def write_log(message: str) -> None:
    with open("request.log", "a", encoding="utf-8") as f:
        f.write(message + "\n")

@router.post("/events")
async def create_event(
    name: str,
    background_tasks: BackgroundTasks,
):
    background_tasks.add_task(write_log, f"Event created: {name}")
    return {"status": "accepted", "name": name}
```

**Syntax:**

```python
background_tasks.add_task(callable, *args, **kwargs)
```

- `callable` — sync or async function to run later
- `*args`, `**kwargs` — passed to that function when it runs

### What the client sees

```bash
curl -X POST "http://127.0.0.1:8000/events?name=launch"
```

```json
{"status": "accepted", "name": "launch"}
```

The response returns **before** `write_log` finishes (or even starts). The log line appears shortly after.

## Adding BackgroundTasks to a Route

Here is a realistic chat endpoint pattern for this curriculum:

```python
from fastapi import APIRouter, BackgroundTasks, Depends
from app.schemas.chat import ChatRequest, ChatResponse
from app.services.llm import LLMService
from app.dependencies import llm_service

router = APIRouter(prefix="/v1/chat", tags=["chat"])

def log_chat_request(user_id: str, model: str, preview: str) -> None:
    line = f"user={user_id} model={model} preview={preview[:50]!r}\n"
    with open("chat_audit.log", "a", encoding="utf-8") as f:
        f.write(line)

@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    background_tasks: BackgroundTasks,
    service: LLMService = Depends(llm_service),
):
    response = await service.chat(body.messages, model=body.model)
    last_message = body.messages[-1].content if body.messages else ""
    background_tasks.add_task(
        log_chat_request,
        user_id="anonymous",
        model=body.model or "default",
        preview=last_message,
    )
    return response
```

### Order of execution

```text
1. Route handler runs
2. LLM service returns ChatResponse
3. background_tasks.add_task(...) registers work
4. FastAPI serializes response and sends it to client
5. Background task runs (log write)
```

### Multiple tasks

You can register many tasks on one request:

```python
background_tasks.add_task(send_analytics, event="chat")
background_tasks.add_task(update_cache, key=cache_key)
background_tasks.add_task(notify_slack, channel="#alerts", text="New chat")
```

They run **in order** after the response is sent.

## Sync vs Async Background Functions

Both work. FastAPI runs sync functions in a thread pool so they don't block the event loop.

```python
# Sync — fine for file I/O, simple DB writes
def sync_task(x: int) -> None:
    print(f"sync: {x}")

# Async — fine for await redis, httpx, etc.
async def async_task(x: int) -> None:
    await asyncio.sleep(0.1)
    print(f"async: {x}")

@router.get("/demo")
async def demo(background_tasks: BackgroundTasks):
    background_tasks.add_task(sync_task, 1)
    background_tasks.add_task(async_task, 2)
    return {"ok": True}
```

**Output** (after response):

```text
sync: 1
async: 2
```

### Don't await background work in the route

```python
# ❌ Wrong — blocks the response
await send_email(...)

# ✅ Right — defer until after response
background_tasks.add_task(send_email, ...)
```

## When BackgroundTasks Is Enough

Use `BackgroundTasks` when side effects are:

- **Fast** — milliseconds to a few seconds
- **Best-effort** — losing one log line on crash is acceptable
- **Same process** — no need for a dedicated worker fleet
- **No retries required** — failure is rare or ignorable

| Use case | BackgroundTasks? |
|----------|------------------|
| Append to audit log file | ✅ |
| Fire-and-forget analytics beacon | ✅ |
| Invalidate a local cache key | ✅ |
| Send welcome email (with retry) | ⚠️ risky alone |
| Process 50-page PDF for RAG | ❌ use queue |
| Charge a credit card | ❌ use queue + idempotency |

## When BackgroundTasks Is Not Enough

Background tasks die if:

- The server process crashes or is killed (deploy, OOM, scale-down)
- The task takes longer than the platform allows idle work
- You need **at-least-once** delivery with retries

For those cases, use a **job queue** with a **worker** process.

```text
                    ┌─────────────┐
  POST /documents ─►│  FastAPI    │──► enqueue job ──► Redis
                    └─────────────┘                        │
                                                           ▼
                    ┌─────────────┐                  ┌───────────┐
  GET /jobs/{id} ◄──│  FastAPI    │◄── read status │  Worker   │
                    └─────────────┘                  │ (ARQ/     │
                                                     │  Celery)  │
                                                     └───────────┘
```

## Job Queue Concepts

### Producer vs consumer

| Role | Who | Job |
|------|-----|-----|
| **Producer** | FastAPI route | Enqueues work, returns quickly |
| **Broker** | Redis, RabbitMQ, SQS | Stores jobs durably |
| **Consumer** | Worker process | Picks jobs, runs them, updates status |

### Job lifecycle

```text
pending → running → succeeded
                 └→ failed → retry → running → ...
                 └→ dead (max retries exceeded)
```

### Idempotency

If a job retries, it might run **twice**. Payment or email jobs must be **idempotent** — running twice doesn't double-charge or double-send.

```python
# Sketch: only charge once per idempotency_key
async def charge_user(job_id: str, amount: float):
    if await already_processed(job_id):
        return
    await payment_api.charge(amount)
    await mark_processed(job_id)
```

## ARQ — Async Redis Queue (Sketch)

**ARQ** is a lightweight async job queue for Python. It fits FastAPI projects that already use `async`/`await`.

### Install

```bash
uv add arq redis
```

### Worker definition

```python
# worker.py
from arq import create_pool
from arq.connections import RedisSettings

async def process_document(ctx, doc_id: str) -> dict:
    """Chunk, embed, and index a document."""
    # ctx["redis"] — shared redis connection
    # ctx["session"] — optional DB session from on_startup
    chunks = await chunk_document(doc_id)
    vectors = await embed_chunks(chunks)
    await store_vectors(doc_id, vectors)
    return {"doc_id": doc_id, "chunks": len(chunks)}

async def startup(ctx):
    ctx["db"] = await create_db_pool()

async def shutdown(ctx):
    await ctx["db"].close()

class WorkerSettings:
    functions = [process_document]
    on_startup = startup
    on_shutdown = shutdown
    redis_settings = RedisSettings(host="localhost", port=6379)
```

### Run worker

```bash
arq worker.WorkerSettings
```

### Enqueue from FastAPI

```python
from arq import create_pool
from arq.connections import RedisSettings

@router.post("/documents/{doc_id}/process")
async def enqueue_processing(doc_id: str):
    redis = await create_pool(RedisSettings())
    job = await redis.enqueue_job("process_document", doc_id)
    return {"job_id": job.job_id, "status": "queued"}
```

**Output:**

```json
{"job_id": "abc123...", "status": "queued"}
```

ARQ supports retries, job timeouts, and cron-like scheduling via `cron_jobs`.

## Celery — The Classic Python Worker (Sketch)

**Celery** is the most widely used Python task queue. It uses a **broker** (Redis/RabbitMQ) and **workers** you scale independently.

### Install

```bash
uv add celery redis
```

### Celery app

```python
# celery_app.py
from celery import Celery

celery = Celery(
    "tasks",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",
)

@celery.task(bind=True, max_retries=3)
def summarize_document(self, doc_id: str):
    try:
        return run_summarization(doc_id)
    except ProviderError as exc:
        raise self.retry(exc=exc, countdown=60)
```

### Enqueue from route

```python
@router.post("/summarize/{doc_id}")
async def start_summarize(doc_id: str):
    task = summarize_document.delay(doc_id)
    return {"task_id": task.id, "status": "pending"}
```

### Run worker

```bash
celery -A celery_app worker --loglevel=info
```

| Feature | ARQ | Celery |
|---------|-----|--------|
| Async-native | ✅ | ⚠️ (sync-first) |
| Ecosystem / docs | Smaller | Huge |
| Scheduled jobs | ✅ cron | ✅ Beat |
| Best for | FastAPI + async | Large teams, existing Celery |

## Long-Running AI Jobs Pattern

Never hold an HTTP connection open for a 5-minute embedding job. Use **202 Accepted** + polling (or webhooks).

```text
Client                          API                         Worker
  │                              │                            │
  ├── POST /jobs ───────────────►│ enqueue                    │
  │◄── 202 {job_id} ─────────────│                            │
  │                              ├───────────────────────────►│ process
  ├── GET /jobs/{id} ───────────►│ read status: running       │
  │◄── 200 {status: running} ────│                            │
  │                              │                            │ done
  ├── GET /jobs/{id} ───────────►│ status: succeeded          │
  │◄── 200 {status: succeeded} ──│                            │
  ├── GET /jobs/{id}/result ─────►│ return output              │
  │◄── 200 {summary: "..."} ─────│                            │
```

### Why 202 instead of 200?

| Code | Meaning |
|------|---------|
| `200 OK` | Work finished; body is the result |
| `202 Accepted` | Work **accepted**; not finished yet |
| `404` | Job ID unknown |
| `409` | Job still running when result requested |

## Job Status API Design

### Request schema — create job

```python
from pydantic import BaseModel, Field

class CreateJobRequest(BaseModel):
    doc_id: str
    task: str = Field(default="summarize", pattern="^(summarize|embed|index)$")

class JobCreatedResponse(BaseModel):
    job_id: str
    status: str = "pending"
```

### Response schema — poll status

```python
class JobStatusResponse(BaseModel):
    job_id: str
    status: str  # pending | running | succeeded | failed
    progress: float | None = None  # 0.0 - 1.0
    error: str | None = None
```

### Example flow with curl

```bash
# Create job
curl -X POST http://127.0.0.1:8000/v1/jobs \
  -H "Content-Type: application/json" \
  -d '{"doc_id": "doc-42", "task": "summarize"}'
```

```json
{"job_id": "job_7f3a", "status": "pending"}
```

```bash
# Poll status
curl http://127.0.0.1:8000/v1/jobs/job_7f3a
```

```json
{"job_id": "job_7f3a", "status": "running", "progress": 0.4, "error": null}
```

```bash
# Get result when succeeded
curl http://127.0.0.1:8000/v1/jobs/job_7f3a/result
```

```json
{"job_id": "job_7f3a", "summary": "This document discusses FastAPI background tasks..."}
```

Store job state in **Redis** or your **database** — not in memory alone (lost on restart).

## Background Tasks in This Repo

Your `app/services/llm.py` chat flow is a good place to add audit logging without slowing responses:

```python
# In app/routers/chat.py (sketch)
@router.post("/completions")
async def create_chat_completion(
    body: ChatRequest,
    background_tasks: BackgroundTasks,
    service: LLMService = Depends(llm_service),
):
    response = await service.chat(body.messages)
    background_tasks.add_task(record_usage, tokens=response.usage_tokens)
    return response
```

For document ingestion (Day 27), you'll combine:

1. `POST /documents` — save metadata, return `202`
2. ARQ/Celery worker — chunk + embed
3. `GET /jobs/{id}` — poll until `succeeded`

## Common Mistakes

### Mistake 1 — Using BackgroundTasks for critical payments

```python
# ❌ If the process dies after response but before task runs, payment never happens
background_tasks.add_task(charge_card, amount=99.99)
```

Use a durable queue + idempotency keys instead.

### Mistake 2 — Heavy CPU work in BackgroundTasks

Embedding 10,000 chunks blocks a thread and can starve other requests. Offload to a worker.

### Mistake 3 — Passing large objects by reference

Tasks run after the response; ensure data is serializable or re-fetch from DB by ID:

```python
# ✅ Pass ID, reload in task
background_tasks.add_task(process_doc, doc_id=doc.id)

# ❌ Pass huge in-memory blob that may be GC'd
background_tasks.add_task(process_doc, raw_bytes=huge_blob)
```

### Mistake 4 — No timeout on long jobs

Workers should set `job_timeout` (ARQ) or `time_limit` (Celery) so stuck jobs don't run forever.

### Mistake 5 — Returning 200 for async jobs

```python
# ❌ Client thinks summarization is done
return {"status": "processing"}  # with 200

# ✅ Use 202 Accepted
return JSONResponse(status_code=202, content={"job_id": job_id, "status": "pending"})
```

🌕 You have learned when to defer work with BackgroundTasks and when to reach for ARQ or Celery. Tomorrow you persist data with async SQLAlchemy. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 23

### Exercises: Level 1

1. What is the main benefit of `BackgroundTasks` for API latency?
2. Does a background task run **before** or **after** the HTTP response is sent?
3. Write the one line that registers `send_email(to, subject)` as a background task.
4. Name two things BackgroundTasks **cannot** do that a real queue can.
5. What HTTP status code should you return when a long job is **accepted** but not finished?
6. What is a **broker** in a job queue architecture?
7. What is a **worker** (consumer) in a job queue architecture?
8. Why should payment processing **not** rely on BackgroundTasks alone?
9. What does `background_tasks.add_task(fn, arg1, kw=val)` pass to `fn`?
10. Can you register **multiple** background tasks on one request?
11. Should you `await send_email()` in the route or use `add_task`? Why?
12. What happens to queued BackgroundTasks if the server process is killed mid-task?
13. Name one use case where BackgroundTasks is **enough**.
14. Name one use case where you need ARQ or Celery instead.
15. In the long-running jobs pattern, what endpoint does the client poll for status?

### Exercises: Level 2

1. Add `BackgroundTasks` to log each chat request to `chat_audit.log` with timestamp, model, and first 50 chars of the last user message. Confirm the JSON response arrives before the log line is written.
2. Design JSON schemas for `POST /v1/jobs`, `GET /v1/jobs/{id}`, and `GET /v1/jobs/{id}/result`. Include field types and example payloads.
3. Sketch an ARQ worker with one task `embed_document(doc_id: str)` and show how a FastAPI route enqueues it. Explain where job status is stored.
4. Why aren't BackgroundTasks safe for payment processing alone? Describe a failure scenario and how a queue + idempotency key fixes it.
5. **Stretch:** Implement a fake async summarization endpoint that returns `202` with a `job_id`, stores status in an in-memory dict, and exposes `GET /v1/jobs/{id}` returning `pending` → `running` → `succeeded` after 3 polls.

🎉 CONGRATULATIONS ! 🎉

[<< Day 22](../22_Day_LLM_Integration/22_llm.md) | [Day 24 >>](../24_Day_Databases/24_databases.md)
