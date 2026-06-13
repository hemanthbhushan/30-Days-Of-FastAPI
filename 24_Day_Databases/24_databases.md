<div align="center">
  <h1>30 Days Of FastAPI: Day 24 - Databases</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 23](../23_Day_Background_Tasks/23_background.md) | [Day 25 >>](../25_Day_Caching_Rate_Limiting/25_caching.md)

---

- [📘 Day 24](#-day-24)
  - [Why Databases for AI APIs?](#why-databases-for-ai-apis)
  - [Sync vs Async ORM](#sync-vs-async-orm)
  - [Installing SQLAlchemy Async](#installing-sqlalchemy-async)
  - [Engine and Session Factory](#engine-and-session-factory)
  - [The get_db Dependency](#the-get_db-dependency)
  - [Declarative Models](#declarative-models)
  - [Relationships](#relationships)
  - [Queries with select()](#queries-with-select)
  - [Create, Update, Delete](#create-update-delete)
  - [Pydantic vs SQLAlchemy Models](#pydantic-vs-sqlalchemy-models)
  - [Lifespan Integration](#lifespan-integration)
  - [AI-Specific Table Design](#ai-specific-table-design)
  - [Alembic Migrations](#alembic-migrations)
  - [SQLite for Dev, Postgres for Prod](#sqlite-for-dev-postgres-for-prod)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 24](#-exercises-day-24)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 24

## Why Databases for AI APIs?

Chat APIs need **memory**. Without a database:

- Conversations disappear when the server restarts
- You can't bill users by token usage
- RAG documents have nowhere to live
- Analytics and audit trails vanish

```text
In-memory dict          Database
────────────────        ────────────────────────
Fast to prototype       Survives restarts
Lost on deploy          Queryable, indexed
No relations            Foreign keys, joins
One process only        Shared across workers
```

**Production AI APIs** almost always persist:

| Data | Table examples |
|------|----------------|
| Chat history | `conversations`, `messages` |
| Users & auth | `users`, `api_keys` |
| RAG corpus | `documents`, `chunks`, `embeddings` |
| Billing | `usage_logs`, `subscriptions` |

## Sync vs Async ORM

FastAPI routes are often `async def`. If you use a **sync** database driver inside them, you **block the event loop** — one slow query stalls all concurrent requests.

```python
# ❌ Blocks event loop in async route
@router.get("/users")
async def list_users():
    users = session.query(User).all()  # sync driver
    return users
```

**Solution:** Use **SQLAlchemy 2.0 async** with an async driver.

| Database | Async driver | Connection URL prefix |
|----------|--------------|----------------------|
| PostgreSQL | asyncpg | `postgresql+asyncpg://` |
| SQLite | aiosqlite | `sqlite+aiosqlite://` |
| MySQL | aiomysql | `mysql+aiomysql://` |

```python
# ✅ Non-blocking
@router.get("/users")
async def list_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User).limit(20))
    return result.scalars().all()
```

## Installing SQLAlchemy Async

```bash
# PostgreSQL (recommended for production)
uv add "sqlalchemy[asyncio]" asyncpg

# SQLite (great for local dev)
uv add "sqlalchemy[asyncio]" aiosqlite

# Alembic for migrations
uv add alembic
```

Add to `.env`:

```env
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/aifastapi
# Dev fallback:
# DATABASE_URL=sqlite+aiosqlite:///./dev.db
```

Update `app/config.py`:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str = "sqlite+aiosqlite:///./dev.db"

    model_config = SettingsConfigDict(env_file=".env")
```

## Engine and Session Factory

The **engine** manages connections to the database. The **session factory** creates `AsyncSession` objects for each request.

```python
# app/db.py
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from app.config import Settings

def create_engine_from_settings(settings: Settings):
    return create_async_engine(
        settings.database_url,
        echo=settings.debug,  # log SQL in dev
        pool_pre_ping=True,   # verify connections before use
    )

def create_session_factory(engine):
    return async_sessionmaker(
        engine,
        class_=AsyncSession,
        expire_on_commit=False,  # objects usable after commit
    )
```

### What each piece does

| Object | Role |
|--------|------|
| `create_async_engine` | Connection pool to DB |
| `async_sessionmaker` | Factory for sessions |
| `AsyncSession` | Unit of work — queries, commits |

**Output** (with `echo=True` in dev):

```text
INFO sqlalchemy.engine.Engine SELECT conversations.id, conversations.title ...
INFO sqlalchemy.engine.Engine [generated in 0.00012s] ()
```

## The get_db Dependency

FastAPI dependencies with `yield` are perfect for database sessions — open at start, close at end.

```python
from collections.abc import AsyncIterator
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

### Using in a route

```python
@router.get("/conversations")
async def list_conversations(
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(
        select(Conversation).order_by(Conversation.created_at.desc()).limit(20)
    )
    return result.scalars().all()
```

```bash
curl http://127.0.0.1:8000/v1/conversations
```

```json
[
  {"id": 1, "user_id": "u1", "title": "FastAPI help"},
  {"id": 2, "user_id": "u1", "title": "RAG design"}
]
```

### Why yield + commit?

- **yield** — route runs with an open session
- **commit** — saves changes if no exception
- **rollback** — undoes on error
- **async with** — closes session automatically

## Declarative Models

SQLAlchemy 2.0 uses typed `Mapped` columns — clean and IDE-friendly.

```python
# app/models/base.py
from datetime import datetime
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import func

class Base(DeclarativeBase):
    pass

class Conversation(Base):
    __tablename__ = "conversations"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[str] = mapped_column(index=True)
    title: Mapped[str] = mapped_column(default="New chat")
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
```

### Message model

```python
from sqlalchemy import ForeignKey, Text
from sqlalchemy.orm import relationship

class Message(Base):
    __tablename__ = "messages"

    id: Mapped[int] = mapped_column(primary_key=True)
    conversation_id: Mapped[int] = mapped_column(ForeignKey("conversations.id"))
    role: Mapped[str] = mapped_column()  # system | user | assistant
    content: Mapped[str] = mapped_column(Text)
    tokens: Mapped[int | None] = mapped_column(default=None)
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

    conversation: Mapped["Conversation"] = relationship(back_populates="messages")
```

Add to `Conversation`:

```python
messages: Mapped[list["Message"]] = relationship(
    back_populates="conversation",
    cascade="all, delete-orphan",
)
```

## Relationships

```text
User (string id in JWT) ──► many Conversations ──► many Messages
```

```python
# Load conversation with messages
stmt = (
    select(Conversation)
    .where(Conversation.id == conv_id)
    .options(selectinload(Conversation.messages))
)
result = await db.execute(stmt)
conversation = result.scalar_one_or_none()
```

**Output shape:**

```json
{
  "id": 1,
  "title": "FastAPI help",
  "messages": [
    {"role": "user", "content": "What is Depends()?"},
    {"role": "assistant", "content": "Depends() is FastAPI's dependency injection..."}
  ]
}
```

## Queries with select()

SQLAlchemy 2.0 style uses `select()` — not legacy `session.query()`.

```python
from sqlalchemy import select

# List all
await db.execute(select(Conversation))

# Filter
await db.execute(
    select(Conversation).where(Conversation.user_id == user_id)
)

# One row
await db.execute(
    select(Conversation).where(Conversation.id == conv_id)
)
conversation = result.scalar_one_or_none()  # None if missing

# Count
from sqlalchemy import func
await db.execute(select(func.count()).select_from(Message))
```

### Pagination

```python
@router.get("/conversations")
async def list_conversations(
    skip: int = 0,
    limit: int = Query(default=20, le=100),
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(
        select(Conversation)
        .order_by(Conversation.id.desc())
        .offset(skip)
        .limit(limit)
    )
    return result.scalars().all()
```

## Create, Update, Delete

### Create

```python
@router.post("/conversations", status_code=201)
async def create_conversation(
    body: ConversationCreate,
    db: AsyncSession = Depends(get_db),
):
    conv = Conversation(user_id=body.user_id, title=body.title)
    db.add(conv)
    await db.flush()  # get conv.id before commit
    return conv
```

### Update

```python
@router.patch("/conversations/{conv_id}")
async def update_conversation(
    conv_id: int,
    body: ConversationUpdate,
    db: AsyncSession = Depends(get_db),
):
    conv = await db.get(Conversation, conv_id)
    if not conv:
        raise HTTPException(status_code=404, detail="Conversation not found")
    if body.title is not None:
        conv.title = body.title
    return conv
```

### Delete

```python
@router.delete("/conversations/{conv_id}", status_code=204)
async def delete_conversation(conv_id: int, db: AsyncSession = Depends(get_db)):
    conv = await db.get(Conversation, conv_id)
    if not conv:
        raise HTTPException(status_code=404, detail="Conversation not found")
    await db.delete(conv)
```

## Pydantic vs SQLAlchemy Models

Keep them **separate**. They serve different layers.

| Layer | Model type | Purpose |
|-------|------------|---------|
| HTTP | Pydantic `schemas/` | Request validation, response shape |
| Database | SQLAlchemy `models/` | Tables, columns, relationships |

```python
# app/schemas/conversation.py
from pydantic import BaseModel, ConfigDict
from datetime import datetime

class ConversationCreate(BaseModel):
    user_id: str
    title: str = "New chat"

class ConversationResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    user_id: str
    title: str
    created_at: datetime
```

```python
@router.get("/conversations/{id}", response_model=ConversationResponse)
async def get_conversation(id: int, db: AsyncSession = Depends(get_db)):
    conv = await db.get(Conversation, id)
    if not conv:
        raise HTTPException(404, "Conversation not found")
    return conv  # Pydantic reads ORM via from_attributes=True
```

**Never** expose SQLAlchemy models directly if they contain internal fields you don't want in JSON.

## Lifespan Integration

Create the engine once at startup; dispose on shutdown.

```python
# app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.db import create_engine_from_settings, create_session_factory

@asynccontextmanager
async def lifespan(app: FastAPI):
    settings = get_settings()
    engine = create_engine_from_settings(settings)
    app.state.engine = engine
    app.state.session_factory = create_session_factory(engine)

    # Dev only: create tables (use Alembic in prod)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    yield

    await engine.dispose()

app = FastAPI(lifespan=lifespan)
```

Updated `get_db` using app state:

```python
async def get_db(request: Request) -> AsyncIterator[AsyncSession]:
    factory = request.app.state.session_factory
    async with factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

## AI-Specific Table Design

### conversations + messages

```text
conversations
├── id (PK)
├── user_id (indexed)
├── title
└── created_at

messages
├── id (PK)
├── conversation_id (FK → conversations.id)
├── role (system|user|assistant)
├── content (TEXT)
├── tokens (nullable)
└── created_at
```

### usage_logs (billing)

```python
class UsageLog(Base):
    __tablename__ = "usage_logs"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[str] = mapped_column(index=True)
    model: Mapped[str]
    prompt_tokens: Mapped[int]
    completion_tokens: Mapped[int]
    cost_usd: Mapped[float]
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
```

### embeddings (RAG — Day 27)

```python
class DocumentChunk(Base):
    __tablename__ = "document_chunks"

    id: Mapped[int] = mapped_column(primary_key=True)
    document_id: Mapped[str] = mapped_column(index=True)
    content: Mapped[str] = mapped_column(Text)
    embedding: Mapped[list[float] | None]  # or pgvector column
    chunk_index: Mapped[int]
```

## Alembic Migrations

**Never** edit production schema by hand. Use **Alembic** to version migrations.

### Initialize

```bash
uv run alembic init alembic
```

Edit `alembic/env.py` to use async engine and import `Base.metadata`.

### Create migration

```bash
uv run alembic revision --autogenerate -m "add conversations and messages"
```

Generated file (sketch):

```python
def upgrade():
    op.create_table(
        "conversations",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("user_id", sa.String(), nullable=False),
        sa.Column("title", sa.String(), nullable=False),
    )

def downgrade():
    op.drop_table("conversations")
```

### Apply

```bash
uv run alembic upgrade head
```

**Output:**

```text
INFO  [alembic.runtime.migration] Running upgrade  -> abc123, add conversations
```

### Workflow

```text
1. Change SQLAlchemy models
2. alembic revision --autogenerate -m "describe change"
3. Review generated migration (always review!)
4. alembic upgrade head
5. Commit migration file to git
```

## SQLite for Dev, Postgres for Prod

| Environment | Database | Why |
|-------------|----------|-----|
| Local dev | SQLite + aiosqlite | Zero setup, file-based |
| CI tests | SQLite in-memory | Fast, isolated |
| Production | PostgreSQL + asyncpg | Concurrent writes, pgvector |

```python
# config.py — switch via env
database_url: str = "sqlite+aiosqlite:///./dev.db"
# prod: postgresql+asyncpg://user:pass@db:5432/aifastapi
```

Docker Compose (Day 28) will run Postgres alongside your API.

## Common Mistakes

### Mistake 1 — Forgetting await

```python
# ❌ Returns coroutine, not rows
result = db.execute(select(User))

# ✅
result = await db.execute(select(User))
```

### Mistake 2 — Sharing one session across requests

Each request needs its **own** session via `get_db`. Never use a global session.

### Mistake 3 — N+1 queries

```python
# ❌ One query per conversation for messages
for conv in conversations:
    print(conv.messages)  # lazy load in async = trouble

# ✅ Eager load
.options(selectinload(Conversation.messages))
```

### Mistake 4 — Returning ORM objects with lazy relationships

Always load what you need or use explicit response schemas.

### Mistake 5 — create_all in production

Use Alembic. `create_all` doesn't migrate existing data safely.

🌕 You have learned async SQLAlchemy, sessions, models, and Alembic. Tomorrow you protect your API with Redis caching and rate limits. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 24

### Exercises: Level 1

1. Why use an **async** database driver with async FastAPI routes?
2. What URL prefix does PostgreSQL use with asyncpg?
3. What does `create_async_engine` do?
4. What does `async_sessionmaker` create?
5. Why does `get_db` use `yield` instead of `return`?
6. What happens in `get_db` when the route raises an exception?
7. What is `expire_on_commit=False` for?
8. Sketch an ER diagram: User → Conversations → Messages (label PK/FK).
9. What is the difference between `scalar_one_or_none()` and `scalars().all()`?
10. What goes in a **Pydantic schema** vs a **SQLAlchemy model**?
11. What does `ConfigDict(from_attributes=True)` enable?
12. Why use Alembic instead of `Base.metadata.create_all` in production?
13. Name two AI-specific tables you might add beyond conversations.
14. What HTTP status code should `POST /conversations` return on success?
15. What status code when `GET /conversations/999` doesn't exist?

### Exercises: Level 2

1. Write a complete `get_db` dependency with `yield`, commit on success, rollback on error, and session close.
2. Implement `Conversation` and `Message` SQLAlchemy models with a one-to-many relationship and cascade delete.
3. Add `POST /v1/conversations` and `GET /v1/conversations/{id}` with separate Pydantic request/response schemas.
4. Wire the engine and session factory into FastAPI **lifespan** and dispose the engine on shutdown.
5. **Stretch:** Initialize Alembic, autogenerate a migration for your models, run `upgrade head`, and verify tables exist with a sqlite CLI or psql.

🎉 CONGRATULATIONS ! 🎉

[<< Day 23](../23_Day_Background_Tasks/23_background.md) | [Day 25 >>](../25_Day_Caching_Rate_Limiting/25_caching.md)
