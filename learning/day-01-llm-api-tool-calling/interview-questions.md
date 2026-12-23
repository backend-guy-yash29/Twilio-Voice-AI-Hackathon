# Day 1 interview questions: LLM APIs, tool calling and the agent loop

Questions that companies ask on this topic, gathered from interview reports and prep guides (Dec 2026). Each has a short answer for revision.

Tags:
- **[Company]**: a source names the company. Most of these come from prep guides built on candidate reports, not official question lists.
- **[Practice]**: written by a guide's author, not reported from a real interview.
- **[Common]**: shows up across general guides with no company named.

## 1. LLM API basics

- **"What is a context window, and what breaks when you exceed it?"** [Common]
  - It is the max tokens per request (input plus output). Going over gives a 400 before any generation, and long inputs also raise cost and latency.
- **"Have you used the OpenAI API before, and what did you build with it?"** [OpenAI, forward deployed engineer, recruiter screen]
  - Name one shipped project, the model, the calls (messages, tools, streaming) and one real problem you solved, such as latency or bad tool calls.
- **"Which Claude models have you used, and what stood out?"** [Anthropic, forward deployed engineer, recruiter screen]
  - Compare by trade-off: a large model for reasoning, a small fast one for summaries or routing, and how you chose between them.
- **Know the API surface ("streaming, tool calling, token limits") well enough to reason about failure modes.** [Sierra, prep advice]
  - Stop reasons, `max_tokens` cutoffs, malformed tool input, rate limits (429), retryable vs non-retryable errors.
- **"Design an API that lets users sample from large language models efficiently, with good batching and request orchestration."** [Anthropic]
  - A queue in front of the model, dynamic batching by size or wait time, streaming responses, per-tenant rate limits, retries and timeouts.

## 2. Tool calling and the agent loop

- **Build a small agent loop that chooses between calling a tool and replying to the user.** [Decagon, coding round]
  - Call the model with `tools`. On `tool_use`, run the tool, append the assistant turn and a `tool_result`, and loop. Stop on a final reply or `max_steps`.
- **Parse a stream of tool-call results.** [Decagon, coding round]
  - With streaming, tool input arrives as partial JSON deltas. Buffer per block id, parse when the block stops, validate before running.
- **"Design a reasoning loop for an enterprise customer support agent."** Probed on stop conditions and bad step output. [Sierra]
  - Stop on a final answer, a step cap, a token or time budget, or escalation. Bad output goes back as an error result, or triggers a human handoff after N failures.
- **"Implement a function to select the best tool for an AI agent based on a user's query."** [Anthropic, practice question in a prep guide]
  - Embed the tool descriptions and the query, rank by cosine similarity, send the top-k tools to the model. Fewer, well-described tools mean better picks.
- **"An AI agent can use a set of tools, where each tool has a cost and a list of dependency tools that must be executed first."** [Anthropic, practice coding question in a prep guide; exact ask not given]
  - Model it as a DAG: topological sort for a valid order, sum each dependency once, detect cycles.
- **"You're designing an AI agent and need to decide whether to give it access to a new, powerful tool."** [Anthropic, prep guide]
  - Weigh blast radius, reversibility and how often it's needed. Start read-only or sandboxed, add confirmation for writes, log every call.
- **"How would you design a robust tool-calling system?"** [Common]
  - Strict schemas and input validation, timeouts, backoff on transient errors, logging, rate limits and circuit breakers, tools easy to mock.
- **"How do you handle tool failures and partial results?"** [Common]
  - Return structured errors the model can act on (`is_error`), fall back or degrade, resume from saved state, escalate to a human when critical.
- **"Implement tool-calling for high-throughput synchronous queries" with p99 under 200 ms.** [Practice]
  - Skip extra LLM round trips where possible, run tools in parallel, cache, set strict timeouts, and use a small fast model.

## 3. Context management

- **"Design a system for an AI agent that acts as a long-term project assistant." Follow-up: "How would you manage the agent's context ... without exceeding token limits?"** [Anthropic, prep guide]
  - Rolling summary in `system`, the last turns word for word, long-term facts in a store fetched on demand, a token budget checked with `count_tokens`.
- **"How would you manage the context window and memory when working from a large document?"** [Anthropic, forward deployed engineer]
  - Chunk and retrieve only the relevant parts. Summarize per section, keep notes outside the context, never paste the whole document every turn.
- **"Design a file uploader for an AI chat app that handles large multimodal uploads and feeds them into a model's context."** [xAI]
  - Chunked or resumable upload, store the file, extract text, then summarize or retrieve chunks instead of inlining the whole file.
- **Keep multi-turn state without looping forever.** [Sierra]
  - State lives in your app, not the model. Cap steps and detect repeated identical tool calls.
- **Trimming history safely.** [Common, and our Day 1 quiz]
  - Cut at whole exchanges, keep the first message as `user`, never split a `tool_use` from its `tool_result`, summarize what you cut.

## 4. Reliability: timeouts, retries, idempotency

- **"Writing a retry wrapper around a flaky API."** Follow-ups: a tool times out, the model requests the same action twice, two agents act on one account at once. [Decagon]
  - Backoff with jitter and a cap, retry only safe operations, an idempotency key per action, a lock or version check per account.
- **"Debug and extend a Python codebase to add an async exponential retry mechanism with timeouts and backoff."** [Sierra]
  - `asyncio.wait_for` for the timeout, a loop with `delay * 2**attempt` plus jitter, retry only transient errors, re-raise after the last try.
- **Wrap an API in retries and rate limiting and coordinate async calls, reasoning about race conditions and timeouts.** [Sierra]
  - A semaphore or token bucket for the rate limit, `gather` for parallel calls, shared state guarded, a timeout on every await.
- **Design accounts for "retries, idempotency, and failure recovery".** [OpenAI, forward deployed engineer, what interviewers look for]
  - A timeout means unknown, not failed. Check before you retry a write. Keys come from the user's confirmed decision.
- **"How would you build a reliable Claude workflow for a long-running task that risks timing out?"** [Anthropic, forward deployed engineer]
  - Split it into checkpointed steps, run it in the background with a job ID, make steps idempotent, stream progress, resume from the last checkpoint.
- **Actions in a support agent: "Idempotency keys come up naturally here."** [Decagon, system design]
  - Every write tool (refund, cancel, booking) carries a key, so a retry returns the first result instead of acting twice.

## 5. Guarding actions

- **Tool use with security boundaries for CRM, billing and knowledge-base access; "gate destructive actions like a refund or an account change behind an explicit guardrail".** [Sierra]
  - Separate read tools from write tools, check permissions server-side, confirm with the user before writes, treat tool output as untrusted (prompt injection).
- **A customer pressures the agent into an unauthorized refund.** [Decagon]
  - Policy is enforced in code, not the prompt. The tool checks eligibility and limits whatever the model asks.
- **"You're building an agent like Claude Code that can use a terminal ... What are the three most critical safety mechanisms" before shipping?** [Anthropic, prep guide]
  - A sandbox (limited filesystem and network), an allowlist plus confirmation for risky commands, audit logs with a kill switch.

## 6. Latency and cost

- **"Walk me through how you'd diagnose high latency in an LLM inference pipeline."** [OpenAI, forward deployed engineer]
  - Trace each stage: queue, time to first token, generation, tool calls, network. Then fix the biggest one: streaming, a smaller model, shorter prompts, caching, parallel tools.
- **"A customer's traffic spikes 10x overnight. Walk through how you keep the system within latency and cost targets."** [OpenAI, forward deployed engineer]
  - Rate limits and queues, autoscaling, cheaper model tiers for easy requests, caching, batching non-urgent work.
- **Keep voice responses fast, because "a two-second pause sounds like a dropped call".** [Decagon]
  - Stream tokens to TTS, speak a filler line during slow tools, keep prompts short, pick a fast model.
- **"Walk through a single call from the phone network to a model and back."** [Practice, voice-agent prep guide]
  - Phone network to Twilio, speech to text, your server, LLM (and tools), text to speech, back to the caller. Budget about a second from the caller going quiet.
- **"A customer says their agent talks over callers. How would you debug the interruption handling?"** [Practice, voice-agent prep guide]
  - Check voice-activity and end-of-turn settings, cancel the in-flight reply on barge-in, and trim history to what was actually spoken.

## 7. Evals (preview, covered on a later day)

- **"What evaluation would you build to catch failures before a customer sees them?"** [OpenAI, forward deployed engineer]
  - A labelled test set of real conversations, checks on tool choice and arguments, LLM-as-judge for tone, run on every prompt change.
- **How to regression-test prompt changes so fixing one case doesn't break others.** [Decagon]
  - Keep a fixed eval suite, compare scores before and after, block merges on regressions.

## Sources

- https://www.datainterview.com/blog/anthropic-ai-engineer-interview
- https://www.aced.io/guides/anthropic-forward-deployed-engineer-interview
- https://www.aced.io/guides/openai-forward-deployed-engineer-interview
- https://www.aced.io/blog/ai-engineer-interview-questions
- https://www.techinterview.org/post/3233475471/decagon-engineering-interview-loop/
- https://www.techinterview.org/companies/sierra-interview-guide/
- https://www.techinterview.org/post/3233478070/vapi-interview-guide/
- https://prachub.com/concepts/llm-tool-calling-and-agent-orchestration
- https://www.kdnuggets.com/10-essential-agentic-ai-interview-questions-for-ai-engineers
