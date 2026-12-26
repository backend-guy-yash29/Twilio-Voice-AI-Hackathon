# Day 3: FastAPI basics and one WebSocket

Goal (from `docs/LEARNING.md`): by the end you can write a working FastAPI app without looking anything up.

## The idea in five lines

- **FastAPI** turns Python functions into HTTP routes; **uvicorn** is the server that runs it.
- Type hints and **Pydantic** models read and validate path, query and body data; bad input gets `422`.
- Inside uses `await` → `async def`; inside blocks → plain `def`. Never block inside `async def`.
- `status_code=201` for creates, `raise HTTPException(404, ...)` for errors.
- A **WebSocket route** runs for the whole connection: `accept()`, loop of receive and send, `WebSocketDisconnect`. Twilio Conversation Relay connects to one for every call.

## Files, in reading order

1. [01-fastapi-and-uvicorn.md](01-fastapi-and-uvicorn.md): what FastAPI and uvicorn do, ASGI in one line, the first app.
2. [02-routes-and-parameters.md](02-routes-and-parameters.md): routes, path and query parameters.
3. [03-pydantic-models.md](03-pydantic-models.md): request and response models, validation errors.
4. [04-async-vs-def-routes.md](04-async-vs-def-routes.md): the one rule, and the blocking mistake.
5. [05-status-codes-and-errors.md](05-status-codes-and-errors.md): status codes and `HTTPException`.
6. [06-websocket-endpoint.md](06-websocket-endpoint.md): accept, receive, send, disconnect.
7. [07-testing.md](07-testing.md): `TestClient` for HTTP and WebSocket routes.
8. [08-conversation-relay-link.md](08-conversation-relay-link.md): where all of this sits in a Twilio call.
9. [quiz.md](quiz.md): six foundational questions, answers at the end.
10. [interview-questions.md](interview-questions.md): foundational questions with short answers.
11. [homework/](homework/README.md): the day's homework.

For later: [advanced.md](advanced.md) lists the deeper topics as bullets only (dependency injection, middleware, lifespan, auth, WebSocket auth, heartbeats, backpressure, workers, connection manager, and the harder interview questions).

Related: WebSocket theory (handshake, frames, vs polling and SSE) is in [Day 6, part 4](../day-06-communication-patterns/04-websockets.md). Streaming an LLM reply over the socket and stopping it on an interrupt is Day 4.

The examples use books and a word-count socket on purpose, so the homework's `/health`, `/echo` and `/ws` echo are left for you to write.

## One-line definitions

- **FastAPI:** Python framework that maps functions to HTTP and WebSocket routes.
- **uvicorn:** ASGI server that runs the app on a port.
- **ASGI:** the async standard between a Python server and app; allows WebSockets.
- **Path parameter:** `{name}` in the path; identifies one resource.
- **Query parameter:** `?key=value`; filters or pages a list.
- **Pydantic model:** a `BaseModel` class describing data; validates and converts it.
- **`response_model`:** limits the reply to that model's fields.
- **`HTTPException`:** raise it to reply with an error code and `{"detail": ...}`.
- **`TestClient`:** calls the app in memory for tests.
- **`WebSocketDisconnect`:** raised on receive when the client has closed.
