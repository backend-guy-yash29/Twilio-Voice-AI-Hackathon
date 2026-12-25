# Day 6, part 5: Webhooks

Everything so far had a client holding a connection open to hear news. A webhook flips it: when something happens, **the server that has the news makes an HTTP request to you**. It's how services talk to each other about events (Twilio, Stripe, GitHub, Slack), and it's how every phone call to your agent begins.

Back to the overview: [notes.md](notes.md). Previous: [04-websockets.md](04-websockets.md). Next: [06-queues-pubsub-and-delivery.md](06-queues-pubsub-and-delivery.md).

## 1. The idea

- You give a provider a **URL** you own ("call me here"). When an event happens, the provider sends an **HTTP POST** to that URL with the event in the body.
- It's still plain request-response; the roles are just reversed. For that one request, the provider is the client and you are the server.
- Often called a "reverse API" or "HTTP callback".
- Compared with polling the provider's API: no wasted requests, news arrives in seconds. The cost: **you must run a public HTTPS endpoint** that's always up, and you must defend it, because anyone on the internet can POST to it.
- Server to server only. A browser or phone can't receive webhooks (no public address); that's what SSE and WebSockets are for.

## 2. The life of one delivery

1. You register the URL (in a dashboard, or via the provider's API), often choosing which event types you want.
2. Event happens (a call comes in, a payment succeeds).
3. Provider builds the payload: event id, type, timestamp, data. It **signs** it with a secret shared with you.
4. Provider POSTs to your URL and waits a few seconds.
5. You verify the signature, record the event, reply **2xx** quickly.
6. No 2xx in time (error, timeout, your server down)? The provider **retries** later, with growing gaps, for hours or days. Then it gives up and may disable the endpoint.

## 3. Rule 1: verify who sent it (signatures)

- The URL is public, so anyone can POST fake events ("payment succeeded"). The fix is an **HMAC signature**:
  - At registration, you and the provider share a **secret**.
  - The provider computes `HMAC(secret, payload)` and sends it in a header (`Stripe-Signature`, `X-Hub-Signature-256` at GitHub, `X-Twilio-Signature`).
  - You compute the same HMAC over the **raw bytes** you received and compare. Only someone with the secret can produce a matching value; any change to the body breaks it.
- Details that interviewers probe:
  - Verify the **raw body** before parsing. Re-serialising JSON changes spacing or key order and the HMAC won't match.
  - Compare with **`hmac.compare_digest`** (constant time), not `==`, so response timing doesn't leak how many characters matched.
  - **Replay protection**: include a timestamp in what's signed and reject anything older than ~5 minutes. Otherwise an attacker who captured one valid request can resend it forever.
  - **Secret rotation**: accept signatures from both the old and the new secret for a while, then drop the old one.
  - Extra layers: HTTPS only, an allow-list of the provider's IP ranges where they publish them, unguessable URL paths. These help but don't replace signatures.

```python
import hmac, hashlib, time

SECRET = b"whsec_demo_secret"          # shared once, out of band, when the webhook is registered

def sign(body: bytes, ts: int) -> str:            # what the provider does
    mac = hmac.new(SECRET, f"{ts}.".encode() + body, hashlib.sha256).hexdigest()
    return f"t={ts},v1={mac}"

def verify(body: bytes, header: str, tolerance: int = 300) -> bool:   # what you do
    parts = dict(p.split("=", 1) for p in header.split(","))
    ts = int(parts["t"])
    if abs(time.time() - ts) > tolerance:            # too old: maybe a replay
        return False
    expected = hmac.new(SECRET, f"{ts}.".encode() + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, parts["v1"])  # constant-time compare

body = b'{"id":"evt_1","type":"call.completed"}'
now = int(time.time())
header = sign(body, now)
print(verify(body, header))                                        # True
print(verify(b'{"id":"evt_1","type":"call.refunded"}', header))    # False: body changed
print(verify(body, sign(body, now - 3600)))                        # False: replayed an hour later
```

### How Twilio signs its webhooks

- Key = your **auth token**. Data = the **full URL** Twilio called (scheme, host, path, query string), then for form POSTs every parameter as `name + value`, sorted by name, all joined. HMAC-SHA1, base64, sent as `X-Twilio-Signature`.
- Classic bug: behind a load balancer or ngrok that terminates TLS, your app sees `http://...` while Twilio signed `https://...`, so validation fails. Rebuild the URL Twilio actually used (from `X-Forwarded-Proto` / `Host`, or a configured public base URL).

By hand, then the SDK's validator, to show they agree:

```python
import base64, hashlib, hmac
from twilio.request_validator import RequestValidator

AUTH_TOKEN = "your_auth_token"      # your Twilio auth token is the signing key
url = "https://example.ngrok.app/voice"
params = {"CallSid": "CA123", "From": "+14155550100", "To": "+14155550199", "CallStatus": "ringing"}

def twilio_signature(url: str, params: dict) -> str:
    # full URL, then every POST param as key+value, sorted by key, all concatenated
    data = url + "".join(k + params[k] for k in sorted(params))
    mac = hmac.new(AUTH_TOKEN.encode(), data.encode(), hashlib.sha1).digest()
    return base64.b64encode(mac).decode()

by_hand = twilio_signature(url, params)
print(by_hand)                                                 # f5uDifHJ6hxxFLn3LhCh1EBc3TU=
validator = RequestValidator(AUTH_TOKEN)                       # the SDK way
print(validator.validate(url, params, by_hand))                # True
print(validator.validate(url.replace("https", "http"), params, by_hand))   # False: URL must match exactly
```

## 4. Rule 2: expect duplicates (idempotent receivers)

- Providers deliver **at least once**. You will get the same event twice: you replied 200 but the response was lost; the provider timed out while you were still working; a retry crossed with a slow success.
- So the receiver must be **idempotent**: processing an event twice has the same effect as once.
- How: every event carries a unique **event id**. Record processed ids (a DB table with a unique constraint, or Redis `SET key NX` with a TTL); if the id is already there, reply 200 and do nothing.
- Do the dedupe check and the side effect **in one transaction** where you can, or a crash between them leaves you unsure.
- Day 7 covers the mirror image: idempotency keys on requests **you** send.

## 5. Rule 3: reply fast, work later

- Providers wait only a few seconds (Twilio's voice webhook waits about 15 s by default; many wait 5 to 10 s). Slow work in the handler means timeouts, which mean retries, which mean duplicates and load.
- Pattern: verify, record or enqueue, reply 2xx. Do the real work in the background: a queue and worker in production (part 6), `BackgroundTasks` for small things.
- Status codes matter: **2xx** = "got it, don't retry". **4xx** for "never send this again" cases (bad signature: 401). **5xx** or a timeout = "try again later". Don't return 500 for an event you've already stored, or you'll get it again.

```python
import json, hmac, hashlib
from fastapi import FastAPI, Request, Header, HTTPException, BackgroundTasks
from fastapi.testclient import TestClient

SECRET = b"whsec_demo_secret"
app = FastAPI()
seen_event_ids: set[str] = set()       # production: a DB table with a unique constraint, or Redis SET NX + TTL

def handle(event: dict):
    print("processing", event["id"], event["type"])   # slow work: DB writes, LLM summary, emails

@app.post("/webhooks/calls")
async def receive(request: Request, background: BackgroundTasks,
                  x_signature: str = Header()):
    raw = await request.body()                          # verify the RAW bytes, before parsing
    expected = hmac.new(SECRET, raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, x_signature):
        raise HTTPException(status_code=401, detail="bad signature")
    event = json.loads(raw)
    if event["id"] in seen_event_ids:                   # duplicate delivery: ack and do nothing
        return {"status": "duplicate"}
    seen_event_ids.add(event["id"])
    background.add_task(handle, event)                  # reply fast, work after the response
    return {"status": "accepted"}

client = TestClient(app)
body = json.dumps({"id": "evt_1", "type": "call.completed"}).encode()
sig = hmac.new(SECRET, body, hashlib.sha256).hexdigest()

print(client.post("/webhooks/calls", content=body, headers={"x-signature": sig}).json())
print(client.post("/webhooks/calls", content=body, headers={"x-signature": sig}).json())  # retry
print(client.post("/webhooks/calls", content=body, headers={"x-signature": "forged"}).status_code)
# processing evt_1 call.completed
# {'status': 'accepted'}
# {'status': 'duplicate'}
# 401
```

## 6. Rule 4: don't trust order

- Retries and parallel delivery mean events can arrive **out of order**: `call.completed` before `call.ringing`, `subscription.updated` before `subscription.created`.
- Options: compare the event's own timestamp or version number with what you stored and ignore older ones; treat events as "something changed" and **fetch the current state** from the provider's API; design state changes so order doesn't matter.

## 7. The other side: designing a webhook sender

A classic interview prompt ("design a webhook delivery system", asked at Stripe and OpenAI per candidate reports). The main pieces:

- **Subscriptions**: endpoint URL, event types, secret, status (active / disabled).
- **Outbox**: when an event happens, write it to a durable store (or queue) in the same transaction as the business change, so an event is never lost if the process crashes right after.
- **Delivery workers** pull from a queue, sign, POST with a short timeout, record the attempt.
- **Retries** with **exponential backoff and jitter**: 1 s, 2 s, 4 s ... capped, spread randomly so a recovering endpoint isn't hit by every retry at once. Stop after a limit (say 3 days); move the event to a **dead letter queue** (part 6) and alert the owner.
- **Isolation**: one slow or dead endpoint must not delay everyone else. Per-endpoint queues or concurrency limits; a **circuit breaker** that pauses an endpoint that keeps failing.
- **Security on the sender side**: block URLs that point to private networks (`10.x`, `169.254.169.254`, localhost) or attackers can use your sender to reach your own internal services (SSRF).
- **Replay and visibility**: a log of attempts, a "resend" button, and an API to list missed events so a customer who was down for a day can catch up.
- **Payload choice**: "fat" events (the full object) vs "thin" events (just the id, receiver fetches the details). Thin events avoid stale or out-of-order data and leak less if a URL is misconfigured.

```python
import random
random.seed(7)

def backoff_schedule(attempts: int, base: float = 1, cap: float = 3600) -> list[float]:
    """Exponential backoff with full jitter: wait a random time up to base * 2^n, capped."""
    return [round(random.uniform(0, min(cap, base * 2 ** n)), 1) for n in range(attempts)]

print(backoff_schedule(8))
# [0.3, 0.3, 2.6, 0.6, 8.6, 11.7, 3.7, 65.0]   <- the ceiling doubles each try; the actual wait is random below it
```

## 8. Webhooks vs the alternatives

| | Webhook | Polling the provider | Message queue between services |
| --- | --- | --- | --- |
| Who starts | Provider, on each event | You, on a timer | Producer writes, consumer pulls |
| Freshness | Seconds | Up to one interval late | Seconds |
| You need | A public, always-up HTTPS endpoint | Nothing public | Access to the same broker |
| Delivery | At least once, retries, may reorder | You control it | At least once, configurable |
| Across companies | Yes, the standard way | Yes | Rarely (both must share a broker) |

Common combination: webhooks for speed, plus a periodic poll (reconciliation) to catch anything a webhook missed.

## 9. In the voice agent

- **The incoming-call webhook is how every call starts.** Your Twilio number is configured with your URL (`https://.../voice`). When someone calls, Twilio POSTs the call details (`CallSid`, `From`, `To`, form-encoded) and waits for your reply.
- Your reply is **TwiML** (Twilio's XML instructions): "connect this call to Conversation Relay at this WebSocket URL". Twilio then opens the WebSocket from part 4.
- **Status callbacks** (call ringing, answered, completed, recording ready) are webhooks too: verify them, dedupe by `CallSid` + status, reply fast, and kick off post-call work (summary, CRM update) in the background.
- Development: Twilio can't reach `localhost`, so a tunnel (ngrok) gives you a public HTTPS URL. Remember the signature uses that public URL.

The TwiML, as raw XML and with the SDK (the SDK only builds the string; both send the same reply):

```python
# Raw: return the XML string yourself
from fastapi import FastAPI, Response
app = FastAPI()

@app.post("/voice")
async def voice():
    twiml = (
        '<?xml version="1.0" encoding="UTF-8"?>'
        "<Response><Connect>"
        '<ConversationRelay url="wss://example.ngrok.app/relay" welcomeGreeting="Hi! How can I help?" />'
        "</Connect></Response>"
    )
    return Response(content=twiml, media_type="application/xml")
```

```python
# SDK: build the same TwiML with the twilio library
from twilio.twiml.voice_response import VoiceResponse, Connect

response = VoiceResponse()
connect = Connect()
connect.conversation_relay(url="wss://example.ngrok.app/relay",
                           welcome_greeting="Hi! How can I help?")
response.append(connect)
print(response.to_xml())
# <?xml version="1.0" encoding="UTF-8"?><Response><Connect><ConversationRelay url="wss://example.ngrok.app/relay" welcomeGreeting="Hi! How can I help?" /></Connect></Response>
```

## Quick revision

- Webhook = provider POSTs an event to your public HTTPS URL when it happens. Server to server.
- Verify an HMAC signature over the raw body, constant-time compare, reject old timestamps (replay), rotate secrets.
- At-least-once delivery: dedupe by event id; make handling idempotent.
- Reply 2xx fast; work in the background; 5xx / timeout means "retry".
- Order isn't guaranteed: version checks or fetch current state.
- Sender design: outbox, workers, exponential backoff with jitter, DLQ after N tries, per-endpoint isolation, SSRF protection, replay tools.
- Voice agent: incoming-call webhook returns TwiML pointing to the Conversation Relay WebSocket; status callbacks for post-call work; Twilio signs with the auth token over URL + sorted params.
