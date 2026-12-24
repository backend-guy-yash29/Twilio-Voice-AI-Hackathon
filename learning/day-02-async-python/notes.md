# Day 2: Async Python

Goal (from `docs/LEARNING.md`): by the end you can say when async helps and spot code that blocks the loop.

Covers: the event loop, coroutines, `await`, `gather`, tasks and timeouts, plus the generator machinery underneath.

## The big picture first: what the event loop is

- A voice agent spends almost all its time **waiting**: on the LLM, on tools, on Twilio's WebSocket. Waiting is I/O, not CPU work.
- In normal Python a function that waits **blocks** the thread: nothing else runs until the reply arrives. One call at a time.
- Async lets a function **pause** at the point where it waits (`await`), keep its place, and hand the thread back.
- The **event loop** is the program that holds all those paused functions. It runs whichever one is ready, and when nothing is ready it asks the OS to wake it when a timer fires or network data arrives. Then it resumes the right function exactly where it paused.
- So one thread can keep many calls moving: while call 1 waits on the LLM, the loop runs call 2.
- It only works if every wait is an `await` on something async. One blocking call (`time.sleep`, `requests.get`, a heavy CPU loop) freezes the loop and every call on it.

```
             +------------------- event loop (one thread) -------------------+
 ready  ---> | run task until it pauses at an await --> put it in a wait list | ---> timers
 queue  <--- | wait over (timer due / data arrived) <-- OS selector / timers  | <--- sockets
             +---------------------------------------------------------------+
```

## Reading order

Each file builds on the one before it. Every snippet was run on Python 3.13 and its output is in the comments.

1. [01-functions-and-blocking.md](01-functions-and-blocking.md): threads, how a normal call runs, call stack and frames, CPU vs I/O, blocking, threads vs async as the two ways out.
2. [02-generators.md](02-generators.md): `yield`, generator objects, `next()`, `send()`, `StopIteration`, kept frames, laziness, `yield from`, `close()`, a tiny round-robin scheduler.
3. [03-coroutines-and-await.md](03-coroutines-and-await.md): `async def`, coroutine objects, how `await` pauses up the chain and resumes down it, where the real `yield` lives (Future), rules of `await`, blocking inside `async def`.
4. [04-event-loop-gather-tasks.md](04-event-loop-gather-tasks.md): a toy event loop from scratch, asyncio's real loop, `asyncio.run`, `gather`, `create_task`, `TaskGroup`, timeouts, cancellation, fixing blocking code, concurrency vs parallelism, `Semaphore`, how it maps to the voice agent.

Then: [quiz.md](quiz.md) (questions to answer), [interview-questions.md](interview-questions.md) (what companies ask), [homework/](homework/README.md).

## One-line definitions

- **`async def`:** defines a function that, when called, returns a paused coroutine object instead of running its body.
- **`await`:** runs an awaitable and stops this coroutine on that line until it finishes, letting the pause travel up to the event loop if something has to wait.
- **asyncio:** Python's library that provides the event loop, which drives many coroutines on one thread and resumes each one when what it waits on is ready.
- **`yield`:** pauses a generator at that line, hands a value out, and keeps its place so it can carry on later.
- **`send()`:** resumes a paused generator or coroutine from where it stopped, optionally passing a value back in.
- **`asyncio.gather()`:** runs several awaitables concurrently and waits until all of them finish, returning their results in order.
- **`asyncio.create_task()`:** hands a coroutine to the event loop to start running now in the background, without waiting for it on that line.

## Interview revision summary

**Why async**
- Async helps with **I/O-bound** work (network, DB, disk, timers): many waits overlap on one thread.
- It does **not** speed up **CPU-bound** work. Use processes for that.
- Blocking = the thread sits idle on a wait and can do nothing else.

**Generators (the machinery)**
- `yield` in a body makes a generator function; calling it returns an object; nothing runs until `next()`.
- The frame is kept inside the object while paused. `send(v)` resumes and sets the value of `yield`. Return value travels in `StopIteration.value`.
- `yield from` chains generators: pause goes up, send goes down. `await` is the modern form of this.

**Coroutines and `await`**
- Calling an `async def` makes a coroutine object; it runs only when awaited, wrapped in a task, or passed to `asyncio.run`. Otherwise: "never awaited" warning.
- `await` with no wait underneath is just a call. With a wait underneath, every coroutine in the chain pauses and the loop gets control.
- The only real `yield` is at the bottom, in asyncio's Future. The loop resumes the chain when the Future gets its result.
- `await` outside `async def` is a `SyntaxError`. From sync code use `asyncio.run` once.

**Event loop**
- Ready queue + timers + I/O waits (OS selector: epoll / kqueue). Runs a ready task until it pauses, repeats. Cooperative: switches only at awaits.
- One loop per thread. Only one coroutine runs at a time.

**Tools**
- `gather`: concurrent, results in argument order, takes as long as the slowest. First error propagates, others keep running; `return_exceptions=True` returns errors in the list.
- `create_task`: schedule now, keep a reference, await later. Task = scheduled coroutine; coroutine object = not started.
- `TaskGroup` (3.11+): waits for all, cancels siblings on failure, raises `ExceptionGroup`.
- `wait_for` / `asyncio.timeout`: time limits; on expiry the work is cancelled and `TimeoutError` raised.
- Cancellation: `CancelledError` thrown at the paused await; clean up in `finally`; always re-raise.
- `Semaphore(n)`: cap concurrent calls (LLM rate limits).

**What blocks the loop and fixes**
- `time.sleep`, `requests`, sync DB drivers and SDK clients, heavy CPU loops inside `async def`.
- Fix: async libraries; `asyncio.to_thread` / `run_in_executor` for blocking I/O; process pool for CPU work. Detect with `asyncio.run(..., debug=True)`.

**Async vs threads vs processes**
- asyncio: cooperative, cheap, huge scale, one blocking call hurts all.
- Threads: OS pre-emptive, work with any library, need locks, limited by the GIL for CPU work.
- Processes: true parallelism for CPU work, more memory and startup cost.
- Concurrency = taking turns; parallelism = at the same instant.

**In the voice agent**
- Each call's WebSocket is a coroutine on FastAPI's loop; LLM, tools and Twilio messages are awaits; async clients only; timeouts on every external call; interruptions = `task.cancel()`; Semaphore for rate limits.
