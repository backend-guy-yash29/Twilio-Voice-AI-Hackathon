# Learning track

Yash studies one concept a day, Dec 21 to Jan 31, and writes a small homework for each by hand. The full plan, with each day's concept, goal and homework, is in the study plan:

https://claude.ai/artifact/XDmNyE2L85UHiHbEaCpyNN

The Doc and this file are kept in sync: when the plan changes in the Doc, this file is updated to match. Claude Code can't open the Doc, so **this file is what Claude Code uses to check homework**. Each day's task is in the Day by day section below.

## Weekly rhythm

- **Monday to Thursday:** learning only.
- **Friday night:** the build, using that week's concepts (see `docs/PROJECT.md`).
- **Saturday and Sunday:** long study mornings of 3 to 4 hours. Each Sunday opens with 30 minutes of recall on the week.
- **Holidays:** Christmas and weekends. Jan 1 is an office day, so Build 2 runs after office.
- Slipped work moves to the next weekday, never into a free evening.

## Daily slots

- **5:45 to 7:00 AM:** agentic AI study.
- **Office gaps (30 to 50 min, when the day allows):** the day's hand-written homework.
- Other times of day belong to other tracks and are not part of this plan.

## Normal and deep days

- **Normal days** (hackathon weeks, Dec 21 to Jan 15): about 1 hour.
- **Deep days:** 1.5 hours. Every weekday from Jan 18, plus decorators and generators (Jan 2) and the GIL (Jan 29).
- **Deep day layout:** 20 min first principles, 30 min deep dive with a small experiment, 10 min break, 30 min interview drill out loud with no notes.

## Which week feeds which build

| Week | Concepts | Feeds |
| --- | --- | --- |
| Dec 21 to 27 | LLM API and tool calling, async Python, FastAPI and WebSockets, streaming and interruptions | Build 1 (Dec 25); weekend FastAPI depth feeds Build 2 |
| Dec 28 to Jan 3 | Spec and session state, designing tools, latency, tokens and cost, evals basics | Build 2 (Jan 1); weekend decorators, generators, evals and token budget feed Build 3 |
| Jan 4 to 10 | Memory, guardrails, timeouts, retries and fallbacks, observability | Build 3 (Jan 8); weekend Docker and LLM judges feed Build 4 |
| Jan 11 to 17 | Prompting for agents, reasoning patterns, workflows vs agents, explaining an agent end to end | Build 4 (Jan 15); weekend starts RAG |
| Jan 18 to 24 | RAG in depth, multi-agent, LangGraph, MCP and harnesses | Interview prep |
| Jan 25 to 31 | Core Python | Interview prep |

## Mock interviews

Sat Jan 23 (agents and RAG) and Sat Jan 30 (core Python). When asked to run one, act as a senior engineer experienced in agentic AI systems and push follow-up questions.

## Day by day

### Week 1: Dec 21 to 27

#### Mon Dec 21: LLM API basics and tool calling

Messages, roles, the system prompt, tool definitions and the tool use loop. Interviews ask how tool calling works end to end and how you check tool inputs. Every agent turn in your voice agent is this loop.

**Goal:** By the end you can explain the tool use loop and write one from memory.

**Homework:** Write a script that sends one question to the Claude API with a `get_time` tool, runs the tool when the model asks, and loops until a final answer.

#### Tue Dec 22: Async Python

The event loop, coroutines, `await`, `gather`, tasks and timeouts. Interviews ask async vs threads and what blocks the loop. Every LLM call and WebSocket message in the build is async.

**Goal:** By the end you can say when async helps and spot code that blocks the loop.

**Homework:** Write three fake API calls with `asyncio.sleep`, run them together with `gather` and a 2 second timeout each, and print the total time.

#### Wed Dec 23: FastAPI basics and one WebSocket

Routes, Pydantic request models, uvicorn and a WebSocket endpoint. Interviews often ask you to write a small API live. Conversation Relay talks to your server over this WebSocket.

**Goal:** By the end you can write a working FastAPI app without looking anything up.

**Homework:** Write an app with `GET /health`, `POST /echo` that takes a Pydantic model, and a `/ws` WebSocket that echoes each message back.

#### Thu Dec 24: Streaming and interruptions

Streaming tokens from the LLM, async generators, and cancelling a reply when the caller talks over it. Interviews ask how you cut time to first word in a voice agent.

**Goal:** By the end you can stream a reply and stop it cleanly midway.

**Homework:** Write an async generator that yields words with a delay, and a consumer task that stops as soon as an `asyncio.Event` called interrupt is set.

#### Fri Dec 25: Build 1, first live call

**This week:** LLM API and tool calling, async Python, FastAPI and WebSockets, streaming and interruptions.

**Build:** A Twilio number calls your FastAPI server through Conversation Relay. The agent streams an LLM reply back and stops when the caller talks over it.

#### Sat Dec 26: FastAPI in depth, part 1

Path and query parameters, request and response models, validation errors, status codes and async endpoints. Interviews ask you to design and code a small REST API.

**Goal:** By the end you can build a clean CRUD API with correct status codes.

**Homework:** Write an in-memory notes API with create, read, list, update and delete, response models, and a 404 for a missing note.

#### Sun Dec 27: FastAPI in depth, part 2, and pick the idea

Starts with 30 minutes of recall on the week. Then dependency injection, middleware, error handlers, project structure and testing. Interviews ask how you structure and test a real service. The session ends with picking your developer-focused project idea.

**Goal:** By the end you can structure a FastAPI service and test it.

**Homework:** Add to the notes API a dependency that checks an API key header, a middleware that logs request time, a custom error handler and two pytest tests.

### Week 2: Dec 28 to Jan 3

#### Mon Dec 28: One-page spec and session state

Writing the spec for your idea, and keeping per-call state keyed by the call. Interviews ask where agent state lives and what happens when a server restarts mid-call.

**Goal:** By the end you have the spec written and a state model for one call.

**Homework:** Write a `CallSession` Pydantic model and an in-memory store keyed by call ID with create, get, update and end.

#### Tue Dec 29: Designing good tools

Tool names, descriptions, JSON schemas, argument validation and error messages the model can recover from. Interviews ask how you stop a model from calling tools wrongly.

**Goal:** By the end you can write tool definitions a model uses correctly on the first try.

**Homework:** Write two tool schemas for your idea and a dispatcher that validates arguments with Pydantic and returns a clear error string on bad input.

#### Wed Dec 30: Latency, tokens and cost

Time to first token, total latency, input and output tokens, caching and model choice. Interviews ask how you would make a voice agent faster and cheaper.

**Goal:** By the end you can measure where a call’s time and money go.

**Homework:** Write a helper that records time to first token and total time for a streamed reply, and computes cost from the token counts it returns.

#### Thu Dec 31: Evals basics

Test cases, expected behaviour, pass rates and regression checks for an agent. Interviews ask how you know a prompt change made the agent better, not worse.

**Goal:** By the end you can write a small eval set and run it.

**Homework:** Write 10 test cases for your agent as data, and a runner that scores each pass or fail with simple checks and prints the pass rate.

#### Fri Jan 1: Build 2, the agent does real work

**This week:** the spec and session state, designing good tools, latency, tokens and cost, evals basics.

**Build:** After office, wire your idea’s tools into the call, keep state through the call, and run the first scripted test calls.

#### Sat Jan 2: Decorators and generators (deep)

Functions as objects, decorators with arguments, `functools.wraps`, generators, `yield` and lazy evaluation. Interviews ask you to write a decorator live. Retries and streaming both lean on these.

**Goal:** By the end you can write a decorator with arguments and a generator from memory.

**Homework:** Write a `retry(times, delay)` decorator that works on async functions, and a generator that yields a list in batches of n.

#### Sun Jan 3: Evals in depth, context management and token budget

Starts with 30 minutes of recall on the week. Then eval design beyond pass or fail, and how to keep a long call inside the context window. Interviews ask what you drop when the history gets too long.

**Goal:** By the end you can keep a long conversation under a token budget without losing what matters.

**Homework:** Write a function that trims a message history to a token budget, keeping the system prompt and latest turns, with a summary line for what was dropped.

### Week 3: Jan 4 to 10

#### Mon Jan 4: Short and long term memory

The conversation buffer, summaries, and facts saved across calls. Interviews ask what an agent should remember, where it is stored and how it is recalled. Your agent loads a caller’s memory at call start.

**Goal:** By the end you can design memory for an agent and say what goes where.

**Homework:** Write a small SQLite store that saves facts per caller number, and loads the 5 newest into the system prompt when a call starts.

#### Tue Jan 5: Guardrails and safety

Input checks, output checks, prompt injection, allowed actions and spend limits. Interviews ask how you stop an agent doing something harmful or expensive.

**Goal:** By the end you can name the checks a voice agent needs and where each sits.

**Homework:** Write an input check that blocks card numbers by pattern, an output check that rejects tool calls outside an allowlist, and a per-call spend counter.

#### Wed Jan 6: Timeouts, retries and fallbacks

Timeouts, exponential backoff with jitter, which errors to retry, and a fallback answer. Interviews ask what your agent does when the LLM API is slow or down.

**Goal:** By the end you can make any LLM or tool call fail safely.

**Homework:** Write an async wrapper with a timeout, backoff with jitter, a retry cap, and a spoken fallback line after the last failure.

#### Thu Jan 7: Observability and tracing

Structured logs, a trace per call, spans for LLM and tool calls, and the metrics worth watching. Interviews ask how you would debug one bad call in production.

**Goal:** By the end you can trace a single call from first word to hang up.

**Homework:** Write JSON logging with a trace ID per call and timed spans around an LLM call and a tool call.

#### Fri Jan 8: Build 3, reliable on long calls

**This week:** short and long term memory, guardrails and safety, timeouts, retries and fallbacks, observability and tracing.

**Build:** Memory across calls, guardrails and spend limits, retries, and tracing on every call.

#### Sat Jan 9: Docker and deployment

Images, layers, a lean Python Dockerfile, environment variables, secrets and a public HTTPS URL for Twilio. Interviews ask how you ship and run a service.

**Goal:** By the end you can containerise and deploy a FastAPI app.

**Homework:** Write a Dockerfile for the notes API by hand, with a non-root user and a health check, then build and run it.

#### Sun Jan 10: Eval metrics and LLM judges

Starts with 30 minutes of recall on the week. Then metrics for agents, LLM as judge, rubrics, and checking the judge against your own labels. Interviews ask when you can trust an LLM judge.

**Goal:** By the end you can build a judge and say how far to trust it.

**Homework:** Write a judge function with a rubric prompt that returns a JSON score, and measure how often it agrees with your labels on 10 cases.

### Week 4: Jan 11 to 17

#### Mon Jan 11: Prompting for agents

System prompts for agents, tool guidance, rules, examples, and prompts written for speech, not text. Interviews ask how you would fix an agent that keeps calling the wrong tool.

**Goal:** By the end you can write and defend your agent’s system prompt line by line.

**Homework:** Write a function that builds your system prompt from sections and the call’s state, then write 3 inputs that try to break it.

#### Tue Jan 12: Reasoning patterns

ReAct, planning, reflection and when each is worth the extra tokens. Interviews ask you to explain ReAct and its failure modes.

**Goal:** By the end you can explain each pattern and when you would pick it.

**Homework:** Write a ReAct loop of think, act and observe with a step cap, driven by a fake LLM function that returns scripted steps.

#### Wed Jan 13: Workflows vs agents

Fixed prompt chains and routing versus an agent that chooses its own steps. Interviews ask when an agent is the wrong tool.

**Goal:** By the end you can argue for a workflow or an agent for a given task.

**Homework:** Write the same small task twice, once as a 3-step prompt chain and once as an agent loop with tools, and note what differs.

#### Thu Jan 14: Explaining an agent end to end

Walking through your own agent: the call flow, state, tools, memory, guardrails, evals and trade-offs. This is the answer to “walk me through a project”.

**Goal:** By the end you can explain your voice agent in 5 minutes, out loud.

**Homework:** Write the whole call handler as pseudocode from memory, from the first WebSocket message to hang up.

#### Fri Jan 15: Build 4, ship it

**This week:** prompting for agents, reasoning patterns, workflows vs agents, explaining an agent end to end.

**Build:** Deploy the agent, record the demo video, write the README and submit.

#### Sat Jan 16: RAG overview, embeddings and similarity

Why RAG, the retrieval pipeline, embedding models and cosine similarity. Interviews ask you to draw a RAG pipeline and explain each stage.

**Goal:** By the end you can explain RAG end to end and code similarity search.

**Homework:** Write cosine similarity with numpy, embed 20 sentences, and return the top k for a query.

#### Sun Jan 17: Chunking, vector databases and indexes

Starts with 30 minutes of recall on the week. Then chunk size and overlap, vector databases, and index types like HNSW. Interviews ask how chunking choices change answer quality.

**Goal:** By the end you can pick a chunking plan and an index and say why.

**Homework:** Write a chunker with size and overlap that keeps sentences whole, load the chunks into a local vector store, and query it.

### Week 5: Jan 18 to 24

Every weekday from here is a deep day of 1.5 hours.

#### Mon Jan 18: Hybrid search and reranking

Keyword search with BM25, vector search, fusing the two, and rerankers. Interviews ask why pure vector search misses exact terms like names and IDs.

**Goal:** By the end you can explain and code hybrid retrieval.

**Homework:** Combine BM25 results and vector results with reciprocal rank fusion, written by hand.

#### Tue Jan 19: Advanced and agentic RAG

Query rewriting, multi-step retrieval, retrieval as a tool, and citing sources. Interviews ask how an agent decides when to search.

**Goal:** By the end you can explain how agentic RAG differs from a fixed pipeline.

**Homework:** Write a `search_docs` tool and an agent loop that decides when to search, rewrites the query, and cites chunk IDs in its answer.

#### Wed Jan 20: RAG evals

Retrieval metrics like recall@k and MRR, plus answer faithfulness and relevance. Interviews ask how you would tell a retrieval failure from a generation failure.

**Goal:** By the end you can measure each half of a RAG system on its own.

**Homework:** Write recall@k and MRR by hand and run them on 10 labelled queries.

#### Thu Jan 21: Multi-agent systems

Orchestrator and worker setups, routing, handoffs, shared state, and their cost. Interviews ask when several agents beat one agent with more tools.

**Goal:** By the end you can sketch a multi-agent design and name its failure points.

**Homework:** Write a router that sends a request to one of two specialist functions, and an orchestrator that merges their results.

#### Fri Jan 22: Spare build night for fixes

Kept free for anything Build 4 left open, three days before the Jan 25 deadline.

#### Sat Jan 23: LangGraph basics, persistence and human in the loop, then a mock interview

Graphs, nodes, edges and state, checkpointers, and pausing for a human before an action. The mock interview covers agents and RAG, out loud with no notes.

**Goal:** By the end you can build a small LangGraph agent and answer agent and RAG questions under pressure.

**Homework:** Build a 3-node graph with typed state, a checkpointer, and an interrupt before a tool runs.

#### Sun Jan 24: MCP and agent harnesses

Starts with 30 minutes of recall on the week. Then what MCP standardises, servers and clients, and what a harness around a model does. Interviews ask how MCP differs from plain tool calling.

**Goal:** By the end you can explain MCP and a harness in your own words.

**Homework:** Write a tiny MCP server with one tool using the Python SDK, and call it from a client.

### Week 6: Jan 25 to 31

Core Python for interviews. Every weekday is a deep day of 1.5 hours.

#### Mon Jan 25: Python data model and copying

Objects, identity, mutability, dunder methods, and shallow vs deep copy. Interviews ask why a default list argument or a shallow copy causes bugs.

**Goal:** By the end you can predict what any copy or mutation does.

**Homework:** Write a class with `__repr__`, `__eq__`, `__hash__`, `__len__` and `__getitem__`, then show a shallow copy bug with nested lists and fix it.

#### Tue Jan 26: Functions, closures and scope

The LEGB rule, closures, `nonlocal`, first-class functions and the late binding trap. Interviews ask you to explain a closure and fix a loop of lambdas.

**Goal:** By the end you can explain scope rules and write closures with confidence.

**Homework:** Write a counter with a closure and `nonlocal`, a memoize decorator, and a fix for the late binding lambda bug.

#### Wed Jan 27: Iterators and itertools

The iterator protocol, iterables vs iterators, generator expressions and itertools. Interviews ask how a `for` loop works under the hood. Streaming LLM output is an iterator.

**Goal:** By the end you can write an iterator both as a class and as a generator.

**Homework:** Write a custom iterator class, then the same as a generator, and use `groupby`, `islice` and `chain` on a sample log file.

#### Thu Jan 28: OOP, dataclasses and Pydantic

Classes, inheritance, the MRO, abstract base classes, dataclasses and Pydantic validation. Interviews ask dataclass vs Pydantic and when to use each. Every tool schema in your agent is a Pydantic model.

**Goal:** By the end you can model data cleanly and say which tool fits.

**Homework:** Model an Order as a frozen dataclass and as a Pydantic model with a validator, and write an abstract base class with two subclasses.

#### Fri Jan 29: GIL, threads, processes and asyncio (deep)

What the GIL is, CPU-bound vs I/O-bound work, threads, processes and asyncio. Interviews almost always ask about the GIL. Your agent’s concurrency choices rest on this.

**Goal:** By the end you can pick the right concurrency model and defend it.

**Homework:** Time a CPU task and an I/O task with threads, processes and asyncio, then explain the numbers in three sentences.

#### Sat Jan 30: Context managers, exceptions, typing and memory, then a mock interview

The `with` protocol, `contextlib`, exception design, type hints with generics and Protocol, and reference counting with garbage collection. The mock interview covers all of core Python, out loud with no notes.

**Goal:** By the end you can write a context manager two ways and answer core Python questions under pressure.

**Homework:** Write a timing context manager as a class and with `contextlib`, a small custom exception hierarchy, and a typed generic function.

#### Sun Jan 31: Final revision of weak spots

Starts with 30 minutes of recall on the week. Then the topics where homework or mock interviews went worst.

**Goal:** By the end you can answer your three weakest topics cleanly.

**Homework:** Redo your two lowest-scored homeworks from scratch, with no notes.
