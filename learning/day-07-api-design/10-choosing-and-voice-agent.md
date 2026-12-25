# Day 7, part 10: Putting it together: gateways, agent tools, and designing the voice agent's API

Parts 1 to 9 covered the pieces. This part adds the one piece of infrastructure that ties them together (the API gateway), treats LLM tools as API design, walks through designing a small API end to end the way an interview expects, and maps every API the voice agent touches.

Back to the overview: [notes.md](notes.md). Previous: [09-graphql-and-grpc.md](09-graphql-and-grpc.md).

## 1. API gateway and backend-for-frontend

- An **API gateway** is one entry point in front of many services (AWS API Gateway, Kong, Envoy, nginx, Cloudflare). It handles the cross-cutting work once instead of in every service:
  - **TLS termination**, **routing** (`/calls/*` → calls service), **authentication** (verify the API key or JWT), **rate limiting** (part 8), request size limits, **CORS**, logging, request ids, sometimes caching and protocol translation (REST outside, gRPC inside).
- A **backend-for-frontend (BFF)** is a thin API built for one client type (the mobile app, the web dashboard) that calls internal services and returns exactly what that client needs. GraphQL is often used as one (part 9).
- In a system design diagram: client → CDN → **load balancer / gateway** → services. Saying where auth and rate limiting happen earns points.

## 2. LLM tools are APIs

- When the agent calls `book_appointment`, the model is a **client of your API**. Every rule in this folder applies, and some matter more because the client is a language model:
  - **Clear names and descriptions**: the description is the model's only documentation. `get_booking_by_id`, not `fetch2`.
  - **Small, strict inputs**: a JSON Schema with required fields, enums instead of free text, formats (`date`, E.164 phones). Validate on the server anyway; the model will sometimes send nonsense.
  - **Errors the model can act on** (part 4): `"Slot 3 PM is taken. Free: 4 PM, 5 PM."` beats `500`. Return errors as tool results so the model can recover instead of crashing the turn.
  - **Idempotent writes** (part 3): keyed by `call_sid + tool_use_id`, because the model may repeat a call and your code may retry.
  - **Authorization in the tool** (part 5): the tool acts for this caller only; never trust an id the model supplies without checking ownership.
  - **Timeouts and limits** (parts 3, 8): a slow tool must not leave the caller in silence; cap how many writes one call can make.
  - **Paginate and trim** (part 4): return the 5 relevant items, not 500 rows that flood the context window.
- Tool design gets its own study day later in the plan; this is the API foundation under it.

## 3. Designing an API end to end: the agent's backend

A worked example of section 8 in part 4, for "design the API behind a voice agent that books appointments and sends call summaries to clinics".

**Users and clients**: the voice agent (an LLM calling tools), clinic staff (a web dashboard), clinics' own systems (server-to-server).

**Resources**: `clinics`, `appointments`, `calls`, `summaries`, `webhook_endpoints`.

**Endpoints** (all under `/v1`, JSON, problem-details errors):

| Method + path | Purpose | Success | Notable errors |
| --- | --- | --- | --- |
| `GET /v1/clinics/{id}/slots?date=2026-12-30` | Free slots for a day | 200 | 404 clinic, 422 bad date |
| `POST /v1/appointments` + `Idempotency-Key` | Book a slot | 201 + `Location` | 409 slot taken, 422 invalid, 429 |
| `GET /v1/appointments/{id}` | Read one | 200 | 404 (also when it belongs to someone else) |
| `PATCH /v1/appointments/{id}` + `If-Match` | Move or cancel | 200 | 409 too late to change, 412 changed meanwhile |
| `GET /v1/appointments?clinic_id=&status=&cursor=&limit=` | List, cursor-paginated | 200 | 422 bad filter |
| `POST /v1/calls/{call_sid}/summary` + `Idempotency-Key` | Start summarising a finished call | 202 + `Location` | 404, 409 already running |
| `GET /v1/summaries/{id}` | Poll the summary job | 200 | 404 |
| `POST /v1/webhook_endpoints` | Clinic registers a URL for `appointment.*` and `summary.ready` events | 201 (returns the signing secret once) | 422 |

**Cross-cutting**:
- **Auth**: the agent and clinic servers use scoped **API keys** (`appointments:write`, `summaries:read`), hashed at rest; dashboard users sign in with **OIDC** and get sessions; every query filtered by clinic (tenant isolation).
- **Idempotency** on every POST that creates something; ETag / If-Match on edits.
- **Rate limits**: token bucket per API key at the gateway; tighter per-call limits on writes from the agent.
- **Async**: summaries are a queue job (202 + job URL); completion goes out as a signed **webhook** with retries and a DLQ (Day 6 parts 5 and 6).
- **Evolution**: `/v1` in the path, additive changes only, `Deprecation` / `Sunset` headers before any `/v2`.
- **Docs**: OpenAPI from FastAPI, with example requests and every error.

## 4. Every API the voice agent touches

| API | Style | Direction | Auth | Covered in |
| --- | --- | --- | --- | --- |
| Incoming-call webhook `POST /voice` | Webhook, returns TwiML | Twilio → you | `X-Twilio-Signature` | Day 6 part 5 |
| Conversation Relay `wss://.../relay` | WebSocket, JSON messages | Both ways | Signed handshake | Day 6 part 4 |
| LLM Messages / Chat API | REST + SSE streaming | You → provider | API key header | Day 6 part 3 |
| Twilio REST API (calls, SMS) | REST, form-encoded | You → Twilio | Basic auth (SID + token / API key) | Below |
| Status callbacks `POST /status` | Webhook | Twilio → you | `X-Twilio-Signature` | Day 6 part 5 |
| Your tools (bookings, tickets) | REST (or direct function calls in-process) | Agent → your backend | API key, per-caller authZ | Parts 2 to 8 |
| Post-call jobs | Queue | Your services | Internal | Day 6 part 6 |

### Twilio's REST API: raw HTTP and the SDK

Start an outbound call that, when answered, fetches TwiML from your `/voice` webhook (not run here: needs a Twilio account, and Twilio charges for calls):

```bash
curl -X POST "https://api.twilio.com/2010-04-01/Accounts/$TWILIO_ACCOUNT_SID/Calls.json" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  --data-urlencode "To=+14155550100" \
  --data-urlencode "From=+14155550199" \
  --data-urlencode "Url=https://example.ngrok.app/voice"
# HTTP 201 Created
# {"sid": "CA...", "status": "queued", "to": "+14155550100", "from": "+14155550199", ...}
```

```python
import os
from twilio.rest import Client

client = Client(os.environ["TWILIO_ACCOUNT_SID"], os.environ["TWILIO_AUTH_TOKEN"])
call = client.calls.create(to="+14155550100", from_="+14155550199",
                           url="https://example.ngrok.app/voice")
print(call.sid, call.status)                        # CA... queued

client.calls(call.sid).update(status="completed")   # hang up a live call: POST .../Calls/{Sid}.json
```

Notice the REST ideas in Twilio's design: a dated version in the path (`2010-04-01`), resources nested under the account, `POST` to the collection to create (201), `POST` to the item to update, form-encoded bodies (an older convention; most new APIs use JSON), Basic auth, cursor-style `next_page_uri` pagination on lists.

## 5. Interview answers worth having ready

- *"Walk me through designing an API for X."* Users → resources → endpoints with methods, shapes and codes → auth → pagination and filtering → errors → idempotency for writes → rate limits → async parts → versioning (part 4, section 8; this file, section 3).
- *"How do you stop a customer being charged twice?"* Idempotency keys stored atomically with the result, same key on retries, passed down to the payment provider; plus unique constraints (part 3).
- *"401 vs 403? 400 vs 422? When 409?"* Part 2, section 4.
- *"Offset or cursor pagination?"* Cursor for large or changing data; offset when you need page jumps on small, stable data (part 4).
- *"How would you version this API?"* `/v1` in the path, additive changes, deprecate with headers, 410 after sunset (part 4).
- *"JWT or sessions? How do you revoke a JWT?"* Parts 5 and 6.
- *"Design a rate limiter."* Key, algorithm (token bucket), Redis + Lua for a shared atomic count, 429 + Retry-After, fail open, per-region (part 8).
- *"REST, GraphQL or gRPC?"* Part 9, part C.
- *"How would you design tools for an LLM agent?"* Section 2 of this file.

## Quick revision

- Gateway: TLS, routing, auth, rate limits, CORS, logging in one place; BFF for client-specific shapes.
- LLM tools are APIs: clear names, strict schemas, actionable errors, idempotent writes, per-caller authZ, timeouts, small results.
- Design flow: users → resources → endpoints → auth → pagination / filtering → errors → idempotency → limits → async → versioning → docs.
- Voice agent APIs: webhook in, WebSocket for the call, LLM over SSE, Twilio REST out, status webhooks, tools, a queue after the call.
