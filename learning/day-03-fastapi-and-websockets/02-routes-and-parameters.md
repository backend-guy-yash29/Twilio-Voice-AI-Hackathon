# Day 3, part 2: Routes, path and query parameters

Goal: read values from the URL, and know when to use a path or a query parameter.

Back to the overview: [notes.md](notes.md). Previous: [01-fastapi-and-uvicorn.md](01-fastapi-and-uvicorn.md). Next: [03-pydantic-models.md](03-pydantic-models.md).

## 1. Routes

- A **route** = an HTTP method + a path, mapped to one function.
- One decorator per method: `@app.get`, `@app.post`, `@app.put`, `@app.patch`, `@app.delete`.
- What each method means (GET reads, POST creates, and so on) is in [Day 7, part 2](../day-07-api-design/02-rest-fundamentals.md).

## 2. Path parameters

- A part of the path in braces, like `/books/{book_id}`, that names **one specific thing**.
- Add a function argument with the same name. Its type hint converts the text: `"2"` becomes `2`.
- If it can't convert (`/books/abc`), FastAPI answers `422` on its own, before your code runs.

## 3. Query parameters

- The `?key=value&key2=value2` part after the path, used to **filter, search, sort or page** a list.
- Any function argument that isn't in the path is a query parameter.
- Give it a default to make it optional (`limit: int = 10`); `str | None = None` means "may be missing".

## 4. Code

```python
from fastapi import FastAPI

app = FastAPI()

BOOKS = {1: "Clean Code", 2: "Designing Data-Intensive Applications", 3: "Fluent Python"}

@app.get("/books/{book_id}")          # {book_id} is a path parameter
def get_book(book_id: int):           # the type hint converts "2" to 2
    return {"id": book_id, "title": BOOKS.get(book_id)}

@app.get("/books")                    # limit and search are query parameters
def list_books(limit: int = 10, search: str | None = None):
    titles = list(BOOKS.values())
    if search:
        titles = [t for t in titles if search.lower() in t.lower()]
    return {"books": titles[:limit]}
```

Raw HTTP with curl:

```bash
curl http://127.0.0.1:8000/books/2
# {"id":2,"title":"Designing Data-Intensive Applications"}

curl "http://127.0.0.1:8000/books?limit=2"
# {"books":["Clean Code","Designing Data-Intensive Applications"]}

curl "http://127.0.0.1:8000/books?search=python"
# {"books":["Fluent Python"]}

curl http://127.0.0.1:8000/books/abc
# {"detail":[{"type":"int_parsing","loc":["path","book_id"],"msg":"Input should be a valid integer, unable to parse string as an integer","input":"abc"}]}
```

The same with `httpx` (`params=` builds the query string for you):

```python
import httpx

response = httpx.get("http://127.0.0.1:8000/books", params={"search": "code", "limit": 5})
print(response.json())
# {'books': ['Clean Code']}
```

## 5. Which one to use

| Use | Example |
| --- | --- |
| Path: which single thing | `/books/2`, `/calls/CA123` |
| Query: how to filter or page a list | `/books?search=python&limit=10` |

## Revision bullets

- Route = method + path + function.
- Path parameter: `{name}` in the path, identifies one resource; required.
- Query parameter: any other argument; optional with a default; for filters and paging.
- Type hints convert and check; a bad value gets `422` automatically.
