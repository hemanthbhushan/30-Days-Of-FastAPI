<div align="center">
  <h1>30 Days Of FastAPI: Day 29 - Capstone Project</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 28](../28_Day_Docker_Deployment/28_docker.md) | [Day 30 >>](../30_Day_Conclusions/30_conclusions.md)

---

- [📘 Day 29](#-day-29)
  - [Capstone Goal](#capstone-goal)
  - [Track A — Conversation History API](#track-a--conversation-history-api)
  - [Track B — RAG Document Q&A](#track-b--rag-document-qa)
  - [Track C — Production Hardening Pass](#track-c--production-hardening-pass)
  - [Architecture Checklist](#architecture-checklist)
  - [Layer-by-Layer Guide](#layer-by-layer-guide)
  - [Definition of Done](#definition-of-done)
  - [Suggested Timeline](#suggested-timeline)
  - [Testing Strategy](#testing-strategy)
  - [Code Review Questions](#code-review-questions)
  - [Demo and Documentation](#demo-and-documentation)
  - [Common Pitfalls](#common-pitfalls)
  - [💻 Exercises: Day 29](#-exercises-day-29)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 29

## Capstone Goal

Today you stop following tutorials and **ship one complete feature** using everything from Days 1–28.

You will:

1. Pick **one** capstone track
2. Design schemas and endpoints
3. Implement routers → services → database (if needed)
4. Write tests
5. Document and demo your work

```text
Days 1–28 = learning pieces
Day 29    = assemble them into something real
Day 30    = reflect and plan what's next
```

This is your **portfolio piece**. A recruiter or teammate should be able to clone your repo, read your README section, run curl commands, and see a working feature.

## Track A — Conversation History API

Build a **persistent chat** API — conversations and messages stored in a database.

### Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/v1/conversations` | Create a new session |
| `GET` | `/v1/conversations` | List user's conversations |
| `GET` | `/v1/conversations/{id}` | Get conversation + messages |
| `POST` | `/v1/conversations/{id}/messages` | Send message, get LLM reply |
| `DELETE` | `/v1/conversations/{id}` | Delete conversation |

### Request/response sketch

```bash
# Create conversation
curl -X POST http://127.0.0.1:8000/v1/conversations \
  -H "Content-Type: application/json" \
  -d '{"title": "FastAPI help", "user_id": "u1"}'
```

```json
{"id": 1, "title": "FastAPI help", "user_id": "u1", "created_at": "2026-06-13T10:00:00Z"}
```

```bash
# Send message
curl -X POST http://127.0.0.1:8000/v1/conversations/1/messages \
  -H "Content-Type: application/json" \
  -d '{"content": "What is Depends()?"}'
```

```json
{
  "user_message": {"role": "user", "content": "What is Depends()?"},
  "assistant_message": {"role": "assistant", "content": "Depends() is FastAPI's dependency injection..."}
}
```

### Requirements

- SQLite or PostgreSQL + SQLAlchemy async (Day 24)
- Pydantic schemas separate from ORM models
- `404` when conversation doesn't exist
- Tests: create conversation, send message, get 404 for missing ID
- Optional: persist full message history for multi-turn context

### Service layer sketch

```python
class ConversationService:
    async def create(self, db, body: ConversationCreate) -> Conversation: ...
    async def add_message(self, db, conv_id: int, content: str, llm: LLMService) -> MessagePair: ...
    async def get_with_messages(self, db, conv_id: int) -> Conversation: ...
```

## Track B — RAG Document Q&A

Build a **document Q&A** API — upload docs, ask questions, get grounded answers.

### Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/v1/documents` | Upload text/PDF |
| `GET` | `/v1/documents` | List documents |
| `GET` | `/v1/documents/{id}` | Document status |
| `POST` | `/v1/ask` | Question → retrieval → answer + sources |
| `POST` | `/v1/ask/stream` | Streaming answer (optional) |

### Flow

```text
POST /documents (file upload)
    → save file metadata
    → background job: chunk + embed (mock embeddings OK)
    → status: processing → ready

POST /ask {"question": "..."}
    → retrieval.search(question, top_k=5)
    → LLM with context
    → {"answer": "...", "sources": [...]}
```

### Requirements

- Background task or fake job for ingestion (Day 23)
- Mock `RetrievalService` is fine for learning — real embeddings optional
- Strict system prompt: answer only from context (Day 27)
- Return `sources` in response
- Tests: ask with mock chunks, 404 when no docs indexed

### Mock embeddings shortcut

```python
class MockRetrievalService:
    async def search(self, question: str, k: int = 5) -> list[RetrievedChunk]:
        return [
            RetrievedChunk(
                document_id="doc-1",
                content="Refunds accepted within 30 days.",
                score=0.95,
            ),
        ]
```

Swap for real OpenAI embeddings + Chroma/pgvector when ready.

## Track C — Production Hardening Pass

Take the **existing** `app/` and harden it for production — no new feature, but make it deploy-ready.

### Checklist

| Area | Task |
|------|------|
| Auth | API key on all `/v1/*` routes |
| Rate limiting | 10 req/min on `/v1/chat/completions` |
| Logging | structlog + request ID middleware |
| Metrics | Prometheus `/metrics` endpoint |
| Health | `/ready` checks DB or Redis |
| Tests | pytest suite with ≥5 tests |
| Docker | Working `Dockerfile` + `docker-compose.yml` |
| Config | All secrets from `.env`, none in code |

### API key auth sketch

```python
async def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key != settings.api_key:
        raise HTTPException(401, "Invalid API key")

router = APIRouter(prefix="/v1", dependencies=[Depends(verify_api_key)])
```

```bash
curl -H "X-API-Key: dev-secret-key" http://127.0.0.1:8000/v1/chat/completions ...
```

### Expected test coverage

```text
tests/
├── test_health.py       # GET /health, /ready
├── test_chat.py         # mock LLM completion
├── test_auth.py         # 401 without key
├── test_rate_limit.py   # 429 after limit
└── test_errors.py       # 422 validation
```

This track proves you can **operate** an API, not just build endpoints.

## Architecture Checklist

Every track must follow the layered architecture from this curriculum:

```text
✅ routers/       — thin HTTP; no business logic
✅ schemas/       — Pydantic request/response contracts
✅ services/      — business logic, LLM, retrieval
✅ dependencies.py — DI wiring
✅ config.py      — env settings (pydantic-settings)
✅ exceptions.py  — domain errors → HTTP mapping
✅ models/        — SQLAlchemy (if persistence needed)
✅ tests/         — automated checks
```

### Anti-patterns to avoid

```python
# ❌ LLM call directly in router
@router.post("/chat")
async def chat(body: ChatRequest):
    client = AsyncOpenAI(...)
    return await client.chat.completions.create(...)

# ✅ Router delegates to service
@router.post("/chat")
async def chat(body: ChatRequest, service: LLMService = Depends(llm_service)):
    return await service.chat(body.messages)
```

```python
# ❌ SQLAlchemy model as response
@router.get("/users/{id}")
async def get_user(id: int, db=Depends(get_db)):
    return await db.get(User, id)  # exposes internal fields

# ✅ Explicit response schema
@router.get("/users/{id}", response_model=UserResponse)
async def get_user(id: int, db=Depends(get_db)):
    user = await db.get(User, id)
    if not user:
        raise HTTPException(404)
    return user
```

## Layer-by-Layer Guide

### Phase 1 — Schemas (30 min)

Define Pydantic models first — they are your API contract.

```python
# schemas/conversation.py
class ConversationCreate(BaseModel):
    title: str = "New chat"
    user_id: str

class MessageCreate(BaseModel):
    content: str = Field(min_length=1, max_length=32000)

class ConversationDetail(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    messages: list[MessageResponse]
```

Open `/docs` — you should see accurate request/response shapes before writing logic.

### Phase 2 — Service (1–2 hours)

Implement business logic testable without HTTP:

```python
class ConversationService:
    async def add_message(self, db, conv_id, content, llm):
        conv = await db.get(Conversation, conv_id)
        if not conv:
            raise ConversationNotFound(conv_id)

        user_msg = Message(conversation_id=conv_id, role="user", content=content)
        db.add(user_msg)

        history = await self._load_history(db, conv_id)
        response = await llm.chat(history + [ChatMessage(role="user", content=content)])

        assistant_msg = Message(conversation_id=conv_id, role="assistant", content=response.content)
        db.add(assistant_msg)
        return MessagePair(user=user_msg, assistant=assistant_msg)
```

### Phase 3 — Router (30 min)

Thin HTTP layer:

```python
@router.post("/conversations/{conv_id}/messages")
async def send_message(
    conv_id: int,
    body: MessageCreate,
    db: AsyncSession = Depends(get_db),
    service: ConversationService = Depends(get_conversation_service),
    llm: LLMService = Depends(llm_service),
):
    try:
        return await service.add_message(db, conv_id, body.content, llm)
    except ConversationNotFound:
        raise HTTPException(404, f"Conversation {conv_id} not found")
```

### Phase 4 — Tests (1 hour)

```python
def test_create_conversation(client):
    r = client.post("/v1/conversations", json={"title": "Test", "user_id": "u1"})
    assert r.status_code == 201
    assert r.json()["title"] == "Test"

def test_send_message_404(client):
    r = client.post("/v1/conversations/999/messages", json={"content": "Hi"})
    assert r.status_code == 404
```

### Phase 5 — Polish (1 hour)

- Structured logging on key events
- Error handlers for domain exceptions
- README section with curl examples

## Definition of Done

Your capstone is **done** when every row passes:

| Criteria | Required | How to verify |
|----------|----------|---------------|
| Runs locally | ✅ | `uv run uvicorn app.main:app` |
| Documented in `/docs` | ✅ | Open Swagger UI |
| ≥3 tests passing | ✅ | `uv run pytest` |
| No secrets in code | ✅ | grep for `sk-`, passwords |
| README section | ✅ | "Capstone" heading with usage |
| Correct status codes | ✅ | 201 create, 404 missing, 422 invalid |
| Layered architecture | ✅ | No LLM calls in routers |

### Optional stretch goals

- Docker Compose with Postgres
- Rate limiting on expensive routes
- Streaming endpoint
- Alembic migration for new tables

## Suggested Timeline

| Phase | Time | Output |
|-------|------|--------|
| Spec + schemas | 45 min | Pydantic models, endpoint list |
| Models + DB (Track A/B) | 1 h | SQLAlchemy + migration |
| Service layer | 1.5 h | Testable business logic |
| Routers + wire up | 45 min | Working `/docs` |
| Tests | 1 h | ≥3 passing tests |
| Polish + README | 45 min | Logging, errors, docs |
| Demo | 30 min | curl script or screen recording |

**Total: ~6 hours** — split across two sessions if needed.

## Testing Strategy

### Minimum tests (all tracks)

```python
# 1. Happy path
def test_main_flow(client): ...

# 2. Not found
def test_404(client): ...

# 3. Validation error
def test_422_invalid_body(client): ...
```

### Track-specific tests

| Track | Extra tests |
|-------|-------------|
| A | Multi-turn history, list conversations |
| B | Ask returns sources, empty corpus handling |
| C | 401 without API key, 429 rate limit |

### Test LLM without cost

Use `MOCK_LLM=true` in test settings:

```python
@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c
```

Mock mode returns instant fake completions — tests stay fast and free.

## Code Review Questions

Before you call it done, ask yourself:

1. **Can I test the service without HTTP?** — If not, logic is stuck in routers.
2. **What happens when the LLM provider is down?** — Should return 502 with safe message, not stack trace.
3. **What returns 422 vs 404 vs 502?**
   - `422` — invalid request body (Pydantic)
   - `404` — resource not found (conversation, document)
   - `502` — upstream LLM failure
4. **Would this survive 100 concurrent users?** — Workers, Redis cache, connection pool sizing.
5. **Are secrets in `.env` only?** — grep the codebase.
6. **Does `/docs` match actual behavior?** — response models accurate?

## Demo and Documentation

### README section template

```markdown
## Capstone: Conversation History API

### Setup
uv sync && uv run uvicorn app.main:app --reload

### Create a conversation
curl -X POST http://127.0.0.1:8000/v1/conversations ...

### Send a message
curl -X POST http://127.0.0.1:8000/v1/conversations/1/messages ...
```

### Demo options

| Format | When |
|--------|------|
| curl script (`demo.sh`) | Quick, reproducible |
| Screen recording | Portfolio, interviews |
| Swagger UI walkthrough | Internal demos |

```bash
#!/bin/bash
# demo.sh
set -e
BASE=http://127.0.0.1:8000
CONV=$(curl -s -X POST $BASE/v1/conversations -H "Content-Type: application/json" \
  -d '{"title":"Demo","user_id":"demo"}' | jq -r .id)
curl -s -X POST $BASE/v1/conversations/$CONV/messages \
  -H "Content-Type: application/json" \
  -d '{"content":"Hello!"}' | jq .
```

## Common Pitfalls

### Pitfall 1 — Skipping the service layer

All logic in the router → untestable, messy.

### Pitfall 2 — No tests

"It works in Swagger" is not done.

### Pitfall 3 — Returning ORM objects without schemas

Leaks internal fields, breaks when models change.

### Pitfall 4 — Forgetting 404 handling

`db.get()` returns `None` — always check.

### Pitfall 5 — Scope creep

Pick **one** track. Ship it. Improve later.

🌕 This is your portfolio piece. Pick a track, follow the checklist, and ship it today. Tomorrow we wrap up with conclusions and your production checklist.

---

## 💻 Exercises: Day 29

### Exercises: Level 1

1. What are the three capstone tracks?
2. Name four required endpoints for Track A.
3. What does Track B's `POST /v1/ask` return besides the answer?
4. Name five items on the production hardening checklist (Track C).
5. What layers belong in the architecture checklist?
6. What is the minimum number of tests required?
7. What HTTP status for creating a new conversation?
8. What HTTP status when conversation ID 999 doesn't exist?
9. Why keep Pydantic schemas separate from SQLAlchemy models?
10. Why use `MOCK_LLM=true` in tests?
11. What should a README capstone section include?
12. What is the suggested time for the service layer phase?
13. Name one anti-pattern this lesson warns against.
14. What status code when the LLM provider fails?
15. What makes Day 29 different from Days 1–28?

### Exercises: Level 2

1. Pick a track and write a 3-bullet spec: endpoints, storage, and success criteria.
2. Implement your capstone on a new git branch. Commit in logical chunks (schemas → service → router → tests).
3. Write ≥3 pytest tests covering happy path, 404, and 422 validation.
4. Add a README "Capstone" section with setup instructions and curl examples for the full flow.
5. **Stretch:** Record a 2-minute demo (curl script or screen recording) showing create → interact → verify persistence (Track A) or upload → ask → sources (Track B).

🎉 CONGRATULATIONS ! 🎉

[<< Day 28](../28_Day_Docker_Deployment/28_docker.md) | [Day 30 >>](../30_Day_Conclusions/30_conclusions.md)
