# Day 2, part 1: Generators

Goal: know what a generator is, why it saves memory, and where it's used.

## 1. What a generator is

- A function with `yield` in its body is a **generator function**.
- Calling it does not run the body. It hands back a **generator object**.
- Each time you ask for the next value (a `for` loop, or `next()`), it runs until the next `yield`, hands out that value and **pauses** there.
- It remembers where it stopped and its local variables, and carries on from that spot next time.
- When the body ends, the loop stops.
- `yield` vs `return`: `return` gives one value and the function is finished; `yield` gives a value and the function can carry on.

```python
def count_up(n):
    i = 1
    while i <= n:
        yield i          # hand out i, pause here
        i += 1           # carry on from here next time

for x in count_up(3):
    print(x)
# 1
# 2
# 3

g = count_up(2)
print(next(g))   # 1
print(next(g))   # 2
```

## 2. Why use them: one item at a time

- A list holds every item in memory at once. A generator makes one item, hands it over, then makes the next.
- So memory stays flat however big the data is. This is called being **lazy**.
- A **generator expression** is the short form: like a list comprehension, but with round brackets.

```python
import sys

squares_list = [x * x for x in range(1_000_000)]   # all 1M numbers built now
squares_gen = (x * x for x in range(1_000_000))    # nothing built yet

print(sys.getsizeof(squares_list))   # 8448728  (about 8 MB)
print(sys.getsizeof(squares_gen))    # 200      (a few hundred bytes)
print(sum(squares_gen))              # 333332833333500000
```

## 3. Where they're used

- **Reading big files** line by line: logs, CSV, JSONL datasets. A file object already gives one line at a time.
- **Data pipelines:** read, then clean, then batch. Each step is a generator feeding the next, so only a few items are in memory at once.
- **Batching** records for embeddings or an LLM batch API.
- **Paging** through an API that returns results one page at a time.
- **Streaming:** LLM tokens arrive one by one. Day 4 uses the same idea with `async`.

A small pipeline (the list stands in for a file; with a real one use `open("big.log")`):

```python
def clean(lines):
    for line in lines:
        line = line.strip()
        if line:                 # skip empty lines
            yield line

def batches(items, size):
    batch = []
    for item in items:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:                    # last, smaller batch
        yield batch

raw = ["hello\n", "\n", "world\n", "foo\n", "bar\n", "\n", "baz\n"]
for b in batches(clean(raw), 2):
    print(b)
# ['hello', 'world']
# ['foo', 'bar']
# ['baz']
```

## 4. One catch: you can use it once

- A generator runs forward only. After it's finished, looping over it again gives nothing.
- Need the data twice? Call the generator function again, or keep a list.

```python
g = count_up(2)
print(list(g))   # [1, 2]
print(list(g))   # []
```

## Revision bullets

- `yield` in a function makes it a generator function; calling it returns a generator object, and nothing runs yet.
- Each `next()` (or loop step) runs to the next `yield`, hands out a value, pauses, and remembers its place.
- Lazy: one item at a time, so memory stays flat. Lists build everything up front.
- `(x for x in ...)` is a generator expression.
- Used for big files, data pipelines, batching, paging APIs, streaming.
- One pass only.
- Deeper parts (`send()`, `StopIteration`, `yield from`, how async is built on this): [inner-technicalities.md](inner-technicalities.md).
