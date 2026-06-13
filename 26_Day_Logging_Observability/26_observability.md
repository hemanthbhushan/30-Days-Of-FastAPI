<div align="center">
  <h1>30 Days Of FastAPI: Day 26 - Logging & Observability</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 25](../25_Day_Caching_Rate_Limiting/25_caching.md) | [Day 27 >>](../27_Day_RAG_Vector_Search/27_rag.md)

---

- [📘 Day 26](#-day-26)
  - [Why Observability Matters](#why-observability-matters)
  - [Logs vs Metrics vs Traces](#logs-vs-metrics-vs-traces)
  - [Problems with print()](#problems-with-print)
  - [Structured Logging with structlog](#structured-logging-with-structlog)
  - [JSON Log Output](#json-log-output)
  - [Request ID Middleware](#request-id-middleware)
  - [Logging in Routes and Services](#logging-in-routes-and-services)
  - [What to Log for AI APIs](#what-to-log-for-ai-apis)
  - [What NOT to Log](#what-not-to-log)
  - [Prometheus Metrics](#prometheus-metrics)
  - [Custom LLM Metrics](#custom-llm-metrics)
  - [OpenTelemetry Tracing](#opentelemetry-tracing)
  - [Health and Metrics Endpoints](#health-and-metrics-endpoints)
  - [Alerts and SLOs](#alerts-and-slos)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 26](#-exercises-day-26)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 26

## Why Observability Matters

When your AI API breaks at 3 AM, you need answers fast:

- Which endpoint failed?
- Was it OpenAI or your code?
- One user or everyone?
- How slow was the LLM call?

**Observability** = logs + metrics + traces that let you **understand production behavior** without redeploying debug prints.

```text
User report: "Chat is slow"

Without observability:
  🤷 "Maybe OpenAI? Maybe us?"

With observability:
  📊 p95 latency on /completions jumped from 800ms → 4.2s
  📋 logs show llm_call duration_ms=3800, provider=openai
  🔍 trace shows DNS delay to api.openai.com
```

Production AI APIs fail in **new ways** — provider timeouts, token limits, rate limits, hallucination-related support tickets. You need data.

## Logs vs Metrics vs Traces

| Pillar | What it is | Example question |
|--------|------------|------------------|
| **Logs** | Discrete events with context | "Why did job abc123 fail?" |
| **Metrics** | Aggregated numbers over time | "What is p95 latency this hour?" |
| **Traces** | Request waterfall across services | "Where did those 3 seconds go?" |

```text
One chat request:

Trace (waterfall):
  HTTP POST /completions     3200ms
    ├── auth middleware        2ms
    ├── rate limit check       1ms
    ├── LLMService.chat     3100ms
    │     └── openai API call 3050ms
    └── serialize response     5ms

Log (events):
  {"event": "request_started", "request_id": "r1", "path": "/completions"}
  {"event": "llm_call_finished", "request_id": "r1", "tokens": 142, "duration_ms": 3050}

Metric (aggregates):
  http_requests_total{path="/completions", status="200"} +1
  llm_tokens_total{model="gpt-4o-mini"} +142
```

Use **all three**. Logs for debugging one request; metrics for dashboards; traces for latency analysis.

## Problems with print()

```python
print(f"User asked: {question}")  # ❌ production anti-pattern
```

| Problem | Why it hurts |
|---------|--------------|
| No structure | Can't filter `model=gpt-4o` in Datadog |
| No levels | INFO and ERROR look the same |
| No timestamps | Unless you add them manually |
| No request correlation | 1000 concurrent prints = chaos |
| stdout mixing | Access logs + app logs interleaved |

**Structured logging** outputs machine-readable JSON:

```json
{"event": "chat_completion", "level": "info", "model": "gpt-4o-mini", "tokens": 42, "request_id": "abc-123", "timestamp": "2026-06-13T10:00:00Z"}
```

Search: `request_id:abc-123` → see every log line for that request.

## Structured Logging with structlog

```bash
uv add structlog
```

### Basic setup

```python
import structlog

structlog.configure(
    processors=[
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer(),
    ],
)

logger = structlog.get_logger()
```

### Logging events

```python
logger.info("chat_completion", model="gpt-4o-mini", tokens=42, user_id="u1")
logger.warning("cache_miss", key="chat:a3f8...")
logger.error("llm_provider_error", error_type="TimeoutError", duration_ms=30000)
```

**Output:**

```json
{"event": "chat_completion", "level": "info", "model": "gpt-4o-mini", "tokens": 42, "user_id": "u1", "timestamp": "2026-06-13T10:00:00.000Z"}
```

### Bind context for a request

```python
log = logger.bind(request_id=request_id, path="/v1/chat/completions")
log.info("request_started")
log.info("llm_call_finished", duration_ms=320)
# Every line includes request_id and path automatically
```

## JSON Log Output

Production log aggregators (Datadog, Grafana Loki, AWS CloudWatch, Google Cloud Logging) ingest JSON.

### Dev vs prod configuration

```python
import sys

def configure_logging(*, json_logs: bool = False):
    processors = [
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.contextvars.merge_contextvars,
    ]
    if json_logs:
        processors.append(structlog.processors.JSONRenderer())
    else:
        processors.append(structlog.dev.ConsoleRenderer())

    structlog.configure(processors=processors)
```

```env
# .env
LOG_JSON=true   # production
LOG_JSON=false  # local dev (pretty colors)
```

**Dev output (ConsoleRenderer):**

```text
2026-06-13T10:00:00 [info     ] chat_completion    model=gpt-4o-mini tokens=42
```

**Prod output (JSONRenderer):**

```json
{"event": "chat_completion", "level": "info", "model": "gpt-4o-mini", "tokens": 42, "timestamp": "2026-06-13T10:00:00.000Z"}
```

## Request ID Middleware

Every request gets a unique ID — propagated through logs and response headers.

```python
import uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(request_id=request_id)

        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

Register in `app/main.py`:

```python
app.add_middleware(RequestIDMiddleware)
```

### Client sends ID (optional)

```bash
curl -H "X-Request-ID: my-trace-42" http://127.0.0.1:8000/v1/chat/completions
```

All server logs include `request_id: my-trace-42`. Response header echoes it back.

### Correlation across services

```text
Frontend → API (X-Request-ID: abc)
              → OpenAI (pass as metadata or log separately)
              → Worker (enqueue job with request_id field)
```

When a user complains, search logs by one ID — see the full story.

## Logging in Routes and Services

**Routers** log HTTP-level events. **Services** log business events.

```python
# app/routers/chat.py
@router.post("/completions")
async def create_chat_completion(body: ChatRequest, service: LLMService = Depends(...)):
    logger.info("chat_request_received", message_count=len(body.messages))
    response = await service.chat(body.messages)
    logger.info("chat_request_completed", tokens=response.usage_tokens)
    return response
```

```python
# app/services/llm.py
async def chat(self, messages, ...):
    logger.info("llm_call_started", model=resolved_model)
    start = time.perf_counter()
    try:
        result = await self._client.chat.completions.create(...)
    except Exception as exc:
        logger.error("llm_call_failed", error=str(exc), duration_ms=...)
        raise LLMServiceError(str(exc)) from exc
    duration_ms = (time.perf_counter() - start) * 1000
    logger.info("llm_call_finished", duration_ms=duration_ms, tokens=...)
    return response
```

### Lifespan logging

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("app_starting", app_name=settings.app_name)
    yield
    logger.info("app_shutting_down")
```

**Output:**

```json
{"event": "app_starting", "app_name": "AI FastAPI", "level": "info", ...}
{"event": "app_shutting_down", "level": "info", ...}
```

## What to Log for AI APIs

| Field | Why |
|-------|-----|
| `request_id` | Correlate all events |
| `model` | Cost and performance by model |
| `prompt_tokens` / `completion_tokens` | Billing, capacity planning |
| `duration_ms` | Latency SLOs |
| `status_code` | Error rates |
| `cache_hit` (bool) | Cache effectiveness |
| `user_id` (hashed) | Per-user debugging |
| `error_type` | Classify failures |

### Example structured log sequence

```json
{"event": "request_started", "method": "POST", "path": "/v1/chat/completions", "request_id": "r1"}
{"event": "llm_call_started", "model": "gpt-4o-mini", "request_id": "r1"}
{"event": "llm_call_finished", "duration_ms": 892, "prompt_tokens": 120, "completion_tokens": 45, "request_id": "r1"}
{"event": "request_completed", "status_code": 200, "duration_ms": 910, "request_id": "r1"}
```

## What NOT to Log

| ❌ Never log | Why |
|-------------|-----|
| Full API keys | Credential leak |
| Raw passwords | Security |
| Full user prompts (prod) | PII, GDPR |
| Full LLM responses (prod) | PII, secrets in output |
| Credit card numbers | PCI compliance |
| Provider error bodies with secrets | May contain keys |

### Safer alternatives

```python
# ❌
logger.info("user_message", content=body.messages[-1].content)

# ✅
logger.info("user_message", content_length=len(body.messages[-1].content), role="user")
```

```python
# ❌
logger.error("openai_error", body=exc.response.text)

# ✅
logger.error("openai_error", status_code=exc.status_code, error_type=type(exc).__name__)
```

In **development**, verbose logging is fine. In **production**, log metadata — not content.

## Prometheus Metrics

**Prometheus** scrapes numeric metrics from your `/metrics` endpoint.

```bash
uv add prometheus-fastapi-instrumentator
```

### Setup

```python
from prometheus_fastapi_instrumentator import Instrumentator

@app.on_event("startup")
def setup_metrics():
    Instrumentator().instrument(app).expose(app, endpoint="/metrics")
```

Or with lifespan:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    Instrumentator().instrument(app).expose(app)
    yield
```

### Default metrics

```text
http_requests_total{handler="/v1/chat/completions", method="POST", status="200"} 1523
http_request_duration_seconds_bucket{handler="/v1/chat/completions", le="1.0"} 1400
```

Scrape with Prometheus or Grafana. Build dashboards for:

- Request rate (RPS)
- Error rate (4xx, 5xx)
- Latency histogram (p50, p95, p99)

## Custom LLM Metrics

Default HTTP metrics don't capture token usage. Add custom counters:

```python
from prometheus_client import Counter, Histogram

LLM_TOKENS = Counter(
    "llm_tokens_total",
    "Total LLM tokens used",
    ["model", "type"],  # type = prompt | completion
)

LLM_LATENCY = Histogram(
    "llm_call_duration_seconds",
    "LLM provider call duration",
    ["model"],
)

# In LLMService.chat after successful call:
LLM_TOKENS.labels(model=resolved_model, type="prompt").inc(prompt_tokens)
LLM_TOKENS.labels(model=resolved_model, type="completion").inc(completion_tokens)
LLM_LATENCY.labels(model=resolved_model).observe(duration_seconds)
```

**Grafana query example:**

```promql
rate(llm_tokens_total[5m])
histogram_quantile(0.95, rate(llm_call_duration_seconds_bucket[5m]))
```

## OpenTelemetry Tracing

**Traces** show a waterfall of spans — HTTP → service → external API.

```bash
uv add opentelemetry-api opentelemetry-sdk opentelemetry-instrumentation-fastapi
```

### Sketch

```python
from opentelemetry import trace
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

tracer = trace.get_tracer(__name__)

FastAPIInstrumentor.instrument_app(app)

# Manual span in service
async def chat(self, messages):
    with tracer.start_as_current_span("llm.chat") as span:
        span.set_attribute("llm.model", resolved_model)
        response = await self._client.chat.completions.create(...)
        span.set_attribute("llm.tokens", total_tokens)
        return response
```

**Trace view (Jaeger / Datadog):**

```text
POST /v1/chat/completions  [910ms]
  ├── middleware.auth       [2ms]
  ├── LLMService.chat       [892ms]
  │     └── openai.request  [885ms]
  └── serialize             [5ms]
```

Export traces to Jaeger, Honeycomb, or Datadog APM.

## Health and Metrics Endpoints

| Endpoint | Purpose | K8s probe |
|----------|---------|-----------|
| `/health` | Process alive | Liveness |
| `/ready` | Dependencies OK | Readiness |
| `/metrics` | Prometheus scrape | — |

```python
@router.get("/health")
async def health():
    return {"status": "ok"}

@router.get("/ready")
async def ready(db: AsyncSession = Depends(get_db), redis=Depends(get_redis)):
    await db.execute(text("SELECT 1"))
    await redis.ping()
    return {"status": "ready", "database": "ok", "redis": "ok"}
```

```bash
curl http://127.0.0.1:8000/metrics
```

```text
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{handler="/health",method="GET",status="200"} 42.0
```

**Do not** expose `/metrics` publicly without auth — it reveals internal paths and traffic patterns.

## Alerts and SLOs

Define **SLOs** (Service Level Objectives) and alert when breached.

| SLO | Target | Alert if |
|-----|--------|----------|
| Availability | 99.9% | 5xx rate > 0.1% for 5 min |
| Latency p95 | < 2s | p95 > 3s for 10 min |
| LLM error rate | < 2% | 502 from provider > 5% |
| Token budget | < $100/day | daily cost > $80 |

### Example alert rule (Prometheus)

```yaml
- alert: HighLLMErrorRate
  expr: rate(http_requests_total{status="502"}[5m]) / rate(http_requests_total[5m]) > 0.05
  for: 5m
  annotations:
    summary: "LLM upstream errors above 5%"
```

When this fires, your on-call checks logs filtered by `error_type=LLMServiceError` and traces for slow OpenAI spans.

## Common Mistakes

### Mistake 1 — Logging full prompts in production

GDPR violation and security risk if prompts contain secrets.

### Mistake 2 — No request ID

Impossible to correlate 50 log lines from one user click.

### Mistake 3 — Metrics without labels

`llm_tokens_total` without `model` label — can't compare gpt-4o vs gpt-4o-mini cost.

### Mistake 4 — Exposing /metrics on public internet

Attackers learn your traffic patterns. Protect with network policy or auth.

### Mistake 5 — Only logging errors

Info logs (`llm_call_finished`) are essential for latency and cost analysis — not just failures.

🌕 You have learned structured logging, request IDs, metrics, and tracing. Tomorrow you build RAG with vector search. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 26

### Exercises: Level 1

1. Name the three pillars of observability.
2. Why is `print()` insufficient for production APIs?
3. What package does this lesson use for structured logging?
4. What header carries a client-supplied request ID?
5. What response header should echo the request ID back?
6. Name five fields you'd log for each chat completion.
7. Name three things you must **not** log in production.
8. What endpoint does Prometheus scrape?
9. What is the difference between `/health` and `/ready`?
10. What HTTP status spike might indicate LLM provider failure?
11. What does `logger.bind(request_id=...)` do?
12. What is p95 latency?
13. Why add custom `llm_tokens_total` metrics beyond default HTTP metrics?
14. What tool visualizes trace waterfalls?
15. What SLO might you set for chat API p95 latency?

### Exercises: Level 2

1. Replace lifespan `print` statements with structlog JSON logs including `app_name` and `environment`.
2. Add `RequestIDMiddleware` — verify `X-Request-ID` appears in response headers and all logs for one curl request.
3. Add middleware that logs `method`, `path`, `status_code`, and `duration_ms` for every request.
4. Define a Prometheus alert: fire when 502 rate exceeds 5% for 5 minutes. Write the PromQL expression and explain what you'd check first.
5. **Stretch:** Instrument `LLMService.chat` with a manual OpenTelemetry span setting `llm.model` and `llm.tokens` attributes; view the trace in Jaeger or console exporter.

🎉 CONGRATULATIONS ! 🎉

[<< Day 25](../25_Day_Caching_Rate_Limiting/25_caching.md) | [Day 27 >>](../27_Day_RAG_Vector_Search/27_rag.md)
