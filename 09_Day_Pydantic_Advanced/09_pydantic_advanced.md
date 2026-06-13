<div align="center">
  <h1>30 Days Of FastAPI: Day 9 - Pydantic Advanced</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 8](../08_Day_Project_Structure_and_Routers/08_routers.md) | [Day 10 >>](../10_Day_Dependency_Injection/10_dependencies.md)

---

- [📘 Day 9](#-day-9)
  - [Recap: Pydantic in FastAPI](#recap-pydantic-in-fastapi)
  - [Field Constraints](#field-constraints)
  - [Enums for Fixed Choices](#enums-for-fixed-choices)
  - [field_validator (Pydantic v2)](#field_validator-pydantic-v2)
  - [model_config and ConfigDict](#model_config-and-configdict)
  - [extra=forbid — Reject Unknown Fields](#extraforbid--reject-unknown-fields)
  - [Nested Models](#nested-models)
  - [Model Inheritance](#model-inheritance)
  - [model_dump and Serialization](#model_dump-and-serialization)
  - [Validation Errors in Practice](#validation-errors-in-practice)
  - [OpenAPI and Swagger Benefits](#openapi-and-swagger-benefits)
  - [Refactoring Our Chat Schemas](#refactoring-our-chat-schemas)
  - [💻 Exercises: Day 9](#-exercises-day-9)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 9

## Recap: Pydantic in FastAPI

On **Day 4** you learned that Pydantic models validate request bodies. FastAPI uses them automatically:

```python
@router.post("/completions", response_model=ChatResponse)
async def create_chat_completion(body: ChatRequest) -> ChatResponse:
    ...
```

When a client sends JSON:
1. FastAPI parses the body
2. Pydantic validates against `ChatRequest`
3. If invalid → **422 Unprocessable Entity**
4. If valid → your route receives a typed Python object

Our current schemas live in `app/schemas/chat.py`:

```python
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

Today we go deeper — enums, validators, config, inheritance, and serialization.

## Field Constraints

`Field()` adds validation rules and documentation metadata.

```python
from pydantic import BaseModel, Field

class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(..., min_length=1)
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)
```

| Constraint | Meaning | Example |
|------------|---------|---------|
| `...` | Required field | `Field(...)` |
| `ge` | Greater than or equal | `ge=0.0` |
| `le` | Less than or equal | `le=2.0` |
| `gt` / `lt` | Strictly greater / less | `gt=0` |
| `min_length` | Minimum string/list length | `min_length=1` |
| `max_length` | Maximum string/list length | `max_length=32_000` |
| `pattern` | Regex for strings | `pattern=r"^[a-z]+$"` |

**Example: invalid temperature**

```json
{
  "messages": [{"role": "user", "content": "Hi"}],
  "temperature": 99
}
```

**Example: response (422)**

```json
{
  "detail": [
    {
      "type": "less_than_equal",
      "loc": ["body", "temperature"],
      "msg": "Input should be less than or equal to 2",
      "input": 99
    }
  ]
}
```

## Enums for Fixed Choices

A plain `str` accepts any string — including typos like `"usr"` or `"USER"`.

**Enum** restricts values to a fixed set:

```python
from enum import Enum

class Role(str, Enum):
    user = "user"
    assistant = "assistant"
    system = "system"


class ChatMessage(BaseModel):
    role: Role
    content: str = Field(..., min_length=1, max_length=32_000)
```

Why `class Role(str, Enum)` instead of `class Role(Enum)`?
- Inherits from `str` so JSON serialization stays `"user"` not `"Role.user"`
- OpenAPI shows allowed values in Swagger dropdown

**Example: valid message**

```json
{"role": "user", "content": "Hello"}
```

**Example: invalid role**

```json
{"role": "admin", "content": "Hello"}
```

```json
{
  "detail": [
    {
      "type": "enum",
      "loc": ["body", "messages", 0, "role"],
      "msg": "Input should be 'user', 'assistant' or 'system'",
      "input": "admin"
    }
  ]
}
```

In `/docs`, the role field becomes a **dropdown** with three options — better developer experience.

## field_validator (Pydantic v2)

Sometimes `Field()` constraints are not enough. Use **`@field_validator`** for custom logic.

```python
from pydantic import BaseModel, field_validator

class ChatMessage(BaseModel):
    role: str
    content: str

    @field_validator("content")
    @classmethod
    def content_not_blank(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("content cannot be blank")
        return v.strip()
```

Rules for Pydantic v2 validators:
- Decorate with `@field_validator("field_name")`
- Method must be `@classmethod`
- Return the cleaned value (or raise `ValueError`)

**Example: whitespace-only content**

```json
{"role": "user", "content": "   "}
```

**Example: 422 detail**

```json
{
  "detail": [
    {
      "type": "value_error",
      "loc": ["body", "messages", 0, "content"],
      "msg": "Value error, content cannot be blank",
      "input": "   "
    }
  ]
}
```

After validation, `"  hello  "` becomes `"hello"` because the validator returns `v.strip()`.

### model_validator (multiple fields)

When validation depends on **more than one field**, use `@model_validator`:

```python
from pydantic import model_validator

class ChatRequest(BaseModel):
    messages: list[ChatMessage]
    temperature: float = 0.7

    @model_validator(mode="after")
    def must_have_user_message(self) -> "ChatRequest":
        if not any(m.role == "user" for m in self.messages):
            raise ValueError("at least one message must have role 'user'")
        return self
```

Preview only — you will use this pattern on **Day 12** for business validation.

## model_config and ConfigDict

Pydantic v2 uses **`model_config`** instead of the old inner `class Config`.

```python
from pydantic import BaseModel, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,
        str_min_length=1,
    )

    name: str
```

Common `ConfigDict` options:

| Option | Effect |
|--------|--------|
| `str_strip_whitespace=True` | Strip leading/trailing spaces on all strings |
| `validate_assignment=True` | Re-validate when you change attributes after creation |
| `frozen=True` | Make model immutable (like a tuple) |
| `extra="forbid"` | Reject unknown JSON keys |
| `extra="ignore"` | Silently drop unknown keys (default in many apps) |

**Example: str_strip_whitespace**

```python
user = User(name="  Asabeneh  ")
print(user.name)  # "Asabeneh"
```

## extra=forbid — Reject Unknown Fields

By default, Pydantic v2 **ignores** extra fields in input JSON. For strict APIs, use **`extra="forbid"`**:

```python
class ChatRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")

    messages: list[ChatMessage]
    model: str | None = None
    temperature: float = 0.7
```

**Example: client sends unknown field**

```json
{
  "messages": [{"role": "user", "content": "Hi"}],
  "temperature": 0.7,
  "hack_field": true
}
```

**Example: 422 response**

```json
{
  "detail": [
    {
      "type": "extra_forbidden",
      "loc": ["body", "hack_field"],
      "msg": "Extra inputs are not permitted",
      "input": true
    }
  ]
}
```

Use `extra="forbid"` on public APIs where unexpected fields might indicate client bugs or security probes.

Compare with our **settings** model (`app/config.py`) which uses `extra="ignore"` — environment variables often include extras the app does not define.

## Nested Models

Models can contain other models — like Python classes with attributes that are also classes.

```python
class ChatMessage(BaseModel):
    role: str
    content: str

class ChatRequest(BaseModel):
    messages: list[ChatMessage]   # nested list of models
```

**Example: nested JSON**

```json
{
  "messages": [
    {"role": "system", "content": "You are helpful."},
    {"role": "user", "content": "Explain FastAPI."}
  ],
  "temperature": 0.5
}
```

Pydantic validates **each** message in the list. If message index 1 fails, the error location includes `[1]`:

```text
loc: ["body", "messages", 1, "content"]
```

### Optional nested fields

```python
class Metadata(BaseModel):
    session_id: str
    source: str = "web"

class ChatRequest(BaseModel):
    messages: list[ChatMessage]
    metadata: Metadata | None = None
```

## Model Inheritance

Share common fields across models with **inheritance**:

```python
class ChatRequestBase(BaseModel):
    messages: list[ChatMessage]
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)

class ChatRequest(ChatRequestBase):
    model: str | None = None

class ChatRequestStrict(ChatRequestBase):
    model_config = ConfigDict(extra="forbid")
    model: str   # required in strict variant
```

**Example: using the base in multiple endpoints**

```python
class ChatSummaryRequest(ChatRequestBase):
    max_tokens: int = Field(default=100, le=500)
```

Inheritance reduces duplication. Do not over-nest — two levels is usually enough.

## model_dump and Serialization

Pydantic models are Python objects. To send data to external APIs or databases, convert to a **dict** with **`model_dump()`**:

```python
message = ChatMessage(role="user", content="Hello")
message.model_dump()
# {'role': 'user', 'content': 'Hello'}
```

Our LLM service uses this when calling OpenAI:

```python
# app/services/llm.py

response = await self._client.chat.completions.create(
    model=resolved_model,
    messages=[m.model_dump() for m in messages],
    temperature=temperature,
)
```

Related methods:

| Method | Purpose |
|--------|---------|
| `model_dump()` | Python dict |
| `model_dump_json()` | JSON string |
| `model_dump(exclude={"usage_tokens"})` | Dict without certain fields |
| `model_dump(mode="json")` | JSON-compatible types (Enum → str) |

**Example: model_dump with Enum**

```python
class ChatMessage(BaseModel):
    role: Role
    content: str

msg = ChatMessage(role=Role.user, content="Hi")
msg.model_dump()
# {'role': <Role.user: 'user'>, 'content': 'Hi'}

msg.model_dump(mode="json")
# {'role': 'user', 'content': 'Hi'}
```

Always use `mode="json"` when preparing data for JSON APIs if you have Enums or dates.

## Validation Errors in Practice

FastAPI returns Pydantic errors as **422** with a consistent shape:

```json
{
  "detail": [
    {
      "type": "string_type",
      "loc": ["body", "messages", 0, "content"],
      "msg": "Input should be a valid string",
      "input": 123
    }
  ]
}
```

Reading `loc`:
- `"body"` — request body (vs `"query"`, `"path"`, `"header"`)
- `"messages"` — field name
- `0` — index in the list
- `"content"` — nested field

**Example: empty messages list**

```json
{"messages": [], "temperature": 0.7}
```

```json
{
  "detail": [
    {
      "type": "too_short",
      "loc": ["body", "messages"],
      "msg": "List should have at least 1 item after validation, not 0"
    }
  ]
}
```

You rarely write 422 handlers — FastAPI does it for you. Your job is to define good models.

## OpenAPI and Swagger Benefits

Everything you add to Pydantic models improves auto-generated docs:

| Feature | Swagger effect |
|---------|----------------|
| `Field(..., examples=[...])` | Sample values in UI |
| `Enum` | Dropdown of allowed values |
| `ge` / `le` | Documented constraints |
| `description=` in Field | Help text per field |

Open `/docs` → **chat** → `POST /v1/chat/completions` → Schema tab → see `ChatRequest` structure.

## Refactoring Our Chat Schemas

Here is a production-ready version combining today's topics:

```python
# app/schemas/chat.py (enhanced — exercise goal)

from enum import Enum

from pydantic import BaseModel, ConfigDict, Field, field_validator


class Role(str, Enum):
    user = "user"
    assistant = "assistant"
    system = "system"


class ChatMessage(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    role: Role = Field(..., examples=["user"])
    content: str = Field(..., min_length=1, max_length=32_000)

    @field_validator("content")
    @classmethod
    def content_not_blank(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("content cannot be blank")
        return v


class ChatRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")

    messages: list[ChatMessage] = Field(..., min_length=1)
    model: str | None = None
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)


class ChatResponse(BaseModel):
    model: str
    content: str
    usage_tokens: int | None = None
```

After refactoring, run the server and test in `/docs` — invalid roles and extra fields should fail with clear 422 messages.

🌕 You have mastered advanced Pydantic — enums, validators, config, inheritance, and serialization. These skills keep your API contracts strict and your docs accurate. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 9

### Exercises: Level 1

1. Open `app/schemas/chat.py`. What are the three model classes defined there?
2. What is the default value and valid range for `temperature`?
3. What HTTP status code does FastAPI return when Pydantic validation fails?
4. Create a `Role` enum with values `user`, `assistant`, `system`. Why inherit from both `str` and `Enum`?
5. Add `@field_validator` to strip and reject blank `content`. Test with `"   "` in `/docs`.
6. What does `Field(..., min_length=1)` on `messages` prevent?
7. Send `temperature: 3.0` in Swagger. Copy the `loc` field from the 422 response.
8. What is the difference between `model_dump()` and `model_dump_json()`?
9. Find where `model_dump()` is used in `app/services/llm.py`. Why is it needed there?
10. Add `model_config = ConfigDict(extra="forbid")` to `ChatRequest`. Send an extra field `"foo": 1`. What error type do you get?
11. What does `loc: ["body", "messages", 0, "role"]` tell you about where the error occurred?
12. Add optional `metadata: dict[str, str] | None = None` to `ChatRequest`. Does it appear in `/docs`?
13. What is the max allowed length for `content` in our schema?
14. Convert this model to dict using `model_dump()`: `ChatMessage(role="user", content="Test")`.
15. What Pydantic v2 decorator replaces the old `@validator` from v1?

### Exercises: Level 2

1. Refactor `role: str` to the `Role` enum in `chat.py`. Update any code that compares role strings. Test all three role values in `/docs`.
2. Implement the full enhanced schema from the "Refactoring Our Chat Schemas" section. Confirm Swagger shows a role dropdown.
3. Create `ChatRequestBase` with shared fields and inherit `ChatRequest` from it. Add a second child model `ChatSummaryRequest` with `max_tokens: int = 100`.
4. Write a `@model_validator` on `ChatRequest` that requires at least one message with `role == user`. Test with only `assistant` messages.
5. Use `model_dump(mode="json")` on a `ChatMessage` with `Role.user`. Compare output to plain `model_dump()`. Explain the difference.

🎉 CONGRATULATIONS ! 🎉

[<< Day 8](../08_Day_Project_Structure_and_Routers/08_routers.md) | [Day 10 >>](../10_Day_Dependency_Injection/10_dependencies.md)
