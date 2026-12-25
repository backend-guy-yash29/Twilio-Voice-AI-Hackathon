# Day 7, part 2: REST fundamentals

REST is the style behind most web APIs you'll build or call, including Twilio's and the LLM providers'. This part covers what REST actually means, how to name resources, what each HTTP method promises, and which status code to send when.

Back to the overview: [notes.md](notes.md). Previous: [01-what-an-api-is.md](01-what-an-api-is.md). Next: [03-idempotency-and-retries.md](03-idempotency-and-retries.md).

## 1. What REST is

- **REST** (Representational State Transfer) is an architectural style from Roy Fielding's 2000 thesis, not a protocol or a library. Its main ideas (constraints):
  - **Client-server**: UI and data storage are separated by the interface.
  - **Stateless**: every request carries everything needed to handle it (auth token, ids). The server keeps no session between requests, so any server instance can handle any request. That's what makes horizontal scaling easy.
  - **Cacheable**: responses say whether and how long they may be cached.
  - **Uniform interface**: everything is a **resource** with an identifier (URL), manipulated through **representations** (JSON) using a small, fixed set of **methods** (GET, POST, PUT, PATCH, DELETE) with agreed meanings.
  - **Layered system**: clients can't tell whether they talk to the server or a proxy, cache or gateway in between.
  - (HATEOAS, section 7: responses include links to related actions.)
- In practice "REST API" means: resources as URLs, HTTP methods for actions, HTTP status codes for outcomes, JSON bodies, stateless requests.
- **REST vs HTTP**: HTTP is the protocol; REST is a way of using it. You can use HTTP non-RESTfully (`POST /getCallStatus`), which is RPC over HTTP.

## 2. Resources and URLs

- A **resource** is any noun the API exposes: a call, an agent, a transcript, a user. A **collection** holds many (`/calls`); an **item** is one (`/calls/CA123`).
- Naming rules that interviewers expect:
  - **Nouns, not verbs**: `/calls`, not `/getCalls` or `/createCall`. The method is the verb.
  - **Plural collections**: `/calls`, `/calls/{id}`.
  - **Nesting for ownership**, one level deep at most: `/calls/{id}/notes`. Beyond that, give the child its own top-level URL with a filter (`/notes?call_id=CA123`).
  - **Lowercase, hyphens** for multi-word paths (`/phone-numbers`); consistent case for JSON fields (pick `snake_case` or `camelCase` and never mix).
  - **Stable, opaque ids** (`call_8f3k...` or UUIDs), not database row numbers that leak counts and invite guessing.
- **Path vs query parameters**: the path **identifies** a resource (`/calls/CA123`); the query **refines** a collection (`/calls?status=completed&limit=20&sort=-created_at`).
- **Actions that aren't CRUD**: model them as a sub-resource or a state change, not a verb in the path where you can: `POST /calls/{id}/cancellation` or `PATCH /calls/{id} {"status": "canceled"}`. Many real APIs accept a pragmatic `POST /calls/{id}/cancel`; be consistent.

## 3. HTTP methods and what they promise

- **Safe** = doesn't change anything on the server (read-only). **Idempotent** = doing it once or ten times leaves the server in the same state (part 3 goes deep).

| Method | Use | Safe | Idempotent | Typical success code |
| --- | --- | --- | --- | --- |
| GET | Read a resource or list | Yes | Yes | 200 |
| HEAD | Like GET, headers only | Yes | Yes | 200 |
| POST | Create in a collection; trigger an action | No | **No** | 201 (created), 202 (accepted), 200 |
| PUT | Replace the whole resource (or create at a known URL) | No | Yes | 200, 201, 204 |
| PATCH | Change some fields | No | Not guaranteed | 200, 204 |
| DELETE | Remove | No | Yes | 204 (or 200, 202) |
| OPTIONS | Which methods are allowed (CORS preflight) | Yes | Yes | 204 |

- **PUT vs PATCH** (asked constantly): PUT sends the **full** new representation; missing fields are removed or reset. PATCH sends **only the changes**. `PUT /agents/a1 {"name": "X"}` wipes the prompt; `PATCH` with the same body keeps it.
- **PATCH idempotency**: `{"status": "completed"}` is idempotent; `{"op": "increment", "field": "retries"}` is not. So PATCH isn't guaranteed idempotent in general.
- **POST is the odd one out**: two identical POSTs create two calls. Making it safe to retry needs idempotency keys (part 3).
- **GET must never change state**: crawlers, prefetchers and caches call GETs freely. `GET /calls/CA123/delete` is a classic bug.

## 4. Status codes: say what happened

- The first digit is the class: **2xx** success, **3xx** go elsewhere, **4xx** the client's fault (don't retry the same request unchanged, except 408 and 429), **5xx** the server's fault (may retry).
- The ones to know cold:
  - **200 OK**: success with a body. **201 Created**: a new resource; add a `Location` header with its URL. **202 Accepted**: queued for async processing (return a job or status URL). **204 No Content**: success, empty body (DELETE, some PUT/PATCH).
  - **301 / 308** moved permanently, **302 / 307** temporarily (307 / 308 keep the method). **304 Not Modified**: your cached copy is still valid (part 4).
  - **400 Bad Request**: malformed request (unparseable JSON, a missing required header).
  - **401 Unauthorized**: really means **unauthenticated**: no valid credentials. Send `WWW-Authenticate`.
  - **403 Forbidden**: authenticated, but **not allowed** to do this.
  - **404 Not Found**: no such resource (also used instead of 403 to avoid revealing that something exists).
  - **405 Method Not Allowed**, **406 Not Acceptable** (can't produce the requested format).
  - **409 Conflict**: clashes with the current state (duplicate unique value, editing a completed call, an idempotent request still in progress).
  - **410 Gone**: existed, deliberately removed (deprecated endpoints).
  - **412 Precondition Failed**: `If-Match` didn't match (someone else changed it first; part 4). **428 Precondition Required**: you must send `If-Match`.
  - **415 Unsupported Media Type**: wrong `Content-Type`.
  - **422 Unprocessable Content**: well-formed but invalid values (FastAPI's validation errors). Rule of thumb: **400 = I can't read it, 422 = I read it and it's wrong**.
  - **429 Too Many Requests**: rate limited; send `Retry-After` (part 8).
  - **500 Internal Server Error**, **502 Bad Gateway** (an upstream gave a bad answer), **503 Service Unavailable** (overloaded or down; may send `Retry-After`), **504 Gateway Timeout** (an upstream was too slow).
- Never return **200 with `{"error": ...}`** in a REST API: clients, monitors, retries and caches all go by the status code.

## 5. A small REST API in FastAPI

- `POST` returns 201 with `Location`; validation gives 422 automatically from Pydantic; a missing item is 404; editing a finished call is 409; `PATCH` uses a model with every field optional and applies only the fields sent (`exclude_unset`); `DELETE` returns 204 and deleting twice is fine.

```python
from fastapi import FastAPI, HTTPException, Response, status
from fastapi.testclient import TestClient
from typing import Literal
from pydantic import BaseModel, Field

app = FastAPI()

class CallCreate(BaseModel):
    to: str = Field(pattern=r"^\+\d{8,15}$")     # E.164 phone number
    agent_id: str

class CallUpdate(BaseModel):                       # PATCH: every field optional
    status: Literal["queued", "in-progress", "completed"] | None = None

class Call(CallCreate):
    id: str
    status: str

calls: dict[str, Call] = {}

@app.post("/calls", status_code=status.HTTP_201_CREATED, response_model=Call)
def create_call(body: CallCreate, response: Response):
    call = Call(id=f"call_{len(calls) + 1}", status="queued", **body.model_dump())
    calls[call.id] = call
    response.headers["Location"] = f"/calls/{call.id}"    # where the new resource lives
    return call

@app.get("/calls", response_model=list[Call])
def list_calls(status: str | None = None):                # filter with a query param
    return [c for c in calls.values() if status is None or c.status == status]

@app.get("/calls/{call_id}", response_model=Call)
def get_call(call_id: str):
    if call_id not in calls:
        raise HTTPException(status_code=404, detail="call not found")
    return calls[call_id]

@app.patch("/calls/{call_id}", response_model=Call)
def update_call(call_id: str, changes: CallUpdate):
    call = get_call(call_id)
    if call.status == "completed":
        raise HTTPException(status_code=409, detail="call already completed")
    updated = call.model_copy(update=changes.model_dump(exclude_unset=True))  # only sent fields
    calls[call_id] = updated
    return updated

@app.delete("/calls/{call_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_call(call_id: str):
    calls.pop(call_id, None)              # deleting twice is fine: still gone

c = TestClient(app)
r = c.post("/calls", json={"to": "+14155550100", "agent_id": "support"})
print(r.status_code, r.headers["location"], r.json())
# 201 /calls/call_1 {'to': '+14155550100', 'agent_id': 'support', 'id': 'call_1', 'status': 'queued'}
print(c.post("/calls", json={"to": "12345", "agent_id": "support"}).status_code)
# 422                 <- not a valid phone number
print(c.get("/calls/call_9").status_code, c.get("/calls/call_9").json())
# 404 {'detail': 'call not found'}
print(c.patch("/calls/call_1", json={"status": "completed"}).json()["status"])
# completed
print(c.patch("/calls/call_1", json={"status": "queued"}).status_code)
# 409                 <- can't reopen a completed call
print(c.get("/calls", params={"status": "completed"}).json())
# [{'to': '+14155550100', 'agent_id': 'support', 'id': 'call_1', 'status': 'completed'}]
print(c.delete("/calls/call_1").status_code, c.delete("/calls/call_1").status_code)
# 204 204             <- DELETE is idempotent
```

The same calls as raw HTTP, and with an HTTP client library:

```bash
curl -i -X POST http://localhost:8000/calls \
  -H "Content-Type: application/json" \
  -d '{"to": "+14155550100", "agent_id": "support"}'
# HTTP/1.1 201 Created
# location: /calls/call_1
# {"to":"+14155550100","agent_id":"support","id":"call_1","status":"queued"}

curl -X PATCH http://localhost:8000/calls/call_1 \
  -H "Content-Type: application/json" -d '{"status": "completed"}'
curl -i -X DELETE http://localhost:8000/calls/call_1      # HTTP/1.1 204 No Content
```

```python
import httpx
with httpx.Client(base_url="http://localhost:8000", timeout=5) as client:
    r = client.post("/calls", json={"to": "+14155550100", "agent_id": "support"})
    r.raise_for_status()                      # raises on 4xx / 5xx
    call = r.json()
    client.patch(f"/calls/{call['id']}", json={"status": "completed"})
    print(client.get("/calls", params={"status": "completed"}).json())
```

## 6. Statelessness in practice

- Every request carries its own auth (an `Authorization` header with an API key or token), not "the user logged in earlier on this connection".
- Server instances keep no per-client memory; shared state lives in a database or cache. Then a load balancer can send each request anywhere, and a crashed instance loses nothing.
- Contrast: a WebSocket (Day 6) **is** stateful, which is why it needs the extra scaling work.

## 7. HATEOAS and the Richardson maturity model (know the names)

- **HATEOAS** (Hypermedia as the Engine of Application State): responses include links to what you can do next (`"links": {"cancel": "/calls/CA123/cancellation"}`), so clients follow links instead of building URLs. Part of Fielding's definition, rarely done fully in practice; pagination `next` links are the common piece.
- **Richardson maturity model** (a way to grade "how RESTful"): level 0 = one URL, everything POSTed (RPC); level 1 = separate resource URLs; level 2 = proper HTTP methods and status codes (where most good APIs sit); level 3 = hypermedia links.

## 8. In the voice agent

- Twilio's API is REST: `POST /2010-04-01/Accounts/{AccountSid}/Calls.json` creates a call (201), `GET .../Calls/{CallSid}.json` reads it, `POST .../Calls/{CallSid}.json` with `Status=completed` hangs it up. Part 10 shows the raw call and the SDK.
- Your tool endpoints should follow the same rules: `GET /bookings/{id}`, `POST /bookings` (with an idempotency key), `PATCH /bookings/{id}`, clear 404 / 409 / 422 errors the agent can read and recover from.

## Quick revision

- REST = resources with URLs, standard methods, status codes, stateless requests, cacheable responses, uniform interface.
- Nouns, plural collections, shallow nesting, path identifies / query refines, opaque ids, consistent casing.
- Safe: GET, HEAD, OPTIONS. Idempotent: those + PUT, DELETE. POST isn't; PATCH not guaranteed.
- PUT replaces, PATCH changes listed fields.
- 201 + Location, 202 for async, 204 empty; 400 unreadable vs 422 invalid; 401 unauthenticated vs 403 forbidden; 404, 409 conflict, 412 precondition, 429 rate limit; 502 / 503 / 504 upstream problems.
- Never 200 with an error body.
