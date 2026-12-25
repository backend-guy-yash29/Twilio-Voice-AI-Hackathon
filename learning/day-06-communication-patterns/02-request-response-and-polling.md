# Day 6, part 2: Request-response, short polling and long polling

Part 1 ended on the one limit: in HTTP only the client can start a conversation. This part starts with the plain pattern, then the two simplest ways to get news from the server: ask again and again (short polling), or ask once and let the server hold the answer until it has one (long polling).

Back to the overview: [notes.md](notes.md). Previous: [01-networking-foundations.md](01-networking-foundations.md). Next: [03-server-sent-events.md](03-server-sent-events.md).

## 1. Request-response: the default

- The client sends a request, waits, and gets **exactly one** response. Then that exchange is over.
- It's the right pattern whenever the answer is ready within the request (a few hundred ms to a few seconds): reading a record, creating an order, calling a tool.
- Strengths: simple, stateless, cacheable, easy to load-balance and retry. Every proxy, CDN and tool understands it.
- Where it breaks:
  - **The work is slow** (a 60 s LLM summary). Holding a request open that long hits proxy and client timeouts (often 30 to 60 s) and ties up a connection.
  - **The server learns something later** (the job finished, a new chat message arrived). The server can't speak first.
- The usual fix for slow work: return **202 Accepted** with a job id at once, do the work in the background, and let the client find out when it's done. How it finds out is the rest of this folder: polling, long polling, SSE, WebSocket, or a webhook.

## 2. Short polling: ask on a timer

- The client asks "is it done yet?" every N seconds. Each ask is a normal, quick request-response.
- The server needs nothing special: just a status endpoint.
- Costs:
  - **Wasted requests**: most answers are "not yet". 10,000 clients polling every 2 s is 5,000 requests per second of mostly nothing.
  - **Delay**: on average the client learns the news half an interval late. Shorter interval = fresher but more waste.
- Fine when: updates are rare or not urgent, clients are few, or you need something that works everywhere today (a dashboard refreshing every 30 s, a job status page).

```python
import asyncio, time
from fastapi import FastAPI
import httpx

app = FastAPI()
jobs: dict[str, str] = {}            # job id -> status

async def summarise(job_id: str):
    await asyncio.sleep(1.2)        # pretend: an LLM writes a call summary
    jobs[job_id] = "done"

@app.post("/summaries", status_code=202)
async def start():
    job_id = "job-1"
    jobs[job_id] = "running"
    asyncio.create_task(summarise(job_id))      # work continues after we reply
    return {"id": job_id, "status": "running"}

@app.get("/summaries/{job_id}")
async def status(job_id: str):
    return {"id": job_id, "status": jobs[job_id]}

async def main():
    # ASGITransport calls the app in-process; a real client would use base_url="http://localhost:8000"
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        r = await client.post("/summaries")
        print(r.status_code, r.json())
        t0 = time.perf_counter()
        polls = 0
        while True:                                   # short polling
            polls += 1
            s = (await client.get("/summaries/job-1")).json()
            if s["status"] == "done":
                break
            await asyncio.sleep(0.5)                  # poll interval
        print(f"done after {polls} polls, {time.perf_counter() - t0:.1f}s")

asyncio.run(main())
# 202 {'id': 'job-1', 'status': 'running'}
# done after 4 polls, 1.5s     <- 3 wasted polls, and 0.3 s late
```

The same two calls as raw HTTP:

```bash
curl -i -X POST http://localhost:8000/summaries
# HTTP/1.1 202 Accepted
# {"id":"job-1","status":"running"}
curl -s http://localhost:8000/summaries/job-1
# {"id":"job-1","status":"running"}   (repeat until "done")
```

## 3. Long polling: ask once, server holds the answer

- The client sends a request; the server **doesn't answer until it has news** (or a timeout passes, say 30 s). As soon as the client gets a response, it sends the next request at once.
- So there is almost always one request waiting on the server, ready to carry news the moment it happens.
- On timeout the server replies "nothing yet" (204 No Content, or 200 with an empty list), and the client reconnects. The timeout stays below the proxy and load balancer idle limits so nothing in between cuts the request.
- The server needs a way to park the request and wake it: in asyncio an `asyncio.Event` (or a queue) per thing being watched. Across several servers, the wake-up comes from a shared channel such as Redis pub/sub (part 6), because the event may happen on a different server than the one holding the request.
- Pros: news arrives almost instantly; works over plain HTTP everywhere, through any proxy; no special protocol.
- Cons:
  - One open request per waiting client. Cheap with async servers, expensive with one thread per request.
  - A reconnect after every message: headers and auth every time, and a small gap where an event can slip between two requests. Fix: the client sends "give me events after id X" (a cursor), so nothing is lost in the gap.
  - Server to client only. The client still sends its own messages as separate requests.
- Who uses it: older chat apps (Facebook chat started this way), message queues' "receive" calls (SQS long polling with `WaitTimeSeconds`), Telegram bots' `getUpdates`, and as the fallback when WebSockets are blocked.

```python
import asyncio, time
from fastapi import FastAPI, Response
import httpx

app = FastAPI()
jobs: dict[str, str] = {}
done_events: dict[str, asyncio.Event] = {}

async def summarise(job_id: str):
    await asyncio.sleep(1.2)
    jobs[job_id] = "done"
    done_events[job_id].set()            # wake every waiting long poll

@app.post("/summaries", status_code=202)
async def start():
    jobs["job-1"] = "running"
    done_events["job-1"] = asyncio.Event()
    asyncio.create_task(summarise("job-1"))
    return {"id": "job-1", "status": "running"}

@app.get("/summaries/{job_id}/wait")
async def wait(job_id: str, timeout: float = 30):
    try:
        # hold the request open until the job finishes or the timeout passes
        await asyncio.wait_for(done_events[job_id].wait(), timeout)
    except TimeoutError:
        return Response(status_code=204)     # "nothing yet, ask again"
    return {"id": job_id, "status": jobs[job_id]}

async def main():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test", timeout=60) as client:
        await client.post("/summaries")
        t0 = time.perf_counter()
        polls = 0
        while True:                                   # long polling loop
            polls += 1
            r = await client.get("/summaries/job-1/wait", params={"timeout": 0.5})
            if r.status_code == 200:
                print(r.json())
                break
            print("204, asking again")                # timed out, reconnect at once
        print(f"done after {polls} requests, {time.perf_counter() - t0:.1f}s")

asyncio.run(main())
# 204, asking again
# 204, asking again
# {'id': 'job-1', 'status': 'done'}
# done after 3 requests, 1.2s     <- news arrived the moment the job finished
# (timeout=0.5 only to show the retry; a real one is ~25-30 s)
```

## 4. Comparing the three

| | Request-response | Short polling | Long polling |
| --- | --- | --- | --- |
| Who speaks first | Client | Client, on a timer | Client, server answers when ready |
| Freshness | Only at request time | Up to one interval late | Near instant |
| Wasted requests | None | Many | Few (only timeouts) |
| Open connections on server | Briefly | Briefly | One per waiting client |
| Infrastructure | Anything | Anything | Anything, timeouts tuned |
| Good for | CRUD, tool calls | Rare updates, simple dashboards | Notifications, fallback for real time |

## 5. System design angle

- Interviewers like hearing that you start simple: "Polling is fine for a job that takes minutes and a handful of users; I'd move to SSE or WebSockets if we need sub-second updates for many users."
- Back-of-envelope on polling cost is a classic: users x (1 / interval) = requests per second, almost all returning "nothing new".
- Long polling and reconnect storms: if a server restarts, every waiting client reconnects at the same moment. Add **random jitter** to reconnect delays.
- The 202 + status URL pattern returns on Day 7 (long-running operations in API design).

## 6. In the voice agent

- Plain request-response: the incoming-call webhook (Twilio asks, you answer with TwiML), tool calls to your own APIs, the LLM call when not streaming.
- Short polling: a post-call job (summary, CRM update) that a dashboard checks. Fine at hackathon scale.
- Long polling: not needed. The live conversation uses a WebSocket (part 4).

## Quick revision

- Request-response: one request, one response; breaks for slow work and server-first news.
- Slow work: return 202 + job id, finish in the background.
- Short polling: repeat on a timer; simple, wasteful, up to an interval late.
- Long polling: server holds the request until news or timeout; near real time over plain HTTP; one open request per client; use a cursor so nothing slips between requests; jitter reconnects.
