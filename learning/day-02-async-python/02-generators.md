# Day 2, part 2: Generators, functions that can pause

Part 1 ended on the missing piece: a function that can stop halfway, keep its place, and carry on later. In Python that is a generator. Coroutines (part 3) are built on the same machinery, so this file is the foundation for everything async.

Back to the overview: [notes.md](notes.md). Previous: [01-functions-and-blocking.md](01-functions-and-blocking.md). Next: [03-coroutines-and-await.md](03-coroutines-and-await.md).

## 1. `yield` turns a function into a generator function

- `yield` is a keyword. If it appears **anywhere** in a function's body, Python marks that function as a **generator function** when it reads the code, before anything runs.
- **Calling** a generator function does not run the body. It returns a **generator object**: a paused function that hasn't started yet.
- So it is the call that gives you the object, and `yield` is what makes the function behave this way.

```python
def counter():
    print("start")
    yield 1
    print("resumed")
    yield 2
    print("end")

g = counter()              # nothing printed: the body hasn't run yet
print(type(g))             # <class 'generator'>
```

## 2. `next()` runs it to the next pause

- `next(g)` runs the body until the next `yield`, hands out the value after `yield`, and **pauses there**.
- The next `next(g)` carries on from that exact line, not from the top.
- When the body reaches its end, Python raises **`StopIteration`**, meaning "this one is finished".
- A `for` loop is just `next()` called repeatedly, stopping quietly on `StopIteration`.

```python
def counter():
    print("start")
    yield 1                # pause here, hand out 1
    print("resumed")
    yield 2                # pause again, hand out 2
    print("end")

g = counter()
print(next(g))             # start
                           # 1
print(next(g))             # resumed
                           # 2
try:
    next(g)                # end
except StopIteration:
    print("finished")      # finished

for value in counter():    # the for loop calls next() and handles StopIteration
    print("got", value)
# start
# got 1
# resumed
# got 2
# end
```

## 3. The frame lives inside the object

- A normal function's frame is thrown away when it returns (part 1, section 3).
- A generator's frame is **kept inside the generator object** while it's paused: local variables plus the line it stopped on.
- That is the "bookmark" that lets it carry on later.
- While it's paused, the thread is free: control is back with whoever called `next()`, and they can run anything else, including other paused generators.

```python
def count_up(limit):
    n = 0
    while n < limit:
        n += 1
        yield n

g = count_up(3)
next(g)
next(g)
print(g.gi_frame.f_lineno)          # 5   (paused on the `yield n` line)
print(dict(g.gi_frame.f_locals))    # {'limit': 3, 'n': 2}
```

## 4. `send()` resumes it and passes a value in

- `yield` works both ways. `x = yield value` hands `value` **out**, pauses, and when resumed, whatever is sent **in** becomes `x`.
- `g.send(v)` resumes the generator and makes the paused `yield` evaluate to `v`.
- `next(g)` is the same as `g.send(None)`.
- The first resume must be `next(g)` or `send(None)`, because there is no paused `yield` yet to receive a value. This first step is called **priming**.

```python
def gen():
    print("running")
    x = yield 1              # hand out 1, wait for a value to come in
    print("got", x)

g = gen()
print(next(g))               # running
                             # 1
try:
    g.send(5)                # got 5, then the body ends
except StopIteration:
    print("finished")        # finished

h = gen()
try:
    h.send(5)                # can't send a real value before the first yield
except TypeError as e:
    print(e)                 # can't send non-None value to a just-started generator
```

A classic use, a running average that keeps its state between sends:

```python
def averager():
    total = count = 0
    average = None
    while True:
        x = yield average    # hand out the current average, wait for a number
        total += x
        count += 1
        average = total / count

avg = averager()
next(avg)                    # prime it: run to the first yield
print(avg.send(10))          # 10.0
print(avg.send(20))          # 15.0
print(avg.send(30))          # 20.0
```

## 5. A return value rides inside `StopIteration`

- A generator can `return` a value. It doesn't come out of `next()`. It is attached to the `StopIteration` as `.value`.
- Coroutines use exactly this to hand back their result (part 3).

```python
def job():
    yield "working"
    return "result"

g = job()
print(next(g))               # working
try:
    next(g)
except StopIteration as e:
    print(e.value)           # result
```

## 6. Why generators are useful on their own: laziness

- A generator produces values **one at a time, on demand**. It never builds the whole sequence in memory.
- A generator expression `(x for x in ...)` is the one-line version of a generator function.
- Good for huge files, streams, paging through an API, batching data for embeddings.
- A generator can only be consumed **once**. After `StopIteration` it stays empty.

```python
import sys

squares_list = [x * x for x in range(1_000_000)]   # builds all one million now
squares_gen = (x * x for x in range(1_000_000))    # builds nothing yet

print(sys.getsizeof(squares_list))   # 8448728   (about 8 MB, on 64-bit CPython 3.13)
print(sys.getsizeof(squares_gen))    # 200       (tiny, whatever the length)

print(sum(squares_gen))              # 333332833333500000
print(sum(squares_gen))              # 0   (already used up)
```

## 7. `yield from`: one generator delegating to another

- `yield from inner()` runs `inner` to the end inside the outer generator.
- While `inner` is paused, the outer one is paused too: values `inner` yields pass **up** through outer to the caller, and values sent in pass **down** to `inner`.
- When `inner` returns, its return value becomes the value of the `yield from` expression.
- This "pause travels up, resume travels down" chain is exactly how `await` works (part 3). `await` is the modern, clearer form of this idea.

```python
def inner():
    x = yield "inner paused"     # the only real pause point
    return f"inner got {x}"

def outer():
    result = yield from inner()  # outer is stuck here while inner is paused
    print("outer:", result)
    yield "outer paused"

g = outer()
print(next(g))                   # inner paused   (came up through outer)
print(g.send("hi"))              # outer: inner got hi
                                 # outer paused
```

## 8. `close()`: stopping a paused generator

- `g.close()` raises `GeneratorExit` inside the generator at the paused `yield`.
- Its `finally` blocks run, so it can clean up (close a file, release a connection).
- Cancelling an async task works the same way in spirit: an exception is thrown in at the pause point and `finally` runs (part 4, section 9).

```python
def reader():
    try:
        while True:
            yield "line"
    finally:
        print("cleanup: file closed")

r = reader()
print(next(r))       # line
r.close()            # cleanup: file closed
```

## 9. A tiny scheduler: two jobs taking turns on one thread

- Because a paused generator keeps its place, you can hold several of them in a list and resume them in turn.
- Each `next(j)` runs one job until its next pause, then the loop moves on to the next job.
- The list holds the **same objects** the whole time, so each one resumes where it stopped.
- This `while` loop is a tiny scheduler. An event loop is a fuller version of it (part 4).

```python
def job(name):
    print(f"{name}: step 1")
    yield
    print(f"{name}: step 2")
    yield
    print(f"{name}: done")

jobs = [job("A"), job("B")]      # two objects made, neither has started
while jobs:
    j = jobs.pop(0)
    try:
        next(j)                  # run j until its next pause
        jobs.append(j)           # same object back in line, bookmark kept
    except StopIteration:
        pass                     # j finished, drop it
# A: step 1
# B: step 1
# A: step 2
# B: step 2
# A: done
# B: done
```

## 10. From generators to coroutines

- Everything async needs is already here: pause (`yield`), keep the frame, resume with `send()`, finish with `StopIteration`, delegate with `yield from`, clean up with `close()`.
- History: Python 3.4's asyncio wrote async code as generators with `@asyncio.coroutine` and `yield from`. Python 3.5 added `async def` and `await` as dedicated syntax on the same machinery. The generator style was removed in Python 3.11.
- Today: you write `await`, never `yield`, in your own async code. The single real `yield` sits at the very bottom, inside asyncio's own code (part 3, section 6).
- Keep separate: `yield` **inside** an `async def` makes an **async generator**, a different tool (Day 4, streaming).

## Revision bullets

- `yield` anywhere in the body makes a generator function. Calling it returns a generator object; the body doesn't run.
- `next(g)` runs to the next `yield` and pauses. End of body raises `StopIteration`.
- The frame (locals plus current line) is kept inside the object while paused.
- `x = yield v`: hands `v` out, then `send(value)` sets `x`. First resume must be `next()` / `send(None)`.
- `return v` in a generator becomes `StopIteration.value`.
- Lazy: one value at a time, tiny memory, single use.
- `yield from`: pause goes up the chain, send goes down, inner's return becomes the expression's value. Ancestor of `await`.
- `close()` throws `GeneratorExit` at the pause; `finally` runs.
- A list of generators plus a loop of `next()` calls is a scheduler.
