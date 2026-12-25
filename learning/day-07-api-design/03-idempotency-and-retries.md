# Day 7, part 3: Idempotency and safe retries

Networks fail in the worst possible way: you often **can't tell whether a request happened**. This part is about designing APIs so a client can simply retry without causing double charges, double bookings or two outbound calls. It's one of the most-asked API design topics (Stripe builds a whole interview round around it) and it matters for every tool your agent calls.

Back to the overview: [notes.md](notes.md). Previous: [02-rest-fundamentals.md](02-rest-fundamentals.md). Next: [04-designing-a-good-rest-api.md](04-designing-a-good-rest-api.md).

## 1. The problem: the ambiguous failure

- The client sends `POST /charges`. Then a timeout or a dropped connection. Three possibilities, and the client can't tell which:
  1. The request never reached the server.
  2. The server did the work, but the response was lost on the way back.
  3. The server is still doing it.
- If the client gives up, case 1 loses the payment. If it retries, case 2 charges twice. Neither is acceptable.
- The fix is to make retrying **harmless**: make the operation **idempotent**.

## 2. What idempotent means

- An operation is **idempotent** if doing it **once or many times leaves the server in the same state**. (The response can differ: the second DELETE may return 404. What matters is the effect.)
- Examples:
  - Idempotent: "set status to completed", "delete booking 42", "PUT this exact agent config", reading anything.
  - Not idempotent: "create a booking", "charge ₹500", "add 1 to retries", "send an SMS".
- Different from **safe** (no change at all): DELETE is idempotent but not safe.
- From part 2: GET, HEAD, OPTIONS, PUT, DELETE are idempotent by definition; **POST is not**; PATCH depends on the body.
- Why it matters everywhere: HTTP clients, SDKs, load balancers, message queues and webhook senders all **retry**. Day 6 showed queues and webhooks deliver at least once. Idempotency is what turns "at least once" into "effectively once".

## 3. Making non-idempotent operations safe

- **Natural idempotency**: design the operation as a state change instead of an action. `PUT /bookings/{client_chosen_id}` instead of `POST /bookings`; "set seats to 4" instead of "add 2 seats".
- **Unique constraints**: the database rejects a second row with the same natural key (one booking per `call_sid` + slot). The second attempt gets 409, or the API returns the existing row.
- **Idempotency keys** (the general solution for POST, popularised by Stripe):
  - The client generates a unique key (a UUID) **once per logical operation** and sends it as a header: `Idempotency-Key: 4f1c...`.
  - It reuses **the same key on every retry** of that operation; a new operation gets a new key.
  - The server stores the key with the result of the first attempt. A repeat with the same key **returns the stored response** instead of doing the work again.
  - An IETF draft standardises the `Idempotency-Key` header; Stripe, Adyen, PayPal and many others already use it.

## 4. Implementing idempotency keys on the server

- Store per key: a **fingerprint** of the request (hash of method + path + body), a **status** (in progress / done), and the **response** (status code + body). Keep keys for a limited time (Stripe: 24 hours).
- On a request:
  1. Key unknown → **atomically** claim it as "in progress" (Redis `SET key value NX`, or a row with a unique constraint) and do the work; store the response.
  2. Key known, same fingerprint, done → return the stored response (often with a header saying it's a replay).
  3. Key known, still in progress → **409 Conflict** (the first attempt is running; retry later).
  4. Key known, **different** fingerprint → **422** (the client reused a key for a different request: a bug).
- **The claim must be atomic**: two retries arriving together must not both see "unknown". A plain Python dict check-then-set (as in the demo) is only safe inside one event loop; across processes use `SET NX` or a unique index.
- **Crash in the middle**: if the server dies after claiming the key but before storing the response, the key is stuck "in progress". Use a lock timeout, and design the work as a DB transaction that writes the business row and the stored response together where possible.
- **External side effects** (calling a payment provider): pass your own idempotency key **down** to them, so a retry of your work doesn't double-charge at their end either.
- Which errors to store: store successes and 4xx validation errors (retrying won't change them); don't store 5xx from a transient failure, so the retry can actually try again.

```python
import hashlib, json
from fastapi import FastAPI, Header, HTTPException, Request
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

app = FastAPI()
idempotency_store: dict[str, dict] = {}    # production: Redis or a DB table, with a TTL (e.g. 24 h)
charges: list[dict] = []

@app.post("/charges")
async def create_charge(request: Request, idempotency_key: str = Header()):
    body = await request.body()
    fingerprint = hashlib.sha256(body).hexdigest()
    saved = idempotency_store.get(idempotency_key)
    if saved:
        if saved["fingerprint"] != fingerprint:          # same key, different request: a client bug
            raise HTTPException(422, "Idempotency-Key reused with a different body")
        if saved["status"] == "in_progress":             # first attempt still running
            raise HTTPException(409, "request with this key is still being processed")
        return JSONResponse(saved["response"], status_code=saved["code"],
                            headers={"Idempotent-Replayed": "true"})
    idempotency_store[idempotency_key] = {"fingerprint": fingerprint, "status": "in_progress"}
    charge = {"id": f"ch_{len(charges) + 1}", **json.loads(body)}
    charges.append(charge)                               # the side effect, done once
    idempotency_store[idempotency_key].update(status="done", response=charge, code=201)
    return JSONResponse(charge, status_code=201)

c = TestClient(app)
key = {"Idempotency-Key": "4f1c-booking-CA123"}
r1 = c.post("/charges", json={"amount": 500, "currency": "inr"}, headers=key)
r2 = c.post("/charges", json={"amount": 500, "currency": "inr"}, headers=key)   # client retried
print(r1.status_code, r1.json())
# 201 {'id': 'ch_1', 'amount': 500, 'currency': 'inr'}
print(r2.status_code, r2.json(), r2.headers.get("idempotent-replayed"))
# 201 {'id': 'ch_1', 'amount': 500, 'currency': 'inr'} true     <- same answer, no new charge
print(len(charges))
# 1
print(c.post("/charges", json={"amount": 900, "currency": "inr"}, headers=key).status_code)
# 422                 <- same key, different body
```

## 5. Retries on the client side

- Retry only when it can help:
  - **Network errors** (connection refused, reset, timeout) and **408, 429, 500, 502, 503, 504**.
  - **Not** other 4xx (400, 401, 403, 404, 409, 422): the same request will fail the same way.
  - Non-idempotent requests only **with an idempotency key**.
- **Exponential backoff**: wait 1, 2, 4, 8 ... seconds, capped, so a struggling server gets room to recover.
- **Jitter**: randomise each wait (full jitter = random between 0 and the cap). Without it, thousands of clients that failed together retry together and knock the server over again (**thundering herd / retry storm**).
- **Respect `Retry-After`** when the server sends it (429, 503).
- **Limit attempts and total time**; give up with a clear error.
- **Retry budgets / circuit breakers**: if most calls are failing, stop retrying for a while instead of multiplying the load. Retries at every layer (client, gateway, service) multiply: 3 retries at each of 3 layers is 27 attempts.
- **Timeouts on every call**: a call with no timeout can hang forever and never get to retry at all. In the agent, a slow tool must not freeze the conversation.
- The LLM SDKs retry 429 / 5xx / connection errors with backoff by default (2 retries); don't wrap them in a second retry loop.

The client below uses one idempotency key for all attempts, backs off with full jitter, honours `Retry-After`, and stops on errors retrying can't fix. `httpx.MockTransport` stands in for a flaky server: a network blip, then a 503, then success.

```python
import random, time, uuid
import httpx

attempts = {"n": 0}
def flaky_server(request: httpx.Request) -> httpx.Response:
    attempts["n"] += 1
    if attempts["n"] == 1:
        raise httpx.ConnectTimeout("network blip")          # nothing got through
    if attempts["n"] == 2:
        return httpx.Response(503, headers={"Retry-After": "0"})
    return httpx.Response(201, json={"id": "ch_1", "key": request.headers["Idempotency-Key"]})

RETRYABLE = {429, 500, 502, 503, 504}

def post_with_retries(client, url, json, max_attempts=5, base=0.1, cap=2.0):
    key = str(uuid.uuid4())                                # ONE key for every attempt
    for attempt in range(max_attempts):
        try:
            r = client.post(url, json=json, headers={"Idempotency-Key": key}, timeout=5)
            if r.status_code not in RETRYABLE:
                return r                                   # success, or a 4xx retrying won't fix
            wait = float(r.headers.get("Retry-After", 0)) or random.uniform(0, min(cap, base * 2 ** attempt))
            print(f"attempt {attempt + 1}: {r.status_code}, retrying")
        except httpx.TransportError as e:
            wait = random.uniform(0, min(cap, base * 2 ** attempt))   # full jitter
            print(f"attempt {attempt + 1}: {type(e).__name__}, retrying")
        time.sleep(wait)
    raise RuntimeError("gave up")

client = httpx.Client(transport=httpx.MockTransport(flaky_server))
r = post_with_retries(client, "https://api.example.com/charges", {"amount": 500})
print(r.status_code, r.json()["id"], len(r.json()["key"]))
# attempt 1: ConnectTimeout, retrying
# attempt 2: 503, retrying
# 201 ch_1 36         <- succeeded on attempt 3, with the same 36-character key all along
```

The same request as raw HTTP: the key is just a header, and a retry sends the identical request.

```bash
curl -X POST https://api.example.com/charges \
  -H "Authorization: Bearer $API_KEY" \
  -H "Idempotency-Key: 6d3c1f0e-1b7a-4a6e-9a51-2f8f6a0f1c42" \
  -H "Content-Type: application/json" \
  -d '{"amount": 500, "currency": "inr"}'
# run it again with the same key: same response, no second charge
```

## 6. Idempotency in the voice agent

- **Tools with side effects** (book an appointment, create a ticket, send an SMS): the LLM may call a tool twice (it repeats itself, or you retry after a timeout). Give each tool call a key, e.g. `call_sid + tool_use_id`, and pass it as `Idempotency-Key` to your backend.
- **Twilio REST calls** you make (send an SMS after the call): retries could send two texts. Use your own dedupe record before sending.
- **Webhooks from Twilio** (Day 6 part 5): dedupe by `CallSid` + event.
- **Post-call queue jobs** (Day 6 part 6): idempotent workers, keyed by `call_sid`.
- Interview line: *"Every write tool the agent can call is idempotent, keyed by the call and the tool-use id, so retries and repeated tool calls can't double-book."*

## Quick revision

- Ambiguous failure: the client can't tell if the server did it, so retries must be harmless.
- Idempotent = same final state however many times; differs from safe.
- Tools: natural idempotency (PUT, set-not-add), unique constraints, idempotency keys.
- Server: atomic claim, fingerprint, stored response, 409 while in progress, 422 on key reuse with a different body, TTL, pass keys downstream, don't store transient 5xx.
- Client: retry network errors, 408, 429, 5xx only; exponential backoff + jitter; `Retry-After`; caps; timeouts everywhere; beware retry multiplication.
