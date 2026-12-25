# Day 6, part 4: WebSockets

SSE (part 3) lets the server talk, but the client still has to send separate requests. A WebSocket turns one TCP connection into a **two-way channel** where either side can send a message at any moment. This is the pattern Conversation Relay uses for the whole phone call, so this file goes deepest.

Back to the overview: [notes.md](notes.md). Previous: [03-server-sent-events.md](03-server-sent-events.md). Next: [05-webhooks.md](05-webhooks.md).

## 1. The idea

- **Full duplex**: client and server can both send at any time, even at the same time. No request-response pairing; messages are independent.
- **Long-lived**: one connection stays open for minutes or hours (a whole phone call).
- **Low overhead per message**: after the start, each message has a 2 to 14 byte header instead of a full set of HTTP headers.
- **Message-based**: unlike raw TCP (a byte stream, part 1), WebSocket delivers whole messages: what you send as one message arrives as one message.
- **Stateful**: the server holds state for each connection (who it is, the conversation so far). That's the main source of the scaling work in section 8.

## 2. The opening handshake: HTTP upgrades itself

- A WebSocket starts as a normal **HTTP/1.1 GET** request with special headers asking to switch protocols:
  - `Upgrade: websocket` and `Connection: Upgrade`: "let's stop speaking HTTP on this connection".
  - `Sec-WebSocket-Key`: 16 random bytes, base64.
  - `Sec-WebSocket-Version: 13`.
  - Optional: `Sec-WebSocket-Protocol` (a subprotocol name), `Origin` (which site the browser page came from), cookies or auth headers.
- The server answers **`101 Switching Protocols`** with `Sec-WebSocket-Accept`. From then on, the **same TCP connection** carries WebSocket frames, not HTTP.
- `Sec-WebSocket-Accept` = base64(SHA-1(key + a fixed GUID from the spec)). It's **not security**: it only proves the server really understood the WebSocket request, so a plain HTTP server or cache can't accidentally accept one.
- Because it starts as HTTP, a WebSocket uses the same ports (80 / 443), passes through most firewalls, and can carry cookies and headers for auth during the handshake.
- URLs: `ws://` (plain) and `wss://` (inside TLS, port 443). Always `wss://` in production; Twilio requires it.

```python
import base64, hashlib
GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"     # fixed by the WebSocket spec (RFC 6455)

def accept_for(key: str) -> str:
    return base64.b64encode(hashlib.sha1((key + GUID).encode()).digest()).decode()

print(accept_for("dGhlIHNhbXBsZSBub25jZQ=="))
# s3pPLMBiTxaQ9kYGzzhZRbK+xOo=      <- the value the server must send back
```

## 3. Frames: what travels after the handshake

- Every message travels in one or more **frames**. Header fields:
  - **FIN** bit: this is the last frame of the message (big messages can be split into several frames).
  - **Opcode** (4 bits): what kind of frame.
    - `0x1` text (UTF-8), `0x2` binary, `0x0` continuation of a split message.
    - Control frames: `0x8` **close**, `0x9` **ping**, `0xA` **pong**.
  - **MASK** bit + 4-byte masking key: every client-to-server frame **must** be masked (payload XORed with the key). Server frames are not. Reason: stops attacks that trick badly built proxies into caching attacker-controlled bytes as if they were an HTTP response.
  - **Payload length**: 7 bits; the value 126 means "the next 2 bytes hold the length", 127 means "the next 8 bytes".
- Below: a raw TCP socket does the handshake by hand against a real FastAPI WebSocket endpoint, then builds one masked text frame byte by byte and decodes the server's frames. Libraries do all this for you; it's here so the protocol isn't magic.

```python
import os, socket, struct, threading, time
import uvicorn
from fastapi import FastAPI, WebSocket

app = FastAPI()

@app.websocket("/ws")
async def echo(ws: WebSocket):
    await ws.accept()
    msg = await ws.receive_text()
    await ws.send_text(f"echo: {msg}")
    await ws.close(code=1000)

server = uvicorn.Server(uvicorn.Config(app, port=8002, log_level="warning"))
threading.Thread(target=server.run, daemon=True).start()
time.sleep(1)

def make_frame(text: str) -> bytes:
    payload = text.encode()
    mask = os.urandom(4)                             # clients must mask every frame
    masked = bytes(b ^ mask[i % 4] for i, b in enumerate(payload))
    first = 0x80 | 0x1                               # FIN=1, opcode 0x1 = text
    second = 0x80 | len(payload)                     # MASK=1, length (< 126 here)
    return bytes([first, second]) + mask + masked

def read_frame(sock) -> tuple[int, bytes]:
    b1, b2 = sock.recv(2)
    opcode, length = b1 & 0x0F, b2 & 0x7F            # server frames are not masked
    return opcode, sock.recv(length)

s = socket.create_connection(("127.0.0.1", 8002))
s.sendall(
    b"GET /ws HTTP/1.1\r\n"
    b"Host: localhost:8002\r\n"
    b"Upgrade: websocket\r\n"
    b"Connection: Upgrade\r\n"
    b"Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==\r\n"
    b"Sec-WebSocket-Version: 13\r\n\r\n"
)
handshake = b""
while not handshake.endswith(b"\r\n\r\n"):
    handshake += s.recv(1)
for line in handshake.decode().splitlines():
    if line.lower().startswith(("http/", "upgrade", "connection", "sec-websocket-accept")):
        print(line)

s.sendall(make_frame("hello"))                       # same TCP socket, now speaking frames
opcode, data = read_frame(s)
print(opcode, data)
opcode, data = read_frame(s)
print(opcode, struct.unpack("!H", data[:2])[0])     # close frame carries a 2-byte code
s.close()
server.should_exit = True
# HTTP/1.1 101 Switching Protocols
# Upgrade: websocket
# Connection: Upgrade
# Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
# 1 b'echo: hello'      <- opcode 1 = text frame
# 8 1000                <- opcode 8 = close, code 1000 = normal closure
```

## 4. Keeping it alive and closing it

- **Ping / pong**: either side sends a ping; the other must answer with a pong. Used as a **heartbeat** to (a) keep proxies and NATs from dropping an idle connection, and (b) detect a dead peer quickly (a phone that lost signal never sends a close). Many servers ping every 20 to 30 s and drop the connection if no pong comes back.
- Some apps also send their own heartbeat message in JSON, because browsers can't send pings from JavaScript and app-level heartbeats can carry extra info.
- **Closing handshake**: one side sends a close frame with a code and optional reason; the other answers with a close frame; then TCP closes.
- Close codes worth knowing:
  - `1000` normal closure; `1001` going away (server shutting down, page closed).
  - `1006` abnormal: the connection died with **no** close frame. Never sent on the wire; it's what you see when the network drops.
  - `1008` policy violation (e.g. auth failed), `1009` message too big, `1011` server error.
  - `4000` to `4999`: free for your own app codes.
- **Reconnecting** is entirely the client's job: exponential backoff with jitter (so 10,000 clients don't reconnect at the same second after a deploy), then **resume**: send the last message id it saw so the server can replay what was missed. Unlike SSE, nothing does this for you.

## 5. A WebSocket endpoint in FastAPI, shaped like Conversation Relay

- `@app.websocket("/path")` declares the endpoint; `await ws.accept()` finishes the handshake (sends the 101).
- `receive_text()` / `receive_json()` / `receive_bytes()` wait for the next message; `send_text()` / `send_json()` / `send_bytes()` send one.
- When the client goes away, the next receive raises **`WebSocketDisconnect`** with the close code.
- **The key design rule**: never let the read loop wait on your own work. If the handler is busy streaming a reply and stops reading, it can't hear the caller interrupt. So the reply runs as a separate task (`create_task`, Day 2) and the loop keeps reading; an `interrupt` message cancels the task.
- Conversation Relay's messages, Twilio to you: `setup` (call details, `callSid`, `from`, `to`), `prompt` (the caller's words in `voicePrompt`, `last` = final transcript), `interrupt` (the caller talked over your reply; `utteranceUntilInterrupt` = how much they heard), `dtmf` (keypad digit), `info`, `error`.
- You to Twilio: `text` (`token` = a piece of your reply, `last: true` on the final piece; Twilio speaks it with text-to-speech as it arrives), `play` (an audio URL), `sendDigits`, `language`, `end` (hang up or hand off).
- The client below plays Twilio's part with the `websockets` library: setup, a prompt, then an interrupt after four tokens.

```python
import asyncio, json
import uvicorn, websockets
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

async def fake_llm(prompt: str):
    for word in f"You said {prompt}. Let me think about that carefully.".split():
        await asyncio.sleep(0.1)          # tokens trickle in
        yield word + " "

async def speak(ws: WebSocket, prompt: str):
    try:
        async for token in fake_llm(prompt):
            await ws.send_json({"type": "text", "token": token, "last": False})
        await ws.send_json({"type": "text", "token": "", "last": True})
    except asyncio.CancelledError:
        print("server: reply cancelled")
        raise

@app.websocket("/relay")
async def relay(ws: WebSocket):
    await ws.accept()
    reply: asyncio.Task | None = None
    try:
        while True:                                     # read loop never waits on the reply
            msg = await ws.receive_json()
            if msg["type"] == "setup":
                print("server: call", msg["callSid"])
            elif msg["type"] == "prompt":
                reply = asyncio.create_task(speak(ws, msg["voicePrompt"]))
            elif msg["type"] == "interrupt":
                if reply and not reply.done():
                    reply.cancel()                      # caller talked over us
    except WebSocketDisconnect as e:
        print("server: disconnected, code", e.code)
        if reply:
            reply.cancel()

async def fake_twilio():
    async with websockets.connect("ws://127.0.0.1:8003/relay") as ws:
        await ws.send(json.dumps({"type": "setup", "callSid": "CA123"}))
        await ws.send(json.dumps({"type": "prompt", "voicePrompt": "book a table", "last": True}))
        for _ in range(4):                              # hear four tokens...
            print("twilio got:", json.loads(await ws.recv())["token"])
        await ws.send(json.dumps({"type": "interrupt", "utteranceUntilInterrupt": "You said book a",
                                  "durationUntilInterruptMs": 400}))
        await asyncio.sleep(0.3)
    # leaving the block sends a close frame (code 1000)

async def main():
    server = uvicorn.Server(uvicorn.Config(app, port=8003, log_level="warning"))
    task = asyncio.create_task(server.serve())
    await asyncio.sleep(0.5)
    await fake_twilio()
    await asyncio.sleep(0.2)
    server.should_exit = True
    await task

asyncio.run(main())
# server: call CA123
# twilio got: You
# twilio got: said
# twilio got: book
# twilio got: a
# server: reply cancelled
# server: disconnected, code 1000
```

Things this toy skips that a real handler needs (Build days): checking the `X-Twilio-Signature` header on the handshake before `accept()`, a per-call state object (conversation history, `callSid`), trimming the history to what the caller actually heard on interrupt, timeouts on the LLM call, and logging with the call id.

## 6. Auth and security

- **Authenticate during the handshake**, before `accept()`. Options: a signed header (Twilio signs the handshake with `X-Twilio-Signature`), a token in a header from non-browser clients, a cookie, or a short-lived token in the query string (browsers can't set custom headers on `new WebSocket()`). Query-string tokens end up in logs, so keep them single-use and short-lived.
- **Check `Origin`** for browser clients: otherwise any website a logged-in user visits can open a WebSocket to you with their cookies (cross-site WebSocket hijacking).
- **Tokens expire mid-connection**: a call can outlive a 15-minute token. Either check expiry and close with an app code so the client reconnects with a fresh token, or accept a "re-auth" message.
- **Validate every message**: it's user input arriving outside your usual request validation. Parse into Pydantic models, cap message size, rate-limit messages per connection.

## 7. Delivery: what a WebSocket does and doesn't promise

- Messages on **one** connection arrive **in order** and **complete** (it's TCP underneath).
- But **`send()` returning doesn't mean the other side got it**: it means the bytes went into a buffer. If the connection dies, anything in flight is lost and you won't know which.
- Across reconnects there's no guarantee at all. If you need "every message delivered", add it yourself: message ids, **acks** from the receiver, a server-side log to replay from, and idempotent handling of duplicates (part 6, delivery semantics). Exactly-once is not something the protocol gives you.
- **Slow consumers / backpressure**: if a client reads slower than you send, its buffer grows in your server's memory. Put a bounded queue per connection; when it's full, drop old messages, merge them, or disconnect the client.

## 8. Scaling WebSockets (classic system design topic)

- **Connections are the resource**, not requests. An async server holds tens of thousands of mostly idle connections per box; limits are memory, file descriptors and the load balancer's connection table.
- **Load balancer**: must support the upgrade and long idle timeouts (AWS ALB, nginx with `proxy_set_header Upgrade` / `Connection`). An L4 (TCP) load balancer passes it through untouched.
- **Sticky sessions**: needed when the connection's state lives in one server's memory, and when a fallback transport (long polling) sends several requests that must reach the same server. A single WebSocket already stays on one server for its whole life.
- **"How do I send to a user whose socket is on another server?"** (asked often):
  - Keep a **connection registry**: user id to which gateway server holds their socket (Redis hash with a TTL refreshed by heartbeats), then route the message to that server, or
  - **Pub/sub fan-out**: every gateway subscribes to a shared channel (Redis pub/sub, Kafka, NATS) and delivers only to sockets it holds locally. Simple; every server sees every message, so shard channels by user id at large scale.
- **Separate gateways from logic**: a thin connection layer (WebSocket gateways) and stateless backend services behind it. Deploying the backend then doesn't drop every connection.
- **Deploys and restarts** drop connections: drain gradually (stop accepting new connections, let old ones finish or tell them to reconnect), and rely on client backoff with jitter to avoid a **reconnect storm**.

```python
import asyncio
from collections import defaultdict

class Bus:
    """Stands in for Redis pub/sub: every server subscribes, any server publishes."""
    def __init__(self):
        self.subscribers: list[asyncio.Queue] = []
    def subscribe(self) -> asyncio.Queue:
        q = asyncio.Queue(); self.subscribers.append(q); return q
    async def publish(self, msg):
        for q in self.subscribers:
            await q.put(msg)

class GatewayServer:
    def __init__(self, name, bus):
        self.name, self.bus = name, bus
        self.local: dict[str, list] = defaultdict(list)   # user -> their sockets on THIS server
        self.inbox = bus.subscribe()
    def connect(self, user):
        self.local[user].append(f"{self.name}-socket")
    async def send_to(self, user, text):                   # called by any business logic
        await self.bus.publish((user, text))               # don't care where the user is
    async def run(self):
        while True:
            user, text = await self.inbox.get()
            for sock in self.local.get(user, []):          # only deliver if connected here
                print(f"{self.name}: deliver {text!r} to {user} via {sock}")

async def main():
    bus = Bus()
    a, b = GatewayServer("server-A", bus), GatewayServer("server-B", bus)
    tasks = [asyncio.create_task(s.run()) for s in (a, b)]
    a.connect("alice")
    b.connect("bob")
    await a.send_to("bob", "hi bob")        # sent from A, but bob's socket lives on B
    await b.send_to("alice", "hi alice")
    await asyncio.sleep(0.1)
    for t in tasks: t.cancel()

asyncio.run(main())
# server-A: deliver 'hi alice' to alice via server-A-socket
# server-B: deliver 'hi bob' to bob via server-B-socket
```

## 9. When WebSocket is the wrong tool

- Server-to-client only (feeds, LLM tokens to a browser, progress bars): **SSE** is simpler and resumes by itself.
- Occasional updates: **polling** or a **webhook** (server to server).
- Server-to-server events where the receiver isn't always connected: **webhooks** or a **message queue**.
- Live audio/video between browsers where lost packets should be skipped: **WebRTC** (UDP, part 7).
- Request-response that just looks chatty: plain **HTTP/2** with keep-alive is often enough.

## 10. In the voice agent

- Twilio calls your webhook (part 5), you answer with TwiML that points Conversation Relay at `wss://your-host/relay`, and Twilio opens a WebSocket to you **for the whole call**.
- Twilio does speech-to-text and text-to-speech; your socket carries text: `prompt` in, `text` tokens out, `interrupt` when the caller talks over you.
- One coroutine per call on FastAPI's event loop; the read loop always running; the LLM reply in its own task; `cancel()` on interrupt.
- One call = one connection = one server, so in-memory call state is fine at hackathon scale. Production scale would add a registry or shared state store so a crash or deploy doesn't lose the conversation.

## Quick revision

- WebSocket = HTTP GET with `Upgrade: websocket`, server answers 101, then frames over the same TCP connection.
- Full duplex, long-lived, message-based, low per-message overhead, stateful.
- `Sec-WebSocket-Accept` = base64(SHA-1(key + GUID)): handshake check, not security.
- Frames: FIN, opcode (text 1, binary 2, close 8, ping 9, pong A), client frames masked, 7/16/64-bit length.
- Heartbeats with ping/pong; close codes 1000, 1001, 1006 (died, no close frame), 1008, 1011.
- Reconnect + resume is your job: backoff with jitter, last message id, server replay.
- Order is kept on one connection; delivery is not guaranteed across failures; `send()` ≠ delivered.
- Auth at the handshake; check Origin; validate and size-limit every message.
- Scaling: connections as the resource, LB upgrade support and idle timeouts, registry or pub/sub to reach a socket on another server, drain on deploy.
- Voice agent: Conversation Relay WebSocket per call; read loop never blocks; reply as a task; interrupt cancels it.
