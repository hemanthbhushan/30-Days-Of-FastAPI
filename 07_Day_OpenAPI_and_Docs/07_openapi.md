<div align="center">
  <h1>30 Days Of FastAPI: Day 7 - OpenAPI & Interactive Docs</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 6](../06_Day_Query_Params_Headers/06_query_headers.md) | [Day 8 >>](../08_Day_Project_Structure_and_Routers/08_routers.md)

---

- [📘 Day 7](#-day-7)
  - [What Is OpenAPI?](#what-is-openapi)
  - [How FastAPI Generates OpenAPI](#how-fastapi-generates-openapi)
  - [Swagger UI at /docs](#swagger-ui-at-docs)
  - [ReDoc at /redoc](#redoc-at-redoc)
  - [Raw Schema at /openapi.json](#raw-schema-at-openapijson)
  - [Tags for Grouping Endpoints](#tags-for-grouping-endpoints)
  - [summary and description on Routes](#summary-and-description-on-routes)
  - [Field Examples in Schemas](#field-examples-in-schemas)
  - [App Metadata in main.py](#app-metadata-in-mainpy)
  - [Trying the Full Chat Flow in Docs](#trying-the-full-chat-flow-in-docs)
  - [Sharing Docs with Your Team](#sharing-docs-with-your-team)
  - [💻 Exercises: Day 7](#-exercises-day-7)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 7

### What Is OpenAPI?

**OpenAPI** (formerly Swagger) is a standard format for describing REST APIs. A single JSON or YAML file lists:

- Every URL path and HTTP method
- Request parameters (path, query, header, body)
- Response schemas and status codes
- Tags, summaries, and descriptions

Tools read OpenAPI to generate **interactive documentation**, client SDKs, and mock servers.

FastAPI builds this schema **automatically** from your Python code — type hints, Pydantic models, and decorators become API documentation without duplicate YAML files.

```text
Your Python code  →  FastAPI  →  openapi.json  →  /docs, /redoc, client generators
```

If you keep types accurate, docs stay accurate. Change `ChatRequest` in `app/schemas/chat.py` and `/docs` updates on server reload.

### How FastAPI Generates OpenAPI

FastAPI inspects:

| Source | Becomes in OpenAPI |
|--------|-------------------|
| `@router.get("/health")` | Path + method |
| Path/query/header params | Parameter objects |
| `ChatRequest` body model | Request body schema |
| `response_model=ChatResponse` | Response schema |
| `tags=["health"]` | Tag groups |
| Docstrings on functions | Operation description |
| `Field(examples=[...])` | Example values |

Our app configures doc URLs in `app/main.py`:

```python
app = FastAPI(
    title=settings.app_name,
    version="0.1.0",
    lifespan=lifespan,
    docs_url="/docs",
    redoc_url="/redoc",
)
```

Default OpenAPI JSON lives at `/openapi.json` unless you change `openapi_url`.

**Example: what gets documented automatically**

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    """Non-streaming chat completion — standard request/response."""
```

OpenAPI records POST `/v1/chat/completions`, request body `ChatRequest`, response `ChatResponse`, tag `chat`, and the docstring text.

### Swagger UI at /docs

**Swagger UI** is an interactive web page. Start the server:

```bash
uv run uvicorn app.main:app --reload
```

Open: **http://127.0.0.1:8000/docs**

What you can do:

1. **Browse** endpoints grouped by tags (`health`, `chat`)
2. **Expand** an operation to read parameters and schemas
3. **Try it out** — fill values and click **Execute**
4. **See** real request/response from your running app

**Walkthrough: GET /health**

1. Expand **health** → `GET /health`
2. Click **Try it out**
3. Click **Execute**
4. Read **Response body**:

```json
{
  "status": "ok",
  "app": "AI FastAPI",
  "mock_llm": true
}
```

5. Note **Response headers** and status `200`

Swagger is best for **developers testing** the API during development.

### ReDoc at /redoc

**ReDoc** is an alternative documentation UI from the same OpenAPI schema.

Open: **http://127.0.0.1:8000/redoc**

| Feature | Swagger `/docs` | ReDoc `/redoc` |
|---------|-----------------|----------------|
| Try requests in browser | Yes | No |
| Reading long reference docs | OK | Excellent |
| Three-column layout | No | Yes |
| Share with frontend team | Good for QA | Good for reading |

Both read the same `/openapi.json`. No duplicate maintenance.

Scroll to **chat** → **POST /v1/chat/completions** in ReDoc. You see request schema, response schema, and field types in a clean reading layout.

### Raw Schema at /openapi.json

The raw OpenAPI document is JSON at:

**http://127.0.0.1:8000/openapi.json**

Tools and scripts consume this URL directly.

**Example: fetch with curl**

```bash
curl -s http://127.0.0.1:8000/openapi.json | python3 -m json.tool | head -30
```

Top-level keys include:

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "AI FastAPI",
    "version": "0.1.0"
  },
  "paths": { ... },
  "components": { "schemas": { ... } }
}
```

**Example: find ChatRequest schema**

```bash
curl -s http://127.0.0.1:8000/openapi.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(json.dumps(data['components']['schemas']['ChatRequest'], indent=2))
"
```

You should see `messages`, `model`, `temperature` with types and constraints — generated from `app/schemas/chat.py`.

Use `/openapi.json` for:
- Importing into Postman or Insomnia
- Generating TypeScript clients
- CI checks that docs match a golden file

### Tags for Grouping Endpoints

**Tags** organize endpoints in documentation UIs.

```python
# app/routers/health.py

router = APIRouter(tags=["health"])
```

```python
# app/routers/chat.py

router = APIRouter(prefix="/v1/chat", tags=["chat"])
```

In Swagger, endpoints appear under collapsible sections **health** and **chat**. Large APIs may use tags like `users`, `billing`, `admin`.

**Example: multiple tags on one route**

```python
@router.get("/status", tags=["health", "monitoring"])
async def status():
    return {"ok": True}
```

Route appears under both tag groups.

**Syntax on APIRouter vs route:**

```python
router = APIRouter(tags=["items"])  # default for all routes in file

@router.get("/special", tags=["admin"])  # adds extra tag
```

Prefer one tag per router file for clarity — our project follows this pattern.

### summary and description on Routes

Improve docs with **summary** (short title) and **description** (longer text), or use the function **docstring**:

```python
@router.post(
    "/completions",
    response_model=ChatResponse,
    summary="Create chat completion",
    description="Send messages and receive a single assistant reply.",
)
async def create_chat_completion(...):
    """Non-streaming chat completion — standard request/response."""
```

| Source | Shows in OpenAPI as |
|--------|---------------------|
| `summary="..."` | Short operation title |
| `description="..."` | Long operation description |
| Docstring | Description (if no `description=` param) |

Our chat router uses docstrings:

```python
async def create_chat_completion(...):
    """Non-streaming chat completion — standard request/response."""
```

```python
async def stream_chat_completion(...):
    """Streaming tokens via Server-Sent Events (SSE)."""
```

Reload the server and check `/docs` — docstrings appear in the operation panel.

**Example: router-level description (advanced)**

```python
router = APIRouter(
    prefix="/v1/chat",
    tags=["chat"],
    responses={502: {"description": "LLM provider error"}},
)
```

We handle 502 via `LLMServiceError` in `app/main.py` — documented behavior for clients.

### Field Examples in Schemas

**Examples** in Pydantic `Field()` populate Swagger's **Example Value** dropdown:

```python
# app/schemas/chat.py

class ChatMessage(BaseModel):
    role: str = Field(..., examples=["user", "assistant", "system"])
    content: str = Field(..., min_length=1, max_length=32_000)
```

In `/docs` → POST `/v1/chat/completions` → **Try it out** → request body editor shows realistic starting JSON.

**Example: add json_schema_extra (Pydantic v2)**

```python
class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(..., min_length=1)
    model: str | None = None
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)

    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "messages": [{"role": "user", "content": "Hello!"}],
                    "temperature": 0.7,
                }
            ]
        }
    }
```

After adding, Swagger shows a full request example. Good examples reduce support questions.

**Example values vs examples:**

| Pydantic v2 | Purpose |
|-------------|---------|
| `Field(examples=[...])` | Single field hints |
| `json_schema_extra` | Full model example in schema |

Both appear in OpenAPI and improve `/docs` UX.

### App Metadata in main.py

Top-level API info comes from the `FastAPI()` constructor:

```python
# app/main.py

app = FastAPI(
    title=settings.app_name,
    version="0.1.0",
    lifespan=lifespan,
    docs_url="/docs",
    redoc_url="/redoc",
)
```

| Parameter | OpenAPI `info` field |
|-----------|---------------------|
| `title` | `info.title` |
| `version` | `info.version` |
| `description` | `info.description` (optional) |
| `contact` | `info.contact` (optional) |
| `license_info` | `info.license` (optional) |

**Example: richer metadata**

```python
app = FastAPI(
    title="AI FastAPI",
    version="0.1.0",
    description="Learning API for 30 Days Of FastAPI — chat completions with mock LLM.",
    docs_url="/docs",
    redoc_url="/redoc",
)
```

Shows at the top of `/docs` and in `openapi.json` → `info`.

Disable docs in production if needed:

```python
app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)
```

Many teams keep docs on internal networks only.

### Trying the Full Chat Flow in Docs

Complete exercise in Swagger:

1. Open **http://127.0.0.1:8000/docs**
2. Expand **chat** → **POST /v1/chat/completions**
3. Click **Try it out**
4. Edit request body:

```json
{
  "messages": [
    {"role": "user", "content": "What is OpenAPI?"}
  ],
  "temperature": 0.7
}
```

5. Click **Execute**
6. Verify **Response body**:

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: What is OpenAPI?",
  "usage_tokens": 42
}
```

7. Expand **Schema** under Responses → `200` — compare to `ChatResponse`
8. Break validation: set `"temperature": 99` — execute — see **422** response schema

**Example: 422 in Swagger**

Invalid body produces documented error shape:

```json
{
  "detail": [
    {
      "loc": ["body", "temperature"],
      "msg": "Input should be less than or equal to 2",
      "type": "less_than_equal"
    }
  ]
}
```

Swagger shows both success and validation error responses when configured — FastAPI adds 422 automatically for body validation.

Also try **POST /v1/chat/completions/stream** — response is `text/event-stream`, not JSON. Notice how OpenAPI documents it differently.

### Sharing Docs with Your Team

| Audience | Share this URL |
|----------|----------------|
| Backend devs testing | `/docs` |
| Frontend reading contracts | `/redoc` or `/openapi.json` |
| External tools | `/openapi.json` |

**Export openapi.json to a file:**

```bash
curl -s http://127.0.0.1:8000/openapi.json -o openapi.json
```

Commit for review in PRs, or diff when schemas change.

**Frontend workflow:**

1. Frontend downloads `openapi.json`
2. Runs generator: `openapi-generator` → TypeScript types
3. Types match `ChatRequest` / `ChatResponse` exactly

When you add a field to `ChatResponse`, CI fails if generated client is stale — docs drive contract testing.

Our project's mock mode (`MOCK_LLM=true` in `app/config.py`) lets anyone explore `/docs` without API keys — ideal for learning and demos.

### Customizing OpenAPI (Preview)

Advanced customization (not required today):

```python
def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    openapi_schema = get_openapi(
        title=app.title,
        version=app.version,
        routes=app.routes,
    )
    openapi_schema["info"]["x-logo"] = {"url": "https://..."}
    app.openapi_schema = openapi_schema
    return app.openapi_schema

app.openapi = custom_openapi
```

Most projects never need this — default generation is enough through Day 29 capstone.

🌕 Your API documents itself. You have completed Day 7 and you are seven steps ahead on your way to greatness. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 7

### Exercises: Level 1

1. Start the server. Open `/docs`, `/redoc`, and `/openapi.json`. What is the same across all three?
2. What is the value of `info.title` in `/openapi.json`?
3. How many tag groups appear in Swagger? Name them.
4. Find `ChatRequest` in `/docs` schemas. List its fields.
5. Find `ChatResponse` in ReDoc. Is `usage_tokens` optional?
6. Execute `GET /health` from Swagger. Paste the response.
7. Execute `POST /v1/chat/completions` with one user message. Paste `content`.
8. What docstring text appears on the streaming chat endpoint?
9. Where is `examples=["user", "assistant", "system"]` defined in the repo?
10. What URL would you disable to hide public docs in production?
11. What FastAPI parameter sets the ReDoc URL?
12. Run curl against `/openapi.json` and confirm `"openapi": "3.1.0"` (or similar).
13. Which file sets `title=settings.app_name`?
14. What HTTP status appears in Swagger when you send `"messages": []`?
15. Why does accurate typing in Python matter for OpenAPI?

### Exercises: Level 2

1. Add `description=` to the `FastAPI()` call in `app/main.py` with one paragraph about this learning project. Reload and verify in `/docs`.

2. Add `summary=` and `description=` to `GET /health` explicitly (keep or replace the docstring). Compare how it renders in Swagger vs ReDoc.

3. Add a full `json_schema_extra` example to `ChatRequest` as shown in this lesson. Confirm **Example Value** updates in `/docs`.

4. Export `/openapi.json` to a file. Use `python3` or `jq` to list all paths under `paths` keys. How many endpoints are documented?

5. Write a short comparison (5 sentences): when would you share `/redoc` with a frontend team vs give them `/openapi.json` for code generation vs invite them to `/docs` for QA?

🎉 CONGRATULATIONS ! 🎉

[<< Day 6](../06_Day_Query_Params_Headers/06_query_headers.md) | [Day 8 >>](../08_Day_Project_Structure_and_Routers/08_routers.md)
