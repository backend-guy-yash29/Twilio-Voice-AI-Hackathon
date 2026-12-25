# Day 7 interview questions: API design

Questions companies ask on these topics, gathered from candidate reports and prep guides (Dec 2026). Each has a short answer for revision; the longer explanation is in the numbered notes files.

Tags:
- **[Company]**: a source names the company. These come from candidate reports or sites that collect them, not official question lists.
- **[Company, via site]**: a prep site retelling Glassdoor or candidate reports; weaker evidence.
- **[Practice]**: from a prep guide's question list, not tied to a named company.
- **[Common]**: shows up across many guides with no company named.

## 1. REST fundamentals [Common]

- **How would you explain what an API is?** [Spotify, via aced.io]
  - A contract for how one program asks another for something: what you can ask, how, and what comes back, hiding how it's done. ([01](01-what-an-api-is.md))
- **What is REST and what are its constraints? What does statelessness mean? HTTP vs REST?**
  - Client-server, stateless, cacheable, uniform interface (resources + representations + standard methods), layered, optional code-on-demand. Stateless: each request carries everything needed; no server-side session between requests. HTTP is the protocol; REST is a style of using it. ([02](02-rest-fundamentals.md))
- **What is a resource / URI? Path vs query params? URI naming best practices?**
  - A resource is a noun the API exposes, identified by a URL. Path identifies (`/calls/7`), query refines (`?status=done`). Plural nouns, no verbs, shallow nesting, lowercase-hyphenated paths.
- **Parts of an HTTP request and response.**
  - Request: method, path, version, headers, body. Response: status line, headers, body.
- **CORS, HATEOAS, content negotiation, caching with Cache-Control and ETags.**
  - CORS: browsers block cross-origin calls unless the server allows them via `Access-Control-*` headers (preflight OPTIONS). HATEOAS: responses carry links to next actions. Content negotiation: `Accept` / `Content-Type`. Caching: `Cache-Control` lifetimes, ETag + `If-None-Match` → 304. ([04](04-designing-a-good-rest-api.md))
- **How do you keep a REST API backward compatible? Swagger vs OpenAPI? REST vs SOAP?**
  - Additive changes only, tolerant readers, version for breaking changes. OpenAPI is the spec (formerly Swagger); Swagger is now the tooling. SOAP: XML envelopes, strict WSDL contracts, heavier; REST: lighter, HTTP-native.

## 2. Methods, idempotency, status codes

- **PUT vs POST vs PATCH. Which methods are safe and which idempotent, and why does it matter?** [Common]
  - POST creates / triggers (not idempotent); PUT replaces (idempotent); PATCH partially updates (depends). Safe: GET, HEAD, OPTIONS. It matters because clients, proxies and SDKs retry, and only idempotent requests are safe to retry blindly.
- **Can POST and PUT be used interchangeably? Is PUT idempotent? Asked about `PUT /content/{id}/tags` with hundreds of thousands of tags.** [Atlassian, system design round, LeetCode post]
  - No: PUT replaces the resource at a known URL; POST creates under a collection. PUT is idempotent. With a huge tag list, replacing the whole array each time is wasteful and racy: use `POST /content/{id}/tags` / `DELETE .../tags/{tag}` for single changes (idempotent on the tag), or a paginated sub-resource.
- **Which status code fits a successful PATCH? Which codes mean success vs error? How do you choose?** [Common]
  - 200 with the updated resource, or 204 with no body. 2xx success, 3xx redirect / not modified, 4xx client error, 5xx server error.
- **401 vs 403.** [Practice]
  - 401: not authenticated (missing / invalid credentials). 403: authenticated but not allowed.
- **400 vs 422, 409, 429** (no company-named source found; they come up in error-format and rate-limit follow-ups). [Practice]
  - 400 unreadable request; 422 readable but invalid values; 409 conflicts with current state; 429 rate limited, with `Retry-After`.

## 3. Idempotency keys and retries

- **What happens if the same request arrives twice? How do you keep a customer from being charged twice? What if the network drops mid-call?** [Stripe, API design round, techinterview.org write-up]
  - Client sends an `Idempotency-Key` per logical operation and reuses it on retries; the server atomically stores the key with the result and returns the stored response for repeats (409 while in progress, 422 if the body differs). Pass a key down to the payment processor too. ([03](03-idempotency-and-retries.md))
- **Data model and API for a payments ledger with refunds, disputes and partial captures; probes on idempotency keys, error codes, versioning and exact JSON shape.** [Stripe, API design round, community candidate post]
  - Resources: payments, captures, refunds, disputes, ledger entries (append-only, double-entry). Every create takes an idempotency key; amounts as integers in minor units with a currency; state machines with 409 on illegal transitions; problem-details errors with stable codes; `/v1` or date-based versions.
- **Add Stripe payments to a backend: handle errors and retries so nobody is charged twice; what payment data do you store; which database (ACID vs availability)?** [Mercor, SWE technical screen]
  - Idempotency keys toward Stripe, a local payment record created before the call with a unique key, webhook confirmation as the source of truth, never store card numbers (store Stripe ids), a relational ACID database for money.
- **The bank call times out and you don't know if the card was charged. What does the gateway do and tell the merchant?** [Practice]
  - Mark the payment "pending / unknown", retry or query the bank with the same idempotency key, tell the merchant it's pending, and send the final result by webhook; never report failure when it might have succeeded.

## 4. Pagination, versioning, errors

- **Offset vs cursor pagination, querying pages by tag.** [Atlassian, tagging-system follow-up]
  - Offset: simple, page jumps, slow on deep pages, duplicates/skips when data changes. Cursor/keyset: index-friendly, stable, no page jumps. For "content by tag" use keyset on `(created_at, id)` with an index on `(tag, created_at, id)`. ([04](04-designing-a-good-rest-api.md))
- **Is cursor pagination always consistent? What goes in a cursor? Should APIs expose total counts?** [Practice]
  - Consistent under inserts/deletes for the chosen sort order, not a full snapshot (an edited sort field can still move an item). The cursor holds the last item's sort key + id, encoded opaquely. Totals are expensive at scale; make them optional or approximate.
- **What changes when the response shape changes, and what happens to old clients? What does an error contain, and can a client act on it? What breaks six months later?** [Stripe, API design round]
  - Breaking shape changes need a version or a new field; old clients stay on the old version until sunset. Errors: status, stable machine code, human message, field details, request id. Six months later: undocumented behaviour clients came to rely on, enums that grew, missing pagination.
- **How do you version a REST API?** [Common]
  - URL path (`/v1`) most common; header or date-based versions (Stripe, Anthropic's `anthropic-version`); media type rarely. Deprecation + Sunset headers, then 410.

## 5. GraphQL and gRPC

- **How does REST compare to GraphQL and gRPC?** [Common]
  - REST: resources over HTTP, simple, cacheable, public APIs. GraphQL: client-shaped queries on one endpoint, solves over/under-fetching, harder caching and cost control. gRPC: protobuf over HTTP/2, fast typed internal calls and streaming, no direct browser support. ([09](09-graphql-and-grpc.md))
- **gRPC: when over REST? What happens in a unary call? Evolving protobuf safely? The four RPC types? Timeout vs deadline? Why idempotency before retries? Long-lived streams and load balancing?** [Practice]
  - Internal, high-volume or streaming calls. Unary: one HTTP/2 stream, request message, response + status trailers. Never reuse or renumber fields; add new numbers; `reserved` for removed. Unary, server, client, bidirectional streaming. A deadline is an absolute time propagated downstream (a timeout is a local duration). Retrying non-idempotent RPCs duplicates effects; add retry budgets against storms. Long-lived HTTP/2 connections defeat L4 balancing; use L7 or client-side balancing.
- **GraphQL N+1 and DataLoader; over- and under-fetching.** [Practice]
  - Per-field resolvers fire one query per parent item; DataLoader batches and de-duplicates ids per tick. Over-fetching = unused fields; under-fetching = extra round trips; GraphQL lets the client ask for exactly what it needs.

## 6. Rate limiting

- **Design a distributed rate limiter: token bucket vs sliding window on one instance (data structures, bursts, concurrency), then distributed (central Redis vs sharded counters, clock skew, atomicity, node loss), and the developer API.** [Google, SWE onsite, system design] Related: two servers each see one request left; how do you enforce the limit?
  - Token bucket = `(tokens, last_refill)` per key, lazy refill, bursts to capacity; sliding window counter = two counters, smooth. Distributed: Redis with an atomic Lua script using Redis time; shard by key; local caches for latency with bounded overshoot; on node loss fail open with local limits. API: `allow(key, cost) -> (allowed, retry_after)`. The "one left" race is solved by atomic check-and-decrement. ([08](08-rate-limiting.md))
- **Rate limiter with per-user token-per-second quotas, multi-token requests, 100K to 1M checks per second, 1 to 2 ms budget.** [xAI, SWE onsite] Follow-ups: enforce globally across regions without cross-region latency; allow bursts; quota upgrade mid-flight; limit by user, IP and endpoint, in what order?
  - Token bucket with variable cost; in-memory buckets on sharded limiter nodes (or Redis cluster) for latency; per-region budgets with async rebalancing for global limits; bursts via bucket capacity; on upgrade, change capacity/rate and keep current tokens (capped); check cheapest/broadest first (IP), then user, then endpoint.
- **Design an API rate limiter as an LLD round (classes and interactions).** [Atlassian, SDE II Bengaluru, ~2.5 years experience, LeetCode post] Also "Rate limiting. Design a tagging system." [Atlassian, Glassdoor]
  - Interface `RateLimiter.allow(key)`; strategies (`TokenBucket`, `SlidingWindow`) behind it; a `RuleStore` (limits per client/endpoint); a store abstraction (in-memory / Redis); thread safety with locks; clock injected for tests.
- **"Design a rate limiter" as a recurring prompt.** [Stripe, via aced.io] **Design a hit counter.** [Uber L4, LLD round]
  - Hit counter: circular buffer of per-second counts (or a deque of timestamps) for "hits in the last 5 minutes".
- **Rate-limit by user, IP, concurrency and token budget in an LLM chat product.** [OpenAI, technical screen]
  - Token buckets measured in tokens per user/tenant, concurrency caps for streams, IP limits for anonymous traffic, admission control and priority tiers when capacity drops.

## 7. Authentication and authorization [Practice unless tagged]

- **Authentication vs authorization; where to enforce authorization; RBAC vs ABAC.**
  - Who you are vs what you may do; on the server for every request and object (plus tenant filters); roles vs attribute rules. ([05](05-authentication-basics.md))
- **JWTs vs server-side sessions? What must an API validate in a JWT? Why is decoding not verifying? How do you revoke a JWT?**
  - Sessions revoke instantly but need a store; JWTs are stateless but hard to revoke. Validate signature with a pinned algorithm, `exp`/`nbf`, `iss`, `aud`. Decoding just reads base64. Revoke: short expiry + refresh revocation, `jti` deny-list, per-user valid-after, or opaque tokens. ([06](06-jwt.md))
- **An account was accessed after a password change. How is that possible with JWTs?**
  - Existing access tokens stay valid until `exp`; fix with a valid-after timestamp bumped on password change, and revoking refresh tokens.
- **Where do you store the access token in an SPA, and what breaks with each choice? What can a stolen token do, and for how long?**
  - localStorage: XSS can steal it. HttpOnly cookie: safe from XSS reads but needs CSRF protection. Memory: lost on reload. A stolen token works for its full lifetime with all its scopes.
- **Is OAuth an authentication protocol? Why authorization code with PKCE? What do state, nonce and PKCE protect? ID token vs access token? Walk through "Login with Google".**
  - OAuth is authorization; OIDC adds authentication. Code + PKCE keeps tokens out of the browser URL and makes stolen codes useless. `state` → CSRF on the redirect; `nonce` → ID token replay; PKCE → code interception. ID token is for the app (who logged in); access token is for the API. ([07](07-oauth2.md))
- **How does HTTP Basic auth work? What is TLS for in APIs?** [Common]
  - `Authorization: Basic base64(user:pass)`; only safe over TLS, which provides encryption, integrity and server identity.
- **Design a secure Copilot API: multi-tenant, OIDC/SAML identity providers, token issuance, signing, validation, rotation and revocation; replay, theft and cross-tenant leakage.** [Microsoft, SWE onsite] Follow-ups: a token stolen and replayed from a new IP within its TTL; the policy engine spikes in latency; a retrieved document carries a prompt injection that tries to trigger a tool.
  - Short-lived signed tokens with `aud` per service and tenant claims checked on every data access; JWKS rotation; sender-constrained tokens (mTLS or DPoP) against replay; anomaly detection + revocation lists; fail closed (never cache a stale "allow"); treat retrieved content as data, require user confirmation or policy checks before tool actions.
- **Redesign an internal authorization system across services; design a login system for all client-facing sites.** [Stripe, via aced.io] **Design an access control system (RBAC + resource-based).** [Atlassian, PracHub list]
  - Central policy decision service with local caching, consistent tenant/resource model; SSO via OIDC with one identity provider and session per site.

## 8. "Design an API for X" rounds

- **URL shortener and its endpoints, then multi-DC, sharding, Kafka, SQL vs NoSQL, Redis.** [Flipkart, SDE 2 backend, system design round, June 2024]
  - `POST /urls` (with optional custom alias, idempotency), `GET /{code}` → 301/302, `GET /urls/{code}/stats`, `DELETE /urls/{code}`; then the scaling deep dive.
- **Tagging system and its REST APIs: CRUD, list content per tag, dashboards, PUT with huge tag arrays, pagination, idempotency.** [Atlassian]
  - See section 2 and the pagination answer in section 4.
- **APIs to store transactions and a transaction log; a ledger service. An API for a payments flow, subscriptions or webhooks.** [Stripe, via aced.io and techinterview.org]
  - Resources and state machines, idempotency keys, integer amounts, events + webhooks, cursor-paginated lists. ([10](10-choosing-and-voice-agent.md) section 3 shows the method end to end.)
- **Design an API for an in-memory database; design the server side behind a user-preferences UI.** [OpenAI SWE, via igotanoffer from Glassdoor]
  - Key-value resources (`PUT /keys/{k}`, `GET`, `DELETE`, TTLs, optimistic concurrency with versions); preferences as a per-user resource with PATCH, ETags, defaults, validation.
- **A resilient bootstrap API aggregating three services that may be slow or down.** [DoorDash, as listed on PracHub]
  - Parallel calls with per-call timeouts, partial responses with clear "unavailable" sections, cached fallbacks, circuit breakers.

## 9. AI-specific API design

- **Design an API for sampling from LLMs efficiently; an end-to-end batching system for LLM queries.** [Anthropic, via aced.io]
  - Messages-style endpoint with streaming (SSE), idempotency, token-based rate limits and quotas; a batch API that accepts many requests, returns a job id (202), processes off-peak, and delivers results via polling or webhook.
- **PDF-to-Markdown inference API: sync streamed response vs async job with polling, webhook or signed URL; idempotent submission; durable queues; DLQ; per-tenant fairness.** [Mistral AI, SWE technical screen, ML system design] Follow-ups: a 1,000-page PDF exceeds the ceiling; stop one tenant starving others.
  - Small docs sync (streamed); large docs async (202 + job, webhook on completion, results at a signed URL); idempotency key on submit; per-tenant queues or weighted fair scheduling and token budgets; reject or route oversized docs to the async path.
- **Design an LLM inference API** (streaming, token-based rate limiting, context overflow, autoscaling with cold starts, safety filtering latency, observability). [techinterview.org lists OpenAI, Anthropic and Scale AI; weak evidence]
  - Streaming by default, `max_tokens` and context checks with clear 400s, token-bucket limits per key, queue + admission control, metrics on TTFT and tokens per second, not just p50/p99 latency.
- **Streaming chat API with token budgets, SSE vs WebSockets.** [OpenAI, technical screen] (Day 6 interview questions, section 7.)

## Sources

Read in full: roadmap.sh REST API questions; aced.io (top REST API questions, Stripe and Anthropic system design); techinterview.org (Stripe API design, JWT revocation, LLM inference API, "hit enter"); LeetCode Discuss (Atlassian tagging 4200830, Atlassian 1102488, Flipkart 5426325, Uber L4 7584609); Glassdoor (Atlassian rate limiting / tagging); PracHub question pages (distributed rate limiter, per-user token quotas, Stripe payment integration, payment gateway, secure Copilot API, PDF-to-Markdown inference API, Atlassian list) and guides (pagination, gRPC, authentication); igotanoffer (OpenAI system design); designgurus OAuth questions; finalroundai Stripe API design thread. Company tags only where the source names the company. Some PracHub items were locked and some 1point3acres threads were behind a login.

- https://roadmap.sh/questions/rest-api
- https://www.aced.io/blog/top-rest-api-interview-questions
- https://www.aced.io/blog/stripe-system-design-interview
- https://www.aced.io/blog/anthropic-system-design-interview
- https://www.techinterview.org/post/3233476020/stripe-bug-bash-api-design-interview/
- https://www.techinterview.org/post/3233477260/revoke-jwt-oauth-interview-questions/
- https://www.techinterview.org/post/3233460079/design-an-llm-inference-api/
- https://leetcode.com/discuss/interview-question/4200830/Atlassian-System-design%3A-Tagging-system/
- https://leetcode.com/discuss/interview-question/1102488/atlassian-software-development-engineer-ygzwg
- https://leetcode.com/discuss/post/5426325/
- https://leetcode.com/discuss/post/7584609/uber-l4-interview-experience-by-anonymou-iufp/
- https://www.glassdoor.com/Interview/Rate-Limiting-Design-a-tagging-system-QTN_3766389.htm
- https://prachub.com/interview-questions/design-a-distributed-rate-limiter
- https://prachub.com/interview-questions/design-a-rate-limiter-with-per-user-token-quotas
- https://prachub.com/interview-questions/stripe-payment-integration-error-handling-idempotent-retries-and-payment-storage
- https://prachub.com/interview-questions/design-a-payment-gateway-like-stripe-with-refunds-and-merchant-webhooks
- https://prachub.com/interview-questions/design-a-secure-copilot-api
- https://prachub.com/interview-questions/design-a-pdf-to-markdown-inference-api
- https://prachub.com/companies/atlassian/categories/system-design
- https://prachub.com/resources/api-pagination-interview-questions-cursors-consistency-and-rate-limits
- https://prachub.com/resources/grpc-interview-questions-for-backend-engineers-protobuf-streaming-deadlines-and-retries
- https://prachub.com/resources/authentication-and-authorization-interview-questions-oauth-oidc-jwt-and-sessions
- https://prachub.com/resources/webhook-vs-api
- https://igotanoffer.com/en/advice/openai-system-design-interview
- https://www.designgurus.io/blog/oauth-interview-questions
- https://finalroundai.com/community/t/stripe-api-design-round-what-actually-gets-you-through-it/156
