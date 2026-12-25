# Day 6 quiz: Communication patterns

Answer each question before scrolling to the answers at the end. Scores and notes get added here after it is checked, as on earlier days.

| Q | Topic | Score |
| --- | --- | --- |
| 1 | Handshakes and latency | Open |
| 2 | Polling cost | Open |
| 3 | SSE vs WebSocket for a chat UI | Open |
| 4 | Events that arrive all at once | Open |
| 5 | The reply that can't be interrupted | Open |
| 6 | Socket on another server | Open |
| 7 | Webhook signature fails in production | Open |
| 8 | Charged twice | Open |
| 9 | The message that never finishes | Open |
| 10 | Pick the pattern | Open |

## Q1. Why is the first request slow?

Your agent's first call to the LLM API after startup takes 300 ms longer than later calls, though the model's own processing time is the same. Name the steps that explain the extra time, and the one code change that keeps later requests fast.

## Q2. Back-of-envelope

50,000 users keep a job-status page open, polling every 3 seconds. Each job finishes once, after about 2 minutes. How many requests per second hit the server, and roughly what share of them return "not done yet"? What would you switch to, and why?

## Q3. Chat UI for your agent's web dashboard

You add a page where a support person can watch a live call's transcript and occasionally type a note that the agent should read. Would you use SSE, a WebSocket, or both? Justify it in terms of direction and infrastructure.

## Q4. All the tokens at once

Your SSE endpoint streams tokens perfectly with `curl` against uvicorn locally. In production, behind nginx, the browser receives nothing for 6 seconds and then the whole reply at once. What's the likely cause and two fixes?

## Q5. The agent won't stop talking

```python
@app.websocket("/relay")
async def relay(ws: WebSocket):
    await ws.accept()
    while True:
        msg = await ws.receive_json()
        if msg["type"] == "prompt":
            async for token in llm_stream(msg["voicePrompt"]):
                await ws.send_json({"type": "text", "token": token, "last": False})
        elif msg["type"] == "interrupt":
            print("interrupted")
```

Callers complain the agent keeps talking after they interrupt. Why does this code never handle the interrupt in time, and how would you restructure it?

## Q6. Two users, two servers

You run 4 WebSocket gateway servers behind a load balancer. User A (connected to server 1) sends a message to user B (connected to server 3). Describe two ways the message reaches B, and one trade-off of each.

## Q7. Signature check fails only in production

Your Twilio webhook signature check passes in local tests but fails for every real call after you deploy behind a load balancer that terminates TLS. What's the most likely cause, and how do you fix it without turning validation off?

## Q8. The double charge

A payment provider sends `payment.succeeded` webhooks. Your handler credits the user's wallet, then calls an email API, then returns 200. The email API sometimes takes 20 seconds. Some users get credited twice. Explain exactly how, and give two changes that fix it.

## Q9. The queue that never drains

One message in your summary queue makes the worker crash every time. Over a day, the queue's oldest message age keeps growing and workers restart constantly. What is this message called, what mechanism should have caught it, and what do you do after it's caught?

## Q10. Pick the pattern

For each, name the pattern and one reason: (a) Stripe telling your server a refund completed, (b) a stock ticker on a website with 100k viewers, (c) your server sending "summarise this call" to a worker, (d) two browsers on a video call, (e) a CI dashboard that refreshes every minute.

---

## Answers

**Q1.** DNS lookup (if not cached), the TCP handshake (one round trip) and the TLS handshake (another round trip) all happen before the request is sent. Later requests reuse the open connection (keep-alive), so they skip all three. Create one HTTP / SDK client at startup and reuse it; never create a client per request.

**Q2.** 50,000 / 3 ≈ 16,700 requests per second. A job is "done" on exactly one poll out of about 40 (120 s / 3 s), so roughly 97 to 98% return "not done yet". Switch to long polling or SSE (the server answers when the job finishes), or a push channel the page already has. That cuts requests to about one per job plus timeouts, and the user learns instantly instead of up to 3 s late.

**Q3.** The transcript is server → browser and continuous, the note is browser → server and rare. SSE for the transcript plus a normal POST for the note is the simplest: plain HTTP, works with existing auth and proxies, auto-reconnects. A single WebSocket is also defensible if the page later needs frequent two-way traffic. Both at once isn't needed.

**Q4.** nginx (or another proxy) is buffering the response, and possibly gzip is holding it back. Fixes: send `X-Accel-Buffering: no` or set `proxy_buffering off` for that route; disable compression for `text/event-stream`; make sure `Cache-Control: no-cache` is set. Also send heartbeats so idle timeouts don't cut long streams.

**Q5.** The loop is busy inside `async for` streaming the reply, so it doesn't call `receive_json()` until the whole reply has been sent. The interrupt sits unread in the socket. Run the reply in its own task (`asyncio.create_task`), keep the loop reading, and on `interrupt` call `task.cancel()` (catch `CancelledError` in the reply to clean up and trim history to what was heard).

**Q6.** (1) Pub/sub fan-out: server 1 publishes to a shared channel (Redis pub/sub, Kafka); every gateway receives it and server 3 delivers it to B's socket. Simple, but every server sees every message, so it gets expensive at scale (shard channels by user). (2) Connection registry: a store maps user → server; server 1 looks up B, then sends directly to server 3 (or its channel). Efficient, but the registry must be kept accurate (TTLs, heartbeats) or messages go to a server B already left.

**Q7.** Twilio signs the public `https://` URL it called. Behind a TLS-terminating load balancer your app sees `http://` (and maybe a different host or port), so the URL you hash differs. Rebuild the original URL from `X-Forwarded-Proto` and `Host` (with trusted proxy headers), or validate against a configured public base URL.

**Q8.** The provider waits only a few seconds. When the email call takes 20 s, the provider times out and retries, but the first request is still running and already credited the wallet; the retry credits again. Fixes: dedupe by event id (unique constraint, checked in the same transaction as the credit) so a repeat is a no-op; and reply 200 right after recording the event, moving the email to a background queue.

**Q9.** A poison message. A dead letter queue with a max-receive count (redrive policy) should have moved it aside after N failed attempts. After that: alert on DLQ depth, inspect the message, fix the bug or the data, then redrive it to the main queue. Also make the worker log and skip bad input instead of crashing the process.

**Q10.** (a) Webhook: the event happens at another company; they POST to you with a signature and retries. (b) SSE (fan-out via pub/sub, maybe a CDN): one-way updates to many readers over plain HTTP. (c) Message queue: async work, retries, one worker per job, survives restarts. (d) WebRTC: live media peer to peer over UDP, signaling over a WebSocket. (e) Short polling: rare updates, nothing new to build.
