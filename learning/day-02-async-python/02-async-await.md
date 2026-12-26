# Day 2, part 2: Async and await

Goal: understand what async is, what `await` does step by step, what you can and can't await, how to run calls together, and why one blocking call breaks everything.

Each section builds on the one before. Concept first, then a small snippet with its output in comments.

## 1. The problem: waiting

- Most work in an AI app is **waiting**: on an LLM API, a database, a tool's HTTP call, a WebSocket message.
- While the request travels over the network, the CPU has nothing to do. This is **I/O-bound** work (I/O = input/output: network, disk, database).
- Work where the CPU is busy the whole time (resizing images, maths on big arrays) is **CPU-bound**.
- **Blocking** means a call holds the thread until it finishes. The thread can't do anything else while it waits.
- Normal (synchronous) Python blocks on every call, so calls run one after another: three 1-second waits take 3 seconds, and for 3 seconds the program is just sitting there.

```python
import time

def fake_llm_call(name):
    time.sleep(1)                # blocks: the thread waits here doing nothing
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

## 2. The idea behind async

- The three waits above don't depend on each other. If we could send all three requests and then wait for all the replies at once, it would take about 1 second.
- **Async** makes that possible on **one thread**: a function can **pause** at the point where it waits, keep its place, and let other functions run in the meantime. When its wait is over, it carries on from that exact line.
- Kitchen picture: one chef puts the rice on, and while it cooks, chops vegetables for the next dish. The chef doesn't stand staring at the pot. The chef is the thread, each dish is a function, and "the rice is cooking" is the wait.
- Three pieces make this work, covered one by one below:
  - `async def`: a function that **can** pause.
  - `await`: the line **where** it pauses.
  - The **event loop**: the part of Python's `asyncio` library that decides what runs next and wakes paused functions up.

## 3. `async def` and coroutine objects

- `async def` defines a **coroutine function**: a function that is allowed to pause.
- Calling it does **not** run its body. It gives back a **coroutine object**: the function's work, packaged up and waiting to be started.
- Why: a function that can pause needs someone to drive it (start it, pause it, resume it). That someone is the event loop, so the call only builds the package and hands it to you.
- If you never run that object, the body never runs, and Python warns you: `RuntimeWarning: coroutine '...' was never awaited`.

```python
async def greet():
    print("running")
    return "hi"

c = greet()          # nothing printed: the body did not run
print(type(c))       # <class 'coroutine'>
print(c)             # <coroutine object greet at 0x...>
# when the program ends:
# RuntimeWarning: coroutine 'greet' was never awaited
```

- A coroutine object runs only when one of these drives it:
  - `await greet()` inside another `async def`,
  - `asyncio.run(greet())` from normal code (section 5),
  - `asyncio.gather(...)` or `asyncio.create_task(...)` (sections 10 and 11).

## 4. `await`: what it does, step by step

- `await something` means: "run this, and if it has to wait, pause **me** on this line until it's done, then give me its result."
- Step by step, when Python reaches `result = await fetch()`:
  1. It starts `fetch()` and runs it right away.
  2. If `fetch()` finishes without any waiting, `await` just hands back the result, like a normal call.
  3. If `fetch()` reaches a real wait (a network reply, a timer), `fetch()` pauses, and so does the function that awaited it. Control goes back to the event loop.
  4. The event loop runs other paused functions that are ready.
  5. When the wait is over, the loop resumes `fetch()` where it stopped, `fetch()` returns, and the result lands in `result`. The line after the `await` runs next.
- So `await` is the **only place** a coroutine can pause. Between two awaits, it runs without interruption.
- To the code that awaits, it looks like an ordinary call: you get the return value back. The difference is that other work could run while it waited.

```python
import asyncio

async def fetch(name):
    print(f"{name}: request sent")
    await asyncio.sleep(1)           # real wait: fetch pauses, control goes to the loop
    print(f"{name}: reply received")
    return f"{name} data"

async def main():
    result = await fetch("A")        # main pauses here until fetch("A") is done
    print("main got:", result)

asyncio.run(main())
# A: request sent
# (1 second passes)
# A: reply received
# main got: A data
```

## 5. Rules of `await`, and why each one exists

- **`await` only works inside `async def`.** Writing it in a normal `def` is a `SyntaxError` before the program even runs.
  - Why: pausing means "keep my place and come back later". Only a coroutine can do that. A normal function always runs to the end once it starts, so it has nowhere to pause.
- **From normal code, start async code with `asyncio.run(main())`**, once, at the top of the program.
  - Why: something has to create the event loop and drive the first coroutine. `asyncio.run` does that: it starts the loop, runs `main()` to the end, then shuts the loop down.
  - Calling `asyncio.run` inside code that's already async raises `RuntimeError: asyncio.run() cannot be called from a running event loop`. Inside async code, use `await` instead.
- **`await` only accepts awaitables** (next section).

```python
def normal():
    await asyncio.sleep(1)
# SyntaxError: 'await' outside async function
```

## 6. Awaitables: what you're allowed to await

- An **awaitable** is an object that knows how to pause and tell the event loop "I'm waiting, wake me when I'm ready". Only awaitables can go after `await`.
- The three kinds you'll meet:
  - **Coroutines**: what calling an `async def` gives you, for example `fetch("A")`.
  - **Tasks**: coroutines already handed to the event loop to run (`asyncio.create_task`, section 11).
  - **Futures**: low-level "the result isn't here yet" placeholders. Libraries use them underneath; you rarely make one yourself.
- Ordinary values (numbers, strings, `None`) and the results of normal functions are **not** awaitable.
- Why `await time.sleep(1)` fails, in order:
  1. Python first evaluates `time.sleep(1)`. That's a normal function, so it **runs right there** and blocks the whole thread for 1 second.
  2. It returns `None`.
  3. Then Python tries `await None`. `None` isn't awaitable, so you get `TypeError: object NoneType can't be used in 'await' expression`.
  - So you get the blocking **and** the error. `await` can't turn a normal function into a pausing one; the pausing has to be built into what you await.
- `asyncio.sleep(1)` works because it's a coroutine: it sets a timer with the event loop and pauses, and the loop wakes it when the timer fires. Nothing blocks.

```python
import asyncio
import time

async def wrong():
    await time.sleep(1)       # time.sleep runs and blocks, returns None, then 'await None'

async def right():
    await asyncio.sleep(1)    # a coroutine: pauses without blocking

try:
    asyncio.run(wrong())
except TypeError as e:
    print("TypeError:", e)
# TypeError: object NoneType can't be used in 'await' expression

asyncio.run(right())
print("right() finished")
# right() finished
```

## 7. The event loop, in plain terms

- The **event loop** is a loop inside `asyncio` that keeps a list of coroutines and what each is waiting for.
- It does one thing over and over: pick a coroutine that's ready, run it until it pauses at an `await`, then pick the next ready one. When nothing is ready, it waits for the next timer or network reply and wakes the coroutine that was waiting on it.
- **Only one coroutine runs at a time.** Async is about taking turns while waiting, not doing two things at the same instant.
- **It can only switch at an `await`.** The loop never interrupts running code. A coroutine runs until it reaches an `await` that has to wait; only then does the loop get control back. This is called **cooperative** multitasking: each coroutine has to give the turn back.
- That last point is why one blocking call freezes everything (section 12).
- How the loop does this inside (timers, the OS telling it a socket is ready) is in [inner-technicalities.md](inner-technicalities.md).

## 8. Seeing the loop take turns

- Below, two coroutines run on one loop. Each pauses at its `await`, and the loop switches to the other while it waits.
- Look at the order of the prints: B starts before A finishes. That's the loop switching at the awaits.

```python
import asyncio
import time

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

async def job(name, seconds):
    log(f"{name}: start")
    await asyncio.sleep(seconds)     # pause: the loop runs the other job
    log(f"{name}: end")

async def main():
    await asyncio.gather(job("A", 1), job("B", 0.5))

asyncio.run(main())
# 0.0s  A: start
# 0.0s  B: start
# 0.5s  B: end
# 1.0s  A: end
```

## 9. Awaiting one after another is still sequential

- `await` pauses **this** coroutine until the awaited one finishes. So three awaits in a row wait one after another: the second call doesn't even start until the first is done.
- Async code written like this takes just as long as the synchronous version. The loop is free during the waits, but this coroutine has nothing else lined up to run.
- To overlap the waits, you have to start them together (next section).

```python
import asyncio
import time

async def fake_llm_call(name):
    await asyncio.sleep(1)
    return f"{name} done"

async def main():
    start = time.perf_counter()
    a = await fake_llm_call("A")     # waits 1s
    b = await fake_llm_call("B")     # starts only after A: another 1s
    c = await fake_llm_call("C")     # another 1s
    print(a, b, c, f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
# A done B done C done 3.0s
```

## 10. Running calls together: `gather`

- `asyncio.gather(a(), b(), c())` takes several awaitables, starts them **all**, and waits until **all** of them finish.
- While one waits, the loop runs the others, so the waits overlap. Total time is about the **slowest** call, not the sum.
- It returns a list of results in the **order you passed them in**, not the order they finished.
- If one of them raises an exception, `await gather(...)` raises that exception (what happens to the others is in inner-technicalities.md).
- Use it when calls don't depend on each other: three tool calls in one turn, a batch of LLM calls.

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
        fake_llm_call("B", 0.5),     # finishes first...
        fake_llm_call("C", 1),
    )
    print(results)                   # ...but its result is still second
    print(f"{time.perf_counter() - start:.1f}s")

asyncio.run(main())
# ['A done', 'B done', 'C done']
# 1.0s
```

## 11. Starting work in the background: `create_task`

- `asyncio.create_task(coro())` hands a coroutine to the event loop and returns a **Task** straight away. You don't wait on that line.
- The task starts running the next time the current coroutine pauses at an `await`.
- You keep going with other work, and `await task` later when you need the result. If it's already finished by then, you get the result at once.
- `gather` vs `create_task`:
  - `gather`: start several things **and** wait for all of them, right here.
  - `create_task`: start one thing now, decide **later** when to wait for it.
- Keep the Task in a variable. A task you don't keep a reference to can disappear before it finishes (more in inner-technicalities.md).
- Voice agent example: start saving the transcript as a task, and reply to the caller without waiting for the save.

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
    task = asyncio.create_task(save_transcript())   # scheduled, not waited on
    log("main: task created, replying to caller")
    await asyncio.sleep(0.3)                         # main pauses: the task starts now
    log("main: reply sent")
    result = await task                              # now wait for the save
    log(f"main: {result}")

asyncio.run(main())
# 0.0s  main: task created, replying to caller
# 0.0s  save: started
# 0.3s  main: reply sent
# 1.0s  save: finished
# 1.0s  main: saved
```

- Note the order: `save: started` prints after `main: task created`. Creating the task only schedules it; it starts when `main` pauses at its first `await`.

## 12. Why a blocking call inside `async def` freezes everything

- From section 7: the loop can only switch to another coroutine when the running one reaches an `await` that waits.
- `time.sleep(1)` has no `await` in it. It's a normal function that holds the thread for 1 second. The loop never gets control back during that second, so **every** other coroutine on the loop is stuck, even ones whose waits are already over.
- `asyncio.sleep(1)` sets a timer with the loop and pauses at an `await`, so the loop is free to run others during that second.
- The same goes for every blocking call:
  - `requests.get(...)` (use `httpx.AsyncClient` instead),
  - a sync SDK client like `Anthropic()` or `OpenAI()` (use `AsyncAnthropic()` or `AsyncOpenAI()`),
  - a sync database driver (use an async one),
  - a heavy CPU loop, which never reaches an `await` at all.
- Writing `async def` doesn't make code non-blocking. What matters is what's **inside**: every wait has to be an `await` on something async.
- If a library has no async version, `await asyncio.to_thread(blocking_func, args)` runs it in a separate thread, so the loop stays free.

```python
import asyncio
import time

async def blocking():
    time.sleep(1)                           # holds the thread: the loop can't switch

async def non_blocking():
    await asyncio.sleep(1)                  # pauses: the loop runs the others

async def blocking_in_thread():
    await asyncio.to_thread(time.sleep, 1)  # the blocking call runs in a thread

async def timed(label, fn):
    start = time.perf_counter()
    await asyncio.gather(fn(), fn(), fn())  # three of them "together"
    print(f"{label}: {time.perf_counter() - start:.1f}s")

async def main():
    await timed("time.sleep", blocking)                       # time.sleep: 3.0s
    await timed("asyncio.sleep", non_blocking)                # asyncio.sleep: 1.0s
    await timed("to_thread(time.sleep)", blocking_in_thread)  # to_thread(time.sleep): 1.0s

asyncio.run(main())
```

- In a server, "3.0s" means: while one caller's request blocks, every other caller waits too.

## 13. Giving up on a slow call: `wait_for` (you need this for the homework)

- `asyncio.wait_for(call, timeout=2)` waits at most 2 seconds. If the call isn't done by then, it's stopped and `TimeoutError` is raised where you awaited.
- Why it matters: an LLM or tool call can hang. Without a timeout, the caller hears silence for as long as it hangs.
- Every call to an outside service should have a timeout, and a fallback for when it fires.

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

## 14. When to use async, and when not

- **Use it** when many waits can overlap: several LLM or tool calls, a web server handling many requests at once, a voice agent with many callers.
- **Don't** expect it to speed up CPU-heavy work. The CPU is busy, not waiting, so there's nothing to overlap. Use multiple processes for that.
- **Skip it** for a small script with one or two calls, where it adds complexity for nothing.
- Async vs threads vs processes, in one line each:
  - **Async:** one thread, takes turns at each `await`. Cheap and handles thousands of waits, but needs async libraries.
  - **Threads:** the OS switches between them at any moment. Work with any blocking library, but shared data needs locks.
  - **Processes:** separate Python programs on separate CPU cores. The way to run CPU-heavy work truly in parallel.

## 15. Where it's used

- **LLM calls:** run independent calls together (tool calls in one turn, eval runs, embedding batches) with `gather`.
- **Web servers:** FastAPI runs `async def` routes on one event loop, so one server answers many requests while each waits on a database or an API (Day 3).
- **The voice agent:** each phone call is a WebSocket connection from Twilio, handled by a coroutine. While one caller waits on the LLM, the loop serves the others. One blocking call in the handler makes every caller go silent.

## Revision bullets

- I/O-bound = waiting on network or disk; CPU-bound = CPU busy. Async only helps I/O-bound work.
- Blocking = a call holds the thread until it finishes; nothing else runs.
- `async def` makes a coroutine function; calling it returns a coroutine object and runs nothing ("never awaited" warning if it's never run).
- `await x`: run `x`; if it has to wait, pause here and let the loop run others; resume here with the result.
- A coroutine can only pause at an `await`; between awaits it runs uninterrupted.
- `await` only inside `async def` (`SyntaxError` otherwise); `asyncio.run(main())` once from normal code.
- Only awaitables can be awaited: coroutines, Tasks, Futures. `await time.sleep(1)` blocks for 1 s and then raises `TypeError` on `await None`.
- Event loop: runs one ready coroutine at a time, switches only at awaits (cooperative).
- Sequential awaits take the sum; `gather` runs them together, takes about the slowest, returns results in argument order.
- `create_task`: start now, await later; keep a reference to the Task.
- Blocking calls inside `async def` (`time.sleep`, `requests`, sync SDK clients, CPU loops) freeze every coroutine. Use async libraries, or `asyncio.to_thread` for a blocking library.
- `wait_for(call, timeout=...)` raises `TimeoutError` when a call takes too long.
- Deeper parts (how await works under the hood, loop internals, cancellation, `TaskGroup`): [inner-technicalities.md](inner-technicalities.md).
