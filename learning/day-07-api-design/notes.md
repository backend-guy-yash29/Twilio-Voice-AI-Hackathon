# Day 7: API design

Planned for Sun Dec 27 morning, after communication patterns on Saturday. A backend and system design topic studied alongside the hackathon: what makes an API clear, safe to retry, secure, fair and able to change over time. Snippets are FastAPI, because that's the build.

Covers: what an API is and the main styles; REST (resources, methods, status codes); idempotency and safe retries; good REST design (errors, pagination, filtering, versioning, long-running work, caching and ETags); authentication vs authorization, sessions vs tokens, API keys; JWT; OAuth 2.0 and OpenID Connect; rate limiting; GraphQL and gRPC; gateways, LLM tools as APIs, and a full design walkthrough.

## The big picture first

- An API is a **contract**: what a client may ask for, how, and what comes back. Once others build on it, it's very hard to change.
- Good API design answers six questions, and the files follow them:

```
  1. What can I ask for?            resources, methods, shapes          (parts 1, 2)
  2. What if I ask twice?           idempotency, retries                (part 3)
  3. Is it pleasant to use?         errors, pagination, versions, cache (part 4)
  4. Who are you, what may you do?  authN / authZ, keys, JWT, OAuth     (parts 5, 6, 7)
  5. How much may you do?           rate limits, quotas                 (part 8)
  6. Is REST even the right style?  GraphQL, gRPC, gateways, tools      (parts 9, 10)
```

## Where this sits in system design interviews

The longer answer to your question about weightage is in [Day 6's notes](../day-06-communication-patterns/notes.md#where-this-sits-in-system-design-interviews). The short version for API design:

- It's a **fixed step in almost every interview**: after requirements and rough numbers, you write the main endpoints before drawing boxes. It takes 5 to 10 minutes, but a vague API makes the rest of the design vague.
- **Whole rounds** are built on it at API-first companies: Stripe's API design round, Atlassian's tagging-system and rate-limiter questions, "design an LLM inference API" at AI companies (see [interview-questions.md](interview-questions.md)).
- **Idempotency, rate limiting and auth** are the most common deep-dive follow-ups, and rate limiting is also a full "design a rate limiter" question (Google, Stripe, Atlassian, xAI reports).
- Compared with caching, sharding and replication: those decide **how the system scales**; API design decides **what the system promises its clients**. Interviewers spend more time on the scaling deep dives, but the API is what they judge first.

## Reading order

Each file builds on the one before it. Every runnable snippet was run on Python 3.13 and its output is in the comments; snippets that need a paid account are marked "not run".

1. [01-what-an-api-is.md](01-what-an-api-is.md): APIs as contracts, library vs web APIs, why design matters, the main styles at a glance.
2. [02-rest-fundamentals.md](02-rest-fundamentals.md): REST constraints, resources and URL naming, methods (safe, idempotent, PUT vs PATCH), status codes, a CRUD API in FastAPI (raw HTTP and client), HATEOAS.
3. [03-idempotency-and-retries.md](03-idempotency-and-retries.md): the ambiguous failure, idempotent operations, idempotency keys on the server, retries with backoff and jitter on the client.
4. [04-designing-a-good-rest-api.md](04-designing-a-good-rest-api.md): problem-details errors, offset vs cursor pagination, filtering and sorting, versioning and deprecation, 202 for long jobs, Cache-Control and ETags, how to answer "design an API for X".
5. [05-authentication-basics.md](05-authentication-basics.md): authN vs authZ, 401 vs 403, RBAC / ABAC / scopes, sessions vs tokens, API keys done properly.
6. [06-jwt.md](06-jwt.md): JWT structure, claims, HS256 vs RS256, verifying (and the attacks), access and refresh tokens, revocation, client storage.
7. [07-oauth2.md](07-oauth2.md): delegated access, roles, authorization code + PKCE, other grants, OpenID Connect and ID tokens.
8. [08-rate-limiting.md](08-rate-limiting.md): why and where, the five algorithms, 429 and headers, distributed limiting with Redis + Lua, being a good client of LLM limits.
9. [09-graphql-and-grpc.md](09-graphql-and-grpc.md): GraphQL (schema, resolvers, N+1, DataLoader), gRPC (protobuf, HTTP/2, streaming, deadlines), REST vs GraphQL vs gRPC.
10. [10-choosing-and-voice-agent.md](10-choosing-and-voice-agent.md): API gateways and BFFs, LLM tools as APIs, a full API design walkthrough, every API the voice agent touches, Twilio REST raw and SDK.

Then: [quiz.md](quiz.md) (questions first, answers at the end), [interview-questions.md](interview-questions.md) (what companies ask).

## One-line definitions

- **API:** the contract for how software asks other software for things, hiding how it's done.
- **REST:** an API style of resources at URLs, acted on with standard HTTP methods, stateless and cacheable.
- **Idempotent:** doing it once or many times leaves the same final state.
- **Idempotency key:** a client-generated id sent with a write so the server can return the first result on retries instead of repeating the work.
- **Cursor pagination:** paging by "continue after this item" instead of by row offset.
- **ETag:** a version fingerprint of a resource, used for 304 caching and If-Match conflict checks.
- **Authentication:** proving who you are. **Authorization:** deciding what you may do.
- **API key:** a long random secret that identifies a calling app or account.
- **JWT:** a signed, base64url token of claims (`header.payload.signature`) a server can verify without a lookup.
- **OAuth 2.0:** a standard for granting an app scoped, revocable access to a user's data without their password.
- **OpenID Connect:** OAuth plus an ID token that says who the user is, for logging in.
- **Token bucket:** a rate limiter that refills tokens at a steady rate and allows bursts up to its capacity.
- **GraphQL:** a query language where the client asks for exactly the fields it needs from one endpoint.
- **gRPC:** remote procedure calls with protobuf messages over HTTP/2, with generated clients and streaming.

## Interview revision summary

**Basics and REST**
- API = contract; public APIs are near-permanent. REST: resources, methods, status codes, stateless, cacheable.
- Nouns, plural collections, shallow nesting; path identifies, query refines.
- Safe: GET/HEAD/OPTIONS. Idempotent: + PUT, DELETE. POST no; PATCH depends. PUT replaces, PATCH updates.
- 201 + Location, 202 async, 204 empty; 400 vs 422; 401 vs 403; 404; 409; 412; 429; 502/503/504. Never 200 with an error.

**Idempotency and retries**
- Ambiguous failures make retries necessary, so writes must be idempotent.
- Idempotency keys: atomic claim, fingerprint, stored response, 409 in progress, 422 on reuse with a new body, TTL, pass downstream.
- Retry network errors, 408, 429, 5xx only; exponential backoff + jitter; Retry-After; caps; timeouts.

**Design quality**
- RFC 9457 errors + request ids; cursor pagination for big or changing lists; whitelisted filters and sorts.
- Additive changes are free; breaking ones need `/v2` (or a header / date version); Deprecation, Sunset, then 410.
- 202 + job for long work; Cache-Control; ETag → 304; If-Match → 412.

**Auth**
- 401 unauthenticated, 403 forbidden; authZ on every request and object; tenant isolation.
- Sessions: revocable, need a store, CSRF. Tokens: stateless, hard to revoke.
- API keys: random, prefixed, hashed, scoped, rotatable, server-side only.
- JWT: signed not encrypted; verify signature + pinned alg + exp + iss + aud; short access + rotating refresh; revoke via deny-list or valid-after.
- OAuth: authorization code + PKCE; client credentials for machines; OIDC ID token for login.

**Rate limiting**
- Key, limit, cost, where, behaviour; fixed window, sliding log, sliding counter, token bucket, leaky bucket.
- 429 + Retry-After + RateLimit headers; Redis + Lua for a shared atomic count; fail open.
- LLM limits: RPM and TPM; semaphores, token budgets, graceful degradation.

**Styles**
- GraphQL: client-shaped queries, N+1 → DataLoader, caching and query cost are hard.
- gRPC: protobuf + HTTP/2 + codegen + streaming + deadlines; internal services; no direct browser calls.
- REST at the edge, gRPC inside, events between, GraphQL when clients vary a lot.

**In the voice agent**
- Webhook in, Conversation Relay WebSocket, LLM over SSE, Twilio REST out (Basic auth), status webhooks, tools as idempotent, authorised, well-described APIs.

## Homework (suggested, for your homework folder)

Extend the in-memory `/calls` API from part 2 by hand: an `Idempotency-Key` on `POST /calls` (same key returns the same call; same key with a different body returns 422), cursor pagination on `GET /calls`, an API-key dependency with a `calls:write` scope (401 vs 403), and a token-bucket limit of 5 requests per 10 seconds per key that returns 429 with `Retry-After`. Write one test per behaviour.
