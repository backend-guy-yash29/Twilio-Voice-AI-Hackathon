# Day 3, part 3: Pydantic models for request and response bodies

Goal: take a JSON body, validate it, and control exactly what goes back.

Back to the overview: [notes.md](notes.md). Previous: [02-routes-and-parameters.md](02-routes-and-parameters.md). Next: [04-async-vs-def-routes.md](04-async-vs-def-routes.md).

## 1. The idea

- **Pydantic** checks data against a class you write. A class that inherits `BaseModel` lists the fields and their types.
- **Request model:** if a route argument's type is a Pydantic model, FastAPI reads the **JSON body** into it. Missing fields or wrong types get `422` before your code runs.
- `Field(...)` adds rules: `min_length=1`, `gt=0` (greater than 0), `max_length`, and so on.
- **Response model:** `response_model=SomeModel` on the route shapes the reply. Only that model's fields are sent, so internal fields never leak.
- `model.model_dump()` turns a model into a plain dict.

## 2. Where it's used

- Every POST or PUT body: sign-up forms, a chat message, an order.
- LLM work: checking a model's JSON output or a tool call's arguments before you use them.
- Response models keep secrets and internal fields (password hashes, notes, keys) out of replies.

## 3. Code

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class BookIn(BaseModel):                  # what the client sends
    title: str = Field(min_length=1)
    pages: int = Field(gt=0)
    tags: list[str] = []                  # optional, defaults to an empty list

class BookOut(BaseModel):                 # what the client gets back
    id: int
    title: str
    pages: int

@app.post("/books", response_model=BookOut)
def create_book(book: BookIn):            # a Pydantic parameter = read the JSON body
    saved = {"id": 7, **book.model_dump(), "internal_note": "not for clients"}
    return saved                          # response_model drops tags and internal_note
```

Raw HTTP with curl (`-d` is the JSON body):

```bash
curl -X POST http://127.0.0.1:8000/books \
  -H "Content-Type: application/json" \
  -d '{"title": "Fluent Python", "pages": 1000, "tags": ["python"]}'
# {"id":7,"title":"Fluent Python","pages":1000}

curl -X POST http://127.0.0.1:8000/books \
  -H "Content-Type: application/json" \
  -d '{"title": "", "pages": -5}'
# {"detail":[{"type":"string_too_short","loc":["body","title"],"msg":"String should have at least 1 character","input":"","ctx":{"min_length":1}},{"type":"greater_than","loc":["body","pages"],"msg":"Input should be greater than 0","input":-5,"ctx":{"gt":0}}]}
```

The same with `httpx` (`json=` sends the body and sets the header):

```python
import httpx

response = httpx.post("http://127.0.0.1:8000/books", json={"title": "Fluent Python", "pages": 1000})
print(response.status_code, response.json())
# 200 {'id': 7, 'title': 'Fluent Python', 'pages': 1000}
```

- The error lists **every** problem, and `loc` says where each one is (`body` → `title`).

## Revision bullets

- `BaseModel` class = the shape of the data; types are checked and converted.
- Model as a route argument = JSON body; invalid body = `422` with a list of errors.
- `Field()` adds rules like `min_length`, `gt`.
- `response_model` = only those fields go out; keeps internals private.
- `model_dump()` = model to dict.
