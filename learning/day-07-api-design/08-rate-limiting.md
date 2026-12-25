# Day 7, part 8: Rate limiting

An API that anyone can call as fast as they like will eventually be knocked over: by a bug in a client's retry loop, a scraper, an attacker, or one big customer starving the rest. Rate limiting caps how much each caller can do. It's a top system design question on its own ("design a rate limiter", reported at Google, Stripe, Atlassian and xAI), and as an AI engineer you live on the other side of it every day: LLM providers limit you by requests **and tokens** per minute.

Back to the overview: [notes.md](notes.md). Previous: [07-oauth2.md](07-oauth2.md). Next: [09-graphql-and-grpc.md](09-graphql-and-grpc.md).

## 1. Why rate limit

- **Protect the service** from overload (accidental or deliberate: DoS, brute-force logins).
- **Fairness**: one tenant can't starve everyone else (noisy neighbour).
- **Cost control**: each LLM call costs money; a runaway agent loop can burn a budget in minutes.
- **Business tiers**: free = 60 requests/min, paid = 1,000.
- Related but different: **quotas** (a daily or monthly total), **concurrency limits** (at most N requests in flight at once), **load shedding** (the server drops work when it's overloaded, whoever sent it).

## 2. Decisions before the algorithm

- **Key**: what you count against. API key or user id (best), tenant, IP address (for anonymous traffic; shared NATs and proxies make IPs blunt), endpoint, or a combination (`user + endpoint`).
- **Limit and window**: "100 requests per minute", "10 per second with bursts up to 50".
- **Cost per request**: not all requests are equal. LLM APIs count **tokens**; a search may cost 5 units, a read 1.
- **Where**: at the **API gateway / load balancer** (Kong, Envoy, nginx, AWS API Gateway) so abuse never reaches your app; in a **middleware** in the app for per-user and per-endpoint rules; and on the **client side** to stay under a provider's limits.
- **What happens when exceeded**: reject with **429 Too Many Requests** and `Retry-After`; or queue and slow down (shaping); or degrade (serve cached data, use a cheaper model).
- **Fail open or closed** if the limiter's store (Redis) is down: open keeps the API up but unprotected; closed protects but takes the API down. Most choose open with a local fallback limit.

## 3. The algorithms

- **Fixed window counter**: count requests per key in each window (`10:00:00 to 10:00:59`); reset at the boundary. One counter per key, very cheap.
  - Flaw: **boundary burst**. 100 requests at 10:00:59 and 100 at 10:01:00 = 200 in two seconds, double the intended rate.
- **Sliding window log**: keep a timestamp for every request; count those in the last 60 s. Exact, but memory grows with the limit (a sorted set per key).
- **Sliding window counter**: keep the current and previous fixed-window counts and weight the previous one by how much of it still overlaps: `estimate = prev × (1 − elapsed_fraction) + current`. Smooth, nearly exact, two counters per key. A popular default.
- **Token bucket**: a bucket holds up to `capacity` tokens and refills at `rate` per second. Each request takes one token (or `cost` tokens); no token, no service. Allows **bursts up to the capacity** while holding the **average rate**, and handles variable cost naturally. Used by AWS, Stripe, and most LLM providers' limits. Store only `(tokens, last_refill_time)` per key and refill lazily on each request.
- **Leaky bucket**: requests go into a fixed-size queue that drains at a constant rate; overflow is rejected. Gives a perfectly **smooth output rate**, good for protecting a fragile downstream; adds queueing delay.

| | Memory per key | Bursts | Accuracy | Notes |
| --- | --- | --- | --- | --- |
| Fixed window | 1 counter | Up to 2× at boundaries | Low at edges | Simplest |
| Sliding log | 1 entry per request | No | Exact | Memory heavy |
| Sliding window counter | 2 counters | Smoothed | Approximate, good | Common default |
| Token bucket | 2 numbers | Yes, up to capacity | Good | Variable cost, the usual choice |
| Leaky bucket | A queue | No (smooths) | Good | Constant output rate |

A fake clock makes the behaviour visible: the fixed window's boundary burst, then a token bucket's burst, refill and variable cost.

```python
class FakeClock:
    def __init__(self): self.t = 0.0
    def __call__(self): return self.t

clock = FakeClock()

class FixedWindow:
    def __init__(self, limit, window):
        self.limit, self.window, self.counts = limit, window, {}
    def allow(self, key):
        bucket = (key, int(clock() // self.window))       # which window are we in?
        self.counts[bucket] = self.counts.get(bucket, 0) + 1
        return self.counts[bucket] <= self.limit

class TokenBucket:
    def __init__(self, capacity, refill_per_sec):
        self.capacity, self.rate, self.state = capacity, refill_per_sec, {}
    def allow(self, key, cost=1):
        tokens, last = self.state.get(key, (self.capacity, clock()))
        tokens = min(self.capacity, tokens + (clock() - last) * self.rate)   # refill since last time
        if tokens >= cost:
            self.state[key] = (tokens - cost, clock())
            return True
        self.state[key] = (tokens, clock())
        return False

# Fixed window, 5 per 10 s: the boundary burst
fw = FixedWindow(limit=5, window=10)
clock.t = 9.9
a = sum(fw.allow("u1") for _ in range(5))
clock.t = 10.0
b = sum(fw.allow("u1") for _ in range(5))
print(f"fixed window: {a + b} requests allowed within 0.1 s")      # 10, double the limit

# Token bucket, capacity 5, refills 0.5 tokens/s (= 5 per 10 s on average)
tb = TokenBucket(capacity=5, refill_per_sec=0.5)
clock.t = 100.0
print("burst:", [tb.allow("u1") for _ in range(7)])               # 5 yes, then no
clock.t = 104.0                                                   # 4 s later: 2 tokens back
print("after 4 s:", [tb.allow("u1") for _ in range(3)])
clock.t = 200.0
print("LLM call costing 3 tokens:", tb.allow("u2", cost=3), tb.allow("u2", cost=3))
# fixed window: 10 requests allowed within 0.1 s
# burst: [True, True, True, True, True, False, False]
# after 4 s: [True, True, False]
# LLM call costing 3 tokens: True False
```

```python
class SlidingWindowCounter:
    """Weighted mix of the previous and current fixed windows: smooth, O(1) memory per key."""
    def __init__(self, limit, window):
        self.limit, self.window, self.counts = limit, window, {}
    def allow(self, key, now):
        cur = int(now // self.window)
        elapsed_frac = (now % self.window) / self.window
        prev_count = self.counts.get((key, cur - 1), 0)
        cur_count = self.counts.get((key, cur), 0)
        estimate = prev_count * (1 - elapsed_frac) + cur_count
        if estimate >= self.limit:
            return False
        self.counts[(key, cur)] = cur_count + 1
        return True

sw = SlidingWindowCounter(limit=5, window=10)
print(sum(sw.allow("u1", 9.9) for _ in range(5)))    # 5 allowed at the end of window 0
print(sum(sw.allow("u1", 10.0) for _ in range(5)))   # 0: previous window still counts ~100%
print(sum(sw.allow("u1", 15.0) for _ in range(5)))   # 3: half the previous window has slid out
```

## 4. Telling the client

- **429 Too Many Requests** with **`Retry-After`** (seconds to wait).
- Headers on every response so well-behaved clients can slow down before hitting the wall. Common forms: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, or the IETF draft's `RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset` (newer drafts combine them as `RateLimit` and `RateLimit-Policy`). LLM providers send their own (requests and tokens remaining, reset times).
- A clear error body: which limit, when it resets.

A per-key token bucket as FastAPI middleware (in-memory, so it only works for one process; section 5 makes it distributed):

```python
import time
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

CAPACITY, RATE = 3, 1.0          # burst of 3, then 1 request per second
buckets: dict[str, tuple[float, float]] = {}

app = FastAPI()

@app.middleware("http")
async def rate_limit(request: Request, call_next):
    key = request.headers.get("X-API-Key", request.client.host)   # limit per key, else per IP
    now = time.monotonic()
    tokens, last = buckets.get(key, (CAPACITY, now))
    tokens = min(CAPACITY, tokens + (now - last) * RATE)
    if tokens < 1:
        retry_after = (1 - tokens) / RATE
        buckets[key] = (tokens, now)
        return JSONResponse({"detail": "rate limit exceeded"}, status_code=429,
                            headers={"Retry-After": str(max(1, round(retry_after))),
                                     "RateLimit-Limit": str(CAPACITY), "RateLimit-Remaining": "0"})
    buckets[key] = (tokens - 1, now)
    response = await call_next(request)
    response.headers["RateLimit-Limit"] = str(CAPACITY)
    response.headers["RateLimit-Remaining"] = str(int(tokens - 1))
    return response

@app.get("/calls")
def calls():
    return []

c = TestClient(app)
for _ in range(4):
    r = c.get("/calls", headers={"X-API-Key": "k1"})
    print(r.status_code, r.headers.get("ratelimit-remaining"), r.headers.get("retry-after"))
# 200 2 None
# 200 1 None
# 200 0 None
# 429 0 1             <- bucket empty: wait about 1 s
print(c.get("/calls", headers={"X-API-Key": "k2"}).status_code)   # other keys unaffected
# 200
```

## 5. Distributed rate limiting

- With 10 API servers behind a load balancer, per-process counters let each key do 10× the limit. The count must be **shared**.
- Usual answer: **Redis** as the central counter store.
  - Fixed window: `INCR key:window` then `EXPIRE` on first use.
  - Token bucket or sliding window: a **Lua script** so read-modify-write is **atomic** (two servers both seeing "1 left" and both allowing is the race interviewers ask about).
  - Redis is fast enough (well under a millisecond per check) for most APIs; shard keys across a Redis cluster at higher scale.
- Trade-offs to mention:
  - **Latency**: a network hop per request. Mitigation: local in-memory buckets that sync with Redis periodically, accepting small overshoot.
  - **Accuracy vs availability**: exact global counts need coordination; approximate (local + periodic sync) is faster and survives Redis blips.
  - **Multi-region**: per-region limits (limit / number of regions) or async sync between regions; global exactness across continents is too slow.
  - **Clock skew**: use the Redis server's time inside the script rather than each app server's clock.
- Most teams don't build this: gateways and libraries do it. Know the design anyway.

A token bucket in Redis with Lua (run against a local Redis 7). The whole script runs atomically inside Redis, so two app servers can never both spend the last token:

```python
import redis.asyncio as redis

TOKEN_BUCKET = """
local key, capacity, rate, cost = KEYS[1], tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local t = redis.call('TIME')                                  -- Redis's clock, not the app server's
local now = tonumber(t[1]) + tonumber(t[2]) / 1e6
local state = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(state[1]) or capacity
local ts = tonumber(state[2]) or now
tokens = math.min(capacity, tokens + (now - ts) * rate)       -- refill since last request
local allowed = 0
if tokens >= cost then tokens = tokens - cost; allowed = 1 end
redis.call('HSET', key, 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', key, math.ceil(capacity / rate) * 2)     -- idle keys clean themselves up
return {allowed, tostring(tokens)}
"""

r = redis.Redis()
bucket = r.register_script(TOKEN_BUCKET)

async def allow(api_key: str, cost: int = 1) -> bool:
    allowed, _ = await bucket(keys=[f"rl:{api_key}"], args=[100, 100 / 60, cost])   # 100 per minute
    return allowed == 1

# 102 quick calls for one key -> 100 allowed, 2 rejected
# allow("k2", cost=150) -> False   (a request bigger than the bucket can never pass)
```

## 6. Being a good client of someone else's limits

- LLM providers limit **requests per minute (RPM)** and **tokens per minute (TPM)**, input and output often separately, per model and tier. A voice agent with long prompts can hit TPM long before RPM.
- On 429: wait for `Retry-After` (or backoff with jitter, part 3), don't hammer. The official SDKs retry 429s with backoff for you.
- Stay under the limit up front: an `asyncio.Semaphore` for concurrency (Day 2), a local token bucket sized to your TPM, prompt caching and shorter prompts to cut tokens, queueing low-priority work (post-call summaries) behind live calls.
- Degrade gracefully: fall back to a smaller model or a canned reply rather than dead air on a live call.

## 7. In the voice agent

- **Inbound**: if you expose tool or admin endpoints, rate limit by API key; Twilio's own traffic to `/voice` is bounded by real calls.
- **Outbound to the LLM**: the bigger risk. Cap concurrent calls with a semaphore, budget tokens per call (trim history), and handle 429 without leaving the caller in silence.
- **Per caller**: limit how many tool actions one call can trigger (a prompt-injected caller shouldn't make the agent send 500 SMS).
- System design answer for an LLM product: per-user and per-tenant **token buckets measured in tokens**, admission control when capacity drops, priority for paying tiers (OpenAI and xAI rounds asked exactly this, per the interview questions file).

## Quick revision

- Why: protect, fairness, cost, tiers. Also quotas, concurrency limits, load shedding.
- Decide key (API key > user > IP), limit, window, cost per request, where (gateway, middleware, client), behaviour on limit, fail open vs closed.
- Fixed window (boundary burst), sliding log (exact, heavy), sliding window counter (smooth, cheap), token bucket (bursts + average rate + variable cost), leaky bucket (smooth output).
- 429 + `Retry-After` + RateLimit headers.
- Distributed: Redis + atomic Lua; local caching for latency; per-region limits; Redis time.
- As a client: RPM and TPM, respect Retry-After, semaphores, token budgets, degrade gracefully.
