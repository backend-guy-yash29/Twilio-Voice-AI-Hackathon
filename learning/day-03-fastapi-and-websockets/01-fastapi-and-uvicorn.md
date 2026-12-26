# Day 3, part 1: What FastAPI is, and your first app

Goal: know what FastAPI and uvicorn each do, and run a one-route app.

Back to the overview: [notes.md](notes.md). Next: [02-routes-and-parameters.md](02-routes-and-parameters.md).

## 1. The idea

- **FastAPI** is a Python framework for building web APIs: you write functions, FastAPI turns them into URLs that answer HTTP requests with JSON.
- It reads your **type hints** to check incoming data and convert it (built on **Pydantic**, part 3).
- It writes **API docs for you**: open `/docs` in the browser for a page where you can try every route.
- It supports **`async def`** routes (Day 2), so one server can keep many slow calls going at once.
- **uvicorn** is the **server** that runs your app: it listens on a port, takes raw HTTP or WebSocket traffic and hands each request to FastAPI.
- **ASGI** in one line: the standard way an async Python server (uvicorn) talks to an async app (FastAPI). Its older sync cousin, WSGI, is what Flask and classic Django use, and it can't do WebSockets.

## 2. Where it's used

- Serving LLM features: a `/chat` or `/summarize` route that calls a model.
- Backends for apps, internal tools and microservices.
- Webhook receivers and WebSocket servers, like the one Twilio connects to in this project.

## 3. Your first app

- `app = FastAPI()` creates the app.
- `@app.get("/")` says "when a GET request comes to `/`, run this function".
- Whatever the function returns (a dict here) is sent back as JSON.

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Hello from FastAPI"}
```

Run it (the `main:app` part means "file `main.py`, variable `app`"; `--reload` restarts on every save):

```bash
pip install fastapi uvicorn
uvicorn main:app --reload
# INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

## 4. Calling it

Raw HTTP with curl:

```bash
curl http://127.0.0.1:8000/
# {"message":"Hello from FastAPI"}
```

The same call from Python with `httpx`:

```python
import httpx

response = httpx.get("http://127.0.0.1:8000/")
print(response.status_code, response.json())
# 200 {'message': 'Hello from FastAPI'}
```

- Open `http://127.0.0.1:8000/docs` for the auto-generated docs page.

## Revision bullets

- FastAPI = framework (your routes); uvicorn = server (the port and the traffic). You need both.
- ASGI = async server-to-app standard; it allows `async def` and WebSockets.
- `@app.get(path)` maps a URL to a function; a returned dict becomes JSON.
- Run with `uvicorn main:app --reload`; free docs at `/docs`.
