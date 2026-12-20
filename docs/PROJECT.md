# What we're building

A voice AI agent for the Twilio Voice AI Hackathon on Devpost, Track 1: an agent that does real work on a phone call.

- **Submission deadline:** Jan 25, 2027.
- **Idea area:** a tool for developers.

## Idea

To be filled in on Sun Dec 27, when the idea is picked.

- **Who calls:** _TBD_
- **What the agent does for them:** _TBD_
- **Why voice beats a screen here:** _TBD_

## Spec

To be filled in on Mon Dec 28.

- **Main call flow:** _TBD_
- **Tools the agent needs:** _TBD_
- **State kept per call:** _TBD_
- **What a successful call looks like:** _TBD_
- **Out of scope:** _TBD_

## Architecture

- **Voice:** a Twilio number connects to the server through Conversation Relay, used directly. Twilio handles speech to text and text to speech.
- **Server:** Python, FastAPI, one WebSocket endpoint that Conversation Relay talks to.
- **Agent:** the LLM streams its reply back over the WebSocket, calls tools, and stops speaking when the caller talks over it.

Suggested layout (adjust as the build grows):

- `app/main.py`: FastAPI app and the WebSocket endpoint
- `app/agent/`: the agent loop, tools, session state, memory
- `app/guardrails/`: input and output checks, limits
- `app/observability/`: logging, tracing, cost and latency
- `tests/`: unit, integration and eval tests

## Build schedule

Builds are Friday nights. Each one uses that week's concepts from `docs/LEARNING.md`.

| Build | Date | What it adds | Status |
| --- | --- | --- | --- |
| 1 | Fri Dec 25 | First live call: Twilio number to FastAPI via Conversation Relay, streamed reply, handles the caller talking over it | Not started |
| 2 | Fri Jan 1 | The idea's tools, state kept through the call, first scripted test calls | Not started |
| 3 | Fri Jan 8 | Memory across calls, guardrails and spend limits, retries, tracing | Not started |
| 4 | Fri Jan 15 | Deploy, demo video, README, submission | Not started |
| Spare | Fri Jan 22 | Fixes only | Not started |

## Production standards

This agent goes on Yash's resume, so build it the way a production team would. Check new code against this list, and say in your summary which items a change covers or still lacks.

- **Structure:** separate layers for the call connection, the agent loop and the tools. Typed tool schemas with Pydantic. Config and secrets in environment variables.
- **Reliability:** a timeout on every LLM and tool call, retries with backoff, a fallback reply when something fails, and clean handling of caller interruptions.
- **Context and memory:** a token budget per call, history trimmed or summarized, session state per call, and a store for long-term memory.
- **Safety:** validate Twilio's request signature, input and output guardrails, limits on what each tool may do, spend caps and rate limits, and no personal data in logs.
- **Evals:** a set of scripted test conversations, automatic checks in CI, an LLM judge for reply quality, and latency tracked per turn.
- **Observability:** structured logs, a trace for every call, turn and tool, and cost and latency recorded per call.
- **Engineering:** unit and integration tests, linting and type checks, Docker, CI, and a README with an architecture diagram and a section on design choices and trade-offs.

## Code style

- Python 3.11+, type hints everywhere, Pydantic models for every tool schema and message.
- `async` all the way down. Never block the event loop (no `time.sleep`, no sync HTTP clients).
- pytest, with a test for each new tool or behaviour.
