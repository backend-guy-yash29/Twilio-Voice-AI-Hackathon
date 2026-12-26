# Day 2 quiz: Generators and async

Foundational questions only. Answer them when you're ready; answers, scores and model answers get added under each question after it is checked, as in Day 1. Deeper questions are listed in [inner-technicalities.md](inner-technicalities.md).

| Q | Topic | Score |
| --- | --- | --- |
| 1 | List vs generator for a big file | Open |
| 2 | What a generator prints | Open |
| 3 | Async and CPU-bound work | Open |
| 4 | Sequential vs together | Open |
| 5 | Spot the blocking call | Open |
| 6 | Forgetting `await` | Open |

## Q1. A 10 GB log file

You need to count the lines that contain `ERROR` in a 10 GB log file. A teammate reads it with `lines = f.readlines()` and loops over the list. What goes wrong, and how would you write it instead?

## Q2. What does this print?

```python
def letters():
    print("start")
    yield "a"
    print("middle")
    yield "b"

g = letters()
print("created")
print(next(g))
print(next(g))
```

Write the output line by line. Why is `start` not printed when `g = letters()` runs?

## Q3. Resizing 1,000 images

You need to resize 1,000 images already on local disk, with no network involved. A teammate makes the resize function `async def` and runs all 1,000 with `asyncio.gather`. Will it be faster than a plain `for` loop? Why or why not?

## Q4. Three tool calls

A turn needs the weather, the calendar and the CRM record. Each API takes about 1 second, and none depends on the others. The code does `await get_weather()`, then `await get_calendar()`, then `await get_crm()`. How long does the turn take, and how would you change it?

## Q5. Why did every call go quiet?

Your FastAPI voice agent's handler is `async def`. Whenever one caller asks for their order status, every other caller goes silent for about a second. The order lookup uses `requests.get`. Why does this happen, and what's the fix?

## Q6. The save that never happened

```python
async def save_transcript(call_id):
    ...

async def end_call(call_id):
    save_transcript(call_id)
    return "bye"
```

Transcripts are never saved. What's missing, and what does Python warn you about?
