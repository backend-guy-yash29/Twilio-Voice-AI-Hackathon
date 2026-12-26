# Day 2: Inner technicalities (for later)

Bullets only, no explanations. Not needed for the first pass. Come back to these when an interview or a bug asks for them, or for senior-level depth.

## Generators, deeper

- `next()` on a fresh generator runs to the first `yield`
- `send(value)`: resume a paused generator and set the value of the `yield` expression
- `send()` on a fresh generator must be `send(None)` (or `next()` first), otherwise `TypeError`
- `StopIteration` ends iteration; a generator's `return x` travels in `StopIteration.value`
- The generator's frame (locals, current line) is kept inside the object while paused
- `close()` throws `GeneratorExit` at the paused `yield`; `finally` blocks run
- `throw()` raises an exception inside a paused generator
- `yield from`: delegate to a sub-generator, values go up, `send()` goes down, return value comes back
- A tiny round-robin scheduler built from generators (jobs taking turns on one thread)
- Iterator protocol: `__iter__` / `__next__`; generators implement it for you
- `itertools` for lazy pipelines (`islice`, `chain`, `batched` in 3.12+)

## Coroutines and `await`, deeper

- Calling an `async def` returns a coroutine object; the body doesn't run
- A coroutine object never awaited: `RuntimeWarning: coroutine ... was never awaited`
- Coroutines are built on the generator machinery (`send()`, `StopIteration`)
- History: generator-based coroutines, `yield from`, `@asyncio.coroutine` (removed in 3.11), then `async`/`await` (3.5)
- How `await` passes a pause up the chain and the resume back down
- Where the real `yield` lives: asyncio's `Future.__await__`
- Awaitables: coroutines, Tasks, Futures, objects with `__await__`
- `await` outside `async def` is a `SyntaxError`; top-level await in Jupyter and `python -m asyncio`
- `await` with nothing waiting underneath is just a call, no switch

## The event loop, inside

- Ready queue, timer heap, I/O waits
- Runs a ready task until its next pause, then the next
- Sleeps in the OS selector (`epoll` on Linux, `kqueue` on macOS) until a timer is due or a socket is ready
- Non-blocking sockets and `selectors`
- Blocked thread vs idle CPU: wall time vs CPU time
- Cooperative scheduling (switches only at `await`) vs pre-emptive (OS threads)
- One loop per thread; one coroutine runs at a time
- `asyncio.run` creates a loop, runs one coroutine, cancels leftovers, closes the loop
- Building a toy event loop from generators and a timer list
- `uvloop` as a faster drop-in loop

## Tasks and Futures

- Future: low-level "result not ready yet" object
- Task: a Future subclass that drives a coroutine on the loop
- Coroutine vs Task vs Future
- `asyncio.create_task()`: schedule now, await later
- Keep a reference to created tasks, or they can be garbage-collected mid-run
- Errors in a never-awaited task: "Task exception was never retrieved"
- `asyncio.wait()` with `FIRST_COMPLETED` / `FIRST_EXCEPTION` / `ALL_COMPLETED`, returns `(done, pending)`
- `asyncio.as_completed()`: react to results as they finish
- `gather` and errors: first error propagates, others keep running; `return_exceptions=True`
- `asyncio.TaskGroup` (3.11+): structured concurrency, cancels siblings on failure, `ExceptionGroup`, `except*`

## Timeouts and cancellation

- `asyncio.timeout()` context manager (3.11+) vs `wait_for`
- `asyncio.TimeoutError` is an alias of built-in `TimeoutError` since 3.11
- `task.cancel()` throws `CancelledError` at the paused `await`
- Clean up in `finally` or `async with`; always re-raise `CancelledError`
- Swallowing `CancelledError` breaks timeouts and shutdown
- `asyncio.shield()`
- Interrupting a reply (barge-in) as task cancellation (Day 4)

## Blocking code and other models

- `asyncio.to_thread(func, ...)` (3.9+) for blocking I/O with no async version
- `loop.run_in_executor(None, func)`; `ProcessPoolExecutor` for CPU work
- `asyncio.run(main(), debug=True)` logs steps that hold the loop over 100 ms
- Concurrency (taking turns) vs parallelism (same instant, many cores)
- GIL: one thread runs Python bytecode at a time; released during I/O; free-threaded build in 3.13+ (optional)
- asyncio vs threads vs processes: who switches, cost per task, scale, shared data, pitfalls
- Locks, `Event`, `Queue` in asyncio
- `asyncio.Semaphore(n)` to cap in-flight calls (LLM rate limits, HTTP 429)
- Retries with exponential backoff and jitter; `retry-after`

## Async Python features met later

- Async iterators (`__aiter__` / `__anext__`), `async for`
- Async generators (`yield` inside `async def`), for streaming tokens (Day 4)
- Async context managers (`__aenter__` / `__aexit__`), `async with`
- Producer/consumer with `asyncio.Queue` (Day 4)

## Deeper interview questions (moved from the quiz and interview list)

- Concurrent web crawler on one hostname: single-threaded BFS first, then concurrent workers, `visited` set, stop condition [Anthropic, phone screen report]
- Same crawler with pages that hang 30 s: semaphore, per-fetch timeouts, skip failed pages [Anthropic, infra report]
- Asyncio web scraping prep for the onsite [Anthropic, new grad report]
- Iterators, generators and coroutines round [OpenAI, onsite report]
- Concurrency primitives in a 75-minute round [OpenAI, onsite reports]
- What is the difference between coroutines, tasks and futures?
- `create_task` vs `gather`; `wait` vs `gather`
- How are exceptions handled in asyncio tasks?
- Explain cancellation and cleanup; what goes wrong if `CancelledError` is swallowed?
- What is structured concurrency? What changed in asyncio from 3.11?
- What does `yield from` do? Generator vs coroutine under the hood
- Blocking vs non-blocking vs asynchronous calls
- How does asyncio avoid GIL problems for I/O?
- `gather` with one of three calls failing: what happens to the others; `return_exceptions` vs `TaskGroup`
- A background task created and never stored: why it can vanish and why its errors go unseen
- Timing out a hung LLM stream after 3 s and making sure the stream is closed
- Stopping a spoken reply the moment the caller talks over it
- Summarising 1,000 documents with at most 50 requests in flight
