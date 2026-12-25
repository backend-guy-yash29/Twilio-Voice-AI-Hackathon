# Day 7, part 1: What an API is, and the main styles

Before designing APIs, pin down what one is and why the design matters so much: an API is a promise other people build on, and promises are hard to change.

Back to the overview: [notes.md](notes.md). Next: [02-rest-fundamentals.md](02-rest-fundamentals.md). Prerequisite: Day 6 part 1 (HTTP request and response) in [../day-06-communication-patterns/01-networking-foundations.md](../day-06-communication-patterns/01-networking-foundations.md).

## 1. The idea

- An **API** (Application Programming Interface) is the agreed way one piece of software asks another to do something. It defines **what you can ask for, how to ask, and what you get back**, and hides **how** it's done.
- It's a **contract**: the provider promises "send me this, I'll return that"; the consumer builds on that promise. As long as the contract holds, either side can change its insides freely.
- Everyday analogy: a restaurant menu. You order from the menu (the interface); you don't walk into the kitchen (the implementation). The kitchen can change cooks or ovens without changing the menu.
- Kinds of API you already use:
  - **Library API**: functions and classes in your language (`json.loads`, the `anthropic` SDK's `messages.create`). The contract is the function signature.
  - **OS API**: system calls (`open`, `socket`) that programs use to ask the operating system for things.
  - **Web API**: requests over the network, usually HTTP (Twilio's REST API, the LLM APIs, your FastAPI app). The contract is method + URL + request and response shapes + status codes. When people say "API design" in backend interviews, they mean this.
- An SDK (like `twilio` or `anthropic` in Python) is a **library API wrapped around a web API**: it builds the HTTP requests for you. That's why the notes show raw HTTP and the SDK side by side.

```python
# Two kinds of API for the same capability

# 1) A library API: a function signature is the contract
def lookup_order(order_id: str) -> dict:
    """Return the order's status. Raises KeyError if unknown."""
    return {"id": order_id, "status": "shipped"}

print(lookup_order("A17"))
# {'id': 'A17', 'status': 'shipped'}

# 2) A web API: an HTTP method + path + JSON shape is the contract
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel

class Order(BaseModel):
    id: str
    status: str

app = FastAPI(title="Orders API", version="1.0.0")

@app.get("/orders/{order_id}", response_model=Order)
def get_order(order_id: str):
    return lookup_order(order_id)

client = TestClient(app)
print(client.get("/orders/A17").json())
# {'id': 'A17', 'status': 'shipped'}
spec = app.openapi()                       # the machine-readable contract, generated for you
print(list(spec["paths"]), spec["paths"]["/orders/{order_id}"]["get"]["responses"].keys())
# ['/orders/{order_id}'] dict_keys(['200', '422'])
```

## 2. Why API design matters more than most code

- **Hard to change**: once others depend on a field name or a status code, changing it breaks them. Internal code can be refactored any time; a public API is effectively permanent (Twilio still serves `/2010-04-01/` in its URLs).
- **It's the product** for developer platforms: Stripe and Twilio won customers largely on clear, predictable APIs.
- **It sets the system's boundaries**: in system design, the API is the first concrete thing you draw. It forces decisions about what each service owns.
- **For agents it's doubly important**: an LLM tool is an API the model calls. Clear names, small inputs, predictable errors and idempotent operations make tools the model uses correctly (Day "Designing good tools" in the plan builds on this file).

## 3. What makes an API good (the checklist the rest of this folder fills in)

- **Predictable**: consistent naming, shapes and status codes; a developer can guess the next endpoint.
- **Hard to misuse**: validation with clear errors; safe retries (idempotency, part 3).
- **Evolvable**: can add features without breaking existing clients (versioning, part 4).
- **Secure**: authentication and authorization on every call (parts 5 to 7); limits against abuse (part 8).
- **Efficient**: pagination, filtering, caching (part 4); the right style for the traffic (part 9).
- **Documented**: a machine-readable spec (OpenAPI) plus examples.

## 4. The main styles of web API, in one view

These get their own files later; here is just enough to place them.

- **REST** (part 2): model the domain as **resources** with URLs (`/calls/CA123`) and act on them with standard **HTTP methods** (GET, POST, PATCH, DELETE). JSON over HTTP. The default for public and most internal APIs.
- **GraphQL** (part 9): **one endpoint**; the client sends a query describing exactly which fields it wants, across related objects, and gets exactly that back. Popular for frontends with many screens.
- **gRPC** (part 9): call **remote functions** defined in a schema (`.proto`), with binary Protocol Buffers over HTTP/2, generated clients, and streaming. Popular between internal services.
- **Others you'll meet**: **SOAP** (older XML-based enterprise style), **RPC over JSON** (JSON-RPC: MCP uses it), **event-driven APIs** (webhooks, queues: Day 6), **WebSocket APIs** (Conversation Relay: Day 6 part 4).

| | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| Shape | Resources + HTTP methods | One endpoint, client-written queries | Remote procedures from a schema |
| Format | JSON (usually) | JSON | Protocol Buffers (binary) |
| Transport | HTTP/1.1 or 2 | HTTP (usually POST) | HTTP/2 |
| Contract | OpenAPI (optional) | Schema (required) | `.proto` (required) |
| Best at | Public APIs, CRUD, caching | Flexible reads for varied clients | Fast internal service calls, streaming |

## 5. In the voice agent

- Twilio's **REST API** (start or update calls, send SMS) and its **webhooks** (Day 6 part 5) are the API you consume.
- The LLM provider's **Messages / Chat API** is a REST-style API with streaming over SSE.
- Your **own endpoints**: `/voice` (TwiML for Twilio), `/relay` (the WebSocket), `/status` (callbacks), and the **tools** the agent calls (check a booking, create a ticket). Designing those tool APIs well is what makes the agent reliable.

## Quick revision

- API = a contract for how software asks other software for things; hides the implementation.
- Library, OS and web APIs; an SDK wraps a web API in a library.
- Public APIs are near-permanent: design for predictability, safety, evolution, security, efficiency and docs.
- Styles: REST (resources + methods), GraphQL (client-chosen fields, one endpoint), gRPC (binary RPC over HTTP/2), plus event and WebSocket APIs.
