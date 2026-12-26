# Day 3, part 7: Testing with `TestClient`

Goal: test HTTP routes and a WebSocket route without starting a server.

Back to the overview: [notes.md](notes.md). Previous: [06-websocket-endpoint.md](06-websocket-endpoint.md). Next: [08-conversation-relay-link.md](08-conversation-relay-link.md).

## 1. The idea

- `TestClient(app)` calls your app **directly in memory**. No uvicorn, no port, no network.
- It has the same methods as `httpx`: `client.get(...)`, `client.post(..., json=...)`, and the response has `.status_code` and `.json()`.
- For WebSockets: `with client.websocket_connect("/path") as ws:` then `ws.send_text()`, `ws.receive_json()` and so on. Leaving the `with` block closes the socket.
- Write tests as `test_*` functions with `assert`, and run them with **pytest**.
- Test the happy path **and** the errors: the 404, the 422.

## 2. Where it's used

- Every real service has tests like these, run on every change (CI).
- Interviews: "how would you test this endpoint?" is a common follow-up to a live-coding API question.
- In this project: you can test the Conversation Relay handler by sending fake Twilio messages (part 8), long before a real call.

## 3. Code

The app under test, `books_app.py` (routes from parts 5 and 6):

```python
from fastapi import FastAPI, HTTPException, WebSocket, WebSocketDisconnect
from pydantic import BaseModel

app = FastAPI()
BOOKS = {1: "Clean Code"}

class BookIn(BaseModel):
    title: str

@app.get("/books/{book_id}")
def get_book(book_id: int):
    if book_id not in BOOKS:
        raise HTTPException(status_code=404, detail="Book not found")
    return {"id": book_id, "title": BOOKS[book_id]}

@app.post("/books", status_code=201)
def create_book(book: BookIn):
    new_id = max(BOOKS) + 1
    BOOKS[new_id] = book.title
    return {"id": new_id, "title": book.title}

@app.websocket("/ws/word-count")
async def word_count(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            text = await websocket.receive_text()
            await websocket.send_json({"text": text, "words": len(text.split())})
    except WebSocketDisconnect:
        pass
```

The tests, `test_books.py`:

```python
from fastapi.testclient import TestClient
from books_app import app

client = TestClient(app)              # calls the app directly, no server needed

def test_get_book():
    response = client.get("/books/1")
    assert response.status_code == 200
    assert response.json() == {"id": 1, "title": "Clean Code"}

def test_missing_book_is_404():
    response = client.get("/books/99")
    assert response.status_code == 404
    assert response.json() == {"detail": "Book not found"}

def test_create_book():
    response = client.post("/books", json={"title": "Fluent Python"})
    assert response.status_code == 201
    assert response.json()["title"] == "Fluent Python"

def test_bad_body_is_422():
    response = client.post("/books", json={})        # title missing
    assert response.status_code == 422

def test_word_count_websocket():
    with client.websocket_connect("/ws/word-count") as ws:
        ws.send_text("hello there")
        assert ws.receive_json() == {"text": "hello there", "words": 2}
```

```bash
pip install pytest httpx
pytest -q test_books.py
# .....
# 5 passed, 1 warning in 0.21s
```

- `TestClient` needs `httpx` installed. The `1 warning` is a Starlette deprecation notice about using `httpx` with `TestClient`; the tests still run.

## Revision bullets

- `TestClient(app)`: in-memory calls, no server.
- `client.get/post(...)` → `.status_code`, `.json()`.
- `client.websocket_connect(path)` → `send_*` / `receive_*` inside a `with` block.
- Test success and failure codes; run with `pytest`.
