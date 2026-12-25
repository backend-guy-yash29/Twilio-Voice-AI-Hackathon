# Day 7, part 9: GraphQL and gRPC (the foundations)

REST (part 2) is the default. Two other styles come up in interviews as "why not REST?": **GraphQL**, which lets the client choose exactly what data it gets, and **gRPC**, which makes calls between services fast and strongly typed. Neither is needed for the voice agent, so this file teaches what each is, how it works and when to pick it, then compares all three.

Back to the overview: [notes.md](notes.md). Previous: [08-rate-limiting.md](08-rate-limiting.md). Next: [10-choosing-and-voice-agent.md](10-choosing-and-voice-agent.md).

## Part A: GraphQL

### 1. The problem it solves

- With REST, the **server** decides the shape of each response. A mobile screen that shows a call, its agent's name and its last 3 notes needs `GET /calls/1`, `GET /agents/a1`, `GET /calls/1/notes?limit=3`:
  - **Under-fetching**: several round trips for one screen (painful on mobile networks).
  - **Over-fetching**: each response carries fields the screen doesn't use.
- Facebook built **GraphQL** (2012, open-sourced 2015) so the **client** describes exactly the data it needs, across related objects, in **one request**.

### 2. How it works

- A **schema** (strongly typed) describes every type, field and relationship: `type Call { id: ID!, minutes: Int, agent: Agent }`. It's the contract, and clients can query it (introspection) to get docs and autocomplete.
- Three operation types:
  - **Query**: read (`{ calls { id minutes agent { name } } }`).
  - **Mutation**: write (`mutation { createCall(to: "+1...") { id status } }`).
  - **Subscription**: server pushes updates, usually over a WebSocket (Day 6).
- **One endpoint** (`POST /graphql`) with a JSON body `{"query": "...", "variables": {...}}`. The response mirrors the query's shape: `{"data": {...}, "errors": [...]}`.
- **Resolvers**: one function per field that fetches its value. The server walks the query and calls the resolvers needed.

### 3. The N+1 problem (the classic follow-up)

- Listing 100 calls and asking for each call's `agent` runs the `agent` resolver **100 times**: 1 query for the calls + N queries for the agents.
- Fix: **DataLoader**: collect all the ids requested during one tick of the event loop, fetch them in **one batched query**, and de-duplicate. (REST has the same problem inside handlers; GraphQL just makes it easy to trigger from the client.)

```python
import strawberry
from strawberry.fastapi import GraphQLRouter
from fastapi import FastAPI
from fastapi.testclient import TestClient

AGENTS = {"support": {"name": "Support bot"}}
CALLS = [{"id": "c1", "agent": "support", "caller": "+1415", "minutes": 4},
         {"id": "c2", "agent": "support", "caller": "+1650", "minutes": 9}]
db_queries = {"n": 0}

def load_agent(agent_id):
    db_queries["n"] += 1                       # count trips to the "database"
    return AGENTS[agent_id]

@strawberry.type
class Agent:
    name: str

@strawberry.type
class Call:
    id: str
    caller: str
    minutes: int
    agent_id: strawberry.Private[str]

    @strawberry.field
    def agent(self) -> Agent:                  # resolver: runs once PER call -> N+1
        return Agent(**load_agent(self.agent_id))

@strawberry.type
class Query:
    @strawberry.field
    def calls(self) -> list[Call]:
        db_queries["n"] += 1
        return [Call(id=c["id"], caller=c["caller"], minutes=c["minutes"], agent_id=c["agent"]) for c in CALLS]

schema = strawberry.Schema(query=Query)
app = FastAPI()
app.include_router(GraphQLRouter(schema), prefix="/graphql")

c = TestClient(app)
# The client picks exactly the fields it wants, in one request
query = "{ calls { id minutes agent { name } } }"
r = c.post("/graphql", json={"query": query})
print(r.status_code, r.json())
# 200 {'data': {'calls': [{'id': 'c1', 'minutes': 4, 'agent': {'name': 'Support bot'}},
#                         {'id': 'c2', 'minutes': 9, 'agent': {'name': 'Support bot'}}]}}
print("db queries:", db_queries["n"])          # 1 for calls + 1 per call for its agent
# db queries: 3         <- N+1: grows with the number of calls

bad = c.post("/graphql", json={"query": "{ calls { id price } }"})
print(bad.status_code, bad.json()["errors"][0]["message"])
# 200 Cannot query field 'price' on type 'Call'.   <- this server reports errors in the body, with 200
```

The same query as a raw HTTP call; a GraphQL client library sends exactly this POST (not run here):

```bash
curl -X POST http://localhost:8000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "query($n: Int) { calls(first: $n) { id minutes agent { name } } }", "variables": {"n": 10}}'
```

With DataLoader, the agents for every call are fetched in one batch:

```python
import strawberry
from strawberry.dataloader import DataLoader

AGENTS = {"support": "Support bot", "sales": "Sales bot"}
CALLS = [("c1", "support"), ("c2", "support"), ("c3", "sales")]
db_queries = {"n": 0}

async def load_agents(ids: list[str]) -> list[str]:      # ONE query for all requested ids
    db_queries["n"] += 1
    return [AGENTS[i] for i in ids]

@strawberry.type
class Call:
    id: str
    agent_id: strawberry.Private[str]

    @strawberry.field
    async def agent_name(self, info: strawberry.Info) -> str:
        return await info.context["agent_loader"].load(self.agent_id)   # batched + de-duplicated

@strawberry.type
class Query:
    @strawberry.field
    def calls(self) -> list[Call]:
        db_queries["n"] += 1
        return [Call(id=i, agent_id=a) for i, a in CALLS]

schema = strawberry.Schema(query=Query)

import asyncio
async def main():
    result = await schema.execute("{ calls { id agentName } }",
                                  context_value={"agent_loader": DataLoader(load_fn=load_agents)})
    print(result.data)
    print("db queries:", db_queries["n"])
asyncio.run(main())
# {'calls': [{'id': 'c1', 'agentName': 'Support bot'}, {'id': 'c2', 'agentName': 'Support bot'}, {'id': 'c3', 'agentName': 'Sales bot'}]}
# db queries: 2         <- 1 for calls + 1 batched query for all agents, however many calls
```

### 4. GraphQL trade-offs

- Pros: exactly the data each screen needs; one round trip; strongly typed schema with great tooling; evolve by adding fields and deprecating old ones (usually no versions).
- Cons:
  - **HTTP caching is harder**: everything is a POST to one URL. Clients cache by object id instead (Apollo, Relay); persisted queries can turn queries into cacheable GETs.
  - **Expensive queries**: a client can ask for deeply nested data (`calls → agent → calls → agent ...`). Limit query **depth** and **complexity / cost**, add timeouts, or allow only pre-registered queries.
  - **Rate limiting by request count means little**; limit by query cost.
  - **Errors** often come back as 200 with an `errors` array, so monitoring must read the body.
  - **Authorization per field**, not per endpoint.
- Use it when: many different clients (web, iOS, Android, partners) need different shapes of deeply related data (GitHub's and Shopify's public APIs, Facebook). Often as a **gateway / BFF** that stitches several backend services together.

## Part B: gRPC

### 5. The problem it solves

- Inside a backend, services call each other millions of times. JSON over HTTP/1.1 is wordy (field names repeated in every message), parsed slowly, loosely typed, and needs a hand-written client in each language.
- Google's **gRPC** (open-sourced 2015) makes a remote call look like a local function call: **`stub.GetCall(request)`**, typed, compact and fast.

### 6. How it works

- **Protocol Buffers (protobuf)**: you define messages and services in a `.proto` file. Each field has a **number**; the binary encoding sends field numbers and values, not names, so messages are small and fast to parse.
- **Code generation**: `protoc` generates client **stubs** and server base classes for Python, Go, Java and more from the same `.proto`. Every service shares one exact contract.
- **HTTP/2** underneath (Day 6 part 1): many calls multiplexed on one connection, binary frames, header compression.
- **Four call types**:
  - **Unary**: one request, one response.
  - **Server streaming**: one request, a stream of responses (a transcript as it's produced).
  - **Client streaming**: a stream of requests, one response (upload audio chunks, get a transcription).
  - **Bidirectional streaming**: both sides stream at once (live speech recognition; many speech-to-text APIs offer this).
- **Deadlines**: every call carries a deadline that propagates to downstream calls, and cancellation flows through. **Status codes** of its own: `OK`, `NOT_FOUND`, `INVALID_ARGUMENT`, `DEADLINE_EXCEEDED`, `UNAVAILABLE`, `RESOURCE_EXHAUSTED` (rate limited), `UNAUTHENTICATED`, `PERMISSION_DENIED`.
- **Schema evolution**: never reuse or change a field's number; add new fields with new numbers; mark removed ones `reserved`. Old and new clients keep working.

```protobuf
syntax = "proto3";

package calls.v1;

service CallService {
  rpc GetCall (GetCallRequest) returns (Call);                       // unary
  rpc StreamTranscript (GetCallRequest) returns (stream TranscriptLine);  // server streaming
}

message GetCallRequest {
  string call_id = 1;          // field NUMBERS, not names, go on the wire
}

message Call {
  string call_id = 1;
  string status = 2;
  int32 duration_seconds = 3;
}

message TranscriptLine {
  string speaker = 1;
  string text = 2;
}
```

Generate the code with `python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. calls.proto` (package `grpcio-tools`), then a server and the generated client:

```python
import json
from concurrent import futures
import grpc
import calls_pb2, calls_pb2_grpc      # generated by: python -m grpc_tools.protoc ... calls.proto

class CallService(calls_pb2_grpc.CallServiceServicer):
    def GetCall(self, request, context):
        if request.call_id != "CA123":
            context.abort(grpc.StatusCode.NOT_FOUND, "no such call")
        return calls_pb2.Call(call_id="CA123", status="completed", duration_seconds=245)

    def StreamTranscript(self, request, context):
        for speaker, text in [("caller", "I need to move my booking"), ("agent", "Sure, to which day?")]:
            yield calls_pb2.TranscriptLine(speaker=speaker, text=text)

server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
calls_pb2_grpc.add_CallServiceServicer_to_server(CallService(), server)
server.add_insecure_port("127.0.0.1:50051")
server.start()

with grpc.insecure_channel("127.0.0.1:50051") as channel:
    stub = calls_pb2_grpc.CallServiceStub(channel)          # generated client: feels like a local call
    call = stub.GetCall(calls_pb2.GetCallRequest(call_id="CA123"), timeout=2)   # deadline: 2 s
    print(call.status, call.duration_seconds)
    for line in stub.StreamTranscript(calls_pb2.GetCallRequest(call_id="CA123")):
        print(f"{line.speaker}: {line.text}")
    try:
        stub.GetCall(calls_pb2.GetCallRequest(call_id="nope"), timeout=2)
    except grpc.RpcError as e:
        print(e.code(), e.details())

binary = call.SerializeToString()
as_json = json.dumps({"call_id": "CA123", "status": "completed", "duration_seconds": 245}).encode()
print(len(binary), "bytes as protobuf vs", len(as_json), "bytes as JSON")
print(binary)
server.stop(0)
# completed 245
# caller: I need to move my booking
# agent: Sure, to which day?
# StatusCode.NOT_FOUND no such call
# 21 bytes as protobuf vs 68 bytes as JSON
# b'\n\x05CA123\x12\tcompleted\x18\xf5\x01'    <- field number + type, then the value; no field names
```

The "raw" way to call a gRPC service, with no generated code, is a tool like `grpcurl` that reads the `.proto` (not run here):

```bash
grpcurl -plaintext -proto calls.proto -d '{"call_id": "CA123"}' \
  127.0.0.1:50051 calls.v1.CallService/GetCall
# { "callId": "CA123", "status": "completed", "durationSeconds": 245 }
```

### 7. gRPC trade-offs

- Pros: small, fast binary messages; strict typed contract and generated clients; streaming in all directions; deadlines and cancellation built in; HTTP/2 multiplexing.
- Cons:
  - **Browsers can't call it directly** (they don't expose HTTP/2 framing control); needs **gRPC-Web** and a proxy, or a REST/JSON gateway (`grpc-gateway`).
  - **Not human-readable**: no `curl` and eyeball; needs tooling.
  - **Load balancing**: one long-lived HTTP/2 connection carries every call, so a plain L4 load balancer pins all traffic to one backend. Needs L7 (request-level) balancing (Envoy, a service mesh) or client-side balancing.
  - Stricter coupling: both sides need the `.proto`.
- Use it when: **internal service-to-service** calls with high volume or strict latency, polyglot microservices, streaming between services (Google, Netflix and many companies' internal traffic, Kubernetes components, many ML model-serving systems).

## Part C: REST vs GraphQL vs gRPC

| | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| Model | Resources + HTTP methods | Typed graph, client-written queries | Remote procedures |
| Endpoint | Many URLs | One (`/graphql`) | One per method (`/package.Service/Method`) |
| Payload | JSON, readable | JSON, exactly what was asked | Protobuf, binary, compact |
| Transport | HTTP/1.1 or 2 | HTTP (usually POST) | HTTP/2 only |
| Contract | OpenAPI, optional | Schema, required | `.proto`, required + codegen |
| Streaming | Via SSE / WebSocket alongside | Subscriptions (WebSocket) | Native, four modes |
| HTTP caching | Easy (GET + ETag + CDN) | Hard (POST) | None at HTTP level |
| Browser support | Native | Native | Needs gRPC-Web proxy |
| Versioning | `/v1`, headers | Add fields, deprecate | Field numbers, add-only |
| Best for | Public APIs, CRUD, webhooks | Varied clients needing different shapes | Internal high-throughput services, streaming |

- A common real architecture uses all three: **REST** (or GraphQL) at the edge for browsers, mobile and partners; **gRPC** between internal services; **webhooks** and **queues** for events.
- Interview answer pattern: *"Public partner API: REST, for reach, caching and simplicity. Our mobile app with many screens: maybe GraphQL as a BFF. Between internal services: gRPC for speed and typed contracts. I'd only add GraphQL or gRPC when there's a concrete need."*

## Quick revision

- GraphQL: client-chosen fields, one endpoint, typed schema, queries / mutations / subscriptions, resolvers; fixes over- and under-fetching; N+1 → DataLoader; caching, cost limits and per-field auth are the hard parts.
- gRPC: protobuf + codegen + HTTP/2; unary, server, client, bidirectional streaming; deadlines, status codes; field numbers for evolution; no direct browser support; needs L7 load balancing.
- REST stays the default for public APIs; gRPC for internal speed; GraphQL for varied clients.
