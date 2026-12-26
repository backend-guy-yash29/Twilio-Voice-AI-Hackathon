# Day 3: Advanced topics (for later)

Bullets only, no explanations. Not needed for the first pass. Come back when a build, a bug or an interview needs them. Several are already on the plan for the FastAPI depth days.

## App structure

- `APIRouter`, `include_router`, prefixes and tags
- Project layout: routers, schemas, services, settings
- Settings from environment variables (`pydantic-settings`)
- Lifespan events (`lifespan=` context manager): open and close shared clients, DB pools
- Shared `httpx.AsyncClient` / LLM client per app, not per request
- `app.state`, `request.app.state`

## Requests and responses

- Dependency injection: `Depends`, sub-dependencies, `yield` dependencies for cleanup
- `Annotated[...]` style for parameters and dependencies
- `Header`, `Cookie`, `Form`, `File`, `UploadFile`
- `Query` / `Path` / `Body` validation (`ge`, `le`, `pattern`, aliases)
- Nested models, `Literal`, enums, discriminated unions
- Pydantic validators (`field_validator`, `model_validator`), `model_config`
- `response_model_exclude_none`, `response_model_exclude_unset`
- Response classes: `JSONResponse`, `PlainTextResponse`, `StreamingResponse`, `FileResponse`, `RedirectResponse`
- SSE with `StreamingResponse` (`text/event-stream`)
- Custom exception handlers (`@app.exception_handler`), overriding the 422 format
- `BackgroundTasks` vs a real job queue

## Middleware and security

- Middleware (`@app.middleware("http")`, pure ASGI middleware)
- Request ID, timing and logging middleware
- CORS (`CORSMiddleware`)
- `TrustedHostMiddleware`, `GZipMiddleware`
- Auth: API key header, OAuth2 password flow, JWT bearer, `Security` scopes
- Verifying Twilio's request signature (`X-Twilio-Signature`) on webhooks
- Rate limiting

## Async and performance

- How plain `def` routes run (`anyio` thread pool, default size, `run_in_threadpool`)
- CPU-bound work: process pool, task queues
- `uvicorn` workers, `gunicorn` with uvicorn workers, `--workers`
- Event loop choices (`uvloop`), `httptools`
- Async DB drivers and connection pools (`asyncpg`, SQLAlchemy async)
- Timeouts on every outbound call

## WebSockets, deeper

- WebSocket auth: token in query string or header at the handshake, `close(code=1008)`
- Close codes and reasons, `websocket.close()`
- `receive()` raw messages, `receive_bytes`, `iter_text()` / `iter_json()`
- Subprotocols (`accept(subprotocol=...)`)
- Heartbeats / ping-pong, idle timeouts (`--ws-ping-interval`, `--ws-ping-timeout`)
- Reading and writing at the same time: separate receive loop and send task
- Backpressure: slow clients, bounded `asyncio.Queue`
- Connection manager: tracking active sockets, broadcast
- Multiple workers or servers: sticky sessions, pub/sub (Redis) for broadcast
- Graceful shutdown with open sockets
- Proxies and load balancers in front of WebSockets (Upgrade headers, timeouts)

## Testing, deeper

- `app.dependency_overrides` to swap real services for fakes
- pytest fixtures for the client and test data
- Async tests with `httpx.AsyncClient` + `ASGITransport`, `pytest-asyncio` / `anyio`
- `TestClient` with lifespan (`with TestClient(app) as client:`)
- Mocking outbound HTTP (`respx`) and LLM calls
- Contract tests against the OpenAPI schema

## Deployment

- Docker image for a FastAPI app
- Reverse proxy (nginx, Caddy), TLS termination, `--proxy-headers`
- Health and readiness checks
- Observability: structured logs, metrics, tracing (OpenTelemetry)

## Deeper interview questions to come back to

- How does dependency injection work inside FastAPI?
- How does FastAPI decide where a parameter comes from (path, query, body)?
- What happens step by step when a request hits a uvicorn + FastAPI app?
- How would you scale a WebSocket service to 10,000 concurrent connections?
- How do you broadcast to clients connected to different server processes?
- How do you handle a slow WebSocket client without running out of memory?
- How would you authenticate a WebSocket connection?
- Your async endpoint blocks unexpectedly under load: how do you find the cause?
- FastAPI vs Flask vs Django: when would you pick each?
