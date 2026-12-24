# Day 2, part 3: Coroutines, `async def` and `await`

Part 2 showed functions that pause with `yield` and resume with `send()`. Coroutines are the same machinery with their own syntax: `async def` to make one, `await` to pause it.

Back to the overview: [notes.md](notes.md). Previous: [02-generators.md](02-generators.md). Next: [04-event-loop-gather-tasks.md](04-event-loop-gather-tasks.md).

## 1. `async def` makes a coroutine function

- `async def` makes a **coroutine function**. Like a generator function, calling it does **not** run the body.
- The call returns a **coroutine object**: a paused job that hasn't started.
- The object keeps a **frame** (locals plus current line), like a generator, so it can stop and carry on later.
- The pause point is different: a generator pauses at `yield`, a coroutine pauses at `await` (section 3).
- Why make and run separately: a scheduler can hold many paused jobs and decide when each one runs, like the jobs list in part 2, section 9.

```python
async def greet(name):
    print(f"hello {name}")
    return f"greeted {name}"

c = greet("A")            # nothing printed: the body hasn't run
print(type(c))            # <class 'coroutine'>
c.close()                 # (only here to silence the "never awaited" warning)
```

## 2. What drives a coroutine, under the hood

- You don't call `next()` on a coroutine. The driver calls **`coro.send(None)`**, which works like `next()`: run until the next pause, or to the end.
- When the body finishes, Python raises **`StopIteration`** with the **return value** inside it, as with generators.
- In real code the driver is `await` or the event loop. You never call `send()` by hand. It is shown here only to see the mechanism.
- If nothing ever drives the object, the body never runs, and Python warns **"coroutine ... was never awaited"**. That warning almost always means a missing `await`.

```python
import asyncio

async def greet(name):
    print(f"hello {name}")
    return f"greeted {name}"

c = greet("A")
try:
    c.send(None)          # hello A
except StopIteration as e:
    print(e.value)        # greeted A  (the return value rides inside StopIteration)

# The normal way: asyncio.run drives it for you
print(asyncio.run(greet("B")))   # hello B
                                 # greeted B

d = greet("C")            # made but never driven
del d                     # RuntimeWarning: coroutine 'greet' was never awaited  (on stderr)
```

## 3. `await`: what it says

- `await x` says: **"run `x` and give me its result. Until it's done, I stop on this line."**
- `x` must be **awaitable**: a coroutine, a Task or a Future (part 4), or any object with an `__await__` method.
- **Case A, nothing underneath has to wait:** `await` behaves exactly like a normal call. The inner coroutine runs straight through and returns. No switching at all.
- **Case B, something underneath has to wait** (network read, `asyncio.sleep`): the pause travels up the chain to whoever drives the top (section 4).
- `await` alone does **not** overlap anything. It only frees the thread during a wait. Using that gap for other work is the event loop's job (part 4).

Case A, nothing pauses, so `await` is just a call:

```python
import asyncio

async def add(a, b):
    return a + b                 # no pause anywhere below this

async def main():
    x = await add(1, 2)          # goes in, runs, comes back. No pause.
    print(x)                     # 3

asyncio.run(main())
```

## 4. Case B, step by step: the pause travels up, the resume travels down

**Step 1, the chain.** A coroutine can `await` another, which can `await` another. That forms a chain, like the call stack in part 1. Below, `handler` awaits `fetch`, and `fetch` awaits `Pause`.

**Step 2, only the bottom can truly pause.** In real code the bottom is something like `asyncio.sleep` or a socket read. Here it is `Pause`, a tiny hand-made awaitable whose `__await__` contains a `yield`. `handler` and `fetch` have no `yield` of their own.

**Step 3, the pause travels up.**
- `Pause` hits its `yield` and stops.
- `fetch` is sitting on `await Pause()` and can't move on without its result, so `fetch` is paused too.
- `handler` is sitting on `await fetch()`, so it is paused too.
- Control lands with whoever called `send()` on `handler`: the driver (us by hand here, the event loop in real code).
- Each of the three keeps its frame, so each remembers which line it stopped on.

**Step 4, the resume travels down.**
- The driver calls `send()` on `handler`, the top. It can only talk to the top.
- `handler` passes it down to `fetch`, `fetch` passes it down to `Pause`.
- `Pause` carries on from its `yield` and finishes, then `fetch` gets its result and finishes, then `handler`.

**Everyday picture:** a manager asks a team lead, who asks a developer, who waits on a vendor. The developer puts the work aside with a note of where they were. The lead can't finish without the developer, so the lead puts it aside too, and so does the manager. The office is free for other work. When the vendor replies, the office tells the manager to pick it up again, and it goes down to the developer, and the answers come back up in order.

```python
class Pause:
    def __await__(self):
        print("    Pause: stepping aside")
        yield "waiting"              # step 3: the only real pause, at the bottom
        print("    Pause: resumed")   # step 4: Pause carries on first

async def fetch():
    print("  fetch: start")
    await Pause()                    # step 3: stuck here, so fetch pauses too
    print("  fetch: got data")       # step 4: runs once Pause has finished
    return "data"

async def handler():
    print("handler: start")
    result = await fetch()           # step 3: stuck here, so handler pauses too
    print("handler: result =", result)   # step 4: runs last
    return "done"

h = handler()

print(h.send(None))                  # driver starts the top of the chain
# handler: start
#   fetch: start
#     Pause: stepping aside
# waiting                            <- the pause reached the driver

print("-- driver is free here --")   # -- driver is free here --

try:
    h.send(None)                     # step 4: resume handler -> fetch -> Pause
except StopIteration as e:
    print(e.value)
#     Pause: resumed
#   fetch: got data
# handler: result = data
# done
```

## 5. `await` in plain words: the chef

- `await` means "this dish can't go on until this step is done".
- If the step is **busy work** (chopping, calculating), you just do it, like a normal call.
- If the step is **waiting** (rice boiling, a network reply), the one chef doesn't stare at the pot. They work on another order, and come back to this dish at the same step when the rice is ready.
- One chef, never two things at the same instant, but no time wasted standing around.
- Two conditions for this to help:
  - The wait must be the **async kind** (`asyncio.sleep`, an async HTTP client). `time.sleep` or `requests.get` is the chef staring at the pot: the whole thread freezes.
  - There must be **other work given to the event loop** (`gather`, `create_task`, part 4). With nothing else to do, the thread just waits.

## 6. Where the real `yield` lives: asyncio's Future

- You never write `yield` in your own `async def`. You write `await`, which passes control down the chain.
- At the bottom of every chain is asyncio's own code. `await asyncio.sleep(1)` or an awaited socket read eventually awaits a **Future**: an object meaning "a result that isn't ready yet".
- The Future's `__await__` contains a `yield`, just like `Pause`. That `yield` hands the Future itself up the chain to the event loop.
- The event loop keeps the Future, runs other coroutines meanwhile, and when the result is ready (timer fires, data arrives) it calls `set_result` and resumes the chain with `send()`.

A heavily simplified sketch of asyncio's Future, driven by hand:

```python
class Future:                        # simplified sketch of asyncio.Future
    def __init__(self):
        self._done = False
        self._result = None

    def set_result(self, value):     # the event loop calls this when data arrives
        self._done = True
        self._result = value

    def __await__(self):
        if not self._done:
            yield self               # the real pause: hand this Future to the driver
        return self._result          # becomes the value of `await future`

async def read_reply(fut):
    data = await fut                 # pauses until someone sets a result
    return f"reply: {data}"

fut = Future()
coro = read_reply(fut)
waiting_on = coro.send(None)         # runs until the yield inside Future.__await__
print(waiting_on is fut)             # True  (the driver now knows what coro waits on)

fut.set_result("hello")              # "data arrived"
try:
    coro.send(None)                  # resume: the await returns "hello"
except StopIteration as e:
    print(e.value)                   # reply: hello
```

## 7. Rules of `await`

- **`await` only inside `async def`.** A normal function can't pause, so Python refuses it at compile time: `SyntaxError`, before anything runs.
  - Exceptions you may see: Jupyter notebooks and `python -m asyncio` allow top-level `await`, because they run your code inside a hidden event loop.
- **You can call an async function from anywhere**, normal code included. The call only makes the object. It runs only when something drives it.
- **Drivers:**
  - From normal (sync) code: `asyncio.run(coro)`. It starts an event loop, runs `coro` to the end, closes the loop. Use it once, at the program's entry point.
  - From async code: `await coro` (wait for it here), or `asyncio.create_task(coro)` (start it in the background, part 4).
- `asyncio.run` can't be called while a loop is already running in that thread (`RuntimeError`), so never call it from inside async code.

```python
def normal():
    await asyncio.sleep(1)
# SyntaxError: 'await' outside async function
```

```python
import asyncio

async def greet():
    print("hello")
    return "done"

def normal():
    c = greet()                  # allowed: makes the object, prints nothing
    print(type(c))               # <class 'coroutine'>
    print(asyncio.run(c))        # hello
                                 # done

normal()
```

## 8. Awaiting one after another is still sequential

- Each `await` waits for its result before the next line runs.
- So three awaited 1-second waits in a row take 3 seconds, even though they are async.
- To overlap them you must hand them to the event loop together (`gather`, `create_task`). That is part 4.

```python
import asyncio
import time

async def call_llm(name):
    await asyncio.sleep(1)           # stands in for a 1 s API wait
    return name

async def main():
    start = time.perf_counter()
    await call_llm("A")
    await call_llm("B")
    await call_llm("C")
    print(f"{time.perf_counter() - start:.1f}s")   # 3.0s

asyncio.run(main())
```

## 9. A blocking call inside `async def` freezes everything

- `async def` does not make the code inside it non-blocking. Only `await` on an async operation steps aside.
- `time.sleep`, `requests.get`, a sync database driver, or a heavy CPU loop inside `async def` **block the whole thread**, so every other coroutine stops too.
- Use the async version: `asyncio.sleep`, an async HTTP client (`httpx.AsyncClient`, `aiohttp`, the `AsyncAnthropic` / `AsyncOpenAI` SDK clients), an async database driver.
- If no async version exists, push the blocking call to a thread (part 4, section 10).
- Classic interview question: "why did my async server get slow?" Usually a blocking call is hiding inside an `async def`.

```python
import asyncio
import time

async def good():
    await asyncio.sleep(1)   # steps aside: the thread can run other work for 1 s

async def bad():
    time.sleep(1)            # blocks: the whole thread is frozen for 1 s,
                             # even though it's inside an async def
```

Part 4, section 10 runs both versions side by side and times them.

## Revision bullets

- `async def`: calling returns a coroutine object; body doesn't run. Same frame machinery as generators.
- Driver calls `send(None)`; finish raises `StopIteration` with the return value. Undriven: "never awaited" warning.
- `await x`: run awaitable `x`, stop on this line until it's done.
- No wait underneath: `await` is just a call. Wait underneath: pause travels up to the driver, resume travels down.
- The only real `yield` is at the bottom, in asyncio's Future. The loop resumes the chain when the Future gets a result.
- `await` only inside `async def` (SyntaxError otherwise). From sync code use `asyncio.run` once.
- Sequential `await`s don't overlap. Blocking calls inside `async def` freeze the loop.
