<div align="center">
  <h1>30 Days Of FastAPI: Day 25 - Caching & Rate Limiting</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 24](../24_Day_Databases/24_databases.md) | [Day 26 >>](../26_Day_Logging_Observability/26_observability.md)

---

- [📘 Day 25](#-day-25)
  - [Why Cache AI Responses?](#why-cache-ai-responses)
  - [Cache Key Design](#cache-key-design)
  - [In-Memory Cache (Dev Only)](#in-memory-cache-dev-only)
  - [Redis Overview](#redis-overview)
  - [Redis Cache in FastAPI](#redis-cache-in-fastapi)
  - [TTL and Invalidation](#ttl-and-invalidation)
  - [When Not to Cache LLM Output](#when-not-to-cache-llm-output)
  - [Rate Limiting Basics](#rate-limiting-basics)
  - [slowapi Setup](#slowapi-setup)
  - [Per-Route Limits](#per-route-limits)
  - [429 Too Many Requests](#429-too-many-requests)
  - [Rate Limit Strategies](#rate-limit-strategies)
  - [LLM-Specific Limits](#llm-specific-limits)
  - [Caching + Rate Limiting Together](#caching--rate-limiting-together)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 25](#-exercises-day-25)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 25

## Why Cache AI Responses?

LLM API calls are **slow** and **expensive**. Identical requests should not hit the provider twice.

```text
Without cache:
  Request 1: "What is FastAPI?" → OpenAI ($0.001, 800ms)
  Request 2: "What is FastAPI?" → OpenAI ($0.001, 800ms)  ← wasted

With cache:
  Request 1: "What is FastAPI?" → OpenAI → store in Redis
  Request 2: "What is FastAPI?" → Redis hit (0 cost, 5ms)
```

| Benefit | Impact |
|---------|--------|
| Lower latency | Redis ~1–5ms vs LLM ~500–3000ms |
| Lower cost | No duplicate token charges |
| Provider relief | Fewer upstream rate-limit hits |
| Better UX | Instant repeat answers |

Caching is especially valuable for:

- FAQ bots with fixed answers
- `temperature=0` deterministic completions
- Embeddings (same text → same vector)

## Cache Key Design

A cache key must **uniquely identify** the inputs that affect the output.

```python
import hashlib
import json

def cache_key(messages: list, model: str, temperature: float) -> str:
    payload = json.dumps(
        {"messages": messages, "model": model, "temperature": temperature},
        sort_keys=True,
    )
    digest = hashlib.sha256(payload.encode()).hexdigest()
    return f"chat:{digest}"
```

### What to include in the key

| Field | Include? |
|-------|----------|
| Messages (roles + content) | ✅ |
| Model name | ✅ |
| Temperature | ✅ (if > 0, consider skipping cache) |
| max_tokens | ✅ |
| System prompt version | ✅ |
| User ID | ⚠️ only if responses are user-specific |
| API key / tenant | ✅ for multi-tenant isolation |

### Example keys

```text
chat:a3f8b2c1...   ← SHA-256 of normalized payload
embed:doc-42:v1    ← document ID + embedding model version
health:static      ← simple string key for static data
```

**Rule:** If changing a field would change the LLM output, it belongs in the key.

## In-Memory Cache (Dev Only)

For local development and mock mode, a dict is fine:

```python
from functools import lru_cache

# Simple TTL cache sketch
_cache: dict[str, tuple[float, str]] = {}
TTL_SECONDS = 3600

def get_cached(key: str) -> str | None:
    import time
    entry = _cache.get(key)
    if not entry:
        return None
    expires_at, value = entry
    if time.time() > expires_at:
        del _cache[key]
        return None
    return value

def set_cached(key: str, value: str) -> None:
    import time
    _cache[key] = (time.time() + TTL_SECONDS, value)
```

**Limitations:**

- Lost on restart
- Not shared across uvicorn workers
- Memory grows unbounded without eviction

Use **Redis** in any shared or production environment.

## Redis Overview

**Redis** is an in-memory data store used as cache, session store, and message broker.

```bash
# Run locally with Docker
docker run -d --name redis -p 6379:6379 redis:7-alpine
```

```bash
uv add redis
```

Connect:

```python
import redis.asyncio as redis

redis_client = redis.from_url("redis://localhost:6379/0", decode_responses=True)

# Test
await redis_client.ping()  # True
```

Common commands:

| Command | Purpose |
|---------|---------|
| `GET key` | Read value |
| `SET key value EX 3600` | Set with TTL (seconds) |
| `SETEX key 3600 value` | Set + expire |
| `DEL key` | Invalidate |
| `INCR rate:user:123` | Counter for rate limits |

## Redis Cache in FastAPI

### Lifespan — connect once

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.redis = redis.from_url(settings.redis_url)
    yield
    await app.state.redis.aclose()
```

### Dependency

```python
async def get_redis(request: Request):
    return request.app.state.redis
```

### Cache-aside pattern in LLM service

```python
class LLMService:
    async def chat(self, messages, *, model=None, temperature=0.7, redis=None):
        key = cache_key([m.model_dump() for m in messages], model or "default", temperature)

        if redis and temperature == 0.0:
            cached = await redis.get(key)
            if cached:
                return ChatResponse.model_validate_json(cached)

        response = await self._call_provider(messages, model, temperature)

        if redis and temperature == 0.0:
            await redis.setex(key, 3600, response.model_dump_json())

        return response
```

### Cache hit vs miss logs

```text
cache_hit   key=chat:a3f8... latency_ms=4
cache_miss  key=chat:a3f8... latency_ms=920
```

## TTL and Invalidation

**TTL** (Time To Live) expires cache entries automatically.

```python
await redis.setex("chat:abc123", 3600, json_response)  # 1 hour
```

| Content type | Suggested TTL |
|--------------|---------------|
| Embeddings | 7–30 days (immutable for same model) |
| Chat (temp=0) | 1–24 hours |
| Health/config | 60 seconds |
| User profile | 5–15 minutes |

### Invalidation strategies

```text
1. TTL expiry         — automatic, simplest
2. Key delete         — on data update (DEL chat:user:5:*)
3. Version prefix     — chat:v2:... bump version on prompt change
4. No cache           — when output must always be fresh
```

When you update the system prompt, bump a version in the cache key:

```python
PROMPT_VERSION = "v3"
key = f"chat:{PROMPT_VERSION}:{digest}"
```

Old keys expire naturally via TTL.

## When Not to Cache LLM Output

| Situation | Cache? |
|-----------|--------|
| `temperature=0`, identical messages | ✅ |
| `temperature > 0` (randomness) | ❌ |
| User-specific personalized answers | ⚠️ careful |
| Streaming responses | ❌ (stream is live) |
| Real-time data ("weather now") | ❌ |
| Tool/function calling with side effects | ❌ |

```python
if temperature > 0:
    # Non-deterministic — skip cache
    return await self._call_provider(...)
```

**Golden rule:** Only cache when the same inputs **guarantee** the same acceptable output.

## Rate Limiting Basics

Rate limiting protects:

- Your **LLM budget** (each request costs money)
- Your **server** (CPU, connections)
- Your **users** (fair quotas)
- Upstream **provider limits** (OpenAI TPM/RPM)

```text
User sends 500 requests/minute
         │
         ▼
   Rate limiter: allow 10/minute
         │
         ├── requests 1–10  → pass through
         └── request 11   → 429 Too Many Requests
```

Without rate limits, one abusive client can exhaust your API key quota in minutes.

## slowapi Setup

**slowapi** integrates rate limiting with FastAPI/Starlette.

```bash
uv add slowapi
```

```python
# app/main.py
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
```

### key_func options

```python
# By IP (public APIs)
get_remote_address

# By API key header
def get_api_key(request: Request):
    return request.headers.get("X-API-Key", "anonymous")

limiter = Limiter(key_func=get_api_key)
```

## Per-Route Limits

**Important:** slowapi requires `Request` in the endpoint signature.

```python
from fastapi import Request

@router.post("/completions")
@limiter.limit("10/minute")
async def create_chat_completion(
    request: Request,
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
):
    return await service.chat(body.messages)
```

### Tiered limits

```python
@router.get("/health")
@limiter.limit("100/minute")
async def health(request: Request):
    return {"status": "ok"}

@router.post("/completions")
@limiter.limit("10/minute")
async def chat(request: Request, body: ChatRequest):
    ...
```

### Multiple limits

```python
@limiter.limit("10/minute")
@limiter.limit("100/hour")
async def expensive_endpoint(request: Request):
    ...
```

## 429 Too Many Requests

When the limit is exceeded, slowapi raises `RateLimitExceeded`. The handler returns:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 42

{"error": "Rate limit exceeded: 10 per 1 minute"}
```

### Custom 429 handler

```python
from fastapi.responses import JSONResponse

@app.exception_handler(RateLimitExceeded)
async def rate_limit_handler(request: Request, exc: RateLimitExceeded):
    return JSONResponse(
        status_code=429,
        content={"detail": "Too many requests. Please slow down."},
        headers={"Retry-After": "60"},
    )
```

### Client behavior

Clients should read `Retry-After` (seconds) and back off:

```python
import asyncio
import httpx

async def call_with_backoff():
    async with httpx.AsyncClient() as client:
        for attempt in range(3):
            r = await client.post("/v1/chat/completions", json={...})
            if r.status_code != 429:
                return r.json()
            wait = int(r.headers.get("Retry-After", 60))
            await asyncio.sleep(wait)
```

## Rate Limit Strategies

| Strategy | Key | Use case |
|----------|-----|----------|
| Fixed window | IP address | Public demo API |
| Per API key | `X-API-Key` | B2B SaaS tiers |
| Per user ID | JWT `sub` | Logged-in apps |
| Per endpoint | path + key | Expensive vs cheap routes |
| Token bucket | Redis INCR | Smooth burst handling |

### Redis-backed limits (sketch)

For multi-worker deployments, store counters in Redis — not in memory:

```python
async def is_rate_limited(redis, key: str, limit: int, window: int) -> bool:
    count = await redis.incr(key)
    if count == 1:
        await redis.expire(key, window)
    return count > limit
```

Each uvicorn worker shares the same Redis counter.

## LLM-Specific Limits

Beyond HTTP rate limits, enforce **business rules**:

### Schema validation

```python
class ChatRequest(BaseModel):
    max_tokens: int = Field(default=512, le=4096)
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)
```

### Daily token budget (sketch)

```python
async def check_daily_budget(redis, user_id: str, tokens: int, cap: int = 100_000):
    key = f"tokens:{user_id}:{date.today()}"
    used = int(await redis.get(key) or 0)
    if used + tokens > cap:
        raise HTTPException(429, "Daily token limit exceeded")
    await redis.incrby(key, tokens)
    await redis.expire(key, 86400)
```

### Provider-side limits

OpenAI enforces **TPM** (tokens per minute) and **RPM** (requests per minute). Your cache reduces pressure on both.

## Caching + Rate Limiting Together

```text
Request
   │
   ▼
Rate limit check ──429──► stop
   │ pass
   ▼
Cache lookup ──hit──► return cached (fast, free)
   │ miss
   ▼
LLM call → store cache → return
```

Order matters: **rate limit first** (cheap), **cache second**, **LLM last** (expensive).

```python
@router.post("/completions")
@limiter.limit("10/minute")
async def create_chat_completion(
    request: Request,
    body: ChatRequest,
    redis=Depends(get_redis),
    service: LLMService = Depends(llm_service),
):
    return await service.chat(body.messages, redis=redis, temperature=body.temperature)
```

## Common Mistakes

### Mistake 1 — Caching at temperature 0.7

Users get the **same** "random" answer repeatedly — confusing and wrong.

### Mistake 2 — In-memory rate limits with multiple workers

Each worker has its own counter — effective limit is `N × limit`. Use Redis.

### Mistake 3 — Forgetting `Request` in limited routes

slowapi silently fails or throws without `request: Request` in signature.

### Mistake 4 — Cache keys missing model name

Switch models but serve stale wrong-model responses.

### Mistake 5 — No TTL

Redis fills up; stale answers live forever.

🌕 You have learned Redis caching and rate limiting with slowapi. Tomorrow you make your API observable with structured logs and metrics. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 25

### Exercises: Level 1

1. Name two reasons to cache LLM responses.
2. What hash function is commonly used to build compact cache keys?
3. What three fields belong in a chat cache key at minimum?
4. When should you **not** cache an LLM response?
5. What does TTL stand for?
6. What Redis command sets a key with a 1-hour expiry?
7. What HTTP status code means "rate limit exceeded"?
8. What response header tells the client how long to wait?
9. What package adds rate limiting to FastAPI in this lesson?
10. Why must `request: Request` appear in a slowapi-limited route?
11. Why is in-memory caching insufficient with multiple uvicorn workers?
12. What is the cache-aside pattern in one sentence?
13. Name one rate limit key strategy for a B2B API with API keys.
14. Why rate-limit **before** checking cache?
15. What happens to cache entries when `temperature > 0` in our sketch?

### Exercises: Level 2

1. Implement `cache_key(messages, model, temperature)` returning a SHA-256 hex string. Test two identical inputs produce the same key.
2. Add an in-memory dict cache to mock LLM mode only — return cached fake responses when `temperature=0`.
3. Wire slowapi with `@limiter.limit("5/minute")` on the chat endpoint. Trigger 429 with a loop of curl requests.
4. Write a custom 429 handler that returns JSON `{"detail": "..."}` and `Retry-After: 60`.
5. **Stretch:** Connect Redis in lifespan, cache real mock responses with `setex` TTL 3600, and log cache hit vs miss with structured fields.

🎉 CONGRATULATIONS ! 🎉

[<< Day 24](../24_Day_Databases/24_databases.md) | [Day 26 >>](../26_Day_Logging_Observability/26_observability.md)
