# Day 6, part 3: Server-sent events (SSE)

Long polling (part 2) needs a new request for every piece of news. SSE keeps **one** HTTP response open and lets the server keep writing events into it. It's how every major LLM API streams tokens to you, so it's the pattern you use most as an AI engineer, even before WebSockets.

Back to the overview: [notes.md](notes.md). Previous: [02-request-response-and-polling.md](02-request-response-and-polling.md). Next: [04-websockets.md](04-websockets.md).

## 1. The idea

- The client makes one normal HTTP request. The server answers with `Content-Type: text/event-stream` and then **never finishes the body**: it writes an event, then another, then another, for as long as it likes.
- So the server can push to the client, but over plain HTTP. No new protocol, no upgrade.
- **One direction only**: server to client. If the client wants to say something, it sends a separate normal request.
- Built for exactly the "server has news first" problem from part 1, without the reconnect-per-message cost of long polling.

## 2. The wire format

- Plain UTF-8 text. Each event is a few `field: value` lines, and a **blank line ends the event**.
- Fields:
  - `data:` the payload (often JSON). Several `data:` lines in one event are joined with newlines.
  - `event:` a name for the event type (`token`, `done`, `error`). Without it, the event is a generic "message".
  - `id:` an id for this event. The client remembers the last one it saw.
  - `retry:` how many milliseconds the client should wait before reconnecting.
  - A line starting with `:` is a **comment**, ignored by clients. Servers send `: ping` every ~15 s as a **heartbeat** so proxies don't close an idle connection.

```
id: 0
event: token
data: {"text": "Hi"}

id: 1
event: token
data: {"text": " there"}

: ping

event: done
data: {}

```

## 3. Reconnect and resume

- If the connection drops, the browser's built-in `EventSource` client **reconnects by itself** (after `retry` ms) and sends the header **`Last-Event-ID: <last id it saw>`**.
- The server reads that header and continues from the next event, so nothing is lost. That requires the server to be able to replay recent events (a buffer per stream, or a store like Redis Streams).
- This is SSE's big advantage over a raw WebSocket, where reconnect and resume are entirely your job.
- Non-browser clients (Python `httpx`, the LLM SDKs) parse the stream themselves; reconnecting is up to them.

## 4. A server and a client, by hand

First the format written by hand with `StreamingResponse`, so every byte is visible, and a client that parses lines into events. The second read shows resume with `Last-Event-ID`.

```python
import asyncio, json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import httpx

app = FastAPI()
EVENTS = ["Hi", " there,", " how", " can", " I", " help?"]   # pretend LLM tokens

def sse(data: dict, event: str | None = None, id: int | None = None) -> str:
    """Format one SSE message: field lines, then a blank line."""
    out = ""
    if id is not None:
        out += f"id: {id}\n"
    if event:
        out += f"event: {event}\n"
    out += f"data: {json.dumps(data)}\n\n"
    return out

@app.get("/reply")
async def reply(request: Request):
    last_id = int(request.headers.get("last-event-id", -1))   # resume support

    async def gen():                                # an async generator (Day 4 topic)
        for i, token in enumerate(EVENTS):
            if i <= last_id:
                continue                            # client already has this one
            yield sse({"text": token}, event="token", id=i)
            await asyncio.sleep(0.05)
        yield sse({}, event="done")

    return StreamingResponse(gen(), media_type="text/event-stream",
                             headers={"Cache-Control": "no-cache"})

async def read_sse(client, headers=None):
    async with client.stream("GET", "/reply", headers=headers) as r:
        print(r.headers["content-type"])
        event = {}
        async for line in r.aiter_lines():
            if line == "":                          # blank line = end of one event
                print(event)
                event = {}
            else:
                field, _, value = line.partition(": ")
                event[field] = value

async def main():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        await read_sse(client)
        print("--- reconnect after id 3")
        await read_sse(client, headers={"Last-Event-ID": "3"})

asyncio.run(main())
# text/event-stream; charset=utf-8
# {'id': '0', 'event': 'token', 'data': '{"text": "Hi"}'}
# {'id': '1', 'event': 'token', 'data': '{"text": " there,"}'}
# {'id': '2', 'event': 'token', 'data': '{"text": " how"}'}
# {'id': '3', 'event': 'token', 'data': '{"text": " can"}'}
# {'id': '4', 'event': 'token', 'data': '{"text": " I"}'}
# {'id': '5', 'event': 'token', 'data': '{"text": " help?"}'}
# {'event': 'done', 'data': '{}'}
# --- reconnect after id 3
# text/event-stream; charset=utf-8
# {'id': '4', 'event': 'token', 'data': '{"text": " I"}'}
# {'id': '5', 'event': 'token', 'data': '{"text": " help?"}'}
# {'event': 'done', 'data': '{}'}
```

Recent FastAPI versions also have SSE built in (`fastapi.sse`), which does the formatting and sends `: ping` heartbeats every 15 s for you:

```python
import asyncio
from fastapi import FastAPI
from fastapi.sse import EventSourceResponse, ServerSentEvent

app = FastAPI()

@app.get("/reply", response_class=EventSourceResponse)
async def reply():
    for i, token in enumerate(["Hi", " there"]):
        yield ServerSentEvent(data={"text": token}, event="token", id=str(i))
        await asyncio.sleep(0.05)
    yield ServerSentEvent(data={}, event="done")
# Body on the wire:
# event: token\ndata: {"text": "Hi"}\nid: 0\n\nevent: token\ndata: {"text": " there"}\nid: 1\n\nevent: done\ndata: {}\n\n
```

In a browser it's three lines: `const es = new EventSource("/reply"); es.addEventListener("token", e => show(JSON.parse(e.data)));`. `EventSource` only does `GET` and can't set custom headers, so apps that need a `POST` body or an `Authorization` header (LLM chat UIs) read the stream with `fetch` instead and parse it the same way.

## 5. Where you already use SSE: LLM streaming

- Ask an LLM API for `"stream": true` and the reply comes back as SSE: one event per chunk of tokens instead of one JSON body at the end.
- Why: **time to first token (TTFT)**. A full reply may take 5 s; the first words arrive in a few hundred ms. In a voice agent that's the difference between a natural reply and an awkward silence.
- Anthropic's Messages API event sequence: `message_start`, then per content block `content_block_start`, many `content_block_delta` (with `text_delta` pieces), `content_block_stop`, then `message_delta` (stop reason, usage), `message_stop`. `ping` events can appear anywhere. OpenAI's Chat Completions stream sends `data: {...chunk...}` lines and ends with `data: [DONE]`.

Raw HTTP: the stream read and parsed by hand (not run here: needs an API key).

```python
import json, os, httpx

body = {
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "stream": True,
    "messages": [{"role": "user", "content": "Say hello in five words."}],
}
headers = {
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2026-10-21",
    "content-type": "application/json",
}
with httpx.stream("POST", "https://api.anthropic.com/v1/messages",
                  json=body, headers=headers, timeout=60) as r:
    for line in r.iter_lines():
        if line.startswith("data: "):
            event = json.loads(line[6:])
            if event["type"] == "content_block_delta" and event["delta"]["type"] == "text_delta":
                print(event["delta"]["text"], end="", flush=True)
            elif event["type"] == "message_stop":
                print()
# Hello there, how are you?   <- printed a few words at a time as events arrive
```

SDK: the client parses the SSE for you (not run here: needs an API key).

```python
from anthropic import Anthropic

client = Anthropic()          # reads ANTHROPIC_API_KEY
with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hello in five words."}],
) as stream:
    for text in stream.text_stream:       # only the text pieces
        print(text, end="", flush=True)
    final = stream.get_final_message()    # the whole message, assembled
print()
print(final.stop_reason)
# Hello there, how are you?
# end_turn
```

In the agent you'd use the async client (`AsyncAnthropic`, `async with ... as stream`, `async for text in stream.text_stream`) so the stream doesn't block the event loop (Day 2).

## 6. Things that go wrong in production

- **Buffering proxies**: nginx and some load balancers collect the response before forwarding it, so events arrive all at once at the end. Turn buffering off for that route (nginx: `X-Accel-Buffering: no` header or `proxy_buffering off`).
- **Idle timeouts**: a proxy closes a connection that's quiet for 60 s. Send `: ping` comments.
- **Browser connection limit on HTTP/1.1**: about 6 connections per domain, shared across tabs. Six tabs with an SSE stream each and the site stops loading. HTTP/2 removes this (all streams share one connection).
- **Compression**: gzip on the response can hold events back until a buffer fills. Disable it for `text/event-stream`.
- **Client goes away**: the server should notice the disconnect and stop generating (and stop paying for LLM tokens). In Starlette, the generator gets cancelled; check `await request.is_disconnected()` in long loops.

## 7. Scaling SSE (system design angle)

- Each client holds one open connection to one server. With an async server, tens of thousands per box is normal; the limit is memory and file descriptors, not CPU.
- The event usually happens somewhere else (a worker finishes, another user posts). So servers subscribe to a shared channel (**Redis pub/sub, Kafka**: part 6) and forward events to their own connected clients.
- Load balancers must allow long-lived responses (raise idle timeouts). No sticky sessions needed for a fresh stream; resume works on any server if the replay buffer is shared.
- Deploys close every connection: clients reconnect with `Last-Event-ID`, so keep a short replay window.

## 8. SSE vs long polling vs WebSocket, in one view

| | Long polling | SSE | WebSocket |
| --- | --- | --- | --- |
| Direction | Server to client (one message per request) | Server to client (stream) | Both ways |
| Protocol | Plain HTTP | Plain HTTP | Upgrade to its own protocol |
| Data | Anything | UTF-8 text only | Text or binary |
| Reconnect / resume | Manual (cursor) | Built in (`Last-Event-ID`) | Manual |
| Proxies, CDNs, auth middleware | Just work | Just work (turn off buffering) | Need upgrade support |
| Typical use | Fallback, simple notifications | LLM token streams, feeds, progress, live scores | Chat, collaboration, voice, games |

## 9. In the voice agent

- **LLM reply**: your server reads the LLM's SSE stream (async SDK) and forwards each text chunk to Twilio as soon as it arrives. SSE in from the LLM, WebSocket out to Twilio.
- You don't serve SSE to Twilio: Conversation Relay needs two-way traffic (the caller's words come in while your reply goes out), which is why it uses a WebSocket.
- If you later add a web dashboard that shows a live call transcript, SSE is the simple choice: read-only, server to browser.

## Quick revision

- SSE = one long HTTP response with `text/event-stream`, events separated by blank lines.
- Fields: `data`, `event`, `id`, `retry`; `:` comments as heartbeats.
- Server to client only; client talks via normal requests.
- Auto-reconnect with `Last-Event-ID` (browser `EventSource`); server must replay.
- LLM APIs stream tokens over SSE: lower TTFT. SDK `stream()` parses it for you.
- Production gotchas: proxy buffering, idle timeouts, 6-connection limit on HTTP/1.1, compression, stop work on disconnect.
- Scale: async servers + shared pub/sub to fan events out to whichever server holds the connection.
