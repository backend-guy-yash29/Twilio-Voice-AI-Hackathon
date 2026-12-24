# Day 2 quiz: Async Python

Questions only. Answer them when you're ready; answers, scores and model answers get added under each question after it is checked, as in Day 1.

| Q | Topic | Score |
| --- | --- | --- |
| 1 | Async and CPU-bound work | Open |
| 2 | Spot the blocking call | Open |
| 3 | Generator state | Open |
| 4 | Missing await | Open |
| 5 | Sequential vs concurrent | Open |
| 6 | `gather` and one failure | Open |
| 7 | Lost background task | Open |
| 8 | Timeout and cleanup | Open |
| 9 | Interrupting a reply | Open |
| 10 | Rate limits | Open |

## Q1. Resizing 1,000 images

You need to resize 1,000 images that are already on local disk. There is no network involved. A teammate rewrites the resize function as `async def` and runs all 1,000 with `asyncio.gather`. Will it be faster than a plain `for` loop? Why or why not, and what would you use instead?

## Q2. Why did the server get slow?

Your FastAPI voice agent handles 20 live calls fine in testing. In production, every call goes silent for about a second whenever any one caller asks for their order status. The handler is `async def`. What is the most likely cause, how would you confirm it, and what are two ways to fix it?

## Q3. What does the generator remember?

```python
def gen():
    total = 0
    while True:
        x = yield total
        total += x

g = gen()
```

What do `next(g)`, then `g.send(3)`, then `g.send(4)` return? Where is `total` stored between the calls? What happens if you call `g.send(3)` straight after `g = gen()`?

## Q4. The function that never ran

```python
async def save_transcript(call_id):
    ...

async def end_call(call_id):
    save_transcript(call_id)
    return "bye"
```

Transcripts are never saved, and the logs show a warning. What is the warning, why does it happen, and what are two different ways to fix `end_call` depending on whether the caller should wait for the save?

## Q5. Three tool calls

A turn needs the weather, the calendar and the CRM record. Each API takes about 1 second, and none depends on the others. The code does `await get_weather()`, then `await get_calendar()`, then `await get_crm()`. How long does the turn take, why, and how would you change it? What changes if the CRM call needs the calendar result?

## Q6. One of three fails

You run three LLM calls with `asyncio.gather`. The second raises a `RateLimitError` after 0.2 s; the others take 1 s. What does `await gather(...)` do, what happens to the other two calls, and how would `return_exceptions=True` or a `TaskGroup` change that? Which would you pick for a voice turn, and why?

## Q7. The background task that vanished

You start a background job with `asyncio.create_task(log_metrics())` and never store the result. Sometimes the metrics never appear, and sometimes an error inside it goes unnoticed. Explain both problems and how to write it properly.

## Q8. Timeout and cleanup

The LLM sometimes hangs for 30 seconds. You want to give up after 3 seconds, tell the caller "sorry, one moment", and make sure the open HTTP stream is closed. Which asyncio tool do you use, what exception do you catch, and where does the cleanup code go? What goes wrong if the LLM coroutine catches `CancelledError` and doesn't re-raise it?

## Q9. The caller talks over the agent

The agent is speaking a long reply word by word. The caller starts talking. Describe, in asyncio terms, how you stop the reply immediately, what the reply coroutine sees, and how you make sure no half-sent audio state is left behind.

## Q10. 1,000 documents, 50 requests at a time

You must summarise 1,000 documents with an LLM API that allows at most 50 requests in flight. Plain `gather` on all 1,000 gets HTTP 429 errors. How do you limit it, what happens to the coroutines waiting their turn, and does waiting block the event loop?
