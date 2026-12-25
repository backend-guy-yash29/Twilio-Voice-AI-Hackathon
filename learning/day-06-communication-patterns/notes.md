# Day 6: Communication patterns (with just enough networking)

Planned for Sat Dec 26. A system design topic studied alongside the hackathon: how two programs exchange information, and how to pick the right way for each job. Every pattern here shows up in the voice agent.

Covers: TCP/UDP, DNS, TLS and HTTP basics; request-response, short and long polling; server-sent events; WebSockets; webhooks; message queues, pub/sub, brokers, delivery guarantees and dead letter queues; WebRTC basics; choosing between them.

## The big picture first

- In plain HTTP **only the client can start a conversation**. The server can only answer.
- That's fine when the client asks and the answer is ready. The hard cases are when **someone else has the news first**: a job finished, a message arrived, a call came in, the caller interrupted.
- Every pattern in this folder is an answer to "how does the party with the news get it to the party that needs it?":

```
                         who needs the news?
                  a browser / app               another server (or service)
               +-----------------------------+-----------------------------------+
  ask again    | short polling, long polling | polling an API                    |
  and again    |                             |                                   |
               +-----------------------------+-----------------------------------+
  keep a       | SSE (one way)               | WebSocket (e.g. Conversation      |
  connection   | WebSocket (two ways)        | Relay: Twilio <-> your server)    |
  open         | WebRTC (live media)         |                                   |
               +-----------------------------+-----------------------------------+
  push when it | push notifications          | webhook (between companies)       |
  happens      | (via Apple / Google)        | queue / pub/sub (inside a backend)|
               +-----------------------------+-----------------------------------+
```

## Where this sits in system design interviews

You asked how much weight these topics carry next to caching, sharding, replication and scalability. A rough picture, based on how common interview frameworks and the reported questions (see [interview-questions.md](interview-questions.md)) are structured:

- **The usual interview flow**: requirements → rough numbers → **API design** → high-level design → **deep dives** on the hardest parts → bottlenecks and trade-offs.
- **API design** (Day 7) shows up in **almost every** interview, as its own step in the first 10 to 15 minutes. It takes a small share of the time, but it's an early signal of how clearly you think. Some companies (Stripe, Atlassian) run a whole round on it.
- **Communication patterns** are **central in a big group of problems** and minor in the rest. Chat, notifications, live location, collaborative editing, streaming LLM chat, live scores, video calls: there the real-time choice (WebSocket vs SSE vs polling, how to fan out across servers, delivery guarantees) **is** the deep dive. For a URL shortener or a news feed it's one sentence.
- **Queues and pub/sub** appear in **most** designs as the glue between services (async work, fan-out, buffering spikes). Delivery semantics, idempotency and DLQs are frequent follow-up questions.
- **Caching, sharding, replication, load balancing** are the **storage and scale building blocks**. They come up in nearly every deep dive about handling more traffic or data, so they carry the most weight overall.
- **How they compare**: think of caching / sharding / replication / scalability as *how each box handles load and data*, and communication patterns / API design as *how the boxes and the users talk to each other*. You need both to draw a credible design; the first group usually gets more deep-dive time, the second decides whether the design works at all for real-time problems.
- **For AI engineering roles the weight shifts up**: streaming (SSE / WebSocket), webhooks, idempotent retries and token-based rate limiting are exactly what "design a ChatGPT-style chat", "design an LLM inference API" or "design a webhook system" rounds are about (OpenAI, Anthropic, xAI and Mistral reports in the interview questions files).

## Reading order

Each file builds on the one before it. Every runnable snippet was run on Python 3.13 and its output is in the comments; snippets that need a paid account or internet are marked "not run".

1. [01-networking-foundations.md](01-networking-foundations.md): client and server, IP and ports, DNS, TCP vs UDP, TLS, one HTTP request start to finish, keep-alive, HTTP/1.1 vs 2 vs 3.
2. [02-request-response-and-polling.md](02-request-response-and-polling.md): request-response and its limits, 202 + job id, short polling, long polling.
3. [03-server-sent-events.md](03-server-sent-events.md): the event-stream format, reconnect with `Last-Event-ID`, FastAPI SSE, LLM token streaming (raw HTTP and SDK), production gotchas, scaling.
4. [04-websockets.md](04-websockets.md): the upgrade handshake, frames by hand, ping/pong and close codes, a Conversation Relay-shaped FastAPI endpoint with interrupts, auth, delivery limits, scaling across servers.
5. [05-webhooks.md](05-webhooks.md): signatures (generic HMAC and Twilio's), replay protection, idempotent receivers, reply fast, ordering, designing a webhook sender, TwiML for the incoming call.
6. [06-queues-pubsub-and-delivery.md](06-queues-pubsub-and-delivery.md): why async messaging, queues vs pub/sub, RabbitMQ / Kafka / SQS / Redis, push vs pull, at-most / at-least / exactly once, ordering, DLQs, outbox.
7. [07-webrtc.md](07-webrtc.md): why UDP for live media, NAT and ICE/STUN/TURN, signaling over WebSocket, SFU vs MCU, where it meets AI voice.
8. [08-choosing-a-pattern.md](08-choosing-a-pattern.md): the five questions, all patterns in one table, common design prompts, one voice agent call end to end.

Then: [quiz.md](quiz.md) (questions first, answers at the end), [interview-questions.md](interview-questions.md) (what companies ask).

## One-line definitions

- **TCP:** a reliable, ordered byte stream between two programs, set up with a handshake.
- **UDP:** independent packets with no delivery or order guarantee, used when fresh beats complete.
- **TLS:** encryption plus server identity on top of TCP; HTTPS and WSS use it.
- **Keep-alive:** reusing one TCP + TLS connection for many HTTP requests to skip repeated handshakes.
- **Short polling:** the client asks for news on a timer.
- **Long polling:** the server holds the request open until it has news or a timeout passes.
- **SSE:** one long HTTP response in which the server keeps writing events to the client.
- **WebSocket:** an HTTP connection upgraded into a long-lived, two-way message channel.
- **Webhook:** an HTTP POST a provider sends to your URL when an event happens.
- **Message queue:** a broker-held list of messages where each message goes to one consumer.
- **Pub/sub:** publishing to a topic so every subscriber gets its own copy.
- **At-least-once delivery:** a message is never lost but may arrive more than once.
- **Idempotent:** doing it twice has the same effect as doing it once.
- **Dead letter queue:** where messages go after failing N times, for inspection and redrive.
- **WebRTC:** peer-to-peer real-time audio, video and data over UDP, set up through signaling.

## Interview revision summary

**Networking**
- Client starts, server answers. IP = machine, port = program, DNS = name to IP (cached by TTL).
- TCP: handshake, ordered, reliable, head-of-line blocking. UDP: no guarantees, for live media.
- TLS: encryption + certificates; adds a round trip; often terminated at the load balancer.
- HTTP: request line + headers + body; stateless; keep-alive pools; HTTP/2 multiplexes; HTTP/3 = QUIC over UDP.

**Polling**
- 202 + job id for slow work. Short polling: simple, wasteful, late. Long polling: near real time over plain HTTP, one held request per client, cursor to avoid gaps, jitter reconnects.

**SSE**
- `text/event-stream`; `data`/`event`/`id`/`retry`; blank line ends an event; `:` heartbeats.
- One way; auto-reconnect with `Last-Event-ID`; how LLM APIs stream tokens.
- Gotchas: proxy buffering, idle timeouts, HTTP/1.1 six-connection limit, stop work on disconnect.

**WebSockets**
- Upgrade handshake → 101 → frames; full duplex, long-lived, stateful.
- Frames: opcodes, client masking, ping/pong, close codes (1000, 1001, 1006, 1008, 1011).
- Auth at handshake, check Origin, validate messages. `send()` ≠ delivered; resume is yours.
- Scale: LB upgrade + timeouts; registry or pub/sub to reach sockets on other servers; drain on deploy; jittered reconnects.

**Webhooks**
- HMAC over raw body, constant-time compare, timestamp against replay, rotate secrets.
- At least once → dedupe by event id. Reply 2xx fast, work async. Don't trust order.
- Sender: outbox, backoff + jitter, DLQ, per-endpoint isolation, SSRF checks, replay tools.

**Queues and pub/sub**
- Decouple, buffer, scale, fan out. Queue divides work; topic copies news.
- RabbitMQ (routing, delete on ack), Kafka (log, partitions, offsets, replay), SQS/SNS (managed), Redis Pub/Sub (fire and forget).
- At most once / at least once (default) / effectively once = at least once + idempotency.
- Order per key; DLQ for poison messages; visibility timeout > processing time; outbox pattern.

**WebRTC**
- UDP media peer to peer, encrypted; ICE with STUN and TURN; signaling over WebSocket; SFU for groups.

**In the voice agent**
- Webhook → TwiML → Conversation Relay WebSocket → LLM over SSE → tokens back → status webhook → queue for post-call work.

## Homework (suggested, for your homework folder)

Write a FastAPI app with two endpoints that deliver the same fake LLM reply word by word: `GET /stream` over SSE and `/ws` over a WebSocket that also accepts an `{"type": "interrupt"}` message and stops mid-reply. Then write one paragraph: which would you give a browser chat UI, which would Conversation Relay need, and why.
