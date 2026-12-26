# Day 3, part 8: How this links to Twilio Conversation Relay

Goal: see where parts 1 to 7 sit in the phone call.

Back to the overview: [notes.md](notes.md). Previous: [07-testing.md](07-testing.md).

## 1. The idea

- **Step 1, a webhook (HTTP):** someone calls your Twilio number. Twilio sends a `POST` to a route on your FastAPI app. You answer with **TwiML** (Twilio's XML instructions) that says "connect this call to Conversation Relay at this WebSocket URL". The URL must start with `wss://`.
- **Step 2, a WebSocket:** Twilio opens a WebSocket to that URL and keeps it for the **whole call**. Twilio turns speech into text and text into speech, so your socket only carries **JSON text messages**.
- Messages Twilio sends you (main ones):
  - `setup`: once at the start, with `callSid`, `from`, `to` and more.
  - `prompt`: what the caller said, in `voicePrompt`.
  - `interrupt`: the caller talked over your reply.
  - Also `dtmf` (a keypad press), `info`, `error`.
- What you send back: `{"type": "text", "token": "...", "last": true}`. Twilio speaks the `token`; `last: true` marks the end of that reply. (Sending it in small tokens as the LLM streams is Day 4.)
- So everything from today is used: an HTTP route (parts 1 to 5), a WebSocket route (part 6), and tests with fake Twilio messages (part 7).
- Message names checked against Twilio's ConversationRelay WebSocket messages docs, Dec 2026.

## 2. Code: the two routes, with a fixed reply instead of an LLM

```python
from fastapi import FastAPI, Response, WebSocket, WebSocketDisconnect

app = FastAPI()
WS_URL = "wss://your-host.example.com/relay"     # your public wss:// address

@app.post("/incoming-call")                       # Twilio's webhook when the number is called
def incoming_call():
    twiml = f"""<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Connect>
    <ConversationRelay url="{WS_URL}" welcomeGreeting="Hi! How can I help?" />
  </Connect>
</Response>"""
    return Response(content=twiml, media_type="application/xml")

@app.websocket("/relay")
async def relay(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            msg = await websocket.receive_json()          # Twilio sends JSON text frames
            if msg["type"] == "setup":
                print("call started:", msg["callSid"])
            elif msg["type"] == "prompt":                 # the caller's words, as text
                reply = f"You asked about {msg['voicePrompt']}"
                await websocket.send_json({"type": "text", "token": reply, "last": True})
            elif msg["type"] == "interrupt":
                print("caller talked over us")
    except WebSocketDisconnect:
        print("call ended")
```

Playing Twilio's part with `TestClient` (part 7), no phone needed:

```python
from fastapi.testclient import TestClient
from relay_app import app        # the code above, saved as relay_app.py

client = TestClient(app)

with client.websocket_connect("/relay") as ws:               # plays Twilio's part
    ws.send_json({"type": "setup", "callSid": "CA123", "from": "+15550100", "to": "+15550101"})
    ws.send_json({"type": "prompt", "voicePrompt": "my order status", "lang": "en-US", "last": True})
    print(ws.receive_json())
# call started: CA123
# {'type': 'text', 'token': 'You asked about my order status', 'last': True}
# call ended
```

## Revision bullets

- Call comes in → Twilio POSTs your webhook → you return TwiML with `<ConversationRelay url="wss://...">`.
- Twilio opens a WebSocket for the whole call; JSON text only, Twilio does speech.
- In: `setup`, `prompt` (`voicePrompt`), `interrupt`. Out: `text` with `token` and `last`.
- Test it with `TestClient.websocket_connect` and fake messages.
