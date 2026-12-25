# Day 7, part 4: Designing a good REST API

Part 2 gave the vocabulary. This part covers the decisions that separate a usable API from a frustrating one, and that interviewers probe after you sketch endpoints: errors, pagination, filtering, versioning, long-running work, caching and concurrent edits, and documentation.

Back to the overview: [notes.md](notes.md). Previous: [03-idempotency-and-retries.md](03-idempotency-and-retries.md). Next: [05-authentication-basics.md](05-authentication-basics.md).

## 1. Errors a client can act on

- An error response should let the client (or an LLM using your tool) decide what to do **without reading your code**: the right status code, a stable machine-readable code, a human message, and which field was wrong.
- Use **one error shape** across the whole API. The standard one is **RFC 9457 "problem details"** (`Content-Type: application/problem+json`): `type` (a URL naming the error kind), `title`, `status`, `detail`, plus your own fields (`errors` per field, `request_id`).
- Include a **request id** (also as a response header, e.g. `X-Request-Id`) so a user can quote it and you can find the logs.
- Don't leak internals: no stack traces, SQL or hostnames in errors.
- For agent tools this is huge: a clear `"detail": "slot 3 PM is taken; free slots: 4 PM, 5 PM"` lets the model recover by itself.

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

app = FastAPI()

def problem(status: int, title: str, detail: str, type_: str, **extra) -> JSONResponse:
    # RFC 9457 "problem details": one error shape for the whole API
    return JSONResponse(
        {"type": f"https://api.example.com/errors/{type_}", "title": title,
         "status": status, "detail": detail, **extra},
        status_code=status, media_type="application/problem+json")

@app.exception_handler(HTTPException)
async def http_error(request: Request, exc: HTTPException):
    return problem(exc.status_code, "Request failed", str(exc.detail), "http-error")

@app.exception_handler(RequestValidationError)
async def validation_error(request: Request, exc: RequestValidationError):
    errors = [{"field": ".".join(map(str, e["loc"][1:])), "message": e["msg"]} for e in exc.errors()]
    return problem(422, "Invalid request", "One or more fields are invalid.", "validation", errors=errors)

@app.get("/calls/{call_id}")
def get_call(call_id: int):
    raise HTTPException(404, f"No call with id {call_id}.")

c = TestClient(app)
print(c.get("/calls/7").json())
# {'type': 'https://api.example.com/errors/http-error', 'title': 'Request failed', 'status': 404,
#  'detail': 'No call with id 7.'}
print(c.get("/calls/abc").json())
# {'type': 'https://api.example.com/errors/validation', 'title': 'Invalid request', 'status': 422,
#  'detail': 'One or more fields are invalid.',
#  'errors': [{'field': 'call_id', 'message': 'Input should be a valid integer, unable to parse string as an integer'}]}
```

## 2. Pagination: never return an unbounded list

- Any list endpoint will one day hold a million rows. Always page it, with a default and a maximum page size (`limit=20`, max 100).
- **Offset pagination** (`?limit=20&offset=40`, or `page=3`):
  - Simple, lets users jump to page 7, easy to show "page 3 of 12".
  - Slow on big tables (the database still walks past every skipped row: `OFFSET 1000000`).
  - **Unstable** when data changes between requests: a new row at the top shifts everything, so the next page repeats items (or skips them after a delete).
- **Cursor (keyset) pagination** (`?limit=20&cursor=eyJiZWZvcmVfaWQiOjV9`):
  - The cursor encodes **where you stopped** (the last item's sort key and id). The next query is `WHERE (created_at, id) < (:last_created_at, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`, which uses an index and is fast at any depth.
  - **Stable** under inserts and deletes: no repeats, no skips.
  - Can't jump to an arbitrary page; total counts are expensive (make them optional).
  - Make the cursor **opaque** (base64 of JSON, or encrypted) so clients don't build or depend on its insides.
- Response shape: `{"data": [...], "next_cursor": "...", "has_more": true}` (or a `next` link). The default for feeds, logs, transcripts, anything large or live. Stripe, Slack, Twilio and the LLM providers' list endpoints all use cursor-style pagination.

```python
import base64, json

rows = [{"id": i, "text": f"note {i}"} for i in range(1, 8)]     # newest last; ids only grow

def offset_page(limit, offset):
    newest_first = sorted(rows, key=lambda r: -r["id"])
    return [r["id"] for r in newest_first[offset:offset + limit]]

def encode(cursor: dict) -> str:                  # opaque to the client
    return base64.urlsafe_b64encode(json.dumps(cursor).encode()).decode()

def cursor_page(limit, cursor=None):
    newest_first = sorted(rows, key=lambda r: -r["id"])
    if cursor:
        before = json.loads(base64.urlsafe_b64decode(cursor))["before_id"]
        newest_first = [r for r in newest_first if r["id"] < before]   # WHERE id < :before_id
    page = newest_first[:limit]
    next_cursor = encode({"before_id": page[-1]["id"]}) if len(page) == limit else None
    return [r["id"] for r in page], next_cursor

print("offset page 1:", offset_page(3, 0))
c_page, cur = cursor_page(3)
print("cursor page 1:", c_page, "next =", cur)

rows.append({"id": 8, "text": "note 8"})          # a new note arrives between page loads
rows.append({"id": 9, "text": "note 9"})

print("offset page 2:", offset_page(3, 3))        # shifted: repeats items already seen
print("cursor page 2:", cursor_page(3, cur)[0])   # carries on exactly where it stopped
# offset page 1: [7, 6, 5]
# cursor page 1: [7, 6, 5] next = eyJiZWZvcmVfaWQiOiA1fQ==
# offset page 2: [6, 5, 4]      <- 6 and 5 shown twice because two new rows pushed everything down
# cursor page 2: [4, 3, 2]      <- exactly where page 1 stopped
```

## 3. Filtering, sorting and field selection

- **Filter** with query params named after fields: `?status=completed&agent_id=support&created_after=2026-12-01T00:00:00Z`. Use ISO 8601 timestamps in UTC.
- **Sort** with one param: `?sort=-created_at,duration` (minus = descending). Only allow sorting on indexed fields, or a user can make the database scan everything.
- **Field selection** (sparse fieldsets): `?fields=id,status` to shrink responses for mobile. **Expansion**: `?expand=agent` to embed a related object instead of a second request (Stripe does this). This is the gap GraphQL fills (part 9).
- Validate and whitelist every filter and sort field; never pass them into SQL as strings.

## 4. Versioning and evolving without breaking clients

- **Non-breaking (additive) changes** need no new version: add an optional field to a request, add a field to a response, add an endpoint, add an enum value **if clients were told to expect unknown values**.
- **Breaking changes**: remove or rename a field, change a type or format, make an optional field required, change a status code or default behaviour, change error codes clients rely on.
- Clients must be **tolerant readers**: ignore unknown fields. You must document that rule and never rely on it in reverse.
- Ways to version:
  - **URL path**: `/v1/calls`, `/v2/calls`. Most common, visible, easy to route and cache. Twilio (`/2010-04-01/`), Stripe's `/v1`, OpenAI's `/v1`.
  - **Header**: `Api-Version: 2024-06-20` or the Anthropic API's `anthropic-version: 2026-10-21`. Keeps URLs clean; date-based versions let each account pin the behaviour it was built against (Stripe's model).
  - **Media type**: `Accept: application/vnd.example.v2+json`. Purist, rarely used.
  - **Query param**: `?version=2`. Easy, but messes with caching; uncommon.
- **Deprecation**: announce, add `Deprecation` and `Sunset` headers with the date, watch who still calls the old version, then return **410 Gone** after the sunset date.
- Internally, keep one code path and translate old versions at the edge where possible, rather than maintaining parallel implementations.

```python
from fastapi import APIRouter, FastAPI

v1 = APIRouter(prefix="/v1")
v2 = APIRouter(prefix="/v2")

@v1.get("/calls/{call_id}")
def get_call_v1(call_id: str):
    return {"id": call_id, "duration": 245}                       # seconds, as an int

@v2.get("/calls/{call_id}")
def get_call_v2(call_id: str):
    return {"id": call_id, "duration": {"value": 245, "unit": "s"}}   # breaking change -> new version

app = FastAPI()
app.include_router(v1)
app.include_router(v2)
# GET /v1/calls/CA1 -> {"id": "CA1", "duration": 245}
# GET /v2/calls/CA1 -> {"id": "CA1", "duration": {"value": 245, "unit": "s"}}
```

## 5. Long-running operations

- If the work takes longer than a few seconds (transcribing a recording, generating a report), don't hold the request open.
- Return **202 Accepted** with a job resource: `{"id": "job_9", "status": "running"}` and a `Location: /jobs/job_9` header.
- The client then learns the result by polling `GET /jobs/job_9`, streaming progress over SSE, or registering a **webhook** for completion (all from Day 6). Combine with an idempotency key so a retried submit doesn't start two jobs.

## 6. Caching and safe concurrent edits (ETags)

- **`Cache-Control`** tells clients and CDNs whether and how long they may reuse a response: `public, max-age=300` for shared data, `private, max-age=60` for per-user data, `no-store` for secrets.
- **ETag** = a fingerprint of the current version of a resource, sent in a response header.
  - **Conditional GET**: the client sends `If-None-Match: <etag>`; if nothing changed, the server answers **304 Not Modified** with no body. Saves bandwidth and work.
  - **Optimistic concurrency** (lost-update protection): the client sends `If-Match: <etag>` with a PUT or PATCH. If someone changed the resource since the client read it, the server refuses with **412 Precondition Failed** instead of silently overwriting their change. Can require it with **428**.
- Interview angle: "two admins edit the same agent prompt at once" → ETag + If-Match (or a `version` field checked in the UPDATE's WHERE clause).

```python
import hashlib, json
from fastapi import FastAPI, Header, HTTPException, Response
from fastapi.testclient import TestClient

app = FastAPI()
agent = {"id": "support", "prompt": "You are a helpful support agent.", "version": 1}

def etag(obj) -> str:
    return '"' + hashlib.sha256(json.dumps(obj, sort_keys=True).encode()).hexdigest()[:16] + '"'

@app.get("/agents/support")
def get_agent(response: Response, if_none_match: str | None = Header(default=None)):
    tag = etag(agent)
    if if_none_match == tag:
        return Response(status_code=304, headers={"ETag": tag})   # "you already have it"
    response.headers["ETag"] = tag
    response.headers["Cache-Control"] = "private, max-age=60"
    return agent

@app.put("/agents/support")
def put_agent(body: dict, if_match: str | None = Header(default=None)):
    if if_match is None:
        raise HTTPException(428, "send If-Match with the ETag you last read")
    if if_match != etag(agent):
        raise HTTPException(412, "agent changed since you read it")  # lost-update protection
    agent.update(body, version=agent["version"] + 1)
    return agent

c = TestClient(app)
r = c.get("/agents/support")
tag = r.headers["etag"]
print(r.status_code, tag)
# 200 "81dee3886343eaff"
print(c.get("/agents/support", headers={"If-None-Match": tag}).status_code)
# 304                 <- unchanged, no body sent
print(c.put("/agents/support", json={"prompt": "Be brief."}, headers={"If-Match": tag}).json()["version"])
# 2
print(c.put("/agents/support", json={"prompt": "Be chatty."}, headers={"If-Match": tag}).status_code)
# 412                 <- stale ETag: someone changed it after we read it
```

## 7. Other details worth a sentence each in an interview

- **Bulk operations**: `POST /calls/batch` with a list, returning a result per item (some may fail); cap the batch size.
- **Request size limits** and **timeouts** on the server; reject huge bodies with 413.
- **Consistent timestamps** (ISO 8601, UTC), **money as integers in minor units** (`amount: 50000` paise, with `currency`), never floats.
- **CORS**: browsers block calls from other origins unless the API answers the preflight `OPTIONS` with `Access-Control-Allow-Origin` and friends. Only matters for browser clients.
- **Compression** (`Content-Encoding: gzip`) for large JSON.
- **Documentation**: an **OpenAPI** spec (FastAPI generates it at `/openapi.json`, with Swagger UI at `/docs`), with examples and error cases, and ideally generated SDKs.
- **Observability**: request ids, structured logs, latency and error rate per endpoint.

## 8. How to answer "design an API for X"

1. Clarify the users and use cases (who calls it: browser, mobile, partner servers, an LLM agent?).
2. List the **resources** and their relationships.
3. Write the **endpoints**: method, path, request and response shapes, status codes.
4. Cover **auth** (who can call what), **pagination**, **filtering**, **errors**, **idempotency** for writes, **rate limits**.
5. Mention **versioning** and how you'd evolve it, and async parts (202 + jobs, webhooks).
6. Only then talk about the implementation behind it.

## Quick revision

- One error shape (RFC 9457 problem details), stable codes, field errors, request ids, no internals.
- Always paginate; offset is simple but slow and unstable; cursor/keyset is fast and stable; opaque cursors; `next_cursor` + `has_more`.
- Filters as query params, `sort=-field`, whitelist fields, `fields` / `expand`.
- Additive changes are safe; breaking ones need a new version (URL `/v1` most common, header/date versions like Stripe's); deprecate with headers then 410.
- Long jobs: 202 + job resource + poll / SSE / webhook.
- Cache-Control; ETag + If-None-Match → 304; If-Match → 412 for lost updates.
- Money in minor units, UTC ISO timestamps, OpenAPI docs.
