# Day 3, part 6: A WebSocket endpoint in FastAPI

Goal: write a WebSocket route that accepts, receives, sends and handles the client leaving.

Back to the overview: [notes.md](notes.md). Previous: [05-status-codes-and-errors.md](05-status-codes-and-errors.md). Next: [07-testing.md](07-testing.md).

What a WebSocket is, the handshake, and how it compares with polling, SSE and webhooks are in [Day 6, part 4](../day-06-communication-patterns/04-websockets.md). This file is only the FastAPI code side.

## 1. The idea

- An HTTP route answers **one request** and is done. A WebSocket route handles **one connection** that stays open, with many messages both ways.
- So the function runs for the **whole connection**, usually as a `while True` loop.
- The steps, always in this order:
  1. `@app.websocket("/path")` and an `async def` that takes `websocket: WebSocket`.
  2. `await websocket.accept()`: finish the handshake. Nothing can be sent before this.
  3. **Receive:** `receive_text()` for plain text, `receive_json()` for JSON. Each one waits for the next message.
  4. **Send:** `send_text(...)` or `send_json(...)`, as often as you like, whenever you like.
  5. **Disconnect:** when the client closes, the next receive raises `WebSocketDisconnect`. Catch it to clean up (save state, log the end).
- It's always `async def`, so never block inside it (part 4).

## 2. Where it's used

- Live chat, live dashboards, multiplayer games, collaborative editing.
- Voice agents: Twilio Conversation Relay keeps one WebSocket open for each phone call (part 8).

## 3. Code: a word-count socket

- Each message is a sentence; the server replies with how many words it has.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws/word-count")
async def word_count(websocket: WebSocket):
    await websocket.accept()                          # 1. finish the handshake
    try:
        while True:                                   # 2. one loop for the whole connection
            text = await websocket.receive_text()     # 3. wait for the next message
            await websocket.send_json({"text": text, "words": len(text.split())})  # 4. reply
    except WebSocketDisconnect:                       # 5. the client closed the connection
        print("client left")
```

## 4. Calling it

- curl is built for request-response, so use a WebSocket client. In Python, the `websockets` library (`pip install websockets`). The handshake it sends is the raw HTTP shown in [Day 6, part 4](../day-06-communication-patterns/04-websockets.md).

```python
import asyncio
import json
import websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:8000/ws/word-count") as ws:
        for line in ["hello there", "how are you today"]:
            await ws.send(line)
            reply = json.loads(await ws.recv())
            print(reply)

asyncio.run(main())
# {'text': 'hello there', 'words': 2}
# {'text': 'how are you today', 'words': 4}
```

- When the `async with` block ends, the client closes, and the server prints `client left`.
- In production the URL is `wss://` (WebSocket inside TLS), never `ws://`.

## Revision bullets

- `@app.websocket(path)` + `async def handler(websocket: WebSocket)`.
- Order: `accept()` → loop of `receive_*()` / `send_*()` → `WebSocketDisconnect`.
- `receive_text` / `receive_json`, `send_text` / `send_json`.
- The handler lives as long as the connection; one handler call per client.
- Never block inside it; use `wss://` in production.
