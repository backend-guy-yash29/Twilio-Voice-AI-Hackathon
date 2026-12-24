# Day 2, part 4: The event loop, `gather`, tasks, timeouts

Part 3 drove coroutines by hand with `send()`. In real code the driver is the **event loop**. This file builds one from scratch, then covers the asyncio tools you'll use every day: `asyncio.run`, `gather`, `create_task`, timeouts, cancellation, and what to do with blocking code.

Back to the overview: [notes.md](notes.md). Previous: [03-coroutines-and-await.md](03-coroutines-and-await.md).

## 1. What the event loop is

- The event loop is **a loop that drives many paused coroutines on one thread**. It is the "driver" from part 3, automated.
- It keeps three things:
  - a **ready queue**: coroutines (wrapped as Tasks) that can run right now,
  - **timers**: coroutines waiting until a certain time (`asyncio.sleep`),
  - **I/O waits**: coroutines waiting for a socket to have data or be writable.
- Each turn of the loop:
  1. Move anything whose wait is over (timer due, data arrived) into the ready queue.
  2. Run each ready coroutine with `send()` until it pauses at its next real `yield` (deep inside an `await`), or finishes.
  3. If nothing is ready, sleep until the next timer is due **or** the OS says a socket is ready, whichever comes first.
- It is **cooperative**: the loop can only switch when the running coroutine pauses. It cannot interrupt code that never awaits.
- Only one coroutine runs at any instant. The win is that waiting never wastes the thread.

## 2. A toy event loop, built from what you already know

- This is the two-jobs scheduler from part 2, section 9, grown up a little.
- `Sleep` is a hand-made awaitable (like `Pause` in part 3) whose `yield` tells the loop how long to wait.
- The loop keeps a ready queue (`deque`) and a heap of timers sorted by wake-up time.
- When nothing is ready, it sleeps until the earliest timer. asyncio does the same thing, except it waits in the OS selector so network data can also wake it (section 3).
- Three calls of 1 s, 1 s and 0.5 s finish in about 1 s total, on one thread.

```python
import heapq
import time
from collections import deque

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

class Sleep:
    """Awaitable that asks the loop to wake this coroutine after `seconds`."""
    def __init__(self, seconds):
        self.seconds = seconds

    def __await__(self):
        yield self.seconds           # the real pause: tell the loop how long

class ToyLoop:
    def __init__(self):
        self.ready = deque()         # coroutines that can run right now
        self.timers = []             # heap of (wake_time, counter, coroutine)
        self.counter = 0             # tie-breaker so the heap never compares coroutines

    def spawn(self, coro):
        self.ready.append(coro)

    def run(self):
        while self.ready or self.timers:
            # 1. move every timer that is due into the ready queue
            now = time.monotonic()
            while self.timers and self.timers[0][0] <= now:
                _, _, coro = heapq.heappop(self.timers)
                self.ready.append(coro)

            # 2. nothing ready: wait until the earliest timer is due
            if not self.ready:
                time.sleep(self.timers[0][0] - now)
                continue

            # 3. run one ready coroutine until its next pause
            coro = self.ready.popleft()
            try:
                seconds = coro.send(None)
            except StopIteration:
                continue             # finished, drop it
            self.counter += 1
            heapq.heappush(self.timers, (time.monotonic() + seconds, self.counter, coro))

async def call_llm(name, seconds):
    log(f"{name}: request sent")
    await Sleep(seconds)             # pauses, the loop runs others meanwhile
    log(f"{name}: reply received")

loop = ToyLoop()
loop.spawn(call_llm("A", 1))
loop.spawn(call_llm("B", 1))
loop.spawn(call_llm("C", 0.5))
loop.run()
# 0.0s  A: request sent
# 0.0s  B: request sent
# 0.0s  C: request sent
# 0.5s  C: reply received
# 1.0s  A: reply received
# 1.0s  B: reply received
```

## 3. How asyncio's real loop differs from the toy

- **Futures instead of numbers.** The bottom `yield` hands up a Future (part 3, section 6). The loop attaches a callback to it: "when this Future gets a result, put its Task back in the ready queue".
- **Tasks wrap coroutines.** A Task is the loop's handle for one coroutine: it calls `send()`, catches `StopIteration`, stores the result or exception, and is itself awaitable.
- **I/O readiness from the OS.** Sockets are non-blocking. The loop registers them with the OS **selector** (`epoll` on Linux, `kqueue` on macOS) and calls `select(timeout=time until next timer)`. The OS wakes it as soon as any socket has data, or the timeout passes.
- **One loop per thread.** `asyncio.run` creates it, and `asyncio.get_running_loop()` returns it from inside a coroutine.
- **Fast alternative:** `uvloop` is a drop-in faster loop. Uvicorn (which serves FastAPI) uses it when installed.

```python
import asyncio

async def main():
    loop = asyncio.get_running_loop()
    print(type(loop).__name__)           # _UnixSelectorEventLoop   (on Linux/macOS)
    fut = loop.create_future()           # a real asyncio Future
    loop.call_later(0.1, fut.set_result, "data")   # "data arrives" in 0.1 s
    print(await fut)                     # data

asyncio.run(main())
```

## 4. `asyncio.run`: the entry point

- `asyncio.run(main())` creates a new event loop, runs `main()` until it finishes, cancels any tasks still left, and closes the loop.
- Call it **once**, from normal code, at the top of the program. Everything else is `await` and tasks inside `main()`.
- It raises `RuntimeError` if a loop is already running in this thread (e.g. inside another coroutine, or a Jupyter cell, where you just `await` instead).
- FastAPI / Uvicorn call the equivalent for you. Your endpoints are coroutines that the server's loop drives.

```python
import asyncio

async def main():
    return "finished"

print(asyncio.run(main()))       # finished

async def inner_misuse():
    asyncio.run(main())          # a loop is already running here

try:
    asyncio.run(inner_misuse())
except RuntimeError as e:
    print(e)                     # asyncio.run() cannot be called from a running event loop
```

(Python also warns "coroutine 'main' was never awaited" on stderr for the failed attempt.)

## 5. `asyncio.gather`: run several awaitables concurrently

- `gather(a, b, c)` wraps each coroutine in a Task, so the loop runs them **concurrently**, and waits until **all** are done.
- Results come back **in the order you passed them**, not the order they finished.
- Total time is about the **slowest** one, not the sum.
- This is the fix for part 3, section 8 (sequential awaits).

```python
import asyncio
import time

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

async def call_llm(name, seconds):
    log(f"{name}: request sent")
    await asyncio.sleep(seconds)     # stands in for an API wait
    log(f"{name}: reply received")
    return f"{name} result"

async def main():
    results = await asyncio.gather(
        call_llm("A", 1),
        call_llm("B", 0.5),
        call_llm("C", 1),
    )
    print(results)                   # order of arguments, not finish order
    log("all done")

asyncio.run(main())
# 0.0s  A: request sent
# 0.0s  B: request sent
# 0.0s  C: request sent
# 0.5s  B: reply received
# 1.0s  A: reply received
# 1.0s  C: reply received
# ['A result', 'B result', 'C result']
# 1.0s  all done
```

## 6. `gather` and errors

- **Default:** the first exception is raised straight out of `await gather(...)`. The **other tasks keep running** in the background (they are not cancelled), and their results are lost to you.
- **`return_exceptions=True`:** nothing is raised. Exceptions come back as values in the results list, in position, so you can check each one.
- For "if one fails, cancel the rest", use `TaskGroup` (section 8).

```python
import asyncio

async def ok():
    await asyncio.sleep(0.1)
    return "ok"

async def boom():
    await asyncio.sleep(0.05)
    raise ValueError("boom")

async def main():
    try:
        await asyncio.gather(ok(), boom())
    except ValueError as e:
        print("caught:", e)                      # caught: boom

    results = await asyncio.gather(ok(), boom(), return_exceptions=True)
    print(results)                               # ['ok', ValueError('boom')]
    for r in results:
        if isinstance(r, Exception):
            print("failed with", repr(r))        # failed with ValueError('boom')

asyncio.run(main())
```

## 7. `asyncio.create_task`: start something in the background

- `create_task(coro)` wraps the coroutine in a **Task** and puts it in the ready queue. It starts running at the **next pause** of the current coroutine, without you waiting on it.
- The line returns immediately with the Task. You can do other work, then `await task` to get its result (or its exception).
- **Coroutine vs Task:**
  - a coroutine object does nothing until someone awaits it;
  - a Task is already scheduled and runs on its own; awaiting it only collects the result.
- **Keep a reference.** The loop holds only a weak reference to tasks, so a task you don't store can be garbage-collected mid-run. Keep it in a variable or a set, and await it (or cancel it) before you exit.
- An exception inside a task you never await is only logged ("Task exception was never retrieved"), easy to miss.

```python
import asyncio
import time

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

async def save_transcript():
    log("save: started")
    await asyncio.sleep(1)
    log("save: finished")
    return "saved"

async def main():
    task = asyncio.create_task(save_transcript())   # scheduled, not running yet
    log("main: task created")
    await asyncio.sleep(0.3)                        # main pauses, the task gets to run
    log("main: doing other work")
    result = await task                             # wait for it and collect the result
    log(f"main: {result}")

asyncio.run(main())
# 0.0s  main: task created
# 0.0s  save: started
# 0.3s  main: doing other work
# 1.0s  save: finished
# 1.0s  main: saved
```

Keeping references to fire-and-forget tasks:

```python
import asyncio

background_tasks = set()

async def log_event(n):
    await asyncio.sleep(0.1)
    print("logged", n)

async def main():
    for n in range(3):
        t = asyncio.create_task(log_event(n))
        background_tasks.add(t)                     # strong reference keeps it alive
        t.add_done_callback(background_tasks.discard)   # drop it once finished
    await asyncio.sleep(0.2)
    print(len(background_tasks))                    # 0 at the end (all done and removed)

asyncio.run(main())
# logged 0
# logged 1
# logged 2
# 0
```

## 8. `TaskGroup` (Python 3.11+): structured concurrency

- `async with asyncio.TaskGroup() as tg:` then `tg.create_task(...)` for each job.
- The `async with` block doesn't exit until **every** task in it has finished.
- If any task fails, the group **cancels the others** and raises an `ExceptionGroup` holding the errors. Catch it with `except*`.
- Preferred over bare `create_task` in new code because no task can be forgotten or outlive its block.

```python
import asyncio

async def fetch(name, seconds, fail=False):
    try:
        await asyncio.sleep(seconds)
        if fail:
            raise ConnectionError(f"{name} failed")
        return name
    except asyncio.CancelledError:
        print(f"{name}: cancelled")
        raise

async def main():
    async with asyncio.TaskGroup() as tg:
        a = tg.create_task(fetch("A", 0.1))
        b = tg.create_task(fetch("B", 0.2))
    print(a.result(), b.result())        # A B

    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(fetch("slow", 1))
            tg.create_task(fetch("bad", 0.1, fail=True))
    except* ConnectionError as eg:
        print("errors:", eg.exceptions)

asyncio.run(main())
# A B
# slow: cancelled
# errors: (ConnectionError('bad failed'),)
```

## 9. Timeouts and cancellation

- **Never wait forever on the network.** Every LLM, speech or HTTP call gets a timeout.
- `asyncio.wait_for(aw, timeout)` runs one awaitable with a time limit. If time runs out, it **cancels** it and raises `TimeoutError` (in 3.11+, `asyncio.TimeoutError` is the same class).
- `async with asyncio.timeout(seconds):` (3.11+) puts a time limit on a whole block of code.
- **Cancellation** = the loop throws `asyncio.CancelledError` into the coroutine at the `await` where it is paused (like `close()` on a generator, part 2, section 8).
  - `finally` blocks run, so clean up there (close connections, stop audio).
  - If you catch `CancelledError`, **re-raise it**. Swallowing it breaks timeouts and TaskGroups.
- `task.cancel()` requests cancellation of a task from outside. This is how a voice agent stops a reply when the caller interrupts (Day 4).

```python
import asyncio

async def slow_llm():
    try:
        await asyncio.sleep(5)
        return "answer"
    finally:
        print("slow_llm: cleanup")          # runs even when cancelled

async def main():
    try:
        await asyncio.wait_for(slow_llm(), timeout=0.5)
    except TimeoutError:
        print("wait_for: timed out")

    try:
        async with asyncio.timeout(0.5):
            await slow_llm()
    except TimeoutError:
        print("timeout block: timed out")

asyncio.run(main())
# slow_llm: cleanup
# wait_for: timed out
# slow_llm: cleanup
# timeout block: timed out
```

Cancelling a task from outside:

```python
import asyncio

async def speak_reply():
    try:
        for word in ["Sure,", "your", "order", "ships", "tomorrow"]:
            print("say:", word)
            await asyncio.sleep(0.1)
    except asyncio.CancelledError:
        print("reply stopped: caller interrupted")
        raise                                # always re-raise

async def main():
    task = asyncio.create_task(speak_reply())
    await asyncio.sleep(0.25)                # caller starts talking here
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("task cancelled:", task.cancelled())

asyncio.run(main())
# say: Sure,
# say: your
# say: order
# reply stopped: caller interrupted
# task cancelled: True
```

## 10. What blocks the loop, and the fixes

- Anything that holds the thread without awaiting blocks **every** coroutine on the loop:
  - `time.sleep`, `requests`, sync database drivers, sync SDK clients, reading big files,
  - heavy CPU work: big loops, image or audio processing, JSON on huge payloads.
- Fixes for **blocking I/O** with no async version: `await asyncio.to_thread(func, *args)` (3.9+), or `loop.run_in_executor(None, func, *args)`. The call runs in a worker thread and the loop stays free.
- Fix for **heavy CPU work**: a process pool (`loop.run_in_executor(ProcessPoolExecutor(), func)`), because threads share the GIL (section 11).
- Spotting it: `asyncio.run(main(), debug=True)` logs any step that holds the loop longer than 100 ms ("Executing ... took 1.002 seconds").

Same three calls, three ways:

```python
import asyncio
import time

async def blocking_call():
    time.sleep(1)                        # holds the thread: nothing else can run

async def async_call():
    await asyncio.sleep(1)               # steps aside

async def threaded_call():
    await asyncio.to_thread(time.sleep, 1)   # blocking work moved to a thread

async def timed(label, make):
    start = time.perf_counter()
    await asyncio.gather(make(), make(), make())
    print(f"{label}: {time.perf_counter() - start:.1f}s")

async def main():
    await timed("time.sleep in async def", blocking_call)   # time.sleep in async def: 3.0s
    await timed("asyncio.sleep", async_call)                # asyncio.sleep: 1.0s
    await timed("to_thread(time.sleep)", threaded_call)     # to_thread(time.sleep): 1.0s

asyncio.run(main())
```

## 11. Concurrency vs parallelism, and the GIL in one line

- **Concurrency:** many tasks in progress at once, taking turns (one chef, many orders). asyncio gives you this.
- **Parallelism:** tasks literally running at the same instant on different CPU cores (many chefs). Processes give you this.
- **GIL:** in standard CPython only one thread runs Python bytecode at a time, so threads help with waiting (the GIL is released during I/O) but not with CPU-heavy Python code. (Python 3.13+ has an optional free-threaded build without the GIL, not the default yet.)
- Rule of thumb:

| Work | Tool | Why |
| --- | --- | --- |
| Many network waits (LLM, WebSockets, HTTP) | asyncio | One thread, thousands of cheap waits |
| Blocking library with no async version | threads (`to_thread`) | Waits in a thread, loop stays free |
| Heavy CPU (resize 1,000 images, number crunching) | processes | Real parallelism across cores, no GIL limit |

## 12. Limiting concurrency: `asyncio.Semaphore`

- `gather` on 500 LLM calls fires 500 requests at once and gets rate-limited (HTTP 429).
- A `Semaphore(n)` lets at most `n` coroutines inside its `async with` block at a time. The rest wait their turn without blocking the loop.
- Common AI-engineering interview question: "call the LLM for 1,000 documents without hitting the rate limit".

```python
import asyncio
import time

start = time.perf_counter()
limit = asyncio.Semaphore(2)             # at most 2 calls in flight

async def call_llm(n):
    async with limit:                    # waits here if 2 are already running
        print(f"{time.perf_counter() - start:.1f}s  call {n} start")
        await asyncio.sleep(0.5)
        return n

async def main():
    results = await asyncio.gather(*(call_llm(n) for n in range(5)))
    print(results, f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
# 0.0s  call 0 start
# 0.0s  call 1 start
# 0.5s  call 2 start
# 0.5s  call 3 start
# 1.0s  call 4 start
# [0, 1, 2, 3, 4] 1.5s
```

## 13. Async vs threads, side by side

| | asyncio | threads |
| --- | --- | --- |
| Who switches | Your code, at each `await` (cooperative) | The OS, at any moment (pre-emptive) |
| Cost per task | A small object (a few KB) | An OS thread with its own stack |
| Scale | Tens of thousands of waits | Hundreds before it hurts |
| Shared data | Safe between awaits, few locks | Races, needs locks |
| Pitfall | One blocking call freezes everything | Race conditions, deadlocks |
| Needs | Async libraries all the way down | Works with any library |

## 14. How this maps to the voice agent

- **One server, many calls.** FastAPI runs on one event loop. Each phone call's Conversation Relay WebSocket is a coroutine, so one process can hold many calls at once.
- **Everything is a wait.** Receiving the caller's text from Twilio, calling the LLM, calling tools (CRM, database), sending text back: all awaits, so the loop serves other calls in between.
- **Use async clients only.** `AsyncAnthropic` / `AsyncOpenAI`, `httpx.AsyncClient`, async database drivers. One `requests.get` in a handler stalls every live call.
- **Run independent work together.** Two tool calls that don't depend on each other go through `gather` or a `TaskGroup`.
- **Timeouts on every external call.** A hung LLM request must not leave a caller in silence. `asyncio.timeout` plus a spoken fallback line.
- **Interruptions are cancellation.** The reply is a task; when the caller talks over it, `task.cancel()` stops it, and `finally` cleans up (Day 4).
- **Background jobs as tasks.** Saving the transcript or logging after a turn can be a task you keep a reference to, so the caller doesn't wait on it.
- **Rate limits with a Semaphore** around LLM calls when many calls are live.

## Revision bullets

- Event loop: ready queue + timers + I/O waits; runs each ready Task until its next pause; sleeps in the OS selector when nothing is ready. Cooperative, one thread.
- Task: the loop's wrapper around a coroutine; already scheduled; awaitable for its result.
- `asyncio.run`: create loop, run main, clean up, close. Once, from sync code.
- `gather`: concurrent, results in argument order, time of the slowest. First error raised, others keep running; `return_exceptions=True` returns errors as values.
- `create_task`: start now in the background; keep a reference; await it.
- `TaskGroup`: waits for all, cancels siblings on failure, raises `ExceptionGroup`.
- `wait_for` / `asyncio.timeout`: cancel and raise `TimeoutError`. Cancellation = `CancelledError` at the await; clean up in `finally`; re-raise.
- Blocking code: `to_thread` / `run_in_executor`; CPU-heavy: processes.
- Concurrency (asyncio, turns) vs parallelism (processes, cores). GIL: one thread runs Python at a time.
- `Semaphore(n)`: cap concurrent calls to respect rate limits.
