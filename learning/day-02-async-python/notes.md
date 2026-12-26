# Day 2: Generators and async Python

Goal (from `docs/LEARNING.md`): by the end you can say when async helps and spot code that blocks the loop.

## The idea in four lines

- A **generator** hands out values one at a time and pauses between them, so big data doesn't fill memory.
- **Async** lets a function pause while it waits on the network, so one thread can keep many calls going.
- `asyncio.gather` runs independent calls together: total time is about the slowest one.
- A blocking call (`time.sleep`, `requests`) inside `async def` freezes everything, so use async libraries.

## Files, in reading order

1. [01-generators.md](01-generators.md): what a generator is, what runs when (step by step), how a `for` loop drives it, why it saves memory, where it's used.
2. [02-async-await.md](02-async-await.md): the waiting problem, `async def` and coroutine objects, what `await` does step by step, the rules of `await` and why, awaitables (and why `await time.sleep` fails), the event loop in plain terms, sequential awaits vs `gather`, `create_task`, why blocking calls freeze everything, `wait_for`, when and where to use async.
3. [quiz.md](quiz.md): eight foundational questions.
4. [interview-questions.md](interview-questions.md): foundational questions with short answers.
5. [homework/](homework/README.md): the day's homework.

For later: [inner-technicalities.md](inner-technicalities.md) lists the deeper topics as bullets only (`send()`, how `await` works under the hood, how the event loop works inside, Futures, cancellation, `TaskGroup`, the GIL, and the harder interview questions).

## One-line definitions

- **`yield`:** hands out a value and pauses the generator at that line.
- **`async def`:** defines a coroutine, a function that can pause while it waits.
- **Coroutine object:** what calling an `async def` gives you; nothing runs until it's awaited or scheduled.
- **`await`:** runs an awaitable; if it has to wait, pauses this coroutine there and lets other work run, then resumes with the result.
- **Awaitable:** something you can `await`: a coroutine, a Task or a Future.
- **Event loop:** the part of asyncio that resumes each paused coroutine when its wait is over.
- **`asyncio.run()`:** starts the event loop and runs your main coroutine.
- **`asyncio.gather()`:** runs several calls together and returns their results in order.
- **`asyncio.create_task()`:** starts a coroutine in the background and returns a Task to await later.
- **`asyncio.wait_for()`:** stops a call that takes longer than a timeout and raises `TimeoutError`.
