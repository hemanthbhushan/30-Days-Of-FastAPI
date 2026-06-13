<div align="center">
  <h1>30 Days Of FastAPI: Day 19 - File Uploads</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 18](../18_Day_Streaming_SSE/18_streaming.md) | [Day 20 >>](../20_Day_Authentication/20_auth.md)

---

- [📘 Day 19](#-day-19)
  - [Why File Uploads in AI APIs?](#why-file-uploads-in-ai-apis)
  - [multipart/form-data Explained](#multipartform-data-explained)
  - [python-multipart Requirement](#python-multipart-requirement)
  - [UploadFile vs bytes](#uploadfile-vs-bytes)
  - [File() — Required Upload](#file--required-upload)
  - [Optional File Uploads](#optional-file-uploads)
  - [Form() — Text Fields with Files](#form--text-fields-with-files)
  - [Reading Upload Contents](#reading-upload-contents)
  - [Saving Files Safely](#saving-files-safely)
  - [Validation: Size and Type](#validation-size-and-type)
  - [Multiple Files](#multiple-files)
  - [Upload + JSON Metadata Pattern](#upload--json-metadata-pattern)
  - [AI Use Cases: Documents and Images](#ai-use-cases-documents-and-images)
  - [Example Router for Our Project](#example-router-for-our-project)
  - [Testing Uploads with curl and httpx](#testing-uploads-with-curl-and-httpx)
  - [Security Checklist](#security-checklist)
  - [💻 Exercises: Day 19](#-exercises-day-19)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 19

## Why File Uploads in AI APIs?

Chat APIs often accept more than JSON text:

| Input | AI use case |
|-------|-------------|
| PDF / DOCX | RAG document ingestion (**Day 27**) |
| CSV | Data analysis assistants |
| Images | Vision models (GPT-4o, Claude) |
| Audio | Speech-to-text pipelines |

These files travel as **multipart/form-data** — not raw JSON. FastAPI makes uploads ergonomic with `UploadFile`, `File`, and `Form`.

Our starter project focuses on JSON chat today, but production AI backends always add upload endpoints. This lesson teaches the patterns you will extend later.

## multipart/form-data Explained

JSON requests use `Content-Type: application/json`. File uploads use **multipart** — each field is a separate part with boundaries:

```text
POST /v1/documents/upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxk

------WebKitFormBoundary7MA4YWxk
Content-Disposition: form-data; name="title"

My Research Paper
------WebKitFormBoundary7MA4YWxk
Content-Disposition: form-data; name="file"; filename="paper.pdf"
Content-Type: application/pdf

%PDF-1.4 ... binary bytes ...
------WebKitFormBoundary7MA4YWxk--
```

FastAPI parses this automatically when you declare `UploadFile` or `Form` parameters.

**Compare to our chat endpoint:**

```text
POST /v1/chat/completions
Content-Type: application/json
{"messages": [...]}
```

Different content type → different parameter types in the route.

## python-multipart Requirement

FastAPI needs **`python-multipart`** to parse forms. Our project already includes it in `pyproject.toml`:

```toml
dependencies = [
    ...
    "python-multipart>=0.0.32",
]
```

Without it:

```text
RuntimeError: Form data requires "python-multipart" to be installed.
```

Install is automatic with `uv sync`. Never skip this dependency if you use `File()` or `Form()`.

## UploadFile vs bytes

Two ways to accept files:

```python
from fastapi import File, UploadFile

# Recommended — streams large files, spools to disk
async def upload_a(file: UploadFile = File(...)):
    content = await file.read()

# Small files only — loads entire file into memory
async def upload_b(file: bytes = File(...)):
    ...
```

| Type | Memory | Best for |
|------|--------|----------|
| `UploadFile` | Spooled temp file | PDFs, images, video |
| `bytes` | All in RAM | Tiny configs, < 1 MB |

**UploadFile attributes:**

```python
file.filename      # "report.pdf"
file.content_type  # "application/pdf"
file.size          # may be None until read
```

Always prefer `UploadFile` for AI document pipelines.

## File() — Required Upload

Basic single-file endpoint:

```python
from fastapi import APIRouter, File, UploadFile

router = APIRouter(prefix="/v1/files", tags=["files"])


@router.post("/upload")
async def upload_file(file: UploadFile = File(...)) -> dict:
    return {
        "filename": file.filename,
        "content_type": file.content_type,
    }
```

`File(...)` means **required** — missing file → `422 Unprocessable Entity`.

**Example curl:**

```bash
curl -s http://127.0.0.1:8000/v1/files/upload \
  -F "file=@README.md"
```

```json
{
  "filename": "README.md",
  "content_type": "application/octet-stream"
}
```

## Optional File Uploads

Use `File(None)` for optional uploads:

```python
@router.post("/maybe-upload")
async def maybe_upload(
    file: UploadFile | None = File(None),
) -> dict:
    if file is None:
        return {"uploaded": False}
    return {"uploaded": True, "filename": file.filename}
```

**Example without file:**

```bash
curl -s -X POST http://127.0.0.1:8000/v1/files/maybe-upload
```

```json
{"uploaded": false}
```

Useful when chat accepts optional image attachment.

## Form() — Text Fields with Files

Combine text metadata and file in one request:

```python
from fastapi import Form

@router.post("/upload-with-meta")
async def upload_with_meta(
    title: str = Form(...),
    description: str = Form(""),
    file: UploadFile = File(...),
) -> dict:
    return {
        "title": title,
        "description": description,
        "filename": file.filename,
    }
```

**Example curl:**

```bash
curl -s http://127.0.0.1:8000/v1/files/upload-with-meta \
  -F "title=Training Data" \
  -F "description=Customer support logs" \
  -F "file=@data.csv"
```

```json
{
  "title": "Training Data",
  "description": "Customer support logs",
  "filename": "data.csv"
}
```

You **cannot** mix `Form()` and JSON body in the same route — choose multipart or JSON.

## Reading Upload Contents

**Read entire file:**

```python
content = await file.read()  # bytes
text = content.decode("utf-8")
```

**Read in chunks** (large files):

```python
while chunk := await file.read(1024 * 1024):  # 1 MB
    await process_chunk(chunk)
```

**Reset after read:**

```python
await file.seek(0)
```

**Example: count lines in uploaded text**

```python
@router.post("/analyze-text")
async def analyze_text(file: UploadFile = File(...)) -> dict:
    raw = await file.read()
    text = raw.decode("utf-8", errors="replace")
    lines = text.splitlines()
    return {"filename": file.filename, "line_count": len(lines)}
```

## Saving Files Safely

Never trust `file.filename` — sanitize paths:

```python
import uuid
from pathlib import Path

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)


@router.post("/save")
async def save_upload(file: UploadFile = File(...)) -> dict:
    safe_name = f"{uuid.uuid4().hex}_{Path(file.filename or 'upload').name}"
    dest = UPLOAD_DIR / safe_name
    content = await file.read()
    dest.write_bytes(content)
    return {"saved_as": safe_name, "bytes": len(content)}
```

| Rule | Why |
|------|-----|
| Generate UUID prefix | Prevent overwrite attacks |
| Use `.name` only | Block `../../etc/passwd` |
| Limit size | Prevent disk fill |
| Scan in production | Malware in user uploads |

Add `uploads/` to `.gitignore` — never commit user files.

## Validation: Size and Type

**Content type check:**

```python
ALLOWED = {"application/pdf", "text/plain", "text/csv"}

@router.post("/documents")
async def upload_document(file: UploadFile = File(...)) -> dict:
    if file.content_type not in ALLOWED:
        raise HTTPException(
            status_code=400,
            detail=f"Type {file.content_type} not allowed",
        )
    ...
```

**Size limit** (read with cap):

```python
MAX_BYTES = 10 * 1024 * 1024  # 10 MB

content = await file.read()
if len(content) > MAX_BYTES:
    raise HTTPException(status_code=413, detail="File too large")
```

For stricter limits, use middleware or reverse proxy `client_max_body_size`.

**Example rejection:**

```text
HTTP/1.1 400 Bad Request
{"detail": "Type image/png not allowed"}
```

## Multiple Files

Upload several files at once:

```python
from typing import Annotated

@router.post("/batch")
async def upload_batch(
    files: Annotated[list[UploadFile], File(...)],
) -> dict:
    names = [f.filename for f in files]
    return {"count": len(files), "filenames": names}
```

**curl:**

```bash
curl -s http://127.0.0.1:8000/v1/files/batch \
  -F "files=@a.txt" \
  -F "files=@b.txt"
```

```json
{
  "count": 2,
  "filenames": ["a.txt", "b.txt"]
}
```

Same field name `files` repeated — standard HTML form behavior.

## Upload + JSON Metadata Pattern

When you need rich JSON **and** a file, common patterns:

**Pattern A:** Two-step — upload file, get `file_id`, reference in JSON chat

**Pattern B:** Multipart with JSON string in Form field

```python
import json

@router.post("/upload-json-meta")
async def upload_json_meta(
    metadata: str = Form(...),
    file: UploadFile = File(...),
) -> dict:
    meta = json.loads(metadata)
    return {"meta": meta, "filename": file.filename}
```

```bash
curl -F 'metadata={"tags":["rag","pdf"]}' -F "file=@doc.pdf" ...
```

**Pattern C:** Separate endpoints — our chat stays JSON; uploads go to `/v1/files`

## AI Use Cases: Documents and Images

**RAG pipeline preview (Day 27):**

```text
POST /v1/files/upload  →  save PDF
                      →  extract text
                      →  chunk + embed
                      →  store in vector DB
POST /v1/chat/completions  →  retrieve chunks + answer
```

**Vision model:**

```python
@router.post("/vision")
async def describe_image(
    prompt: str = Form("Describe this image"),
    image: UploadFile = File(...),
) -> dict:
    image_bytes = await image.read()
    # base64 encode → send to vision API
    return {"prompt": prompt, "bytes_received": len(image_bytes)}
```

Our `LLMService` (**Day 15**) can grow a `vision_chat()` method — upload router stays thin.

## Example Router for Our Project

Suggested addition (practice — not in repo yet):

```python
# app/routers/files.py
from fastapi import APIRouter, File, Form, HTTPException, UploadFile

router = APIRouter(prefix="/v1/files", tags=["files"])

MAX_BYTES = 5 * 1024 * 1024
ALLOWED = {"text/plain", "application/pdf"}


@router.post("/upload")
async def upload_document(
    purpose: str = Form("rag"),
    file: UploadFile = File(...),
) -> dict:
    if file.content_type not in ALLOWED:
        raise HTTPException(status_code=400, detail="Unsupported file type")
    data = await file.read()
    if len(data) > MAX_BYTES:
        raise HTTPException(status_code=413, detail="Max 5 MB")
    return {
        "purpose": purpose,
        "filename": file.filename,
        "size": len(data),
        "content_type": file.content_type,
    }
```

Register in `main.py`:

```python
from app.routers import chat, health, files
app.include_router(files.router)
```

Follows **thin router** pattern — validation at HTTP boundary; extraction logic moves to service later.

## Testing Uploads with curl and httpx

**curl `-F`** sends multipart:

```bash
echo "Hello doc" > sample.txt
curl -s -X POST http://127.0.0.1:8000/v1/files/upload \
  -F "purpose=rag" \
  -F "file=@sample.txt;type=text/plain"
```

**httpx TestClient (Day 21):**

```python
def test_upload(client):
    response = client.post(
        "/v1/files/upload",
        data={"purpose": "rag"},
        files={"file": ("sample.txt", b"hello", "text/plain")},
    )
    assert response.status_code == 200
    assert response.json()["size"] == 5
```

**Async httpx:**

```python
files = {"file": ("a.pdf", pdf_bytes, "application/pdf")}
data = {"title": "Report"}
await ac.post("/v1/files/upload", data=data, files=files)
```

## Security Checklist

Before exposing uploads in production:

| Check | Action |
|-------|--------|
| Auth | Require API key (**Day 20**) |
| Size limit | 413 on oversized |
| Type allowlist | Reject executables |
| Filename | UUID, no path traversal |
| Storage | Private bucket, not public web root |
| Virus scan | ClamAV or cloud scanner |
| Rate limit | Prevent upload floods (**Day 25**) |

**Never** execute uploaded files. **Never** serve uploads with `Content-Disposition: inline` from user-controlled paths without sanitization.

🌕 You have learned file uploads — UploadFile, File, Form, multipart encoding, validation, and how AI apps ingest documents. Your chat API can now grow into RAG and vision features. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 19

### Exercises: Level 1

1. What `Content-Type` header do multipart uploads use?
2. What package must be installed for `File()` and `Form()` to work?
3. Is `UploadFile` or `bytes` better for a 50 MB PDF? Why?
4. What does `File(...)` mean compared to `File(None)`?
5. Can you send JSON body and `Form()` in the same route? Why or why not?
6. Write a curl command that uploads `notes.txt` to a `/upload` endpoint.
7. What attribute on `UploadFile` gives the original filename?
8. Why should you sanitize `file.filename` before saving to disk?
9. What HTTP status fits "file too large"?
10. How do you upload multiple files in one request with curl?
11. Name two AI use cases for file uploads.
12. What method reads upload bytes asynchronously?
13. Is `python-multipart` listed in our `pyproject.toml`? Check.
14. What is the difference between `read()` and chunked `read(1024)`?
15. Why add `uploads/` to `.gitignore`?

### Exercises: Level 2

1. Create `app/routers/files.py` with `POST /v1/files/upload` accepting `purpose` (Form) and `file` (PDF or text only, max 1 MB). Register the router in `main.py`.
2. Write a TestClient test that uploads a tiny text file and asserts `size` in the response.
3. Add an endpoint `POST /v1/files/lines` that returns line count for a `.txt` upload.
4. Design (on paper) how uploaded PDFs would connect to RAG on Day 27 — three steps from upload to chat.
5. Research path traversal via `filename="../../../tmp/evil"`. Explain the attack and your UUID-based fix in a short paragraph.

🎉 CONGRATULATIONS ! 🎉

[<< Day 18](../18_Day_Streaming_SSE/18_streaming.md) | [Day 20 >>](../20_Day_Authentication/20_auth.md)
