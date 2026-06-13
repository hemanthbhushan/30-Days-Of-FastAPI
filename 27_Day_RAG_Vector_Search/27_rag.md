<div align="center">
  <h1>30 Days Of FastAPI: Day 27 - RAG & Vector Search</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 26](../26_Day_Logging_Observability/26_observability.md) | [Day 28 >>](../28_Day_Docker_Deployment/28_docker.md)

---

- [📘 Day 27](#-day-27)
  - [What is RAG?](#what-is-rag)
  - [RAG vs Fine-Tuning vs Long Context](#rag-vs-fine-tuning-vs-long-context)
  - [The RAG Pipeline](#the-rag-pipeline)
  - [Architecture in FastAPI](#architecture-in-fastapi)
  - [Document Ingestion](#document-ingestion)
  - [Chunking Strategies](#chunking-strategies)
  - [Embeddings Explained](#embeddings-explained)
  - [Vector Databases](#vector-databases)
  - [Retrieval Service](#retrieval-service)
  - [The Ask Endpoint](#the-ask-endpoint)
  - [System Prompts for RAG](#system-prompts-for-rag)
  - [Streaming RAG Answers](#streaming-rag-answers)
  - [Evaluation and Quality](#evaluation-and-quality)
  - [Common Mistakes](#common-mistakes)
  - [💻 Exercises: Day 27](#-exercises-day-27)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 27

## What is RAG?

**RAG** — **Retrieval-Augmented Generation** — gives the LLM **relevant context** from your own documents before it answers.

Without RAG, the model only knows its training data (cutoff date, no your-company docs). With RAG:

```text
User: "What is our refund policy?"

Without RAG:
  LLM guesses or hallucinates a generic refund policy

With RAG:
  1. Embed question → vector
  2. Search vector DB → top 3 policy chunks
  3. LLM reads chunks + question → accurate answer with sources
```

RAG is the standard pattern for **document Q&A**, **support bots**, and **internal knowledge bases**.

## RAG vs Fine-Tuning vs Long Context

| Approach | When to use | Pros | Cons |
|----------|-------------|------|------|
| **RAG** | Dynamic docs, FAQs, manuals | Updatable, cite sources | Retrieval quality matters |
| **Fine-tuning** | Style, format, domain tone | Consistent voice | Expensive, stale data |
| **Long context** | Small corpus fits in window | Simple pipeline | Costly tokens, slower |

```text
1000-page handbook     → RAG (retrieve relevant pages)
Medical billing codes  → RAG + structured DB
"Always reply as pirate" → fine-tuning or system prompt
5-page contract        → long context (maybe no RAG needed)
```

Most production AI apps use **RAG first** — fine-tune only when retrieval isn't enough.

## The RAG Pipeline

### Ingestion (offline / background)

```text
Document upload
    → extract text (PDF, HTML, markdown)
    → split into chunks (500–1000 tokens each)
    → embed each chunk → vector[1536]
    → store {chunk_id, text, vector, metadata} in vector DB
```

### Query (online / request time)

```text
User question
    → embed question → vector
    → similarity search → top-k chunks
    → build prompt: system + context + question
    → LLM generate answer
    → return answer + source citations
```

```text
┌──────────┐    ┌─────────────┐    ┌───────────┐    ┌─────┐
│  User    │───►│  FastAPI    │───►│ Vector DB │───►│ LLM │
│ question │    │ /v1/ask     │    │ top-k     │    │     │
└──────────┘    └─────────────┘    └───────────┘    └─────┘
                     │                                  │
                     └──────── answer + sources ◄───────┘
```

Latency budget: embed (~50ms) + search (~20ms) + LLM (~1–3s).

## Architecture in FastAPI

Keep layers clean — same pattern as the rest of this curriculum:

```text
app/
├── routers/
│   ├── rag.py          # POST /ask, POST /documents
│   └── documents.py    # upload, list, delete
├── schemas/
│   └── rag.py          # RAGRequest, RAGResponse, DocumentCreate
├── services/
│   ├── retrieval.py    # embed + vector search
│   ├── ingestion.py    # chunk + store
│   └── llm.py          # generate with context
└── models/
    └── document.py     # SQLAlchemy metadata (optional)
```

| Layer | Responsibility |
|-------|----------------|
| Router | HTTP, validation, status codes |
| RetrievalService | Embeddings, similarity search |
| LLMService | Prompt assembly, completion |
| IngestionService | Chunk documents, enqueue jobs |

## Document Ingestion

### Upload endpoint

```python
from fastapi import UploadFile, BackgroundTasks

@router.post("/documents", status_code=202)
async def upload_document(
    file: UploadFile,
    background_tasks: BackgroundTasks,
    ingestion: IngestionService = Depends(get_ingestion_service),
):
    doc_id = await ingestion.save_upload(file)
    background_tasks.add_task(ingestion.process_document, doc_id)
    return {"doc_id": doc_id, "status": "processing"}
```

For large files, use a **job queue** (Day 23) instead of BackgroundTasks.

### Document schema

```python
class DocumentCreate(BaseModel):
    title: str
    source_url: str | None = None

class DocumentResponse(BaseModel):
    id: str
    title: str
    status: str  # pending | processing | ready | failed
    chunk_count: int = 0
    created_at: datetime
```

### Text extraction sketch

```python
async def extract_text(file: UploadFile) -> str:
    if file.content_type == "text/plain":
        return (await file.read()).decode("utf-8")
    if file.content_type == "application/pdf":
        return extract_pdf(await file.read())  # pypdf, pdfplumber
    raise HTTPException(415, "Unsupported file type")
```

**Output after processing:**

```json
{"id": "doc-42", "title": "Refund Policy", "status": "ready", "chunk_count": 12}
```

## Chunking Strategies

LLMs have context limits. Split long documents into **chunks** small enough to retrieve precisely.

| Strategy | How | Best for |
|----------|-----|----------|
| Fixed size | 500 tokens, 50 overlap | General text |
| Paragraph | Split on `\n\n` | Articles, docs |
| Semantic | Split by topic (LLM) | Mixed content |
| Markdown headers | Split on `#` | Technical docs |

```python
def chunk_text(text: str, size: int = 500, overlap: int = 50) -> list[str]:
    words = text.split()
    chunks = []
    start = 0
    while start < len(words):
        end = start + size
        chunks.append(" ".join(words[start:end]))
        start = end - overlap
    return chunks
```

**Example:**

```text
Original: 3000-word policy document
Chunks: 8 chunks × ~400 words, 50-word overlap
```

Overlap prevents sentences split across chunk boundaries from losing meaning.

## Embeddings Explained

An **embedding** is a list of floats (e.g. 1536 dimensions) representing **semantic meaning**.

```text
"refund within 30 days"  → [0.02, -0.11, 0.38, ...]
"return policy one month" → [0.03, -0.10, 0.36, ...]  ← similar vectors

"weather in Helsinki"     → [-0.22, 0.55, 0.01, ...]  ← far away
```

**Similarity** = cosine distance or dot product between vectors. Closer = more semantically related.

```python
# OpenAI embeddings sketch
response = await client.embeddings.create(
    model="text-embedding-3-small",
    input="What is our refund policy?",
)
vector = response.data[0].embedding  # list[float], len=1536
```

### Don't embed meaningless raw data

Blockchain transaction hashes, random UUIDs, and encrypted blobs have **no semantic similarity**. Embed **human-readable content** — decoded text, descriptions, behavioral features.

## Vector Databases

Store vectors and run **approximate nearest neighbor** (ANN) search.

| Database | Type | Notes |
|----------|------|-------|
| **pgvector** | Postgres extension | Simple ops, one DB for everything |
| **Chroma** | Embedded / server | Dev-friendly, Python-native |
| **Pinecone** | Managed cloud | Scales, minimal ops |
| **Qdrant** | Open source | Fast, good filters |
| **Weaviate** | Open source | Hybrid search |

### pgvector example (sketch)

```sql
CREATE EXTENSION vector;

CREATE TABLE document_chunks (
    id SERIAL PRIMARY KEY,
    document_id TEXT,
    content TEXT,
    embedding vector(1536)
);

CREATE INDEX ON document_chunks USING ivfflat (embedding vector_cosine_ops);
```

```python
# Search similar chunks
stmt = (
    select(DocumentChunk)
    .order_by(DocumentChunk.embedding.cosine_distance(query_vector))
    .limit(top_k)
)
```

### Chroma dev setup

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection("documents")
collection.add(ids=["c1"], documents=["Refund within 30 days..."], embeddings=[[0.1, ...]])
results = collection.query(query_embeddings=[query_vector], n_results=5)
```

## Retrieval Service

Encapsulate embed + search behind a service class:

```python
# app/services/retrieval.py
class RetrievalService:
    def __init__(self, embed_client, vector_store):
        self._embed = embed_client
        self._store = vector_store

    async def embed_query(self, text: str) -> list[float]:
        response = await self._embed.embeddings.create(
            model="text-embedding-3-small",
            input=text,
        )
        return response.data[0].embedding

    async def search(self, question: str, *, k: int = 5) -> list[RetrievedChunk]:
        vector = await self.embed_query(question)
        return await self._store.similarity_search(vector, k=k)

class RetrievedChunk(BaseModel):
    chunk_id: str
    content: str
    score: float
    document_id: str
```

```python
chunks = await retrieval.search("refund policy", k=5)
# [RetrievedChunk(content="Returns accepted within 30 days...", score=0.89, ...), ...]
```

## The Ask Endpoint

```python
# app/schemas/rag.py
class RAGRequest(BaseModel):
    question: str = Field(min_length=1, max_length=2000)
    top_k: int = Field(default=5, ge=1, le=20)

class SourceChunk(BaseModel):
    document_id: str
    content: str
    score: float

class RAGResponse(BaseModel):
    answer: str
    sources: list[SourceChunk]

# app/routers/rag.py
@router.post("/ask", response_model=RAGResponse)
async def ask(
    body: RAGRequest,
    retrieval: RetrievalService = Depends(get_retrieval_service),
    llm: LLMService = Depends(llm_service),
):
    chunks = await retrieval.search(body.question, k=body.top_k)

    if not chunks:
        raise HTTPException(404, "No relevant documents found")

    context = "\n\n---\n\n".join(
        f"[{i+1}] {c.content}" for i, c in enumerate(chunks)
    )

    messages = [
        ChatMessage(role="system", content=RAG_SYSTEM_PROMPT),
        ChatMessage(
            role="user",
            content=f"Context:\n{context}\n\nQuestion: {body.question}",
        ),
    ]

    response = await llm.chat(messages, temperature=0.0)
    sources = [
        SourceChunk(document_id=c.document_id, content=c.content, score=c.score)
        for c in chunks
    ]
    return RAGResponse(answer=response.content, sources=sources)
```

### Example request/response

```bash
curl -X POST http://127.0.0.1:8000/v1/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "How long do I have to request a refund?", "top_k": 3}'
```

```json
{
  "answer": "You have 30 days from purchase to request a full refund.",
  "sources": [
    {
      "document_id": "doc-42",
      "content": "Returns accepted within 30 days of purchase for a full refund.",
      "score": 0.91
    }
  ]
}
```

## System Prompts for RAG

The system prompt **controls hallucination**. Be strict:

```python
RAG_SYSTEM_PROMPT = """You are a helpful assistant that answers questions using ONLY the provided context.

Rules:
1. If the answer is not in the context, say "I don't have enough information to answer that."
2. Do not use outside knowledge.
3. Cite source numbers [1], [2] when relevant.
4. Be concise and accurate."""
```

### Weak vs strong prompts

```text
❌ Weak: "You are a helpful assistant."
   → Model invents refund policies from training data

✅ Strong: "Answer using ONLY the context below. If unknown, say so."
   → Model stays grounded
```

Test with **adversarial questions** not in your docs — the model should refuse, not hallucinate.

## Streaming RAG Answers

Stream tokens to the client while retrieving context first (retrieval is not streamed):

```python
from fastapi.responses import StreamingResponse

@router.post("/ask/stream")
async def ask_stream(body: RAGRequest, ...):
    chunks = await retrieval.search(body.question, k=body.top_k)
    context = build_context(chunks)
    messages = build_rag_messages(context, body.question)

    async def token_generator():
        async for token in llm.stream_chat(messages):
            yield f"data: {token}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(token_generator(), media_type="text/event-stream")
```

```text
Client sees:
  data: You
  data:  have
  data:  30
  data:  days
  ...
  data: [DONE]
```

Send **sources** in a preceding metadata event or a final JSON chunk.

## Evaluation and Quality

RAG quality depends on **retrieval** and **generation**.

| Metric | What it measures |
|--------|------------------|
| Retrieval recall@k | Correct chunk in top-k? |
| Answer faithfulness | Answer supported by context? |
| Latency | End-to-end p95 |
| Citation accuracy | Sources match claims? |

### Manual test set

```python
TEST_CASES = [
    {"question": "Refund window?", "expected_contains": "30 days"},
    {"question": "Who is the CEO?", "expected": "I don't have enough information"},
]
```

Run after every ingestion pipeline change.

### Hybrid search

Combine **vector search** + **keyword search** (BM25) for better recall on exact terms like product SKUs:

```text
vector_results ∪ keyword_results → rerank → top-k
```

## Common Mistakes

### Mistake 1 — Chunks too large

Whole PDF as one chunk → retrieval returns irrelevant wall of text.

### Mistake 2 — No overlap

Sentences split across chunks → neither chunk matches the query.

### Mistake 3 — Weak system prompt

Model ignores context and hallucinates from training data.

### Mistake 4 — Not returning sources

Users can't verify answers; debugging retrieval failures is impossible.

### Mistake 5 — Embedding raw hashes or binary

No semantic meaning → random similarity scores.

### Mistake 6 — Synchronous ingestion blocking upload

Large PDFs should return `202` and process in background/worker.

🌕 You have learned RAG pipelines, vector search, and the ask endpoint pattern. Tomorrow you containerize and deploy with Docker. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 27

### Exercises: Level 1

1. What does RAG stand for?
2. In one sentence, what problem does RAG solve?
3. List the four steps of the **query-time** RAG pipeline.
4. How is RAG different from fine-tuning?
5. What is a **chunk** and why do we need chunking?
6. What is an embedding (in one sentence)?
7. Name two vector database options from this lesson.
8. What does `top_k` control in a RAG request?
9. Why use `temperature=0.0` for RAG answers?
10. What should the model say when context doesn't contain the answer?
11. What HTTP status if no documents match the query at all?
12. Why return `sources` in the API response?
13. What file types might an ingestion pipeline accept?
14. Why use background jobs for large PDF ingestion?
15. Why shouldn't you embed raw transaction hashes?

### Exercises: Level 2

1. Draw a diagram: user question → FastAPI → embed → vector DB → LLM → response with sources.
2. Write a strict RAG system prompt with at least four rules (grounding, refusal, citations, conciseness).
3. Define Pydantic schemas: `DocumentResponse`, `RAGRequest`, `RAGResponse`, `SourceChunk`.
4. Implement a mock `RetrievalService` returning 3 hard-coded chunks; wire it to `LLMService` in `POST /v1/ask`.
5. **Stretch:** Chunk a `.txt` file into 500-word segments with 50-word overlap, store in memory, and implement cosine similarity search without an external vector DB.

🎉 CONGRATULATIONS ! 🎉

[<< Day 26](../26_Day_Logging_Observability/26_observability.md) | [Day 28 >>](../28_Day_Docker_Deployment/28_docker.md)
