# Day 3 quiz: FastAPI basics and the WebSocket endpoint

Foundational questions. Answer them first, then check against the answers at the end. Scores go in the table after a check. Deeper questions are in [advanced.md](advanced.md).

| Q | Topic | Score |
| --- | --- | --- |
| 1 | FastAPI vs uvicorn | Open |
| 2 | Path or query parameter | Open |
| 3 | What the client gets back | Open |
| 4 | `async def` or `def` | Open |
| 5 | Status codes | Open |
| 6 | The WebSocket handler | Open |

## Q1. Who does what?

You run `uvicorn main:app`. What is uvicorn's job, what is FastAPI's job, and what does `main:app` mean?

## Q2. Path or query?

You're adding two routes: one returns a single call record by its id, the other lists calls and can filter by `status=completed`. Which values go in the path and which in the query string? Write the two route paths.

## Q3. What comes back?

```python
class UserIn(BaseModel):
    name: str
    password: str

class UserOut(BaseModel):
    id: int
    name: str

@app.post("/users", response_model=UserOut)
def create_user(user: UserIn):
    return {"id": 1, **user.model_dump()}
```

1. What JSON does a client get back for `{"name": "Asha", "password": "s3cret"}`?
2. What happens if the client sends `{"name": "Asha"}`?

## Q4. `async def` or `def`?

A route calls an internal service with `requests.get(...)`, which takes about 2 seconds. Should the route be `async def` or plain `def`? What happens to other requests if you pick wrong?

## Q5. Which status code?

Give the status code and how you'd send it in FastAPI for each:

1. A new booking was created.
2. The booking id in the URL doesn't exist.
3. The client sent `"guests": "four"` where an integer is expected.

## Q6. Fix the handler

```python
@app.websocket("/ws")
async def chat(websocket: WebSocket):
    text = await websocket.receive_text()
    await websocket.send_text(text.upper())
```

Name two problems with this handler and write the fixed outline (no need for the full code).

---

## Answers

**Q1.** uvicorn is the ASGI server: it listens on the port, takes raw HTTP and WebSocket traffic and passes each request to the app. FastAPI is the framework: it matches the URL to your function, validates input and turns the return value into JSON. `main:app` = the `app` variable in `main.py`.

**Q2.** The id identifies one record, so it's a path parameter: `GET /calls/{call_id}`. The filter narrows a list, so it's a query parameter: `GET /calls?status=completed`.

**Q3.** (1) `{"id": 1, "name": "Asha"}`: `response_model=UserOut` drops `password`. (2) `422`, with an error saying `password` is missing (`loc: ["body", "password"]`); the function never runs.

**Q4.** Plain `def`: `requests` blocks, and FastAPI runs `def` routes in a thread pool, so only that thread waits. If you write `async def`, the blocking call holds the event loop and every other request waits about 2 seconds behind it. (Or switch to `httpx.AsyncClient` with `await`, and then `async def` is right.)

**Q5.** (1) `201`: `status_code=201` on the decorator. (2) `404`: `raise HTTPException(status_code=404, detail="Booking not found")`. (3) `422`: FastAPI sends it on its own when the Pydantic model or type hint rejects the value.

**Q6.** It never calls `accept()`, so the connection can't be used; it handles only one message and then the function ends, which closes the socket; and it doesn't catch `WebSocketDisconnect`. Fixed outline: `await websocket.accept()`, then `try:` a `while True` loop of `receive_text()` and `send_text()`, `except WebSocketDisconnect:` to clean up.
