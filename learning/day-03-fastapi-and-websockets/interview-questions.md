# Day 3 interview questions: FastAPI and WebSockets

Foundational questions with short answers for revision. Gathered from FastAPI interview prep guides (Dec 2026); none of the guides read names a company, so there are no company tags here. Deeper questions are listed at the end of [advanced.md](advanced.md).

Tags: **[Common]** shows up across guides; **[Practice]** from one prep guide.

## FastAPI basics

- **"What is FastAPI, and why is it popular?"** [Common]
  - A Python framework for web APIs. It uses type hints and Pydantic to validate input, writes OpenAPI docs for you (`/docs`), and supports `async def`, so it's fast for I/O-heavy work like LLM calls.
- **"What is uvicorn / what is ASGI?"** [Common]
  - uvicorn is the ASGI server that runs a FastAPI app. ASGI is the async standard between server and app; it allows async routes and WebSockets, which the older WSGI can't do.
- **"FastAPI vs Flask?"** [Common]
  - Flask is WSGI, sync by default, with no built-in validation or docs. FastAPI is ASGI, async-ready, with validation and docs from type hints.
- **"How do you define a route?"** [Common]
  - A decorator with the method and path on a function: `@app.get("/books/{book_id}")`. The return value becomes JSON.
- **"Path vs query parameters?"** [Common]
  - Path (`/books/2`) identifies one resource and is required. Query (`?limit=10`) filters or pages and is usually optional with a default.
- **"What is the automatic API documentation?"** [Common]
  - FastAPI builds an OpenAPI schema from your routes and models, and serves Swagger UI at `/docs` and ReDoc at `/redoc`.

## Pydantic and validation

- **"What role does Pydantic play?"** [Common]
  - It defines the shape of request and response data, checks types and rules, and converts values. A model as a route argument means "read and validate the JSON body".
- **"How does request validation work?"** [Common]
  - FastAPI validates path, query and body against the type hints and models before calling your function. On failure it returns `422` with a list of errors and where each one is.
- **"What are response models, and why use them?"** [Common]
  - `response_model=` limits the reply to that model's fields, so internal or secret fields never leak, and it documents the reply shape.

## Status codes and errors

- **"How do you set a custom status code?"** [Practice]
  - `status_code=201` on the decorator for success codes.
- **"How do you handle errors?"** [Common]
  - `raise HTTPException(status_code=404, detail="...")` for expected errors. FastAPI returns `{"detail": ...}` with that code. Unhandled exceptions become `500`.
- **"Which status codes should an API use?"** [Common]
  - 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401/403 for auth, 404 Not Found, 422 validation, 429 rate limited, 500 server error.

## Async in FastAPI

- **"What's the difference between async and sync endpoints?"** [Common]
  - `async def` runs on the event loop and should only `await` async libraries. Plain `def` runs in a thread pool, so blocking libraries are fine there.
- **"What happens when you use a blocking call in an async endpoint?"** [Common]
  - It holds the event loop, so every other request (and every WebSocket) waits until it finishes. Use an async library, or make the route plain `def`.

## WebSockets

- **"How does FastAPI support WebSockets, and how is that different from an HTTP endpoint?"** [Practice]
  - `@app.websocket(path)` with an `async def` handler. An HTTP route answers one request; a WebSocket handler runs for the whole connection: `accept()`, then a loop of receive and send, until `WebSocketDisconnect`.
- **"How do you detect that a WebSocket client disconnected?"** [Common]
  - The next `receive_*` raises `WebSocketDisconnect`; catch it to clean up.
- **"When would you use a WebSocket instead of HTTP?"** [Common]
  - When both sides need to send at any time over a long-lived connection: chat, live updates, voice agents. Comparison with polling and SSE: [Day 6, part 8](../day-06-communication-patterns/08-choosing-a-pattern.md).

## Testing

- **"How do you test FastAPI endpoints?"** [Common]
  - `TestClient(app)` with pytest: call routes in memory, assert on `status_code` and `json()`. `websocket_connect()` tests WebSocket routes.

## In AI engineering

- **"How would you serve an LLM feature with FastAPI?"** [Common]
  - An `async def` route with a Pydantic request model, the provider's async client with a timeout, a response model, and clear error codes. Streaming replies come later (Day 4).
- **"Why does a voice agent server use a WebSocket?"** [Common]
  - The caller can speak while the agent is replying, so both sides need to send at any moment over one connection for the whole call.

## Sources

- DataCamp, FastAPI interview questions: https://www.datacamp.com/blog/fastapi-interview-questions
- TechPrep, FastAPI interview questions: https://www.techprep.app/blog/fastapi-interview-questions
- Twilio, ConversationRelay WebSocket messages (for the voice agent answer): https://www.twilio.com/docs/voice/conversationrelay/websocket-messages
