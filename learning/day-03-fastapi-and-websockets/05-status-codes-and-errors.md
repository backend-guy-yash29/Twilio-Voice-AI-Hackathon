# Day 3, part 5: Status codes and `HTTPException`

Goal: send the right status code for success and for errors.

Back to the overview: [notes.md](notes.md). Previous: [04-async-vs-def-routes.md](04-async-vs-def-routes.md). Next: [06-websocket-endpoint.md](06-websocket-endpoint.md).

## 1. The idea

- Every HTTP reply has a **status code**: a number that tells the client what happened before it reads the body.
- The ones you'll use most (full list and meanings: [Day 7, part 2](../day-07-api-design/02-rest-fundamentals.md)):
  - `200 OK`: worked (FastAPI's default).
  - `201 Created`: a new thing was made (POST).
  - `204 No Content`: worked, nothing to send back (often DELETE).
  - `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`.
  - `422 Unprocessable Content`: the body or parameters failed validation. FastAPI sends this for you.
  - `500 Internal Server Error`: an unhandled exception in your code.
- **Set the success code** on the decorator: `status_code=201` (or `status.HTTP_201_CREATED`, the same number with a readable name).
- **Send an error** by raising `HTTPException(status_code=..., detail=...)`. FastAPI stops the function and replies with `{"detail": ...}`.

## 2. Where it's used

- Clients and retry logic decide what to do from the code: a `404` isn't worth retrying, a `503` might be (Day 7, part 3).
- LLM providers answer `429` when you're rate limited; your own API should be just as clear.

## 3. Code

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()
BOOKS = {1: "Clean Code"}

class BookIn(BaseModel):
    title: str

@app.post("/books", status_code=status.HTTP_201_CREATED)    # 201 instead of the default 200
def create_book(book: BookIn):
    new_id = max(BOOKS) + 1
    BOOKS[new_id] = book.title
    return {"id": new_id, "title": book.title}

@app.get("/books/{book_id}")
def get_book(book_id: int):
    if book_id not in BOOKS:
        raise HTTPException(status_code=404, detail="Book not found")
    return {"id": book_id, "title": BOOKS[book_id]}
```

Raw HTTP with curl (`-i` shows the status line and headers; date and server lines left out):

```bash
curl -i -X POST http://127.0.0.1:8000/books \
  -H "Content-Type: application/json" -d '{"title": "Fluent Python"}'
# HTTP/1.1 201 Created
# content-type: application/json
#
# {"id":2,"title":"Fluent Python"}

curl -i http://127.0.0.1:8000/books/99
# HTTP/1.1 404 Not Found
# content-type: application/json
#
# {"detail":"Book not found"}
```

The same with `httpx`:

```python
import httpx

response = httpx.get("http://127.0.0.1:8000/books/99")
print(response.status_code, response.json())
# 404 {'detail': 'Book not found'}
```

## Revision bullets

- Status code first, body second: clients act on the code.
- `status_code=201` on the decorator for creates.
- `raise HTTPException(404, detail=...)` for errors; reply body is `{"detail": ...}`.
- `422` = validation failed (automatic); `500` = your code crashed.
