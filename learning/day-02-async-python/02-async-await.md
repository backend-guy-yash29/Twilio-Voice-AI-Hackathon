# Day 2, part 2: Async and await

Goal: know what async is, why we use it, how to run calls together, and the one mistake that breaks it.

## 1. The problem: waiting

- Most work in an AI app is **waiting**: on an LLM API, a database, a tool's HTTP call. This is **I/O-bound** work: the CPU sits idle while the reply travels.
- Normal (synchronous) code does one call at a time and waits for each, so three 1-second calls take 3 seconds.
- Work where the CPU is busy the whole time (resizing images, maths on big arrays) is **CPU-bound**. Async doesn't help that kind.

```python
import time

def fake_llm_call(name):
    time.sleep(1)                # stands in for waiting on the network
    return f"{name} done"

start = time.perf_counter()
for name in ["A", "B", "C"]:
    print(fake_llm_call(name))
print(f"{time.perf_counter() - start:.1f}s")
# A done
# B done
# C done
# 3.0s
```

## 2. What async is

- **Async** lets a function pause while it waits, so other work can run in the meantime. One thread keeps many calls moving.
- `async def` defines a function that can pause. It's called a **coroutine**.
- `await` marks the line where it waits: "pause me here until this finishes, run something else meanwhile".
- `await` only works inside an `async def`.
- `asyncio.run(main())` starts everything from normal code. Use it once, at the top.
- The **event loop** is the part of asyncio that switches between paused functions and resumes each when its wait is over. `asyncio.run` starts it for you.

```python
import asyncio

async def fake_llm_call(name):
    await asyncio.sleep(1)       # async wait: frees the loop
    return f"{name} done"

async def main():
    result = await fake_llm_call("A")
    print(result)

asyncio.run(main())
# A done
```

- Awaiting calls one after another is still one at a time: three `await`s in a row take 3 seconds.

## 3. Running calls together: `gather`

- `asyncio.gather(a(), b(), c())` starts them all and waits until all finish.
- Total time is about the **slowest** one, not the sum.
- Results come back in the order you passed them, whichever finishes first.

```python
import asyncio
import time

async def fake_llm_call(name, seconds):
    await asyncio.sleep(seconds)
    return f"{name} done"

async def main():
    start = time.perf_counter()
    results = await asyncio.gather(
        fake_llm_call("A", 1),
        fake_llm_call("B", 0.5),
        fake_llm_call("C", 1),
    )
    print(results)
    print(f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
# ['A done', 'B done', 'C done']
# 1.0s
```

## 4. The one mistake: blocking inside `async def`

- `await` only helps if the thing you wait on is async too.
- A **blocking** call (`time.sleep`, `requests.get`, a sync SDK client, a heavy CPU loop) holds the thread. While it runs, no other coroutine can run.
- So writing `async def` around blocking code gives no speed-up and freezes every other call on the server.
- Use the async version: `asyncio.sleep`, `httpx.AsyncClient`, the SDK's async client (`AsyncAnthropic`, `AsyncOpenAI`).

```python
import asyncio
import time

async def blocking():
    time.sleep(1)                # blocks the whole thread

async def non_blocking():
    await asyncio.sleep(1)       # pauses only this coroutine

async def timed(label, fn):
    start = time.perf_counter()
    await asyncio.gather(fn(), fn(), fn())
    print(f"{label}: {time.perf_counter() - start:.1f}s")

async def main():
    await timed("time.sleep", blocking)          # time.sleep: 3.0s
    await timed("asyncio.sleep", non_blocking)   # asyncio.sleep: 1.0s

asyncio.run(main())
```

## 5. Giving up on a slow call: `wait_for` (you need this for the homework)

- `asyncio.wait_for(call, timeout=2)` waits at most 2 seconds. If the call isn't done, it's stopped and `TimeoutError` is raised.
- Every call to an outside service should have a timeout, so one hung request doesn't leave a caller in silence.

```python
import asyncio

async def slow_call():
    await asyncio.sleep(5)
    return "finally"

async def main():
    try:
        print(await asyncio.wait_for(slow_call(), timeout=2))
    except TimeoutError:
        print("gave up after 2s")

asyncio.run(main())
# gave up after 2s
```

## 6. When to use it, and when not

- **Use it** when many waits can overlap: several LLM or tool calls, a web server handling many requests, a voice agent with many callers.
- **Skip it** for CPU-heavy work (use processes instead) and for small scripts with one or two calls, where it adds complexity for nothing.

## 7. Where it's used

- **LLM calls:** run independent calls together (tool calls in one turn, eval runs, embedding batches).
- **Web servers:** FastAPI runs `async def` routes on one event loop, so one server answers many requests while each waits on a database or an API.
- **The voice agent:** each phone call is a WebSocket connection from Twilio. While one caller waits on the LLM, the server keeps serving the others. A blocking call in the handler would make every caller go silent.

## Revision bullets

- I/O-bound = waiting on network or disk; CPU-bound = CPU busy. Async helps I/O-bound only.
- `async def` makes a coroutine; `await` pauses it until a wait finishes and lets other work run.
- `asyncio.run(main())` is the entry point; the event loop switches between paused coroutines.
- Sequential awaits take the sum; `gather` takes about the slowest and keeps results in order.
- Never block inside `async def`: `time.sleep`, `requests`, sync clients, heavy CPU. Use async libraries.
- `wait_for(call, timeout=...)` raises `TimeoutError` when a call takes too long.
- Used in LLM calls, FastAPI, the voice agent.
- How it works inside (coroutine objects, the loop's internals, tasks, cancellation, threads vs processes): [inner-technicalities.md](inner-technicalities.md).
