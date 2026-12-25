# Day 6, part 8: Choosing a pattern, and the whole voice agent call

Parts 1 to 7 each covered one pattern. This part puts them side by side, gives you the questions to ask in an interview, and then walks one phone call to your agent through every pattern it touches.

Back to the overview: [notes.md](notes.md). Previous: [07-webrtc.md](07-webrtc.md).

## 1. The five questions that pick the pattern

1. **Who has the news first, and who needs it?** Client asks → request-response. Server has it, a client needs it → polling, long polling, SSE, WebSocket. Another company's server has it → webhook. Another of your services needs it → queue or pub/sub.
2. **Which directions?** Server to client only → SSE. Both ways, often → WebSocket.
3. **How fresh?** Minutes is fine → short polling. Seconds → long polling, SSE, webhook. Sub-second, continuous → WebSocket or WebRTC.
4. **Can it be lost or duplicated?** Must not be lost → durable queue / webhook retries + idempotent consumers. Latest value wins (location, typing indicator) → fire-and-forget is fine.
5. **Is the receiver always connected?** No (a phone app, a customer's server that might be down) → something that stores and retries: queue, webhook with retries, push notifications. Yes → a live connection.

## 2. All patterns in one table

| Pattern | Direction | Connection | Latency | Delivery | Typical use |
| --- | --- | --- | --- | --- | --- |
| Request-response | Client → server → client | Short | Per request | Caller retries | CRUD, tool calls, LLM call (non-streaming) |
| Short polling | Client asks on a timer | Short, repeated | Up to an interval | Client re-asks | Job status, simple dashboards |
| Long polling | Server answers when ready | Held, re-opened | Near real time | Cursor to avoid gaps | Notifications, fallback |
| SSE | Server → client stream | One long HTTP response | Real time | Auto-reconnect + `Last-Event-ID` | LLM tokens, feeds, progress, live scores |
| WebSocket | Both ways | One long TCP connection | Real time | Ordered on one connection; resume is yours | Chat, collaboration, voice agents, games |
| Webhook | Provider → your server | One request per event | Seconds | At least once, retries | Payments, calls, Git pushes between companies |
| Queue | Producer → one consumer | Via broker | Seconds (async) | At least once + DLQ | Background jobs |
| Pub/sub | Publisher → all subscribers | Via broker | Seconds (async) | Depends on broker | Fan-out of events between services |
| WebRTC | Peer ↔ peer media | UDP after signaling | Lowest | Skip and conceal | Video and voice calls |

## 3. Common system design prompts and the usual answer

- **Chat app (WhatsApp, Slack)**: WebSocket per online user to a gateway tier; messages stored first (durable), then fan-out through pub/sub to the gateways holding recipients' sockets; offline users get a push notification and fetch history on reconnect; message ids + acks for delivery and read receipts.
- **Notification system**: event → queue → workers per channel (push, SMS, email) with retries, idempotency keys and a DLQ; in-app notifications over SSE or WebSocket for users who are online.
- **ChatGPT-style streaming chat**: POST the message, stream tokens back over **SSE**; store the reply as it's generated so a refresh or a second device can resume; rate-limit by tokens (Day 7).
- **Live location (Uber driver tracking)**: drivers send location every few seconds (HTTP or a WebSocket; losing one update is fine since the next replaces it); riders get updates over WebSocket or SSE; a pub/sub channel per trip.
- **Live scores / stock ticker**: one-way, many readers → SSE (or WebSocket if clients also send), fan-out via pub/sub, CDN or edge servers for scale.
- **Collaborative editing (Google Docs)**: WebSocket for low-latency edits both ways, plus an algorithm to merge concurrent edits (OT or CRDTs) and a durable log of operations.
- **Payment provider telling merchants about payments (Stripe)**: webhooks with signatures, retries with backoff, idempotent receivers, plus an events API for catch-up.
- **Video call (Zoom)**: WebSocket signaling, STUN/TURN, SFU media servers (WebRTC).
- **Long job (PDF processing, report generation)**: POST returns 202 + job id; client polls, or gets SSE progress, or the caller registers a webhook for completion; a queue feeds the workers.

## 4. One call to your voice agent, end to end

```
Caller           Twilio                         Your FastAPI server                   LLM API
  |  dials number  |                                    |                                  |
  |--------------->|  (1) webhook: POST /voice          |                                  |
  |                |----------------------------------->|  verify X-Twilio-Signature        |
  |                |  TwiML: <Connect><ConversationRelay url="wss://.../relay">            |
  |                |<-----------------------------------|                                  |
  |                |  (2) WebSocket: GET /relay, 101    |                                  |
  |                |===================================>|  setup {callSid, from, to}       |
  |  speaks        |  speech-to-text                    |                                  |
  |--------------->|  prompt {voicePrompt}  ===========>|  (3) POST /v1/messages stream=true|
  |                |                                    |--------------------------------->|
  |                |                                    |  SSE: content_block_delta ...    |
  |                |  text {token}  <===================|<---------------------------------|
  |  hears reply   |  text-to-speech                    |                                  |
  |<---------------|                                    |                                  |
  |  talks over it |  interrupt  ======================>|  cancel the reply task           |
  |  hangs up      |  close frame  ====================>|  WebSocketDisconnect             |
  |                |  (4) status callback webhook: POST /status (completed)                |
  |                |----------------------------------->|  dedupe, reply 200, enqueue      |
  |                |                                    |  (5) queue → worker: summary, CRM|
```

1. **Webhook** (part 5): Twilio tells you a call arrived; you answer with TwiML. Request-response, signed, must be fast.
2. **WebSocket** (part 4): Conversation Relay keeps one connection for the call. Full duplex, because the caller can speak while you reply.
3. **SSE** (part 3): your server streams the LLM reply and forwards each piece over the WebSocket, cutting time to first word.
4. **Webhook** again: status callbacks after the call.
5. **Queue** (part 6): post-call work done by a worker, with retries, idempotency and a DLQ.

Underneath all of it (part 1): DNS to find your ngrok or cloud host, TCP + TLS (`https://`, `wss://`), keep-alive to the LLM API, HTTP/1.1 for the upgrade. The phone audio itself is Twilio's job (UDP media, part 7).

## 5. Interview answers worth having ready

- *"Why does a voice agent use a WebSocket and not SSE?"* The caller's words and interruptions arrive while the reply is still streaming out, so traffic flows both ways at once on one long-lived connection.
- *"Why do LLM APIs use SSE and not WebSockets?"* One request, one streamed reply, server to client only. SSE is plain HTTP, so it works with existing auth, load balancers, proxies and retries, and needs no connection state.
- *"Why a webhook for the incoming call?"* The event happens on Twilio's side, to a server that isn't connected yet; a webhook is how one company's system tells another's that something happened.
- *"How would you push to a user whose WebSocket is on another server?"* Connection registry or pub/sub fan-out across gateways (part 4).
- *"Can you guarantee exactly-once delivery?"* Not over a network on its own; use at-least-once delivery with idempotent processing (part 6).

## Quick revision

- Ask: who has the news, which direction, how fresh, can it be lost or duplicated, is the receiver connected.
- SSE for one-way streams, WebSocket for two-way live traffic, webhooks between companies, queues and pub/sub between your own services, polling when simple is enough, WebRTC for live media.
- The voice agent call: webhook → TwiML → Conversation Relay WebSocket → LLM over SSE → tokens back over the WebSocket → status webhook → queue for post-call work.
