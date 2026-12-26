# Day 3, part 4: `async def` vs `def` routes

Goal: pick the right one every time, and spot the mistake that freezes a server.

Back to the overview: [notes.md](notes.md). Previous: [03-pydantic-models.md](03-pydantic-models.md). Next: [05-status-codes-and-errors.md](05-status-codes-and-errors.md).

## 1. The idea

- FastAPI runs routes in two different ways, depending on how you write them:
  - **`async def`** runs on the **event loop** (Day 2). Fast, but only if everything inside is async (`await`).
  - **plain `def`** runs in a **thread pool**, a set of worker threads. A blocking call there only holds its own thread, so other requests keep going.
- **The one rule:**
  - The code inside uses `await` (async libraries like `httpx.AsyncClient`, `AsyncAnthropic`, `asyncio.sleep`) → write `async def`.
  - The code inside blocks (`requests`, `time.sleep`, a sync SDK or DB driver) → write plain `def`.
- **The mistake:** a blocking call inside `async def`. It holds the event loop, so **every** request on the server waits behind it (Day 2, part 2, section 4).

## 2. Where it matters

- LLM routes: use the SDK's async client inside `async def`, so one slow model call doesn't stall others.
- WebSocket handlers are always `async def`, so a blocking call there freezes every open connection: in this project, every caller.

## 3. Code: three routes, three requests each at the same time

```python
import asyncio
import time
from fastapi import FastAPI

app = FastAPI()

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(1)       # async wait: the loop serves others meanwhile
    return {"ok": True}

@app.get("/good-sync")
def good_sync():
    time.sleep(1)                # blocking, but plain def runs in a thread pool
    return {"ok": True}

@app.get("/bad")
async def bad():
    time.sleep(1)                # blocking inside async def: freezes the whole loop
    return {"ok": True}
```

A client that sends three requests together to each route (Day 2's `gather`):

```python
import asyncio
import time
import httpx

async def hit_three_times(path):
    async with httpx.AsyncClient(base_url="http://127.0.0.1:8000") as client:
        start = time.perf_counter()
        await asyncio.gather(*(client.get(path) for _ in range(3)))
        print(f"{path}: {time.perf_counter() - start:.1f}s")

async def main():
    for path in ["/good-async", "/good-sync", "/bad"]:
        await hit_three_times(path)

asyncio.run(main())
# /good-async: 1.0s
# /good-sync: 1.0s
# /bad: 3.0s
```

- `/bad` takes 3 seconds: the three requests had to wait in line, one second each.

## Revision bullets

- `async def` route → event loop; plain `def` route → thread pool.
- Inside uses `await` → `async def`. Inside blocks → `def`.
- Never block inside `async def`: it stalls every request (and every WebSocket) on the server.
- When unsure and using a blocking library, plain `def` is the safe choice.
