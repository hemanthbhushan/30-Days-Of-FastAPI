<div align="center">
  <h1>30 Days Of FastAPI: Day 20 - Authentication</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 19](../19_Day_File_Uploads/19_uploads.md) | [Day 21 >>](../21_Day_Testing/21_testing.md)

---

- [📘 Day 20](#-day-20)
  - [Why Authenticate AI APIs?](#why-authenticate-ai-apis)
  - [Authentication vs Authorization](#authentication-vs-authorization)
  - [API Keys — Simplest Pattern](#api-keys--simplest-pattern)
  - [Header-Based API Key Dependency](#header-based-api-key-dependency)
  - [Query and Cookie API Keys](#query-and-cookie-api-keys)
  - [OAuth2 Overview](#oauth2-overview)
  - [OAuth2PasswordBearer in FastAPI](#oauth2passwordbearer-in-fastapi)
  - [JWT Overview](#jwt-overview)
  - [JWT Structure and Claims](#jwt-structure-and-claims)
  - [Security Schemes in OpenAPI](#security-schemes-in-openapi)
  - [Protecting Chat Routes](#protecting-chat-routes)
  - [Optional vs Required Auth](#optional-vs-required-auth)
  - [Auth and Dependency Injection](#auth-and-dependency-injection)
  - [Common Mistakes](#common-mistakes)
  - [Production Auth Checklist](#production-auth-checklist)
  - [Relating Auth to Our Project](#relating-auth-to-our-project)
  - [💻 Exercises: Day 20](#-exercises-day-20)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 20

## Why Authenticate AI APIs?

Our chat endpoints are **open by default** — fine for local learning, dangerous in production:

| Risk without auth | Consequence |
|-------------------|-------------|
| Anyone calls `/v1/chat/completions` | Unlimited OpenAI spend |
| Scrapers abuse your GPU/CPU | High cloud bills |
| No user identity | No audit logs or quotas |
| File uploads (Day 19) exposed | Malware storage, data leaks |

Authentication answers: **"Who is calling?"** FastAPI's `Security` utilities integrate with OpenAPI — `/docs` shows a lock icon on protected routes.

## Authentication vs Authorization

| Term | Question | Example |
|------|----------|---------|
| **Authentication (AuthN)** | Who are you? | Valid API key or JWT |
| **Authorization (AuthZ)** | What may you do? | Free tier: 10 req/min; Pro: streaming |

Today focuses on **AuthN** — verifying credentials. Rate limits and roles build on top (**Day 25**, custom dependencies).

```text
Request + credential  →  AuthN passes  →  AuthZ checks scope  →  route handler
```

## API Keys — Simplest Pattern

Many AI APIs (including OpenAI) use **API keys** in headers:

```text
Authorization: Bearer sk-proj-...
```

Or custom headers:

```text
X-API-Key: your-secret-key-here
```

For **your** FastAPI service, you issue keys to clients — separate from `OPENAI_API_KEY` in `.env` which your **server** uses to call OpenAI.

```text
Client ──X-API-Key──► Your FastAPI ──OPENAI_API_KEY──► OpenAI
         (user auth)                    (server secret)
```

Never confuse these two keys.

## Header-Based API Key Dependency

FastAPI provides `APIKeyHeader`:

```python
from fastapi import Depends, HTTPException, Security, status
from fastapi.security import APIKeyHeader

API_KEY_HEADER = APIKeyHeader(name="X-API-Key", auto_error=False)

VALID_KEYS = {"dev-key-123", "prod-key-456"}  # use env / DB in production


async def verify_api_key(api_key: str | None = Security(API_KEY_HEADER)) -> str:
    if api_key is None or api_key not in VALID_KEYS:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or missing API key",
        )
    return api_key
```

Protect a route:

```python
@router.post("/completions", dependencies=[Depends(verify_api_key)])
async def create_chat_completion(...):
    ...
```

Or inject the verified key:

```python
async def create_chat_completion(
    body: ChatRequest,
    api_key: str = Depends(verify_api_key),
    service: LLMService = Depends(llm_service),
):
    ...
```

**Example success:**

```bash
curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "X-API-Key: dev-key-123" \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

**Example failure:**

```bash
curl -s -i http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

```text
HTTP/1.1 401 Unauthorized
{"detail":"Invalid or missing API key"}
```

## Query and Cookie API Keys

FastAPI also ships:

```python
from fastapi.security import APIKeyQuery, APIKeyCookie

api_key_query = APIKeyQuery(name="api_key")
api_key_cookie = APIKeyCookie(name="session")
```

| Location | Use case | Security |
|----------|----------|----------|
| Header | Server-to-server, mobile apps | Best default |
| Query | Quick tests, webhooks | Keys appear in logs/URLs — avoid |
| Cookie | Browser sessions | Needs HTTPS + HttpOnly |

For AI APIs, **prefer headers**. Query keys leak in browser history and server access logs.

**Example query (not recommended for production):**

```text
GET /v1/chat/completions?api_key=secret
```

## OAuth2 Overview

**OAuth2** delegates authentication to an identity provider (Google, GitHub, Auth0):

```text
User  →  Login with Google  →  Access token  →  Your API
```

Flows include:

| Flow | Use case |
|------|----------|
| Authorization Code | Web apps with backend |
| Client Credentials | Machine-to-machine |
| Password (legacy) | Trusted first-party apps only |

FastAPI docs demonstrate OAuth2 with password flow for learning — production apps often use Auth0, Keycloak, or cloud IAM.

Our project uses API keys for simplicity; OAuth2 patterns matter when you add a user-facing login UI.

## OAuth2PasswordBearer in FastAPI

For **Bearer tokens** (often JWT):

```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

async def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    user = decode_and_verify_token(token)
    if user is None:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user
```

`OAuth2PasswordBearer`:

1. Expects `Authorization: Bearer <token>` header
2. Returns `401` if missing (when `auto_error=True`)
3. Registers security scheme in OpenAPI

**Example request:**

```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  http://127.0.0.1:8000/v1/chat/completions ...
```

The `tokenUrl="token"` tells `/docs` where to obtain tokens — usually a `POST /token` login route you implement.

## JWT Overview

**JWT** (JSON Web Token) is a signed string carrying claims:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyMSJ9.signature
```

Parts separated by `.`:

1. **Header** — algorithm (`HS256`, `RS256`)
2. **Payload** — claims (`sub`, `exp`, `scope`)
3. **Signature** — proves integrity with secret/public key

Server verifies signature — no session store required (stateless).

**Create token (conceptual):**

```python
import jwt
from datetime import datetime, timedelta, timezone

SECRET = "change-me-in-production"

def create_access_token(subject: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(hours=1)
    payload = {"sub": subject, "exp": expire}
    return jwt.encode(payload, SECRET, algorithm="HS256")
```

**Verify token:**

```python
def decode_token(token: str) -> dict:
    return jwt.decode(token, SECRET, algorithms=["HS256"])
```

Use `python-jose` or `PyJWT` in real projects. Store `SECRET` in environment — never in source code.

## JWT Structure and Claims

Common claims:

| Claim | Meaning |
|-------|---------|
| `sub` | Subject — user id |
| `exp` | Expiration unix timestamp |
| `iat` | Issued at |
| `scope` | Permissions string |

**Example decoded payload:**

```json
{
  "sub": "user-42",
  "exp": 1718280000,
  "scope": "chat:write"
}
```

Expired token → `401`:

```text
jwt.ExpiredSignatureError: Signature has expired
```

Map to HTTP response in your dependency.

## Security Schemes in OpenAPI

When you use `Security()` or `OAuth2PasswordBearer`, `/docs` adds **Authorize** button.

```python
from fastapi.security import HTTPBearer

bearer = HTTPBearer()

@router.get("/protected")
async def protected(credentials=Depends(bearer)):
    return {"scheme": credentials.scheme, "token": credentials.credentials}
```

Users paste token in Swagger UI — convenient for development.

**Our chat OpenAPI today:** no lock — add `dependencies=[Depends(verify_api_key)]` to see locks on `POST /v1/chat/completions`.

## Protecting Chat Routes

Example integrating auth with existing `app/routers/chat.py` pattern:

```python
# app/dependencies.py (additions)
from fastapi import HTTPException, Security, status
from fastapi.security import APIKeyHeader

_api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)


async def require_api_key(
    key: str | None = Security(_api_key_header),
    settings: Settings = Depends(get_settings),
) -> str:
    expected = settings.api_key  # add to Settings from env
    if expected is None:
        return ""  # auth disabled in dev
    if key != expected:
        raise HTTPException(status_code=401, detail="Invalid API key")
    return key
```

Router:

```python
@router.post(
    "/completions",
    response_model=ChatResponse,
    dependencies=[Depends(require_api_key)],
)
async def create_chat_completion(...):
    ...
```

Health endpoints often stay **public** — load balancers need `/health` without keys.

## Optional vs Required Auth

**Required** — missing key fails:

```python
APIKeyHeader(name="X-API-Key", auto_error=True)
```

**Optional** — route works without key, extra features with key:

```python
async def optional_key(key: str | None = Security(APIKeyHeader(..., auto_error=False))):
    return key

@router.post("/completions")
async def chat(..., api_key: str | None = Depends(optional_key)):
    if api_key:
        # higher rate limit
        ...
```

Our learning project keeps auth off by default — enable via `.env` for staging.

## Auth and Dependency Injection

Auth fits naturally into DI (**Day 10**):

```text
create_chat_completion
    ├── Depends(require_api_key)   # runs first
    ├── Depends(llm_service)
    └── body: ChatRequest
```

Order matters when dependencies depend on each other:

```python
async def get_current_user(token: str = Depends(oauth2_scheme)) -> User: ...
async def require_admin(user: User = Depends(get_current_user)) -> User:
    if not user.is_admin:
        raise HTTPException(status_code=403, detail="Admin only")
    return user
```

403 **Forbidden** vs 401 **Unauthorized**:

- 401 — not authenticated (missing/bad credential)
- 403 — authenticated but not allowed

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Hardcoding API keys in source | Environment variables |
| Logging full `Authorization` header | Redact secrets in logs |
| JWT without `exp` | Always set expiration |
| Symmetric secret in git | Rotate keys, use secrets manager |
| Auth on `/health` | Keep liveness public (Day 17) |
| Same key for OpenAI and your API | Separate server vs client credentials |

**Example leak:**

```python
# NEVER
OPENAI_API_KEY = "sk-live-abc123"  # in git history forever
```

Use `.env` like our project:

```env
OPENAI_API_KEY=sk-...
# Future: API_KEY=your-client-key
```

## Production Auth Checklist

Before shipping:

1. HTTPS everywhere (TLS terminates at load balancer)
2. API keys in secrets manager (GCP Secret Manager, AWS Secrets Manager)
3. Key rotation procedure documented
4. Per-user or per-tenant keys for billing
5. Rate limiting per key (**Day 25**)
6. Audit log: who called what model (**Day 26**)
7. OAuth2/OIDC for human users; API keys for automation

**Example multi-tenant header:**

```text
X-API-Key: tenant_a_key_xyz
```

Map key → tenant id → usage quota in dependency.

## Relating Auth to Our Project

Current state:

| Component | Auth today |
|-----------|------------|
| `POST /v1/chat/completions` | Open |
| `POST /v1/chat/completions/stream` | Open |
| `GET /health`, `/ready` | Open (by design) |
| `OPENAI_API_KEY` in `.env` | Server → OpenAI only |

Your capstone (**Day 29**) may add `API_KEY` to `Settings` and protect chat routes.

**Settings extension preview:**

```python
# app/config.py
api_key: str | None = None  # CLIENT API key for your service
```

```env
API_KEY=local-dev-key-change-me
```

FastAPI + Security + DI = auth that tests well with overrides (**Day 21**).

🌕 You have learned authentication — API keys, OAuth2PasswordBearer, JWT overview, and FastAPI Security schemes. Protecting your LLM endpoints is essential before any public deployment. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 20

### Exercises: Level 1

1. What is the difference between authentication and authorization?
2. Why should `/health` usually stay unauthenticated?
3. What HTTP status code means missing or invalid credentials?
4. What HTTP status code means authenticated but not permitted?
5. Where should clients send an API key — header, query, or cookie — for server APIs?
6. What class reads `X-API-Key` from headers in FastAPI?
7. What header format does OAuth2 Bearer use?
8. Name the three parts of a JWT separated by dots.
9. What claim stores expiration time in a JWT?
10. What is the difference between `OPENAI_API_KEY` and a client `API_KEY` for your service?
11. What FastAPI feature adds a lock icon to routes in `/docs`?
12. What does `OAuth2PasswordBearer(tokenUrl="token")` document?
13. Write a curl command with `-H "X-API-Key: test"` for chat completions.
14. Why is `auto_error=False` useful for optional API keys?
15. Name one auth mistake that exposes secrets in git history.

### Exercises: Level 2

1. Add `api_key: str | None = None` to `Settings` and `require_api_key` dependency. Protect `POST /v1/chat/completions` only. Test with and without header.
2. Implement a minimal `POST /token` that returns a fake JWT string for username/password (hardcoded user for learning). Wire `OAuth2PasswordBearer` to a protected `GET /me` route.
3. Explain in a paragraph why JWT `exp` is critical for stolen token scenarios.
4. Design an auth scheme where free users get non-streaming only and Pro users get streaming — describe AuthZ checks, not full code.
5. Compare API keys vs OAuth2 for a B2B AI SaaS product. List two pros and two cons of each.

🎉 CONGRATULATIONS ! 🎉

[<< Day 19](../19_Day_File_Uploads/19_uploads.md) | [Day 21 >>](../21_Day_Testing/21_testing.md)
