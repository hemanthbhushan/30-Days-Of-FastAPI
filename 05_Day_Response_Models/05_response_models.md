<div align="center">
  <h1>30 Days Of FastAPI: Day 5 - Response Models</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 4](../04_Day_Request_Bodies_and_Pydantic/04_request_bodies.md) | [Day 6 >>](../06_Day_Query_Params_Headers/06_query_headers.md)

---

- [📘 Day 5](#-day-5)
  - [Request vs Response Schemas](#request-vs-response-schemas)
  - [The response_model Parameter](#the-response_model-parameter)
  - [ChatResponse in Our Project](#chatresponse-in-our-project)
  - [Return Type Annotations](#return-type-annotations)
  - [Filtering Extra Fields](#filtering-extra-fields)
  - [Optional and Nullable Response Fields](#optional-and-nullable-response-fields)
  - [Validation on the Way Out](#validation-on-the-way-out)
  - [response_model vs Raw dict](#response_model-vs-raw-dict)
  - [Streaming Endpoints Without response_model](#streaming-endpoints-without-response_model)
  - [Testing Response Shape with curl](#testing-response-shape-with-curl)
  - [💻 Exercises: Day 5](#-exercises-day-5)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 5

### Request vs Response Schemas

On Day 4 you learned **request models** — validating data **coming in**. Today we focus on **response models** — shaping data **going out**.

| Direction | Model example | Purpose |
|-----------|---------------|---------|
| Request | `ChatRequest` | Validate client JSON body |
| Response | `ChatResponse` | Validate and document API output |

Clients trust your API to return predictable JSON. Response models enforce that contract on the server side before data reaches the client.

```python
# app/schemas/chat.py

class ChatResponse(BaseModel):
    model: str
    content: str
    usage_tokens: int | None = None
```

Three fields — no more, no less (unless you add optional ones). Secrets computed internally (API keys, raw provider payloads) should never appear here.

### The response_model Parameter

Pass `response_model` to the route decorator:

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    return await service.chat(
        body.messages,
        model=body.model,
        temperature=body.temperature,
    )
```

What FastAPI does with `response_model=ChatResponse`:

1. **Validates** the return value against `ChatResponse`
2. **Serializes** to JSON using the schema
3. **Filters out** fields not defined in the model
4. **Documents** the response in OpenAPI (`/docs`, `/redoc`)

If your function returns invalid data (wrong type, missing required field), FastAPI raises an internal validation error — catching bugs before users see broken JSON.

**Syntax summary:**

```python
@router.post("/path", response_model=YourModel)
async def handler(...) -> YourModel:
    return YourModel(...)
```

### ChatResponse in Our Project

Full definition in `app/schemas/chat.py`:

```python
class ChatResponse(BaseModel):
    model: str
    content: str
    usage_tokens: int | None = None
```

The service layer creates `ChatResponse` objects — not raw dicts:

```python
# app/services/llm.py — mock mode

return ChatResponse(
    model=resolved_model,
    content=f"[mock] You said: {last_user}",
    usage_tokens=42,
)
```

Live mode after OpenAI call:

```python
return ChatResponse(
    model=resolved_model,
    content=choice.content or "",
    usage_tokens=usage,
)
```

**Architecture rule:** routers stay thin; services return typed models. The router simply `return`s what the service gives back.

**Example: mock response JSON**

Request:

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'
```

Response:

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello",
  "usage_tokens": 42
}
```

Every key matches `ChatResponse`. OpenAPI shows the same shape in `/docs`.

### Return Type Annotations

Use Python return hints together with `response_model`:

```python
async def create_chat_completion(...) -> ChatResponse:
```

| Mechanism | Who reads it | Benefit |
|-----------|--------------|---------|
| `-> ChatResponse` | IDE, mypy, developers | Static type checking |
| `response_model=ChatResponse` | FastAPI runtime | Validation, filtering, docs |

Both should agree. Returning `-> dict` while declaring `response_model=ChatResponse` works but loses IDE support inside the function.

**Example: consistent typing**

```python
async def get_completion(...) -> ChatResponse:
    result: ChatResponse = await service.chat(...)
    return result
```

Your editor knows `result.content` is a `str`.

### Filtering Extra Fields

A powerful feature: **`response_model` strips unknown fields** from the output.

**Example: internal data that must not leak**

```python
class UserPublic(BaseModel):
    id: int
    username: str

class UserInternal(BaseModel):
    id: int
    username: str
    password_hash: str
    api_key: str

@app.get("/users/{user_id}", response_model=UserPublic)
async def get_user(user_id: int) -> UserPublic:
    # Imagine this comes from the database
    return {
        "id": 1,
        "username": "learner",
        "password_hash": "secret_hash",
        "api_key": "sk-live-abc123",
    }
```

Client receives:

```json
{"id": 1, "username": "learner"}
```

`password_hash` and `api_key` are **removed** — even though the function returned them. This is safer than manually deleting keys.

**Production rule:** never expose secrets in responses. Use `response_model` as a safety net, but still avoid putting secrets in return values.

### Optional and Nullable Response Fields

Optional response fields use the same Pydantic syntax as request models:

```python
usage_tokens: int | None = None
```

Meaning:
- Field may be **omitted** from JSON when `None` (depending on Pydantic settings)
- Field may be explicitly **`null`** in JSON
- Type is either `int` or `None`

In live LLM mode, token usage comes from the provider. If unavailable, `usage` may be `None`:

```python
usage = response.usage.total_tokens if response.usage else None
return ChatResponse(..., usage_tokens=usage)
```

Mock mode always sets `usage_tokens=42`.

**Example: response with null usage**

```json
{
  "model": "gpt-4o-mini",
  "content": "Hello!",
  "usage_tokens": null
}
```

**Example: omit optional field**

With default `None`, Pydantic v2 typically **excludes** `None` values from serialized output unless configured otherwise. Check `/docs` to see the documented schema — `usage_tokens` is listed as optional.

Compare required vs optional:

| Field | Required in response? |
|-------|----------------------|
| `model` | Yes — always present |
| `content` | Yes — always present |
| `usage_tokens` | No — may be null or omitted |

### Validation on the Way Out

Pydantic validates **outgoing** data too. Wrong types cause server errors (500) during response serialization — signaling a bug in your code.

**Example: wrong type bug**

```python
return ChatResponse(
    model="gpt-4o-mini",
    content=123,  # should be str!
    usage_tokens=42,
)
```

FastAPI/Pydantic raises a validation error when building the response. Fix the service — do not disable validation.

**Example: missing required field**

```python
return ChatResponse(model="gpt-4o-mini")  # missing content
```

Validation fails — `content` is required.

This **fail-fast** behavior protects clients from malformed API output. Treat response validation errors as bugs to fix in your service layer.

### response_model vs Raw dict

**Without response_model:**

```python
@router.post("/completions")
async def create_chat_completion(...) -> dict:
    return {"model": "x", "content": "y", "debug": "internal"}
```

Client sees `debug`. OpenAPI shows vague `object` schema.

**With response_model:**

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(...) -> ChatResponse:
    return await service.chat(...)
```

Client sees only schema fields. OpenAPI shows exact types.

Our project uses `response_model=ChatResponse` on the non-streaming route. The streaming route returns `StreamingResponse` — a different pattern (Day 18).

| Return type | response_model | Use case |
|-------------|----------------|----------|
| `ChatResponse` | `ChatResponse` | Standard JSON API |
| `StreamingResponse` | None | SSE token stream |
| `dict` | `SomeModel` | Legacy code migration |

Prefer explicit `ChatResponse` returns over dicts.

### Streaming Endpoints Without response_model

```python
# app/routers/chat.py

@router.post("/completions/stream")
async def stream_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> StreamingResponse:
    ...
```

No `response_model` — the body is not JSON. It is **Server-Sent Events** (`text/event-stream`). OpenAPI documents it differently.

For JSON endpoints, always set `response_model`. For streams, files, or redirects, use the appropriate `Response` subclass instead.

**Example: stream response (truncated)**

```sh
data: [mock

data: stream]

data: Echo:

data: Hello

data: [DONE]
```

Same `ChatRequest` body as `/completions`; different response shape.

### Testing Response Shape with curl

**Check JSON keys:**

```bash
curl -s -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Test"}]}' | python3 -m json.tool
```

```json
{
    "model": "gpt-4o-mini",
    "content": "[mock] You said: Test",
    "usage_tokens": 42
}
```

**Confirm no extra keys** — only `model`, `content`, `usage_tokens`.

**Compare with OpenAPI:**

1. Open http://127.0.0.1:8000/docs
2. Expand `POST /v1/chat/completions`
3. Click **Schema** under Responses → `200` → `ChatResponse`
4. Fields should match the curl output

**Pretty-print with jq (if installed):**

```bash
curl -s -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hi"}]}' | jq 'keys'
```

```json
[
  "content",
  "model",
  "usage_tokens"
]
```

🌕 You control what leaves your API. You have completed Day 5 and you are five steps ahead on your way to greatness. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 5

### Exercises: Level 1

1. Open `app/schemas/chat.py`. List the three fields on `ChatResponse`.
2. Which route uses `response_model=ChatResponse`? Give the full path.
3. Why does the streaming route omit `response_model`?
4. In `/docs`, find the response schema for `POST /v1/chat/completions`. Screenshot or describe it.
5. Call the chat endpoint. Is `usage_tokens` always `42` in mock mode?
6. What file creates `ChatResponse` objects — router or service?
7. What happens if `content` is missing from `ChatResponse` at runtime?
8. Explain the difference between `ChatRequest` and `ChatResponse` in one sentence each.
9. Run the curl command from this lesson. Paste the JSON response.
10. Why should `openai_api_key` never appear in a response model?
11. What does `response_model` do to extra keys not in the schema?
12. What is the purpose of `-> ChatResponse` on the function signature?
13. Find two places in `app/services/llm.py` that return `ChatResponse`.
14. If `usage_tokens` is `None`, is the response still valid?
15. Name two benefits of `response_model` besides documentation.

### Exercises: Level 2

1. Add `created_at: datetime` to `ChatResponse` (import from `datetime`). Set it in `LLMService.chat()` with `datetime.now(timezone.utc)`. Confirm `/docs` shows the new field.

2. Demonstrate field filtering: temporarily return a dict with an extra `"debug": "secret"` key from the service, with `response_model=ChatResponse`. Confirm clients do not see `debug`.

3. Intentionally return `content=123` (int) from mock mode. Observe the error. Fix it and explain why outgoing validation matters.

4. Design a `ChatResponsePublic` with only `content` (hide model name and tokens). On paper, explain when you would use a separate public response model.

5. Read `app/main.py` exception handler for `LLMServiceError`. Why is error JSON **not** defined by `response_model` on the chat route? (Preview: Day 12.)

🎉 CONGRATULATIONS ! 🎉

[<< Day 4](../04_Day_Request_Bodies_and_Pydantic/04_request_bodies.md) | [Day 6 >>](../06_Day_Query_Params_Headers/06_query_headers.md)
