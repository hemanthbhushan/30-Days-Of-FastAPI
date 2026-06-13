<div align="center">

# ⚡ 30 Days Of FastAPI

**From your first endpoint to production AI APIs.**

Inspired by [30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python) by Asabeneh Yetayeh.

Author: This curriculum · Edition: 2026

</div>

🇵🇾 [30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python) — recommended Python foundation before or alongside this course

[Day 1 >>](01_Day_Introduction/01_introduction.md)

---

## 🧡🧡🧡 HAPPY CODING 🧡🧡🧡

---

| # Day | Topics |
|------|:------|
| 01 | [Introduction — REST, HTTP, JSON, FastAPI](01_Day_Introduction/01_introduction.md) |
| 02 | [Setup & First Run — uv, uvicorn, `/docs`](02_Day_Setup_and_First_Run/02_setup.md) |
| 03 | [Routing & Path Params](03_Day_Routing_and_Path_Params/03_routing.md) |
| 04 | [Request Bodies & Pydantic](04_Day_Request_Bodies_and_Pydantic/04_request_bodies.md) |
| 05 | [Response Models](05_Day_Response_Models/05_response_models.md) |
| 06 | [Query Params & Headers](06_Day_Query_Params_Headers/06_query_headers.md) |
| 07 | [OpenAPI & Docs](07_Day_OpenAPI_and_Docs/07_openapi.md) |
| 08 | [Project Structure & Routers](08_Day_Project_Structure_and_Routers/08_routers.md) |
| 09 | [Pydantic Advanced](09_Day_Pydantic_Advanced/09_pydantic_advanced.md) |
| 10 | [Dependency Injection](10_Day_Dependency_Injection/10_dependencies.md) |
| 11 | [Settings & Environment](11_Day_Settings_and_Environment/11_settings.md) |
| 12 | [Error Handling](12_Day_Error_Handling/12_errors.md) |
| 13 | [Middleware & CORS](13_Day_Middleware_and_CORS/13_middleware.md) |
| 14 | [Async Python](14_Day_Async_Python/14_async.md) |
| 15 | [Service Layer](15_Day_Service_Layer/15_services.md) |
| 16 | [Lifespan Events](16_Day_Lifespan_Events/16_lifespan.md) |
| 17 | [Health Checks](17_Day_Health_Checks/17_health.md) |
| 18 | [Streaming & SSE](18_Day_Streaming_SSE/18_streaming.md) |
| 19 | [File Uploads](19_Day_File_Uploads/19_uploads.md) |
| 20 | [Authentication](20_Day_Authentication/20_auth.md) |
| 21 | [Testing](21_Day_Testing/21_testing.md) |
| 22 | [LLM Integration](22_Day_LLM_Integration/22_llm.md) |
| 23 | [Background Tasks & Job Queues](23_Day_Background_Tasks/23_background.md) |
| 24 | [Databases — SQLAlchemy async, Alembic](24_Day_Databases/24_databases.md) |
| 25 | [Caching & Rate Limiting](25_Day_Caching_Rate_Limiting/25_caching.md) |
| 26 | [Logging & Observability](26_Day_Logging_Observability/26_observability.md) |
| 27 | [RAG & Vector Search](27_Day_RAG_Vector_Search/27_rag.md) |
| 28 | [Docker & Deployment](28_Day_Docker_Deployment/28_docker.md) |
| 29 | [Capstone Project](29_Day_Capstone/29_capstone.md) |
| 30 | [Conclusions & Production Checklist](30_Day_Conclusions/30_conclusions.md) |

---

## Who is this for?

| Level | What you'll get |
|-------|-----------------|
| **Beginner** | HTTP basics, first routes, Pydantic, Swagger `/docs` |
| **Intermediate** | Routers, DI, config, errors, testing, auth |
| **Experienced** | Streaming, RAG, observability, Docker, production patterns |

You learn by **reading → running → changing** code in this repo's `app/` directory.

---

## Prerequisites

1. **Python 3.12+** installed
2. **Basic Python** — functions, classes, dicts, lists ([30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python) is excellent prep)
3. **`async`/`await`** — helpful from Day 14 onward; not required on Day 1
4. **[uv](https://docs.astral.sh/uv/)** — fast Python package manager (we use it instead of pip)

```bash
# Install uv (macOS/Linux)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## Quick start

Clone or open this repo, then:

```bash
cd "/Users/h77/fastapi learning"
uv sync
uv run uvicorn app.main:app --reload
```

Open interactive docs:

```bash
open http://127.0.0.1:8000/docs
```

Test health:

```bash
curl http://127.0.0.1:8000/health
```

```json
{"status": "ok"}
```

---

## How to use this curriculum

Follow the same loop Asabeneh uses in **30 Days Of Python**:

1. **Pick one day** from the table above
2. **Read the lesson** (15–45 minutes)
3. **Open linked files** in `app/` and read the code
4. **Run the server** and experiment in Swagger UI or curl
5. **Complete exercises** — Level 1 first, then Level 2
6. **Check your work** — compare with solution hints or ask for review

### Suggested pace

| Pace | Time per day | Finish in |
|------|--------------|-----------|
| Steady | 30–60 min | 30 days |
| Weekend binge | 3–4 hours | 2–3 weekends |
| Part-time | 20 min | ~6 weeks |

### Daily practice loop

```text
Read lesson → Run server → Break things in /docs → Do exercises → Ship a small change
```

---

## Curriculum by week

### Week 1 — Foundations

HTTP, REST, JSON, your first FastAPI server, Pydantic validation, OpenAPI docs.

| Day | Topic | Repo files |
|-----|-------|------------|
| [Day 1](01_Day_Introduction/01_introduction.md) | What is FastAPI? REST & HTTP | — |
| [Day 2](02_Day_Setup_and_First_Run/02_setup.md) | Setup, uv, uvicorn, `/docs` | `app/main.py` |
| [Day 3](03_Day_Routing_and_Path_Params/03_routing.md) | Routes, path & status codes | `app/routers/health.py` |
| [Day 4](04_Day_Request_Bodies_and_Pydantic/04_request_bodies.md) | POST, JSON, Pydantic models | `app/schemas/chat.py` |
| [Day 5](05_Day_Response_Models/05_response_models.md) | `response_model`, validation | `app/schemas/chat.py` |
| [Day 6](06_Day_Query_Params_Headers/06_query_headers.md) | Query params, headers | — |
| [Day 7](07_Day_OpenAPI_and_Docs/07_openapi.md) | Swagger, ReDoc, OpenAPI | `app/main.py` |

### Week 2 — Core FastAPI

Project structure, advanced Pydantic, dependency injection, settings, errors, middleware, async.

| Day | Topic | Repo files |
|-----|-------|------------|
| [Day 8](08_Day_Project_Structure_and_Routers/08_routers.md) | `APIRouter`, project layout | `app/routers/` |
| [Day 9](09_Day_Pydantic_Advanced/09_pydantic_advanced.md) | Field, nested models, enums | `app/schemas/chat.py` |
| [Day 10](10_Day_Dependency_Injection/10_dependencies.md) | `Depends()`, DI patterns | `app/dependencies.py` |
| [Day 11](11_Day_Settings_and_Environment/11_settings.md) | `.env`, pydantic-settings | `app/config.py` |
| [Day 12](12_Day_Error_Handling/12_errors.md) | HTTPException, handlers | `app/exceptions.py` |
| [Day 13](13_Day_Middleware_and_CORS/13_middleware.md) | Middleware, CORS | `app/main.py` |
| [Day 14](14_Day_Async_Python/14_async.md) | `async`/`await`, event loop | `app/services/llm.py` |

### Week 3 — Production patterns

Service layer, lifespan, health checks, streaming, uploads, authentication.

| Day | Topic | Repo files |
|-----|-------|------------|
| [Day 15](15_Day_Service_Layer/15_services.md) | Routers vs services | `app/services/llm.py` |
| [Day 16](16_Day_Lifespan_Events/16_lifespan.md) | Startup / shutdown | `app/main.py` |
| [Day 17](17_Day_Health_Checks/17_health.md) | Liveness & readiness | `app/routers/health.py` |
| [Day 18](18_Day_Streaming_SSE/18_streaming.md) | SSE, `StreamingResponse` | `app/routers/chat.py` |
| [Day 19](19_Day_File_Uploads/19_uploads.md) | Files, forms, multipart | — |
| [Day 20](20_Day_Authentication/20_auth.md) | API keys, OAuth2, JWT | — |

### Week 4 — AI APIs & scale

Testing, LLM integration, background jobs, databases, caching, observability, RAG.

| Day | Topic | Repo files |
|-----|-------|------------|
| [Day 21](21_Day_Testing/21_testing.md) | pytest, `TestClient`, httpx | — |
| [Day 22](22_Day_LLM_Integration/22_llm.md) | OpenAI, mock mode | `app/services/llm.py` |
| [Day 23](23_Day_Background_Tasks/23_background.md) | Background tasks, queues | — |
| [Day 24](24_Day_Databases/24_databases.md) | SQLAlchemy async, sessions | — |
| [Day 25](25_Day_Caching_Rate_Limiting/25_caching.md) | Redis, slowapi | — |
| [Day 26](26_Day_Logging_Observability/26_observability.md) | structlog, metrics, tracing | — |
| [Day 27](27_Day_RAG_Vector_Search/27_rag.md) | RAG, vector DBs | — |

### Week 5 — Ship it

Docker, capstone project, conclusions.

| Day | Topic | Repo files |
|-----|-------|------------|
| [Day 28](28_Day_Docker_Deployment/28_docker.md) | Docker, CI/CD basics | `Dockerfile` (you build) |
| [Day 29](29_Day_Capstone/29_capstone.md) | End-to-end feature build | all of `app/` |
| [Day 30](30_Day_Conclusions/30_conclusions.md) | Production checklist, next steps | — |

---

## Project layout

```text
app/
├── main.py          # App factory, lifespan, exception handlers
├── config.py        # Settings from .env
├── dependencies.py  # Dependency injection
├── exceptions.py    # Custom errors
├── routers/         # HTTP layer (thin)
├── schemas/         # Pydantic request/response models
└── services/        # Business logic + external APIs

30_Days_Of_FastAPI/
├── README.md        # You are here
├── 01_Day_Introduction/
├── ...
└── 30_Day_Conclusions/
```

---

## Environment variables

Create a `.env` file in the project root (never commit secrets):

```env
APP_NAME=AI FastAPI
MOCK_LLM=true
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
```

With `MOCK_LLM=true` you can learn without an API key. Set `MOCK_LLM=false` and add a key when you're ready for live LLM calls.

---

## Resources

| Resource | URL |
|----------|-----|
| FastAPI docs | https://fastapi.tiangolo.com/ |
| Pydantic docs | https://docs.pydantic.dev/ |
| 30 Days Of Python | https://github.com/Asabeneh/30-Days-Of-Python |
| Starlette docs | https://www.starlette.io/ |
| uv docs | https://docs.astral.sh/uv/ |
| OpenAI API | https://platform.openai.com/docs |

---

## Acknowledgement

This curriculum follows the **read → exercise → celebrate** rhythm of [Asabeneh Yetayeh's 30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python). If you enjoyed this format, star both repos and keep practicing.

---

🎉 **Start with [Day 1 — Introduction](01_Day_Introduction/01_introduction.md)** — you're one day closer to shipping production AI APIs.

[Day 1 >>](01_Day_Introduction/01_introduction.md)
