# Day 6 interview questions: Communication patterns and networking basics

Questions companies ask on these topics, gathered from candidate reports and prep guides (Dec 2026). Each has a short answer for revision; the longer explanation is in the numbered notes files.

Tags:
- **[Company]**: a source names the company. These come from candidate reports or sites that collect them, not official question lists.
- **[Company, via site]**: a prep site retelling Glassdoor or candidate reports; weaker evidence.
- **[Practice]**: from a prep guide's question list, not tied to a named company.
- **[Common]**: shows up across many guides with no company named.

## 1. Networking foundations

- **What happens when you type a URL and press Enter?** [Common] Expect follow-ups at every step: why each step is slow, what if DNS is down, where latency hides on mobile.
  - DNS (cache → resolver → root → TLD → authoritative) → TCP handshake → TLS handshake → HTTP request → server (load balancer, app, DB) → response → browser parses and fetches more resources over the same connections. Latency hides in round trips (DNS, TCP, TLS), so connection reuse, HTTP/2 and CDNs matter most on high-latency links. ([01](01-networking-foundations.md))
- **Compare TCP and UDP: setup, reliability, ordering, flow and congestion control, message boundaries, overhead. Which apps suit each?** [ByteDance, technical screen]
  - TCP: handshake, reliable, ordered byte stream, flow + congestion control; for anything that must be correct (HTTP, DB, WebSocket). UDP: no handshake, no guarantees, keeps datagram boundaries, tiny header; for live media, games, DNS, QUIC.
- **Why use UDP if it can lose packets? Why is TCP's reliability a problem for live video? Why does QUIC run over UDP?** [Practice]
  - For live media a late packet is useless; TCP stalls everything behind a lost packet (head-of-line blocking). QUIC builds per-stream reliability on UDP so one loss stalls only its stream, and it can evolve outside the OS kernel.
- **What does the TCP 3-way handshake accomplish, and why three messages?** [Practice]
  - Both sides agree on starting sequence numbers and confirm the other can send and receive. Two messages would confirm only one direction. Random initial sequence numbers make it hard to inject fake packets.
- **Flow control vs congestion control.** [Practice]
  - Flow control protects the receiver (it advertises how much it can take). Congestion control protects the network (the sender slows when it sees loss or delay).
- **You changed a DNS record an hour ago and some users still hit the old server. Why?** [Practice]
  - Resolvers and clients cache answers until the TTL runs out (and some ignore short TTLs). Lower the TTL well before a planned change.
- **How does HTTPS stop someone on the same wifi from reading your traffic? Why is asymmetric crypto only used for the key exchange?** [Practice]
  - TLS encrypts with a session key agreed in the handshake and proves the server's identity with a CA-signed certificate. Asymmetric crypto is slow, so it's used only to agree the key; fast symmetric crypto encrypts the data.
- **How does an HTTP request work? When should you use HTTP vs HTTPS?** [Better.com and Amazon, via aced.io]
  - Request line + headers + body over a TCP (+TLS) connection, response with status + headers + body. HTTPS always for anything real: privacy, integrity, identity, and required by browsers and providers like Twilio.
- **Why do keep-alive and connection reuse matter?** [Practice]
  - They skip the TCP and TLS handshakes (one or two round trips each) on every request after the first.
- **What problem does each HTTP version solve? How does HTTP/2 still suffer head-of-line blocking?** [Practice]
  - 1.1: keep-alive, but one request at a time per connection. 2: binary frames, many streams on one connection, header compression; but a lost TCP packet stalls every stream. 3: QUIC over UDP, per-stream recovery, faster handshakes, connection migration.
- **Compare TCP and QUIC: handshake latency and 0-RTT, TLS integration, head-of-line blocking, connection migration, arguments against QUIC.** [Snapchat, onsite, part of a multi-part question] Follow-ups: what risk does 0-RTT data add; what still works if a corporate firewall blocks all UDP?
  - QUIC merges transport and TLS 1.3 (1 RTT, 0 on resume), recovers per stream, survives IP changes via connection ids. Against: UDP blocked or throttled on some networks, more CPU in user space, harder for middleboxes to inspect. 0-RTT data can be replayed, so only allow idempotent requests in it. If UDP is blocked, clients fall back to HTTP/2 over TCP.
- **Name the OSI layers with a protocol for each, map them to TCP/IP, and say where TLS sits.** [Snapchat, onsite]
  - Physical, data link (Ethernet), network (IP), transport (TCP/UDP), session, presentation, application (HTTP). TCP/IP collapses the top three into "application". TLS sits between transport and application; it's arguably session/presentation, which is why it's debated.

## 2. Polling, long polling, SSE, WebSockets

- **Compare WebSocket, SSE and long polling: direction, transport, setup, browser support, reconnection, behaviour behind load balancers and proxies, use cases, decision rule.** [Snapchat, onsite] Follow-up: how do you push to a user whose WebSocket lives on another server?
  - Long polling: plain HTTP, one message per request, works everywhere, the fallback. SSE: one long HTTP response, server → client, text only, auto-reconnect with `Last-Event-ID`, friendly to proxies (turn off buffering). WebSocket: upgrade to a two-way protocol, text or binary, reconnect is manual, needs LB upgrade support. Rule: one-way → SSE; two-way and frequent → WebSocket; restricted networks → long polling. Cross-server push: registry or pub/sub fan-out. ([08](08-choosing-a-pattern.md), [04](04-websockets.md))
- **How do you choose client-to-backend protocols (request/response, polling, SSE, bidirectional) and how do they affect scalability: load balancing, connection state, backpressure, reconnects, auth and idempotency across reconnects?** [Millennium, technical screen] Follow-ups: how do you stop a mass reconnect from overwhelming the service? Where do you store resumable event positions if any frontend can serve a client?
  - Long-lived connections make connections the scaling unit and add state; stateless request/response is easiest to balance. Backpressure: bounded per-connection queues. Reconnect storms: exponential backoff with jitter, server-sent retry hints, admission control. Resume positions: a shared store (Redis Streams, Kafka offsets, a DB) keyed by stream, not server memory.
- **Collaborative file sharing for millions: long polling, WebSockets or SSE? Then: "imagine a file being edited by many users at the same time".** [Intuit]
  - Edits flow both ways with low latency, so WebSocket; plus a merge strategy for concurrent edits (OT or CRDTs) and a durable operation log. SSE alone can't carry the client's edits without extra requests.
- **How does a client learn an event happened (poll, callback, socket)? What does polling cost at scale, and when is polling still better?** [Practice]
  - Polling cost = clients ÷ interval requests per second, mostly empty. Still better when updates are rare, clients are few, or infrastructure can't hold long connections.
- **The interviewer called SSE with custom acks "inefficient, uses too much memory" and disliked polling, for two-user real-time messaging.** [Company not stated, system design, Blind post]
  - The expected answer was WebSockets for a two-way chat: one connection carries both directions and acks, instead of SSE plus a separate POST per message and ack.
- **Which real-time technique fits which product (long-running jobs, Twitter, Instagram, Netflix)?** [Practice]
  - Long jobs: polling or a webhook. Feeds: pull on open, plus SSE or push notifications for new items. Messaging: WebSocket. Video: chunked HTTP streaming (not real-time messaging at all).

## 3. WebSocket deep dive [Practice, from a WebSocket interview guide]

- **What happens in the opening handshake? What does `Sec-WebSocket-Key` prove? Why are browser-to-server frames masked?**
  - HTTP GET with `Upgrade: websocket` → `101 Switching Protocols` with `Sec-WebSocket-Accept` = base64(SHA-1(key + GUID)). It proves the server understood the WebSocket request, not identity. Masking stops attacks that poison proxy caches with attacker-chosen bytes.
- **Text, binary and control frames. Do WebSockets work over HTTP/2?**
  - Opcodes 1 text, 2 binary, 0 continuation; 8 close, 9 ping, 10 pong. Yes, via extended CONNECT (RFC 8441), though most deployments still use HTTP/1.1 upgrades.
- **How do you authenticate a browser WebSocket? What happens when a token expires on a long-lived connection?**
  - At the handshake: cookie (check `Origin`), or a short-lived token in the query string or first message. On expiry, close with an app code and let the client reconnect with a fresh token, or support a re-auth message.
- **Ping/pong vs an application heartbeat; handling close codes.**
  - Ping/pong is protocol-level and detects dead peers and keeps NATs open; app heartbeats work from browsers and can carry data. 1000 normal, 1001 going away, 1006 died without close, 1008 policy, 1011 server error; reconnect on 1001/1006/1011, not on 1008.
- **Does `send()` mean the message was delivered? How do you handle a slow consumer?**
  - No, only that it was buffered. Use acks for anything that matters. Slow consumer: bounded queue per connection, then drop, merge or disconnect.
- **How do you scale WebSocket gateways? How does the system find a user's connection? Are sticky sessions required?**
  - Thin gateway tier, stateless services behind it; registry or pub/sub to locate sockets; a single WebSocket stays on one server anyway; stickiness matters for fallback transports or in-memory state.
- **How do you deploy without a reconnect storm? How does a client resume missed events?**
  - Drain gradually, jittered backoff on clients. Resume with the last seen message id and a server-side log to replay from.
- **What delivery guarantees does WebSocket give? Order? Exactly once?**
  - Ordered and complete on one connection only. Nothing across failures. Exactly-once user-visible effects need ids, acks, a replay log and idempotent handling.

## 4. Webhooks

- **Design a webhook system.** [OpenAI, member of technical staff, via igotanoffer from Glassdoor] Also a prompt option in Stripe's API design round ("design an API for a webhook system") [Stripe, techinterview.org write-up].
  - Subscriptions (URL, events, secret) → outbox written with the business change → queue → delivery workers that sign, POST with timeouts, record attempts → retries with exponential backoff + jitter → DLQ and owner alerts after N tries → per-endpoint isolation and circuit breakers → SSRF protection → replay API and dashboard. ([05](05-webhooks.md))
- **What happens when a subscriber is down, slow or erroring? How long do you retry, and what happens to exhausted deliveries?** [Practice]
  - Retry with growing gaps for hours to days, then DLQ, mark the endpoint failing or disabled, notify the owner, let them replay.
- **How do you isolate subscribers so one failing endpoint doesn't block others?** [Practice]
  - Per-endpoint queues or concurrency caps, short timeouts, circuit breakers.
- **How do consumers handle duplicates? Signature verification, replay protection, secret rotation? Out-of-order events?** [Practice]
  - Dedupe by event id; HMAC over raw body with constant-time compare; signed timestamp with a 5-minute window; accept old + new secret during rotation; version checks or fetch current state for order.
- **A merchant's webhook endpoint is down for a day. How does delivery behave and how does the merchant catch up?** [Practice, payment-gateway question]
  - Retries keep backing off; after the limit events go to the DLQ; the merchant uses an events-list API or replay button to fetch everything since their last processed event.

## 5. WebRTC [Practice; a prep site lists Meta, Netflix, Snap and X for the topic but not per question]

- **How does WebRTC connect two peers through NAT?**
  - Signaling (usually WebSocket) exchanges SDP offer/answer and ICE candidates; ICE tries host, STUN-discovered public addresses, and falls back to a TURN relay.
- **SFU vs MCU vs mesh for group calls.**
  - Mesh for 2 to 4 people; SFU forwards streams without decoding (the standard, supports simulcast); MCU mixes into one stream (heavy server CPU).
- **A participant with a poor connection degrades the call for everyone. What do you do?**
  - With an SFU and simulcast, send them a lower layer instead of lowering everyone's quality; congestion control on their uplink.

## 6. Queues, pub/sub, brokers, delivery semantics

- **Explain Kafka partitions, replication and consumer groups, and how they affect ordering, scale and fault tolerance. Compare at-most-once, at-least-once and exactly-once. How do you get exactly-once processing into a database?** [Bloomberg, technical screen]
  - Partitions = units of order and parallelism (order per partition, by key); replicas on other brokers for durability (`acks=all`, `min.insync.replicas`); a consumer group splits partitions among its members. At-most-once commits before processing, at-least-once after. Into a DB: at-least-once + idempotent writes (dedupe key / upsert), or store offsets in the same DB transaction. ([06](06-queues-pubsub-and-delivery.md))
- **Compare a Kafka-style retained log with a traditional work queue; design processing that survives retries and consumer crashes.** [ByteDance, technical screen]
  - Log: messages kept, many independent readers, replay by offset, order per partition. Queue: deleted on ack, competing consumers, no replay. Survive crashes: commit after processing, idempotent side effects, order by entity key.
- **Kafka probes:** does Kafka guarantee ordering; a hot key carries 40% of traffic; what happens to a crashed consumer's partition; auto-commit fired before processing and the consumer died; lag climbing on one partition only. [Practice]
  - Order only per partition. A hot key overloads one partition and more partitions don't help (same key, same partition): split the key or isolate it. A crashed consumer's partitions are rebalanced to others. Auto-commit before processing = lost messages (at-most-once). One-partition lag = a hot key or a slow message stuck there.
- **Build an at-least-once job queue with timeouts, retries, a dead-letter queue and dependencies.** [OpenAI, software engineer, as listed on PracHub; question page not opened]
  - Visibility timeout per job, redeliver on expiry, retry count, DLQ after N, jobs run only when dependencies are done (a DAG), idempotent jobs.
- **When would you choose Kafka over RabbitMQ or SQS?** [Practice]
  - Kafka for high-throughput event streams, many readers of the same events, replay and retention. RabbitMQ for flexible routing and per-message work queues. SQS when you want zero operations on AWS.
- **Can a notification system guarantee exactly-once? Fan-out on write vs read? Retrying provider failures without duplicates?** [Practice]
  - No; at-least-once + idempotency keys toward providers + dedupe. Fan-out on write precomputes per-user inboxes (fast reads, costly for huge audiences); on read assembles at read time.

## 7. System design rounds that hinge on these

- **Design a ChatGPT-style chat service with streaming replies: tokens per second, concurrent streams, stream through disconnects, refreshes and multiple devices; admission control and per-tier rate limits; TTFT.** [OpenAI, technical screen, system design] Follow-ups: context overflow; capacity halves during an incident; user closes the tab mid-reply and opens the phone; add tools mid-reply.
  - SSE from an API tier to the client; the generation runs in a worker independent of the client connection and writes tokens to a store (Redis Stream per message) so any device can resume from an offset; admission control and token-based rate limits; degrade by tier when capacity drops. ([03](03-server-sent-events.md), Day 7 rate limiting)
- **Design the ChatGPT homepage with streaming: SSE vs WebSockets, backpressure, retries, timeouts, per-user / IP / concurrency / token-budget limits, keep provider secrets server-side.** [OpenAI, technical screen, ML system design]
  - SSE is enough (one request, one streamed reply); the backend holds the provider key and proxies the stream; limits at the gateway; timeouts on the upstream call; cancel upstream generation when the client disconnects.
- **Design Slack / a messenger / a chat application.** [OpenAI, via igotanoffer; Meta, Glassdoor 2021; HelloInterview lists Anthropic, Uber, Meta, Databricks and others]
  - WebSocket gateways, message store first, fan-out via pub/sub, registry of online users, push for offline, ids and acks for delivery and read receipts, history fetch on reconnect.
- **Notification system for sellers after a payment, about 1M requests/day.** [Stripe, SWE onsite 2022, 1point3acres] **Alert notification system with retries and escalation.** [DoorDash] **Scalable notification system.** [Airbnb]
  - Event → queue → per-channel workers → providers with retries, idempotency keys and a DLQ; preferences service; webhooks for merchant systems.
- **Live location: drivers upload every 3 seconds; ~100K parallel trips; search trips for 30 days. The candidate proposed persistent connections and the interviewer disagreed.** [Uber, phone interview]
  - At that rate, plain HTTP POSTs (or batched updates) are fine and stateless; losing one update is harmless since the next replaces it. Persistent connections earn their keep on the read side (riders watching a car), not necessarily for ingestion. Store latest location in memory/Redis, history in a time-series or partitioned store.
- **Real-time collaborative document editor.** [Microsoft, SWE system design; HelloInterview lists Amazon, Google, Netflix]
  - WebSocket per editor, OT or CRDT for concurrent edits, operation log and snapshots for history, presence via pub/sub.

## Sources

Read in full: PracHub question pages (compare WebSocket/SSE/long polling, choose client-service protocols, TCP vs UDP, ChatGPT-style chat, ChatGPT homepage, Kafka partitions and delivery semantics, Kafka vs message queue, payment gateway with webhooks); PracHub guides on WebSocket, webhooks and notification systems; LeetCode Discuss (Intuit 824659, Uber 1894358); Glassdoor ("Design a messenger", Meta); HelloInterview community pages (messenger, collaborative docs); igotanoffer (polling/SSE/WebSockets; OpenAI system design); aced.io (REST questions); techinterview.org (networking "hit enter", Kafka, WebRTC, webhook delivery, Stripe API design); Blind ("interviewer said websockets bad"). Partly visible: 1point3acres Stripe notification thread (login wall). Company tags only where the source names the company.

- https://prachub.com/interview-questions/compare-websocket-sse-and-long-polling
- https://prachub.com/interview-questions/choose-client-service-communication-protocols-for-scale
- https://prachub.com/interview-questions/tcp-vs-udp-key-differences-and-the-applications-that-suit-each
- https://prachub.com/resources/websocket-interview-questions-handshakes-scaling-reconnection-and-delivery-guarantees
- https://prachub.com/resources/webhook-vs-api
- https://prachub.com/resources/notification-system-design-interview-guide-fan-out-preferences-retries-and-delivery-guarantees
- https://prachub.com/interview-questions/design-a-chatgpt-style-chat-service-with-streaming-model-replies
- https://prachub.com/interview-questions/design-chatgpt-homepage-with-streaming-choices
- https://prachub.com/interview-questions/explain-kafka-partitions-and-delivery-semantics
- https://prachub.com/interview-questions/explain-kafka-and-message-queue-delivery-semantics
- https://prachub.com/interview-questions/design-a-payment-gateway-like-stripe-with-refunds-and-merchant-webhooks
- https://prachub.com/interview-questions/design-a-real-time-collaborative-document-editor-with-concurrent-editing
- https://leetcode.com/discuss/interview-question/system-design/824659/intuit-long-poll-vs-web-socket-vs-server-send-events
- https://leetcode.com/discuss/interview-question/system-design/1894358/system-design-interview-question-uber-phone-interview
- https://www.glassdoor.com/Interview/Design-a-messenger-QTN_3716250.htm
- https://www.hellointerview.com/community/questions/messenger-chat-system/cm4szunov00303g2e2gomqo2j
- https://www.hellointerview.com/community/questions/realtime-collaborative-docs/cm69gjz7n020be7bzjsf6a663
- https://igotanoffer.com/blogs/tech/polling-sse-websockets-system-design-interview
- https://igotanoffer.com/en/advice/openai-system-design-interview
- https://www.aced.io/blog/top-rest-api-interview-questions
- https://www.techinterview.org/post/3233476948/what-happens-after-you-hit-enter-networking/
- https://www.techinterview.org/post/3233476148/kafka-partitions-consumer-groups-delivery-guarantees-interview/
- https://www.techinterview.org/post/3233461050/system-design-webrtc-video/
- https://www.techinterview.org/post/3233476020/stripe-bug-bash-api-design-interview/
- https://www.teamblind.com/post/interviewer-said-websockets-bad-mpupvp6x
- https://www.1point3acres.com/interview/thread/926364
