# Day 7 quiz: API design

Answer each question before scrolling to the answers at the end. Scores and notes get added here after it is checked, as on earlier days.

| Q | Topic | Score |
| --- | --- | --- |
| 1 | Fix the endpoints | Open |
| 2 | PUT vs PATCH | Open |
| 3 | Pick the status code | Open |
| 4 | The double booking | Open |
| 5 | Idempotency key edge cases | Open |
| 6 | The duplicate rows on page 2 | Open |
| 7 | A breaking change | Open |
| 8 | Fired employee, valid JWT | Open |
| 9 | Rate limiter across 8 servers | Open |
| 10 | REST, GraphQL or gRPC | Open |

## Q1. Fix the endpoints

A teammate proposes: `GET /getAllCalls`, `POST /createCall`, `GET /deleteCall?id=7`, `POST /calls/7/updateStatus`. Rewrite them RESTfully and point out the one that is actually dangerous, not just ugly.

## Q2. PUT vs PATCH

An agent resource is `{"name": "Support", "prompt": "Be kind", "voice": "en-IN"}`. What is the stored resource after `PUT /agents/a1 {"name": "Help desk"}`, and after `PATCH /agents/a1 {"name": "Help desk"}`? Which of the two is always idempotent?

## Q3. Pick the status code

Give the code for each: (a) the JSON body has a syntax error; (b) the JSON is valid but `to` isn't a phone number; (c) no API key; (d) a valid key without the `calls:write` scope; (e) booking a slot someone just took; (f) `PUT` with an `If-Match` ETag that no longer matches; (g) the request was accepted and a summary job started; (h) too many requests.

## Q4. The double booking

The agent's `book_appointment` tool calls `POST /appointments`. Under load, the backend sometimes takes 12 s; the tool times out at 10 s and retries. Some callers end up with two appointments. Explain why, and design the fix on both the client and the server.

## Q5. Idempotency key edge cases

Your server supports `Idempotency-Key`. What should it return when: (a) a retry arrives with the same key and body after the first attempt succeeded; (b) a retry arrives while the first attempt is still running; (c) a request reuses a key with a different amount; (d) the first attempt failed with a 503 from the database? Why must the "claim the key" step be atomic?

## Q6. Page 2 repeats page 1

A transcript list uses `?page=2&page_size=50` sorted newest first. During a live call, users see lines repeated on page 2. Why, and what pagination would you switch to? What does the next-page token contain?

## Q7. A breaking change

You want to change `duration` from an integer (seconds) to `{"value": 245, "unit": "s"}`. Is that breaking? How would you ship it without breaking existing clients, and how do you retire the old shape?

## Q8. Fired employee, valid JWT

Your dashboard uses 24-hour JWT access tokens. An employee is fired at 10:00 and still uses the dashboard at 14:00. Why does that work, and give three changes, from simplest to strongest, that would have stopped them.

## Q9. Rate limiter across 8 servers

You limit each API key to 100 requests per minute with an in-memory token bucket in each FastAPI process. You run 8 processes behind a load balancer. What actually happens, and how do you fix it? What's the race condition, and what do you do if Redis goes down?

## Q10. REST, GraphQL or gRPC

Pick a style for each, with one reason: (a) a public API for clinics to read appointments; (b) your speech service streaming partial transcripts to your agent service; (c) a mobile app whose 15 screens each need different slices of user, call and billing data.

---

## Answers

**Q1.** `GET /calls`, `POST /calls`, `DELETE /calls/7`, `PATCH /calls/7 {"status": "..."}` (or a sub-resource `POST /calls/7/cancellation` for a real action). `GET /deleteCall?id=7` is dangerous: GET must be safe, and crawlers, link prefetchers and caches call GETs freely, so calls get deleted by accident.

**Q2.** After PUT: `{"name": "Help desk"}`; `prompt` and `voice` are gone (or reset to defaults), because PUT replaces the whole resource. After PATCH: `{"name": "Help desk", "prompt": "Be kind", "voice": "en-IN"}`. PUT is always idempotent; PATCH is only when the patch sets values rather than applying relative changes.

**Q3.** (a) 400; (b) 422; (c) 401 with `WWW-Authenticate`; (d) 403; (e) 409; (f) 412; (g) 202 with a `Location` to the job; (h) 429 with `Retry-After`.

**Q4.** The first request didn't fail: it was just slow. It booked the slot after the tool had given up, and the retry booked a second one (POST isn't idempotent). Client: generate one `Idempotency-Key` per logical booking (e.g. `call_sid + tool_use_id`) and send the same key on every retry; set a timeout that matches the server's real latency; retry with backoff. Server: store the key atomically with the result, return the stored response on repeats, 409 while the first is in progress; also a unique constraint (one active booking per caller per slot) as a second line of defence.

**Q5.** (a) The stored response, same status and body (optionally a replay header). (b) 409 Conflict ("still processing, retry later"). (c) 422: the client reused a key for a different request. (d) Don't store transient 5xx failures; release the key so the retry can run for real. The claim must be atomic (`SET NX`, unique index) because two retries can arrive at the same moment; with check-then-set, both see "new key" and both do the work.

**Q6.** Offset pagination counts rows from the top. New lines arrive at the top during a live call and push older lines down, so page 2's window slides onto lines page 1 already showed. Switch to cursor (keyset) pagination: the token encodes the last item's sort key and id (e.g. `created_at` + `id`, base64-encoded so it's opaque), and the next query is `WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC LIMIT 50`.

**Q7.** Yes: it changes a field's type, so clients that parse an integer break. Options: add a new field (`duration_detail`) alongside the old one (additive, no new version), or ship the new shape in `/v2` while `/v1` keeps the integer. Retire the old shape with `Deprecation` and `Sunset` headers and an announcement, watch traffic on the old version, then return 410 Gone after the sunset date.

**Q8.** A JWT is valid until `exp` wherever it goes; firing someone doesn't change the token, and the server doesn't look anything up. Simplest: much shorter access tokens (5 to 15 min) with refresh tokens that are revoked at termination. Stronger: a per-user `tokens_valid_after` timestamp (reject tokens issued before it), or a `jti` / user deny-list in Redis checked on each request. Strongest: opaque tokens or server sessions checked on every request (instant revocation, at the cost of a lookup).

**Q9.** Each process counts separately, so a key can get up to 8 × 100 = 800 requests per minute, unevenly depending on the load balancer. Fix: a shared store (Redis) with an atomic update (a Lua script doing the token bucket, or INCR + EXPIRE for a fixed window), keyed by API key, ideally at the gateway. Race: two servers both read "1 token left" and both allow; Lua (or MULTI) makes read-modify-write atomic. If Redis is down: usually fail open with a local per-process fallback limit (stay available, accept some overshoot), and alert.

**Q10.** (a) REST: partners use any language, HTTP caching, simple tooling, OpenAPI docs. (b) gRPC with server (or bidirectional) streaming: internal, high volume, typed contract, built-in deadlines. (c) GraphQL (often as a BFF): each screen asks for exactly its fields in one round trip, avoiding both over- and under-fetching.
