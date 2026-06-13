<div align="center">
  <h1>30 Days Of FastAPI: Day 4 - Request Bodies & Pydantic</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 3](../03_Day_Routing_and_Path_Params/03_routing.md) | [Day 5 >>](../05_Day_Response_Models/05_response_models.md)

---

- [📘 Day 4](#-day-4)
  - [Why Request Bodies Matter](#why-request-bodies-matter)
  - [JSON and Content-Type](#json-and-content-type)
  - [Pydantic BaseModel](#pydantic-basemodel)
  - [Field Validation with Field()](#field-validation-with-field)
  - [Using Models in Route Functions](#using-models-in-route-functions)
  - [422 Validation Errors](#422-validation-errors)
  - [Nested Models](#nested-models)
  - [Optional Fields and Defaults](#optional-fields-and-defaults)
  - [Our ChatRequest Schema](#our-chatrequest-schema)
  - [Bad vs Good: dict vs Pydantic](#bad-vs-good-dict-vs-pydantic)
  - [Sending Requests with curl](#sending-requests-with-curl)
  - [💻 Exercises: Day 4](#-exercises-day-4)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 4

### Why Request Bodies Matter

On Day 3 you learned **path parameters** — data in the URL. Many APIs also need data in the **request body**: the JSON payload sent with POST, PUT, or PATCH.

Examples:
- Chat API: list of messages + model settings
- Sign-up form: email and password
- Order API: items and shipping address

The server must **parse** the JSON and **validate** it before running business logic. Invalid input should fail fast with a clear error — not crash your app or corrupt data.

FastAPI integrates **Pydantic** for this job. You declare a schema; FastAPI validates incoming JSON automatically.

Our chat endpoint accepts a structured body:

```python
# app/routers/chat.py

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

The parameter name `body` is conventional but optional — `request: ChatRequest` works too. The **type hint** `ChatRequest` tells FastAPI to read and validate JSON from the body.

### JSON and Content-Type

JSON (JavaScript Object Notation) is the standard format for API request bodies:

```json
{
  "messages": [
    {"role": "user", "content": "Hello FastAPI!"}
  ],
  "temperature": 0.7
}
```

Clients must send the header:

```text
Content-Type: application/json
```

Without it, the server may not parse the body correctly. Swagger UI at `/docs` sets this header automatically when you click **Execute**. With curl, you set it explicitly:

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hi"}]}'
```

| Part | Purpose |
|------|---------|
| `-X POST` | HTTP method |
| `-H "Content-Type: application/json"` | Body format |
| `-d '{...}'` | Raw JSON string |

FastAPI also supports form data and file uploads (Day 19). For REST JSON APIs, `application/json` is the default choice.

### Pydantic BaseModel

A **Pydantic model** is a Python class that describes the shape and rules of your data. Inherit from `BaseModel`:

```python
from pydantic import BaseModel

class ChatMessage(BaseModel):
    role: str
    content: str
```

Each attribute is a **field**. Pydantic checks types at runtime:

```python
msg = ChatMessage(role="user", content="Hello")
print(msg.role)      # user
print(msg.content)   # Hello
```

Create from a dict (like parsed JSON):

```python
data = {"role": "assistant", "content": "Hi there"}
msg = ChatMessage(**data)
```

Convert back to dict or JSON-friendly data:

```python
msg.model_dump()
# {'role': 'assistant', 'content': 'Hi there'}
```

In `app/services/llm.py`, messages are converted before calling OpenAI:

```python
messages=[m.model_dump() for m in messages]
```

**Example: minimal request model**

```python
from pydantic import BaseModel

class ItemCreate(BaseModel):
    name: str
    price: float
    in_stock: bool
```

Valid JSON body:

```json
{"name": "Notebook", "price": 4.99, "in_stock": true}
```

### Field Validation with Field()

Plain type hints allow any string or float. **`Field()`** adds constraints and documentation metadata:

```python
from pydantic import BaseModel, Field

class ChatMessage(BaseModel):
    role: str = Field(..., examples=["user", "assistant", "system"])
    content: str = Field(..., min_length=1, max_length=32_000)
```

| Field argument | Meaning |
|----------------|---------|
| `...` | Required (no default) |
| `default=0.7` | Optional with default |
| `min_length=1` | String/list minimum size |
| `max_length=32_000` | String maximum size |
| `ge=0.0, le=2.0` | Number range (≥ and ≤) |
| `examples=[...]` | Shown in OpenAPI docs |

Full schema from our project (`app/schemas/chat.py`):

```python
class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(..., min_length=1)
    model: str | None = None
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)
```

**Example: temperature out of range**

Request body:

```json
{"messages": [{"role": "user", "content": "Hi"}], "temperature": 5.0}
```

FastAPI responds with **422** and a detailed error (see next section).

**Example: valid temperature**

```json
{"messages": [{"role": "user", "content": "Hi"}], "temperature": 0.2}
```

Request succeeds; mock response:

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hi",
  "usage_tokens": 42
}
```

### Using Models in Route Functions

Declare the model as a parameter. FastAPI:

1. Reads the request body
2. Parses JSON
3. Validates against the model
4. Passes a `ChatRequest` instance to your function

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> ChatResponse:
    # body is already validated — safe to use
    return await service.chat(
        body.messages,
        model=body.model,
        temperature=body.temperature,
    )
```

Access fields with dot notation:

```python
first_message = body.messages[0]
print(first_message.role)
print(first_message.content)
```

Keep routes **thin**: validate with Pydantic, delegate logic to services (`app/services/llm.py`). The service receives typed `list[ChatMessage]`, not raw dicts.

**Example: standalone validation script**

```python
from app.schemas.chat import ChatRequest

payload = {
    "messages": [{"role": "user", "content": "Test"}],
    "temperature": 0.5,
}
request = ChatRequest(**payload)
print(request.model_dump())
```

```json
{"messages": [{"role": "user", "content": "Test"}], "model": null, "temperature": 0.5}
```

### 422 Validation Errors

When validation fails, FastAPI returns **422 Unprocessable Entity**. The body lists every problem:

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "temperature"],
      "msg": "Input should be less than or equal to 2",
      "input": 5.0
    }
  ]
}
```

| Field in error | Meaning |
|----------------|---------|
| `loc` | Location: `body`, field name, nested path |
| `msg` | Human-readable message |
| `type` | Error category |
| `input` | Value that failed |

**Example: empty messages list**

```json
{"messages": []}
```

```json
{
  "detail": [
    {
      "type": "too_short",
      "loc": ["body", "messages"],
      "msg": "List should have at least 1 item after validation, not 0",
      "input": []
    }
  ]
}
```

**Example: empty content string**

```json
{"messages": [{"role": "user", "content": ""}]}
```

Error at `["body", "messages", 0, "content"]` — Pydantic pinpoints the nested field.

**Production rule:** never trust client input. Schemas are your first line of defense. Never use `body: dict` in production APIs when you know the expected shape.

### Nested Models

Real payloads nest objects inside objects or lists. `ChatRequest` contains `list[ChatMessage]` — a **nested model**.

```python
class ChatMessage(BaseModel):
    role: str = Field(..., examples=["user", "assistant", "system"])
    content: str = Field(..., min_length=1, max_length=32_000)

class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(..., min_length=1)
```

Pydantic validates **each** message in the list. One bad message fails the whole request.

**Example: multi-turn conversation**

```json
{
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is FastAPI?"},
    {"role": "assistant", "content": "FastAPI is a Python web framework."},
    {"role": "user", "content": "Why use Pydantic?"}
  ]
}
```

**Example: invalid nested item**

```json
{
  "messages": [
    {"role": "user", "content": "OK"},
    {"role": "user"}
  ]
}
```

Missing `content` → 422 at `["body", "messages", 1, "content"]`.

You can nest deeper — addresses inside users, line items inside orders. The pattern stays the same: define a `BaseModel` per level.

### Optional Fields and Defaults

Not every field is required. Two patterns:

```python
model: str | None = None                    # optional, defaults to None
temperature: float = Field(default=0.7, ...)  # optional, defaults to 0.7
```

| Syntax | Required? | If omitted |
|--------|-----------|------------|
| `role: str` | Yes | 422 error |
| `model: str \| None = None` | No | `None` |
| `temperature: float = 0.7` | No | `0.7` |

In `LLMService.chat()`, optional model falls back to settings:

```python
# app/services/llm.py

resolved_model = model or self._settings.default_model
```

**Example: minimal valid request**

Only messages required:

```json
{
  "messages": [{"role": "user", "content": "Hello"}]
}
```

`model` is `None`, `temperature` is `0.7`.

**Example: override model**

```json
{
  "messages": [{"role": "user", "content": "Hello"}],
  "model": "gpt-4o-mini",
  "temperature": 1.0
}
```

### Our ChatRequest Schema

Open `app/schemas/chat.py` — this is the contract for `POST /v1/chat/completions`:

```python
from pydantic import BaseModel, Field


class ChatMessage(BaseModel):
    role: str = Field(..., examples=["user", "assistant", "system"])
    content: str = Field(..., min_length=1, max_length=32_000)


class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(..., min_length=1)
    model: str | None = None
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)


class ChatResponse(BaseModel):
    model: str
    content: str
    usage_tokens: int | None = None
```

Trace the flow:

1. Client POSTs JSON → FastAPI validates as `ChatRequest`
2. Router passes `body.messages` to `LLMService.chat()`
3. Service returns `ChatResponse` (Day 5 covers response models)
4. Client receives JSON

Streaming endpoint (`/completions/stream`) uses the same `ChatRequest` body — one schema, two routes.

### Bad vs Good: dict vs Pydantic

**Bad — tutorial style, no validation:**

```python
@app.post("/chat")
async def chat(data: dict):
    messages = data.get("messages", [])
    temperature = data.get("temperature", 0.7)  # could be anything
    ...
```

Problems:
- Missing keys fail silently or crash later
- Wrong types (`temperature: "hot"`) slip through
- No OpenAPI schema for clients
- No editor autocomplete

**Good — production style:**

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(body: ChatRequest) -> ChatResponse:
    ...
```

Benefits:
- Automatic validation and 422 errors
- Self-documenting `/docs`
- Typed attributes in your IDE
- Clear separation: schemas in `app/schemas/`, routes in `app/routers/`

This project follows the good pattern everywhere.

### Sending Requests with curl

**Valid chat completion:**

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Hello FastAPI!"}],
    "temperature": 0.7
  }'
```

```json
{
  "model": "gpt-4o-mini",
  "content": "[mock] You said: Hello FastAPI!",
  "usage_tokens": 42
}
```

**Invalid — trigger 422:**

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [], "temperature": 99}'
```

```json
{
  "detail": [
    {
      "type": "too_short",
      "loc": ["body", "messages"],
      "msg": "List should have at least 1 item after validation, not 0",
      "input": []
    },
    {
      "type": "less_than_equal",
      "loc": ["body", "temperature"],
      "msg": "Input should be less than or equal to 2",
      "input": 99
    }
  ]
}
```

Use `-i` to see the status line:

```bash
curl -i -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": []}'
```

```sh
HTTP/1.1 422 Unprocessable Entity
...
```

🌕 You validate data like a pro. You have completed Day 4 and you are four steps ahead on your way to greatness. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 4

### Exercises: Level 1

1. Open `app/schemas/chat.py`. List all fields on `ChatRequest` and whether each is required.
2. What is the minimum length of the `messages` list?
3. What happens if `content` is an empty string `""`?
4. What is the allowed range for `temperature`?
5. In `/docs`, send a valid chat request with one user message. Paste the response `content`.
6. In `/docs`, send `"temperature": 5`. Copy one error object from the 422 response.
7. Send `"messages": []`. What is the `type` field in the error?
8. Why must POST JSON requests include `Content-Type: application/json`?
9. What method converts a Pydantic model to a plain dict? (Hint: `model_dump`.)
10. In `app/services/llm.py`, find where `model_dump()` is used. Why?
11. What is the difference between `model: str | None = None` and `temperature: float = 0.7`?
12. Send a request with a `system` role message plus a `user` message. Does mock mode still work?
13. Run the valid curl command from this lesson. Paste the JSON output.
14. Run the invalid curl command (empty messages). Confirm status 422.
15. Explain in one sentence why `body: dict` is a bad idea for production APIs.

### Exercises: Level 2

1. Add optional field to `ChatRequest`:

   ```python
   max_tokens: int | None = Field(default=None, ge=1, le=4096)
   ```

   Test valid (`4096`), invalid (`0`), and omitted cases in `/docs`.

2. Add a `ChatMessage` validator idea on paper: how would you restrict `role` to only `"user"`, `"assistant"`, or `"system"`? (Full implementation comes on Day 9.)

3. Write a small Python script that loads `ChatRequest` from a JSON file and prints `model_dump()`. Handle validation errors with try/except.

4. Compare the OpenAPI schema for `ChatRequest` in `/docs` vs the Python source in `app/schemas/chat.py`. List two fields shown in both.

5. Trace the full path of a POST body from HTTP request → `create_chat_completion` → `LLMService.chat()` → response. Name every file involved.

🎉 CONGRATULATIONS ! 🎉

[<< Day 3](../03_Day_Routing_and_Path_Params/03_routing.md) | [Day 5 >>](../05_Day_Response_Models/05_response_models.md)
