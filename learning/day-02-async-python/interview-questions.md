# Day 2 interview questions: Async Python, generators and the event loop

Questions companies ask on this topic, gathered from interview reports and prep guides (Dec 2026). Each has a short answer for revision. Longer explanations are in the numbered notes files.

Tags:
- **[Company]**: a source names the company. These come from candidate reports, not official question lists.
- **[Practice]**: from a prep guide's question list, not tied to a named company.
- **[Common]**: shows up across general guides with no company named.

## 1. Concurrency coding rounds (AI labs)

- **Web crawler: crawl every URL on the same hostname as a start URL, first single-threaded, then concurrent.** [Anthropic, software engineer phone screen]
  - Single-threaded: BFS with a queue and a `visited` set; strip the `#fragment`; match the hostname exactly; never visit a URL twice.
  - Concurrent: workers (threads or asyncio tasks) pull from a shared queue. Check-and-add to `visited` must be atomic (a lock with threads; naturally safe between awaits with asyncio). Stop when the queue is empty **and** no worker is busy.
- **Same crawler made concurrent; follow-ups on timeouts and pages that hang for 30 seconds.** [Anthropic, infrastructure engineer report; the candidate used asyncio with a semaphore]
  - `asyncio.Semaphore(n)` caps in-flight requests; `asyncio.timeout()` or the HTTP client's timeout per fetch; a failed or timed-out page is logged and skipped so it never stalls the crawl. Use `TaskGroup` or `gather(..., return_exceptions=True)` so one bad page doesn't kill the rest.
- **Asyncio web scraping in the onsite.** [Anthropic, new grad report titled "tips for asyncio web scraping preparation"; details behind a login]
  - Be fluent with: an async HTTP client, `gather` / `TaskGroup`, `Semaphore`, timeouts, retries with backoff, a queue of URLs with worker tasks.
- **Iterators, generators and coroutines.** [OpenAI, software engineer onsite report; details behind a login]
  - Know `__iter__` / `__next__`, `yield`, `send()`, `StopIteration`, `yield from`, lazy pipelines, and how coroutines sit on the generator machinery ([02-generators.md](02-generators.md)).
- **Concurrency primitives in a 75-minute coding round.** [OpenAI, onsite reports; details behind a login]
  - Locks, semaphores, queues, events, and when to reach for threads vs asyncio.

## 2. The event loop

- **"How does the event loop work in Python?"** [BMAT, reported on Glassdoor]
  - A loop on one thread with a ready queue, timers and I/O waits. It runs each ready task until it pauses at an `await`, then sleeps in the OS selector (epoll / kqueue) until a timer is due or a socket is ready, and resumes the right task.
- **"Explain the event loop clearly." / "What is cooperative multitasking and how does asyncio implement it?"** [Practice]
  - Tasks give up control voluntarily at each `await`; the loop never interrupts running code. That's why one blocking call stalls everything.
- **"What is the purpose of `asyncio.run()` and how is it different from `await`?"** [Practice]
  - `asyncio.run` is the sync entry point: creates a loop, runs one coroutine to the end, cleans up. `await` is used inside a coroutine to wait for another awaitable on the loop that's already running.
- **"Why can't `await` be used outside an async function?"** [Practice]
  - Only a coroutine has a frame that can pause; a normal function can't. It's a compile-time `SyntaxError`. Jupyter and `python -m asyncio` allow top-level `await` by running your code inside a loop.

## 3. Coroutines, tasks, futures

- **"What is the difference between coroutines, tasks and futures?"** [Practice]
  - Coroutine: paused job from calling an `async def`, does nothing until driven. Task: a coroutine scheduled on the loop, runs on its own, awaitable for its result. Future: a low-level "result not ready yet" object; a Task is a Future subclass that drives a coroutine.
- **"How does `asyncio.gather()` differ from `asyncio.create_task()`?"** [Practice]
  - `create_task` schedules one coroutine and returns immediately. `gather` schedules several and waits for all, returning results in argument order.
- **"Why use `gather` over sequential awaits?"** [Practice]
  - Sequential awaits take the sum of the waits; `gather` takes about the longest one.
- **"How does `asyncio.wait()` differ from `gather()`?"** [Practice]
  - `wait` takes tasks and returns `(done, pending)` sets, with `return_when=FIRST_COMPLETED`, `FIRST_EXCEPTION` or `ALL_COMPLETED`; no ordered results. `gather` returns ordered results. Use `wait` or `as_completed` to react to the first result.
- **"How is exception handling done in asyncio tasks?"** [Practice]
  - The exception is stored on the task and re-raised when you await it. `gather` raises the first one (others keep running) unless `return_exceptions=True`. `TaskGroup` cancels siblings and raises an `ExceptionGroup` (`except*`). A task never awaited only logs "Task exception was never retrieved".

## 4. Blocking, threads, the GIL

- **"What is the GIL? Async vs multiprocessing vs multithreading."** [Reported on Glassdoor, company not shown]
  - GIL: one thread runs Python bytecode at a time in standard CPython. Async: one thread, cooperative, best for many I/O waits. Threads: OS-switched, fine for blocking I/O, not for CPU-heavy Python. Processes: real parallelism for CPU work.
- **"Differences between asyncio and threading."** [Practice]
  - Cooperative vs pre-emptive; a small object per task vs an OS thread each; few races vs needing locks; needs async libraries vs works with any library.
- **"How does asyncio avoid GIL problems for I/O?"** [Practice]
  - It doesn't need several threads at all: one thread waits on many sockets through the OS selector, so there's nothing to contend for.
- **"Contrast `asyncio.sleep()` and `time.sleep()`."** [Practice]
  - `asyncio.sleep` pauses only this coroutine and frees the loop; `time.sleep` freezes the whole thread, so every coroutine stops.
- **"What is the difference between blocking, non-blocking and asynchronous calls?"** [Practice]
  - Blocking: waits until done. Non-blocking: returns immediately, possibly with "not ready, try again". Asynchronous: returns immediately and tells you later (a Future, a callback, an awaitable) when it's done.
- **"How do you run blocking code inside asyncio?"** [Practice]
  - `await asyncio.to_thread(func, ...)` or `loop.run_in_executor(None, func, ...)`; for CPU-heavy work, a `ProcessPoolExecutor`.
- **"When should you avoid asyncio?"** [Practice]
  - CPU-bound work; code tied to blocking libraries with no async version; small scripts with a few calls, where the extra complexity buys nothing.

## 5. Cancellation, timeouts, structured concurrency

- **"Explain cancellation and cleanup in asyncio."** [Practice]
  - `task.cancel()` throws `CancelledError` at the task's current `await`. Clean up in `finally` or `async with`. Re-raise `CancelledError` if you catch it.
- **"What is structured concurrency?"** [Practice]
  - Child tasks can't outlive the block that started them; errors propagate to the parent and cancel siblings. In Python: `asyncio.TaskGroup` (3.11+), inspired by Trio's nurseries.
- **"What changed in asyncio from Python 3.11 onward?"** [Practice]
  - `TaskGroup`, `asyncio.timeout()`, `ExceptionGroup` / `except*`, `asyncio.TimeoutError` became an alias of the built-in `TimeoutError`, and the old generator-based `@asyncio.coroutine` was removed.

## 6. Generators

- **"Explain generators and how they help with large-scale data processing in ML."** [Practice, Python-for-AI guide]
  - They yield one item at a time, so memory stays flat however big the data: stream a large file, batch records for embeddings, page through an API.
- **"What is the difference between a generator and a coroutine?" / "What does `yield from` do?"** [Common]
  - Generator: produces values with `yield`, driven by `next()`. Coroutine (`async def`): pauses at `await`, driven by the event loop. Both keep a frame and resume with `send()`. `yield from` delegates to a sub-generator, passing yielded values up and sent values down; `await` is its modern successor.
- **"What are async iterators and how are they different from normal ones?"** [Practice]
  - They define `__aiter__` / `__anext__` and are consumed with `async for`; each step can await (for example, streaming LLM tokens). Async generators (`yield` inside `async def`) are the easy way to write one. Day 4.
- **"How are async context managers (`async with`) implemented?"** [Practice]
  - Through `__aenter__` and `__aexit__`, both coroutines, so setup and teardown can await (open a connection, close a stream).

## 7. AI engineering specifics

- **"How do you handle rate limits when calling OpenAI or Anthropic APIs in Python?"** [Practice, Python-for-AI guide]
  - `asyncio.Semaphore` to cap concurrent requests; retry 429 and 5xx with exponential backoff and jitter (the SDKs do some of this); respect `retry-after`; batch or queue work.
- **Parallel LLM and tool calls in an agent loop.** [Common]
  - Independent tool calls in one turn run through `gather` or a `TaskGroup`; each gets a timeout; a failed tool returns an error result to the model instead of crashing the turn.

## Sources

- prachub.com: "Anthropic Software Engineer Interview Experience: Concurrent Web Crawler, Single-Threaded Then Multi-Threaded" (read)
- prachub.com: "Anthropic Infrastructure Software Engineer interview on concurrency and inference serving" (read)
- 1point3acres.com: "Anthropic Onsite Interview: Tips for Asyncio Web Scraping Preparation" (summary only; details need a login)
- 1point3acres.com: "OpenAI Coding Interview Tips: Iterators, Generators, and Coroutines" and "OpenAI 75-Minute Onsite Coding Interview with Concurrency Primitives" (summaries only; details need a login)
- Glassdoor: "How does the event loop work in python" (BMAT) and "What is the GIL in Python. Async vs multi-processing vs multi-threading" (company not shown)
- dev.to, imsushant12: "Asyncio Interview Questions and Practice Problems"
- dev-atlas (atypicalesper.github.io): "Python AI interview questions"
