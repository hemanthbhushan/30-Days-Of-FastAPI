<div align="center">
  <h1>30 Days Of FastAPI: Day 18 - Streaming & SSE</h1>
  <sub>Inspired by <a href="https://github.com/Asabeneh/30-Days-Of-Python" target="_blank">30 Days Of Python</a> by Asabeneh Yetayeh</sub>
</div>

[<< Day 17](../17_Day_Health_Checks/17_health.md) | [Day 19 >>](../19_Day_File_Uploads/19_uploads.md)

---

- [📘 Day 18](#-day-18)
  - [Why Stream LLM Responses?](#why-stream-llm-responses)
  - [Request-Response vs Streaming](#request-response-vs-streaming)
  - [StreamingResponse in FastAPI](#streamingresponse-in-fastapi)
  - [Server-Sent Events (SSE) Format](#server-sent-events-sse-format)
  - [Our Stream Endpoint in chat.py](#our-stream-endpoint-in-chatpy)
  - [The event_generator Pattern](#the-event_generator-pattern)
  - [Async Generators in Python](#async-generators-in-python)
  - [stream_chat in LLMService](#stream_chat-in-llmservice)
  - [Mock Streaming Behavior](#mock-streaming-behavior)
  - [Live Streaming with OpenAI](#live-streaming-with-openai)
  - [Calling the Stream with curl](#calling-the-stream-with-curl)
  - [SSE vs WebSockets](#sse-vs-websockets)
  - [Headers and Proxies](#headers-and-proxies)
  - [Error Handling During Streams](#error-handling-during-streams)
  - [Client-Side SSE Consumption](#client-side-sse-consumption)
  - [Performance and Backpressure](#performance-and-backpressure)
  - [💻 Exercises: Day 18](#-exercises-day-18)
    - [Exercises: Level 1](#exercises-level-1)
    - [Exercises: Level 2](#exercises-level-2)

# 📘 Day 18

## Why Stream LLM Responses?

Large language models generate text **token by token**. Waiting for the full completion can take 5–30 seconds. Users staring at a blank screen think the app is broken.

**Streaming** sends partial output as it is generated — like ChatGPT typing word by word.

| Mode | User experience | Endpoint |
|------|-----------------|----------|
| Non-streaming | Wait → full answer appears | `POST /v1/chat/completions` |
| Streaming | Answer grows in real time | `POST /v1/chat/completions/stream` |

Our project implements both. The service layer (**Day 15**) owns token generation; the router wraps tokens in **SSE** format.

## Request-Response vs Streaming

**Non-streaming** — one JSON body:

```text
Client ──POST──► Server ──wait 8s──► OpenAI ──► full JSON response
```

```json
{"model": "gpt-4o-mini", "content": "FastAPI is great because...", "usage_tokens": 42}
```

**Streaming** — long-lived HTTP connection, many chunks:

```text
Client ──POST──► Server ──OpenAI stream──► chunk chunk chunk ... [DONE]
```

```text
data: FastAPI

data: is

data: great

data: [DONE]
```

Same `ChatRequest` body for both endpoints — only the response shape differs.

## StreamingResponse in FastAPI

FastAPI provides `StreamingResponse` from Starlette:

```python
from fastapi.responses import StreamingResponse

return StreamingResponse(
    event_generator(),
    media_type="text/event-stream",
)
```

| Parameter | Our value | Meaning |
|-----------|-----------|---------|
| First arg | Async generator | Iterable of `str` or `bytes` chunks |
| `media_type` | `text/event-stream` | Tells clients this is SSE |

Unlike `response_model=ChatResponse`, streaming returns raw bytes over time — no single Pydantic response model.

**Example: wrong media type**

```python
# BAD — browser may buffer entire response
StreamingResponse(gen(), media_type="application/json")
```

Always use `text/event-stream` for SSE.

## Server-Sent Events (SSE) Format

SSE is a simple text protocol over HTTP. Each **event** looks like:

```text
data: payload here\n\n
```

Rules:

1. Lines start with `data: `
2. Blank line (`\n\n`) ends the event
3. Optional `event:` and `id:` fields exist — we use `data:` only
4. Connection stays open until server closes or sends `[DONE]`

Our router formats each token:

```python
yield f"data: {token}\n\n"
```

Final event:

```python
yield "data: [DONE]\n\n"
```

**Example raw stream:**

```text
data: [mock

data: stream]

data: Echo:

data: Hello

data: [DONE]

```

Clients parse line by line, strip `data: ` prefix, stop on `[DONE]`.

## Our Stream Endpoint in chat.py

Full route from `app/routers/chat.py`:

```python
@router.post("/completions/stream")
async def stream_chat_completion(
    body: ChatRequest,
    service: LLMService = Depends(llm_service),
) -> StreamingResponse:
    """Streaming tokens via Server-Sent Events (SSE)."""

    async def event_generator() -> AsyncIterator[str]:
        async for token in service.stream_chat(
            body.messages,
            model=body.model,
            temperature=body.temperature,
        ):
            yield f"data: {token}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
    )
```

Responsibilities split cleanly:

| Layer | Job |
|-------|-----|
| Router | SSE formatting, `StreamingResponse`, HTTP |
| Service | Token generation, OpenAI stream, mock delay |

## The event_generator Pattern

`event_generator` is a **nested async function**. Why?

1. **Encapsulation** — SSE formatting stays inside the route
2. **Lazy execution** — generator runs only when client reads the stream
3. **Access to closure** — uses `body`, `service` from outer scope

```python
async def event_generator() -> AsyncIterator[str]:
    async for token in service.stream_chat(...):
        yield f"data: {token}\n\n"
    yield "data: [DONE]\n\n"
```

FastAPI passes the generator to Starlette, which iterates it as the client consumes bytes.

**Sync generator alternative** (not used here):

```python
def sync_gen():
    yield "data: hello\n\n"
```

For OpenAI async streams, **async generator is required**.

## Async Generators in Python

An async generator uses `async def` + `yield`:

```python
async def count() -> AsyncIterator[int]:
    for i in range(3):
        await asyncio.sleep(0.1)
        yield i
```

Consume with `async for`:

```python
async for value in count():
    print(value)
```

Our chain:

```text
OpenAI async stream
    → service.stream_chat() yields str tokens
    → event_generator() wraps each in SSE
    → StreamingResponse sends to client
```

**Example: mock token flow**

```python
# service yields: "[mock ", "stream] ", "Echo: ", "Hi "
# router sends:
# data: [mock \n\n
# data: stream] \n\n
# ...
```

## stream_chat in LLMService

From `app/services/llm.py`:

```python
async def stream_chat(
    self,
    messages: list[ChatMessage],
    *,
    model: str | None = None,
    temperature: float = 0.7,
) -> AsyncIterator[str]:
```

Returns **`AsyncIterator[str]`** — raw text fragments, not SSE.

This lets you reuse `stream_chat` in:

- SSE endpoint (today)
- WebSocket endpoint (future)
- CLI tool printing to stdout

## Mock Streaming Behavior

Mock mode simulates typing:

```python
if self.is_mock:
    text = f"[mock stream] Echo: {messages[-1].content}"
    for word in text.split():
        await asyncio.sleep(0.05)
        yield word + " "
    return
```

Each word waits 50ms — visible streaming in the terminal with curl.

**Example request:**

```bash
curl -N -s http://127.0.0.1:8000/v1/chat/completions/stream \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

**Example output** (appears gradually):

```text
data: [mock 

data: stream] 

data: Echo: 

data: Hello 

data: [DONE]

```

Flag `-N` disables curl buffering — critical for seeing streaming.

## Live Streaming with OpenAI

When `_client` exists:

```python
stream = await self._client.chat.completions.create(
    model=resolved_model,
    messages=[m.model_dump() for m in messages],
    temperature=temperature,
    stream=True,
)
async for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        yield delta
```

| Detail | Why |
|--------|-----|
| `stream=True` | OpenAI returns chunks, not one response |
| `delta.content` | Only new text in this chunk — may be empty |
| `if delta` | Skip empty chunks |

Errors raise `LLMServiceError` — same as non-streaming (**Day 12**).

## Calling the Stream with curl

**Basic stream:**

```bash
curl -N http://127.0.0.1:8000/v1/chat/completions/stream \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

**With verbose headers:**

```bash
curl -N -i http://127.0.0.1:8000/v1/chat/completions/stream \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

Response headers include:

```text
HTTP/1.1 200 OK
content-type: text/event-stream; charset=utf-8
transfer-encoding: chunked
```

**Compare non-streaming timing:**

```bash
time curl -s http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hi"}]}'
```

Mock non-stream waits ~0.3s once; mock stream spreads ~0.05s per word — different UX.

## SSE vs WebSockets

| Feature | SSE | WebSockets |
|---------|-----|------------|
| Direction | Server → client only | Bidirectional |
| Protocol | Plain HTTP | Upgrade to WS |
| Reconnect | Built-in browser retry | Manual |
| LLM chat UI | ✓ Common choice | ✓ Also works |
| FastAPI support | `StreamingResponse` | `WebSocket` class |

For **token streaming from LLM to browser**, SSE is simpler — one POST starts the stream.

WebSockets shine for collaborative editing, voice, games.

## Headers and Proxies

Production gotchas:

| Issue | Fix |
|-------|-----|
| Nginx buffers SSE | `proxy_buffering off;` |
| Missing flush | Use async generators; avoid huge buffers |
| Timeout | Increase `proxy_read_timeout` for long LLM streams |
| CORS (Day 13) | Allow frontend origin for stream POST |

Optional response headers:

```python
return StreamingResponse(
    event_generator(),
    media_type="text/event-stream",
    headers={
        "Cache-Control": "no-cache",
        "Connection": "keep-alive",
    },
)
```

## Error Handling During Streams

If `stream_chat` raises mid-stream:

1. Exception propagates from generator
2. FastAPI/Starlette closes connection
3. Client may see partial data + abrupt close

Better UX (advanced): yield an SSE error event before closing:

```python
try:
    async for token in service.stream_chat(...):
        yield f"data: {token}\n\n"
except LLMServiceError as exc:
    yield f"data: [ERROR] {exc.message}\n\n"
yield "data: [DONE]\n\n"
```

Our app relies on global exception handler for non-stream routes; streaming errors may need route-level handling.

## Client-Side SSE Consumption

**JavaScript (browser):**

```javascript
const response = await fetch("/v1/chat/completions/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    messages: [{ role: "user", content: "Hello" }],
  }),
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log(decoder.decode(value));
}
```

Note: browser `EventSource` only supports GET — POST streams use `fetch` + reader.

**Python httpx (Day 21 preview):**

```python
async with client.stream("POST", url, json=body) as response:
    async for line in response.aiter_lines():
        if line.startswith("data: "):
            print(line[6:])
```

## Performance and Backpressure

**Backpressure:** If the client reads slowly, the async generator pauses at `yield` — memory stays bounded.

Our mock `await asyncio.sleep(0.05)` between words demonstrates pacing.

Under load:

- Each open stream holds one request slot
- Set uvicorn worker count and reverse-proxy limits
- Rate limiting (**Day 25**) protects stream endpoints too

**Example: concurrent streams**

Ten users streaming = ten open connections. Async event loop (**Day 14**) handles this efficiently compared to thread-per-request.

🌕 You have learned streaming and SSE — StreamingResponse, async generators, the stream endpoint in chat.py, and how tokens flow from LLMService to the client. This is how ChatGPT-like UIs work under the hood. Now do some exercises for your brain and muscles.

---

## 💻 Exercises: Day 18

### Exercises: Level 1

1. Why do LLM apps often stream responses instead of waiting for the full completion?
2. What class does FastAPI use to return a streaming HTTP body?
3. What `media_type` do we set for SSE?
4. What path is our streaming endpoint?
5. What string marks the end of our SSE stream?
6. What does the `-N` flag do in curl?
7. Open `app/services/llm.py`. How long does mock mode wait between words?
8. What OpenAI parameter enables streaming in `chat.completions.create`?
9. Does the service yield SSE-formatted strings or raw tokens?
10. What keyword consumes `stream_chat` in the router?
11. Compare SSE and WebSockets in one sentence each.
12. Run the stream endpoint with curl `-N`. Paste the first two `data:` lines.
13. What HTTP method does the stream endpoint use?
14. Is `event_generator` a sync or async function?
15. What async pattern does `stream_chat` use (`async for` / `for`)?

### Exercises: Level 2

1. Add `Cache-Control: no-cache` header to `StreamingResponse`. Verify with `curl -i`.
2. Write a Python script using `httpx` that POSTs to the stream endpoint and prints tokens as they arrive.
3. Modify mock `stream_chat` to yield character-by-character instead of word-by-word. Observe curl output.
4. Explain the full path from `POST /v1/chat/completions/stream` to bytes on the wire. Use at least five steps.
5. Research nginx `proxy_buffering off` for SSE. Write three sentences on why it matters behind a reverse proxy.

🎉 CONGRATULATIONS ! 🎉

[<< Day 17](../17_Day_Health_Checks/17_health.md) | [Day 19 >>](../19_Day_File_Uploads/19_uploads.md)
