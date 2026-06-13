<div align="center">
  <h1>30 Days Of FastAPI: Day 1 - Introduction</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[Day 2 >>](../02_Day_Setup_and_First_Run/02_setup.md)

---

- [📘 Day 1](#-day-1)
  - [What is an API?](#what-is-an-api)
  - [How the Web Works (Client and Server)](#how-the-web-works-client-and-server)
  - [HTTP Methods](#http-methods)
  - [HTTP Status Codes](#http-status-codes)
  - [JSON — The Language of APIs](#json--the-language-of-apis)
  - [What is REST?](#what-is-rest)
  - [What is FastAPI?](#what-is-fastapi)
  - [FastAPI vs Flask vs Django](#fastapi-vs-flask-vs-django)
  - [Your First FastAPI App (Preview)](#your-first-fastapi-app-preview)
  - [What You Will Build in 30 Days](#what-you-will-build-in-30-days)
  - [💻 Exercises: Day 1](#-exercises-day-1)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 1

## What is an API?

An **API** (Application Programming Interface) is a way for two programs to communicate. When we talk about **Web APIs**, that communication happens over the internet using **HTTP**.

Examples of APIs you use every day:
- A mobile app fetching weather data
- A website calling OpenAI to generate text
- A payment app verifying your bank account

The API does not show you HTML pages like a website. It sends **structured data** — usually **JSON** — that another program can read and use.

```text
Mobile App  ──HTTP request──►  Weather API  ──HTTP response──►  {"temp": 22, "city": "Helsinki"}
```

## How the Web Works (Client and Server)

Every API call has two sides:

| Role | Who | Job |
|------|-----|-----|
| **Client** | Browser, mobile app, curl, Python script | Sends a **request** |
| **Server** | FastAPI app running on uvicorn | Sends a **response** |

A **request** has four important parts:

1. **Method** — what action? (`GET`, `POST`, etc.)
2. **URL** — which resource? (`/users/1`, `/v1/chat/completions`)
3. **Headers** — metadata (`Content-Type: application/json`)
4. **Body** — data sent with POST/PUT (often JSON)

A **response** has three important parts:

1. **Status code** — did it work? (`200`, `404`, `422`)
2. **Headers** — metadata about the response
3. **Body** — the actual data (usually JSON)

**Example: a simple request and response**

```text
Request:
  GET /health HTTP/1.1
  Host: 127.0.0.1:8000

Response:
  HTTP/1.1 200 OK
  Content-Type: application/json

  {"status": "ok", "app": "AI FastAPI"}
```

## HTTP Methods

HTTP methods tell the server **what kind of action** the client wants.

| Method | Purpose | Has body? | Example |
|--------|---------|-----------|---------|
| `GET` | Read / fetch data | No | Get user profile |
| `POST` | Create or trigger action | Yes | Create a chat message |
| `PUT` | Replace entire resource | Yes | Replace user profile |
| `PATCH` | Update part of resource | Yes | Update user email only |
| `DELETE` | Remove resource | Rarely | Delete a conversation |

**Example: REST-style user API**

```text
GET    /users          → list all users
GET    /users/5        → get user with id 5
POST   /users          → create a new user
PUT    /users/5        → replace user 5 completely
PATCH  /users/5        → update one field on user 5
DELETE /users/5        → delete user 5
```

In this project, chat uses `POST` because sending a message creates a completion:

```text
POST /v1/chat/completions
```

## HTTP Status Codes

Status codes tell the client **what happened** on the server. Memorize these common ones:

| Code | Name | When to use |
|------|------|-------------|
| `200` | OK | Request succeeded |
| `201` | Created | New resource created |
| `204` | No Content | Success, no body (e.g. delete) |
| `400` | Bad Request | Client sent invalid data |
| `401` | Unauthorized | Missing or wrong credentials |
| `403` | Forbidden | Authenticated but not allowed |
| `404` | Not Found | Resource does not exist |
| `422` | Unprocessable Entity | Validation failed (Pydantic) |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected server bug |
| `502` | Bad Gateway | Upstream service failed (e.g. OpenAI down) |

**Example: what the client sees**

```text
# Success
200 OK  →  {"content": "Hello!"}

# Validation error (FastAPI + Pydantic)
422 Unprocessable Entity  →  {"detail": [{"loc": ["body", "temperature"], "msg": "..."}]}

# Not found
404 Not Found  →  {"detail": "User not found"}
```

FastAPI returns `422` automatically when request data fails Pydantic validation. You will see this on **Day 4**.

## JSON — The Language of APIs

**JSON** (JavaScript Object Notation) is the standard format for API data. It looks like Python dictionaries and lists.

```json
{
  "name": "Asabeneh",
  "age": 250,
  "country": "Finland",
  "skills": ["Python", "FastAPI", "JavaScript"],
  "address": {
    "city": "Helsinki",
    "zipcode": "02210"
  }
}
```

| JSON type | Python equivalent |
|-----------|-------------------|
| `{}` object | `dict` |
| `[]` array | `list` |
| `"text"` | `str` |
| `42` / `3.14` | `int` / `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

In this project, a chat request body looks like:

```json
{
  "messages": [
    {"role": "user", "content": "Hello FastAPI!"}
  ],
  "temperature": 0.7
}
```

## What is REST?

**REST** (Representational State Transfer) is a style of designing APIs:

1. Use **nouns** for URLs (`/users`, not `/getUsers`)
2. Use **HTTP methods** for actions (`GET` to read, `POST` to create)
3. Return **JSON** representations of resources
4. Be **stateless** — each request has all info needed; server does not remember past requests

**Good REST design:**

```text
GET  /conversations/12/messages   ✅
GET  /getMessages?id=12           ❌ (verb in URL)
```

## What is FastAPI?

**FastAPI** is a modern Python framework for building APIs. It is built on:

- **Starlette** — async web toolkit
- **Pydantic** — data validation
- **uvicorn** — ASGI server that runs your app

Why developers love FastAPI:

1. **Fast** — high performance, comparable to Node.js and Go
2. **Type hints** — write `user_id: int`, get validation + docs for free
3. **Auto documentation** — Swagger UI at `/docs` generated from your code
4. **Async support** — `async def` for LLM calls, databases, HTTP clients
5. **Editor support** — autocomplete and error checking in VS Code / PyCharm

## FastAPI vs Flask vs Django

| | FastAPI | Flask | Django |
|---|---------|-------|--------|
| Best for | APIs, microservices, AI backends | Small apps, scripts | Full websites + admin |
| Validation | Built-in (Pydantic) | Manual or extensions | Django forms/serializers |
| Async | Native | Limited | Django 4+ async views |
| API docs | Auto-generated | Manual | DRF has some support |
| Learning curve | Medium | Easy | Steep |

For **AI backends** (chat, streaming, RAG), FastAPI is the best fit in the Python ecosystem.

## Your First FastAPI App (Preview)

On **Day 2** you will run this. For now, read and understand it:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello FastAPI"}
```

What happens here:

1. `FastAPI()` creates the application
2. `@app.get("/")` registers a route for `GET /`
3. `async def root()` is the function that handles the request
4. `return {"message": ...}` is converted to JSON automatically
5. FastAPI adds this endpoint to `/docs` without extra work

## What You Will Build in 30 Days

By the end of this curriculum, you will understand and extend this project:

```
app/
├── main.py          # App factory, lifespan, exception handlers
├── config.py        # Settings from .env
├── dependencies.py  # Dependency injection
├── routers/         # HTTP endpoints
├── schemas/         # Pydantic models
└── services/        # Business logic + LLM calls
```

You will build:
- Chat completion API (like OpenAI)
- Streaming responses (SSE)
- Health checks for production
- Authentication, testing, Docker, and more

🌕 You have learned the foundation of APIs and FastAPI. Tomorrow you will run your first server. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 1

### Exercises: Level 1

1. What does **API** stand for? Explain it in one sentence.
2. What are the four parts of an HTTP **request**?
3. What are the three parts of an HTTP **response**?
4. What HTTP method would you use to **read** a list of users without changing anything?
5. What HTTP method would you use to **send a chat message** to an AI API?
6. What status code means "success"?
7. What status code means "resource not found"?
8. What status code does FastAPI return when Pydantic validation fails?
9. Convert this Python dict to JSON format on paper:

   ```python
   {"name": "Python", "type": "language", "popular": True}
   ```

10. What is the difference between `401 Unauthorized` and `403 Forbidden`?
11. Is `/getAllUsers` good REST design? Why or why not?
12. Open https://fastapi.tiangolo.com and read the first page of the tutorial.
13. Name two reasons FastAPI is good for **AI backends**.
14. What server will we use to run FastAPI in this project? (Hint: starts with "u")
15. What URL will show interactive API documentation? (You will open it on Day 2)

### Exercises: Level 2

1. A client sends `POST /v1/chat/completions` with JSON body but forgets `Content-Type: application/json`. What might go wrong?
2. Design a simple REST API for a **todo app** with 5 endpoints. Write method + URL for each (e.g. `GET /todos`).
3. A user sends `temperature: 99` but the API only allows 0.0–2.0. What status code and who returns it — your code or FastAPI?
4. Explain the full journey of a request: browser → uvicorn → FastAPI route → JSON response. Use a diagram or numbered steps.
5. Compare JSON and Python dict syntax. List three similarities and one difference.

🎉 CONGRATULATIONS ! 🎉

[Day 2 >>](../02_Day_Setup_and_First_Run/02_setup.md)
