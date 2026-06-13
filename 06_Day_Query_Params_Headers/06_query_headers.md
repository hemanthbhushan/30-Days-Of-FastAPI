<div align="center">
  <h1>30 Days Of FastAPI: Day 6 - Query Parameters & Headers</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 5](../05_Day_Response_Models/05_response_models.md) | [Day 7 >>](../07_Day_OpenAPI_and_Docs/07_openapi.md)

---

- [📘 Day 6](#-day-6)
  - [Path Params vs Query Params](#path-params-vs-query-params)
  - [Basic Query Parameters](#basic-query-parameters)
  - [Optional and Required Query Params](#optional-and-required-query-params)
  - [Query() for Validation and Metadata](#query-for-validation-and-metadata)
  - [List Query Parameters](#list-query-parameters)
  - [HTTP Headers with Header()](#http-headers-with-header)
  - [Cookies with Cookie()](#cookies-with-cookie)
  - [Combining Path, Query, Body, and Headers](#combining-path-query-body-and-headers)
  - [Query and Headers in curl](#query-and-headers-in-curl)
  - [Where This Project Uses Params Today](#where-this-project-uses-params-today)
  - [💻 Exercises: Day 6](#-exercises-day-6)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 6

### Path Params vs Query Params

Day 3 covered **path parameters** — part of the URL path:

```text
GET /users/42
         ^^
      path param
```

**Query parameters** come after `?` in the URL. They filter, sort, paginate, or configure a request:

```text
GET /items?skip=0&limit=10&sort=price
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                  query params
```

| Feature | Path param | Query param |
|---------|------------|-------------|
| Location | In the path `/items/{id}` | After `?key=value` |
| Typical use | Identify one resource | Filter, pagination, options |
| Required? | Usually yes | Often optional |

Our chat API uses a **JSON body** for messages (Day 4), not query params — chat payloads are too large and structured for query strings. Query params shine on GET endpoints and optional flags on POST.

### Basic Query Parameters

Declare query parameters as function arguments that are **not** path parameters:

```python
@app.get("/items")
async def list_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit, "items": []}
```

Request: `GET /items?skip=20&limit=5`

```json
{"skip": 20, "limit": 5, "items": []}
```

FastAPI reads `skip` and `limit` from the query string and converts types like path params.

**Example: search filter**

```python
@app.get("/search")
async def search(q: str, page: int = 1):
    return {"query": q, "page": page}
```

Request: `GET /search?q=fastapi&page=2`

```json
{"query": "fastapi", "page": 2}
```

Parameter names must match query keys: `q` → `?q=...`, `page` → `?page=...`.

### Optional and Required Query Params

Default values make query parameters **optional**:

```python
async def list_items(skip: int = 0, limit: int = 10):
```

| Parameter | Required? | Default if omitted |
|-----------|-----------|-------------------|
| `skip` | No | `0` |
| `limit` | No | `10` |

No default → **required** query param:

```python
@app.get("/search")
async def search(q: str):  # ?q= is mandatory
    return {"query": q}
```

Request without `q`: `GET /search` → **422** validation error.

Optional with explicit `None`:

```python
async def list_items(tag: str | None = None):
    return {"tag": tag}
```

Omitted → `tag` is `None`. Present → `?tag=python` → `"python"`.

**Example: 422 when required param missing**

```bash
curl -i "http://127.0.0.1:8000/search"
```

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["query", "q"],
      "msg": "Field required"
    }
  ]
}
```

### Query() for Validation and Metadata

Use **`Query()`** from FastAPI for constraints, descriptions, and aliases — similar to `Field()` for bodies:

```python
from fastapi import Query

@app.get("/items")
async def list_items(
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=10, ge=1, le=100),
    q: str | None = Query(default=None, min_length=1, max_length=50),
):
    return {"skip": skip, "limit": limit, "q": q}
```

| Query() argument | Purpose |
|------------------|---------|
| `default=0` | Optional with default |
| `ge=0` | Greater than or equal to 0 |
| `le=100` | Less than or equal to 100 |
| `min_length=1` | String minimum length |
| `description="..."` | Shown in OpenAPI docs |
| `alias="search"` | External name `?search=` maps to Python param |

**Example: invalid limit**

Request: `GET /items?limit=500` (with `le=100`)

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["query", "limit"],
      "msg": "Input should be less than or equal to 100",
      "input": "500"
    }
  ]
}
```

**Example: alias**

```python
async def search(query: str = Query(alias="q")):
    return {"query": query}
```

URL uses `?q=fastapi` but Python parameter is `query`.

### List Query Parameters

Repeat the same key for multiple values:

```text
GET /items?tags=python&tags=fastapi&tags=api
```

Declare as a **list**:

```python
@app.get("/items")
async def list_items(
    tags: list[str] = Query(default=[]),
):
    return {"tags": tags}
```

Response:

```json
{"tags": ["python", "fastapi", "api"]}
```

**Example: list of integers**

```python
async def batch(ids: list[int] = Query(...)):
    return {"ids": ids}
```

Request: `GET /batch?ids=1&ids=2&ids=3`

```json
{"ids": [1, 2, 3]}
```

Use `Query(...)` when the list itself is required but can be empty — check FastAPI docs for edge cases. For optional empty lists, `default=[]` or `default=None` depending on your API design.

### HTTP Headers with Header()

**Headers** carry metadata: auth tokens, content negotiation, tracing IDs. They are not in the URL or body.

```python
from fastapi import Header

@app.get("/profile")
async def profile(user_agent: str | None = Header(default=None)):
    return {"user_agent": user_agent}
```

FastAPI converts `user_agent` → header name `user-agent` automatically (underscore to hyphen).

**Example: required custom header**

```python
@app.get("/secure")
async def secure(x_api_key: str = Header(...)):
    return {"ok": True}
```

Request must include:

```text
X-Api-Key: your-secret-key
```

Python param `x_api_key` maps to `X-Api-Key`.

**Example: Authorization header (preview)**

```python
async def protected(authorization: str | None = Header(default=None)):
    if not authorization:
        ...
```

Full auth patterns come on **Day 20**. Headers are the standard place for bearer tokens.

| Header | Typical use |
|--------|-------------|
| `Authorization` | Bearer tokens |
| `Content-Type` | Body format (set automatically on responses) |
| `Accept` | Expected response format |
| `X-Request-ID` | Tracing / logging |

Use `Header()` when the value is HTTP metadata, not business data.

### Cookies with Cookie()

**Cookies** are small key-value pairs the browser stores and sends automatically. APIs use them for sessions (though JWT in headers is common for SPAs).

```python
from fastapi import Cookie

@app.get("/dashboard")
async def dashboard(session_id: str | None = Cookie(default=None)):
    return {"session_id": session_id}
```

Browser sends:

```text
Cookie: session_id=abc123
```

**Example: required cookie**

```python
async def prefs(theme: str = Cookie(default="light")):
    return {"theme": theme}
```

Testing cookies with curl:

```bash
curl http://127.0.0.1:8000/dashboard --cookie "session_id=test123"
```

```json
{"session_id": "test123"}
```

Our AI FastAPI project does not use cookies yet — it is stateless JSON. Cookie() matters when you add browser sessions or CSRF protection later.

### Combining Path, Query, Body, and Headers

FastAPI resolves all parameter types in one function:

```python
@app.post("/users/{user_id}/items")
async def create_user_item(
    user_id: int,                              # path
    important: bool = Query(default=False),    # query
    body: ItemCreate,                          # body (Pydantic)
    x_trace_id: str | None = Header(default=None),  # header
):
    return {
        "user_id": user_id,
        "important": important,
        "item": body.model_dump(),
        "trace": x_trace_id,
    }
```

Request:

```text
POST /users/5/items?important=true
Content-Type: application/json
X-Trace-Id: abc-999

{"name": "Pen", "price": 1.5}
```

```json
{
  "user_id": 5,
  "important": true,
  "item": {"name": "Pen", "price": 1.5},
  "trace": "abc-999"
}
```

**Order in signature does not matter** to FastAPI — it uses types and annotations to know where each value comes from.

Our chat route combines **body** + **dependency** (not query):

```python
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
```

Dependencies (Day 10) are a separate injection mechanism from query/header params.

### Query and Headers in curl

**Query string:**

```bash
curl "http://127.0.0.1:8000/items?skip=0&limit=5"
```

Quote the URL in shell to protect `&`.

**Multiple values:**

```bash
curl "http://127.0.0.1:8000/items?tags=a&tags=b"
```

**Custom header:**

```bash
curl http://127.0.0.1:8000/secure \
  -H "X-Api-Key: test-key-123"
```

**Header + JSON body (chat endpoint):**

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Request-ID: day6-demo" \
  -d '{"messages": [{"role": "user", "content": "Query params day"}]}'
```

The chat route ignores `X-Request-ID` today — but curl shows how clients send extra headers. You could add `Header()` later for logging.

**Inspect response headers:**

```bash
curl -i http://127.0.0.1:8000/health
```

```sh
HTTP/1.1 200 OK
content-type: application/json
content-length: 52
...
```

### Where This Project Uses Params Today

| Mechanism | Used in project? | Example |
|-----------|------------------|---------|
| Path params | Not yet in routers | Day 3 exercises add `/greet/{name}` |
| Query params | Not yet | Good candidate for `GET /history?limit=10` |
| Body (Pydantic) | Yes | `ChatRequest` on POST chat |
| Headers | Implicit | `Content-Type` on POST |
| Depends | Yes | `get_settings`, `llm_service` |

Read `app/dependencies.py` — `Depends()` injects services, not query strings:

```python
def llm_service(
    service: LLMService = Depends(get_llm_service),
) -> LLMService:
    return service
```

Do not confuse **`Depends()`** with **`Query()`**. Both appear as function parameters but serve different purposes.

**Example: future query param on health**

You might extend health for debugging:

```python
@router.get("/health")
async def health(
    verbose: bool = Query(default=False),
    settings: Settings = Depends(get_settings),
) -> dict:
    data = {"status": "ok", "app": settings.app_name}
    if verbose:
        data["mock_llm"] = settings.mock_llm
    return data
```

`GET /health` → minimal. `GET /health?verbose=true` → extra fields.

🌕 You can filter and configure requests with precision. You have completed Day 6 and you are six steps ahead on your way to greatness. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 6

### Exercises: Level 1

1. What character starts the query string in a URL?
2. What is the difference between `/items/5` and `/items?limit=5`?
3. How do you make a query parameter optional in FastAPI?
4. What status code appears when a required query param is missing?
5. Import `Query` from FastAPI. What three validations can you add with it?
6. How do you pass `tags=python&tags=fastapi` into `list[str]`?
7. What does `Header()` do? How does `user_agent` map to an HTTP header name?
8. Write a curl command with query params `skip=0&limit=20` against a hypothetical `/items` route.
9. Write a curl command that sends header `X-Api-Key: secret`.
10. How do you send a cookie named `session_id=abc` with curl?
11. Why are chat messages in a JSON body instead of query params?
12. What is the difference between `Query()` and `Depends()`?
13. Open `/docs`. If you add `q: str` as a query param to a route, where does it appear?
14. Name two HTTP headers clients commonly send with API requests.
15. In our project, which file injects `LLMService` into the chat route?

### Exercises: Level 2

1. Add to `app/routers/health.py`:

   ```python
   @router.get("/ping")
   async def ping(echo: str | None = Query(default=None, max_length=100)):
       if echo:
           return {"ping": "pong", "echo": echo}
       return {"ping": "pong"}
   ```

   Test `GET /ping`, `GET /ping?echo=hello`, and `GET /ping?echo=<101 chars>`.

2. Add `GET /tags` with `tags: list[str] = Query(default=[])` returning `{"tags": tags}`. Test with multiple `tags=` values in curl.

3. Add optional header logging to a temporary route:

   ```python
   async def show_trace(x_request_id: str | None = Header(default=None)):
       return {"trace": x_request_id}
   ```

   Send a request with and without the header.

4. Design (on paper) query params for a `GET /v1/chat/history` endpoint: `limit`, `offset`, `model`. Which should be required? Which need `Query(ge=...)`?

5. Combine path + query in one route: `GET /greet/{name}?excited=true` returning `{"hello": "NAME!!!"}` or `{"hello": "name"}` based on the boolean query param. Implement and test.

🎉 CONGRATULATIONS ! 🎉

[<< Day 5](../05_Day_Response_Models/05_response_models.md) | [Day 7 >>](../07_Day_OpenAPI_and_Docs/07_openapi.md)
