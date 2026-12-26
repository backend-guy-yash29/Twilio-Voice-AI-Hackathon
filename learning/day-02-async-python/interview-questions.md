# Day 2 interview questions: Generators and async

Foundational questions asked on this topic, with short answers for revision. Gathered from interview reports and prep guides (Dec 2026). Deeper and company coding-round questions are listed in [inner-technicalities.md](inner-technicalities.md).

Tags: **[Company]** a source names the company (candidate reports, not official lists); **[Practice]** from a prep guide; **[Common]** shows up across guides.

## Generators

- **"What is a generator?"** [Common]
  - A function with `yield`. It hands out one value at a time and pauses between them, remembering its place.
- **"`yield` vs `return`?"** [Common]
  - `return` gives one value and ends the function. `yield` gives a value and the function can carry on later.
- **"Generator vs list?"** [Common]
  - A list builds every item in memory up front. A generator builds them one at a time on demand, so memory stays flat. A generator can be used once.
- **"How do generators help with large-scale data processing in ML?"** [Practice, Python-for-AI guide]
  - Stream a big file or dataset line by line, batch records for embeddings, page through an API, without loading everything into memory.

## Async basics

- **"What is async programming, and why use it?"** [Common]
  - A way for one thread to keep many waits going at once. A function pauses at `await` while it waits, and other work runs. Used when the program spends most of its time waiting on I/O.
- **"I/O-bound vs CPU-bound: where does async help?"** [Common]
  - I/O-bound (network, database, disk): yes, waits overlap. CPU-bound (image processing, heavy maths): no, use multiple processes.
- **"What do `async def` and `await` do?"** [Common]
  - `async def` defines a coroutine, a function that can pause. `await` pauses it at that line until the awaited thing finishes, and lets other coroutines run meanwhile.
- **"What is the event loop?"** [BMAT, reported on Glassdoor]
  - The part of asyncio that holds paused coroutines and resumes each one when what it waits on is ready. `asyncio.run` starts it. (Internals: inner-technicalities.md.)
- **"What is the purpose of `asyncio.run()`?"** [Practice]
  - The entry point from normal code: starts the event loop, runs your main coroutine to the end, then cleans up.
- **"What is an awaitable? What can you put after `await`?"** [Practice]
  - An object that can pause and tell the event loop when it's ready: coroutines, Tasks and Futures. Plain values and normal function results can't be awaited.
- **"What happens with `await time.sleep(1)`?"** [Common]
  - `time.sleep(1)` runs first as a normal call and blocks the thread for 1 s, returns `None`, then `await None` raises `TypeError`. Use `await asyncio.sleep(1)`.
- **"How does `asyncio.gather()` differ from `asyncio.create_task()`?"** [Practice]
  - `gather` starts several awaitables and waits for all of them right there, returning results in order. `create_task` schedules one coroutine to start in the background and returns a Task you await later.
- **"Why use `gather` over sequential awaits?"** [Practice]
  - Sequential awaits take the sum of the waits; `gather` runs them together and takes about the longest one. Results come back in order.
- **"`asyncio.sleep()` vs `time.sleep()`?"** [Practice]
  - `asyncio.sleep` pauses only this coroutine and lets others run. `time.sleep` blocks the whole thread, so everything stops.
- **"What happens if you call an async function without `await`?"** [Common]
  - The body doesn't run. You get a coroutine object, and Python warns "coroutine ... was never awaited".
- **"Why can't `await` be used outside an async function?"** [Practice]
  - Only an `async def` function can pause. Using `await` elsewhere is a `SyntaxError`.
- **"When should you avoid asyncio?"** [Practice]
  - CPU-heavy work, code stuck with blocking libraries that have no async version, and small scripts where it adds complexity for nothing.
- **"Async vs multithreading vs multiprocessing, in one line each?"** [Reported on Glassdoor, company not shown]
  - Async: one thread, many I/O waits. Threads: OS switches between them, good for blocking I/O. Processes: real parallel CPU work.

## In AI engineering

- **"How would you make several independent LLM or tool calls faster?"** [Common]
  - Make them async and run them together with `asyncio.gather`, with a timeout on each.
- **"Why should a FastAPI handler that calls an LLM use the async client?"** [Common]
  - A sync client blocks the event loop, so every other request on the server waits until it returns.

## Sources

- Glassdoor: "How does the event loop work in python" (BMAT) and "What is the GIL in Python. Async vs multi-processing vs multi-threading" (company not shown)
- dev.to, imsushant12: "Asyncio Interview Questions and Practice Problems"
- dev-atlas (atypicalesper.github.io): "Python AI interview questions"
- prachub.com and 1point3acres.com reports (Anthropic, OpenAI): listed with the deeper questions in inner-technicalities.md
