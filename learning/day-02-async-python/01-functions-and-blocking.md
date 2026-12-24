# Day 2, part 1: Functions, threads and blocking

The starting point. Async exists to fix one specific problem, and this file shows that problem from scratch.

Back to the overview: [notes.md](notes.md). Next: [02-generators.md](02-generators.md).

## 1. A program runs on a thread

- A **thread** is one line of execution. It runs one line at a time, in order.
- Your Python script has one thread (the main thread) unless you create more.
- Everything in this file happens on that one thread unless it says otherwise.

```python
import threading

print(threading.current_thread().name)   # MainThread
print(threading.active_count())          # 1
```

## 2. How a normal function call runs

- Calling a function **hands the thread to it**. The caller stops at the call line.
- The function runs from its first line to its `return`, then the caller carries on from where it stopped.
- A normal function **can't stop halfway**. Once it starts, it keeps the thread until it returns.

```python
def step_b():
    print("  B: start")
    print("  B: end")
    return "B result"

def step_a():
    print("A: start")
    result = step_b()        # A stops here; the thread goes to B
    print("A: got", result)  # runs only after B has fully finished
    print("A: end")

step_a()
# A: start
#   B: start
#   B: end
# A: got B result
# A: end
```

## 3. The call stack and frames

- Every call creates a **frame**: a small record holding that call's local variables and the line to come back to.
- Frames are stacked: A called B, B called C, so C's frame sits on top. This is the **call stack**.
- When a function returns, its frame is **thrown away** and the frame below carries on.
- That "thrown away" part is exactly what generators and coroutines change later (they keep the frame).
- A traceback is just the call stack printed at the moment of an error.

```python
import inspect

def c():
    names = [frame.function for frame in inspect.stack()]
    print(names)             # the stack, top first

def b():
    c()

def a():
    b()

a()
# ['c', 'b', 'a', '<module>']
```

## 4. CPU work vs I/O work

- **CPU work** keeps the processor busy: maths, loops, parsing, resizing an image.
- **I/O work** means waiting on something outside your program: the network, a database, the disk, a timer.
- During I/O the processor has nothing to do. Your program is only waiting for a reply.
- A voice agent is almost all I/O: waiting on the LLM API, on speech, on Twilio's WebSocket.
- You can see the difference: wall-clock time passes during I/O, but CPU time doesn't.

```python
import time

def io_work():
    time.sleep(1)                              # stands in for a 1 s network wait

def cpu_work():
    return sum(i * i for i in range(5_000_000))   # pure computation

for name, fn in [("io", io_work), ("cpu", cpu_work)]:
    wall0, cpu0 = time.perf_counter(), time.process_time()
    fn()
    wall = time.perf_counter() - wall0
    cpu = time.process_time() - cpu0
    print(f"{name}: wall {wall:.1f}s, cpu {cpu:.1f}s")
# io: wall 1.0s, cpu 0.0s      <- a whole second passed, the processor did nothing
# cpu: wall 0.3s, cpu 0.3s     <- (numbers vary by machine) wall time is all CPU time
```

## 5. Blocking

- Your code sends a request (say to the LLM API) and needs the reply before it can go on.
- A normal function can't return until it has the reply, so the thread **sits on that line doing nothing**. The thread is **blocked**.
- The processor is free, but your thread isn't, so nothing else in that thread runs.
- Three 1-second calls take 3 seconds, and the thread is idle for almost all of it.
- On a server it's worse: if one thread handles two phone calls, then while it waits on the LLM for call 1, call 2's audio sits unanswered.

```python
import time

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

def call_llm(name):
    log(f"{name}: request sent, waiting...")
    time.sleep(1)              # thread is stuck here, doing nothing
    log(f"{name}: reply received")

call_llm("A")
call_llm("B")
call_llm("C")
# 0.0s  A: request sent, waiting...
# 1.0s  A: reply received
# 1.0s  B: request sent, waiting...
# 2.0s  B: reply received
# 2.0s  C: request sent, waiting...
# 3.0s  C: reply received
```

B can't even send its request until A's reply is back.

## 6. Two ways out: more threads, or async

- **Way 1, more threads.** Give each call its own thread. Each one still blocks, but they block side by side, so three 1-second waits take about 1 second.
  - The OS decides when to switch threads (pre-emptive), at any moment, so shared data needs locks.
  - Each thread costs memory (its own stack, often around 8 MB reserved on Linux) and switching between thousands of them gets expensive.
- **Way 2, async.** Keep one thread, but stop the waiting from holding it. A function that has to wait **steps aside**, and the thread runs other work meanwhile.
  - Functions only switch at points you mark (`await`), so it's cooperative.
  - One thread can juggle thousands of waiting calls cheaply.
- Way 2 needs a function that can stop halfway and carry on later. Normal functions can't (section 2). Generators can, which is the next file.

Way 1, with a thread pool:

```python
import time
from concurrent.futures import ThreadPoolExecutor

start = time.perf_counter()

def log(msg):
    print(f"{time.perf_counter() - start:.1f}s  {msg}")

def call_llm(name):
    log(f"{name}: request sent, waiting...")
    time.sleep(1)              # this thread blocks, the others carry on
    log(f"{name}: reply received")

with ThreadPoolExecutor(max_workers=3) as pool:
    list(pool.map(call_llm, ["A", "B", "C"]))
# 0.0s  A: request sent, waiting...
# 0.0s  B: request sent, waiting...
# 0.0s  C: request sent, waiting...
# 1.0s  A: reply received        <- the three 1.0s lines can come in any order
# 1.0s  B: reply received
# 1.0s  C: reply received
```

Way 2 is the rest of Day 2. The same three calls with async also finish in about 1 second, on one thread ([04-event-loop-gather-tasks.md](04-event-loop-gather-tasks.md), section 5).

## Revision bullets

- Thread: one line at a time. Normal call: caller stops, callee runs to `return`.
- Frame: locals plus return point. Call stack: frames piled up. Frame is discarded on return.
- CPU work: processor busy. I/O work: waiting on the outside world, processor idle.
- Blocking: the thread waits on I/O and can do nothing else.
- Fixes: threads (OS switches, pre-emptive, costly at scale) or async (one thread, functions step aside at `await`, cooperative).
