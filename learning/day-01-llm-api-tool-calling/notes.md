# Day 1: LLM API basics and tool calling

Goal: explain the tool use loop and write one from memory.

## 1. An LLM API is stateless HTTP

- Every turn is one `POST https://api.anthropic.com/v1/messages`. The model remembers nothing between calls.
- Headers: `x-api-key` (auth and billing), `anthropic-version` (pins the request/response format), `content-type: application/json`.
- Required body fields: `model`, `max_tokens` (caps output tokens only), `messages`.
- Response: `content` (a list of blocks), `stop_reason` (why it stopped), `usage` (input and output tokens, which is what you pay for).

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-4-5", "max_tokens": 200,
       "messages": [{"role": "user", "content": "What is Twilio?"}]}'
```

```python
import anthropic

client = anthropic.Anthropic()          # reads ANTHROPIC_API_KEY
resp = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=200,
    messages=[{"role": "user", "content": "What is Twilio?"}],
)
print(resp.content[0].text, resp.stop_reason, resp.usage)
```

Interview questions
- Does the model remember the previous request? No. The client resends everything it needs on every call.
- What does `max_tokens` limit? Output tokens only, not the input.
- What are you billed on? Input plus output tokens, reported in `usage`.

## 2. SDK vs raw HTTP

- Same request underneath. The SDK adds: headers, retries on 429 and 5xx with exponential backoff, typed errors, timeouts, streaming helpers.
- Client-level options: `api_key`, `base_url`, `timeout`, `max_retries`, `default_headers`.
- Per-request options: `timeout`, `extra_headers`, `extra_body`.

```python
client = anthropic.Anthropic(timeout=20.0, max_retries=3)
client.messages.create(..., timeout=5.0)   # override for one call
```

Interview questions
- Why use the SDK over raw HTTP? Built-in retries, backoff, typed errors and streaming, so less boilerplate and fewer bugs.
- Which errors are worth retrying? 429 (rate limit) and 5xx (server). Not 400 or 401, which fail the same way every time.

## 3. Roles and the system prompt

- `messages` holds only `user` and `assistant` turns, alternating, starting with `user`.
- `system` is a separate top-level field, not a message.
- Put rules in `system`: it survives history trimming, the model trusts it more than user text, and that makes prompt injection harder.

Interview questions
- Where do instructions go and why? In `system`, because it is never trimmed and carries more weight than caller text.
- What roles exist in `messages`? Only `user` and `assistant`.

## 4. Multi-turn history

- The app keeps the conversation list and resends all of it on every call.
- Append the user turn, call, append the assistant reply.

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-4-5", "max_tokens": 200,
       "system": "Phone agent. Reply in 2 short sentences.",
       "messages": [
         {"role": "user", "content": "What is Twilio?"},
         {"role": "assistant", "content": "A cloud platform for calls and SMS."},
         {"role": "user", "content": "Tell me more"}]}'
```

```python
history = []

def turn(text: str) -> str:
    history.append({"role": "user", "content": text})
    resp = client.messages.create(model="claude-sonnet-4-5", max_tokens=200,
                                  system=SYSTEM, messages=history)
    reply = resp.content[0].text
    history.append({"role": "assistant", "content": reply})
    return reply
```

Interview questions
- Who stores conversation state? The application, not the model.
- What grows with every turn? The input tokens, so cost and latency grow too.

## 5. Context limits

- Input tokens plus `max_tokens` must fit the context window, or the API returns 400 before generating anything. On a call that means dead air.
- Count first: `POST /v1/messages/count_tokens` (SDK: `client.messages.count_tokens(...)`). Trim when you near your own budget.
- Trim safely: drop whole turns from the oldest end, keep the list starting with `user`, never split a `tool_use` from its `tool_result`.
- Cut only at a `user` turn that holds plain text, never one that holds a `tool_result`.
- A badly placed cut gives a 400 even when the token count is fine: the list starts with `assistant`, or a `tool_result` points at a `tool_use_id` that was dropped.
- Lost context does not give a 400. The call succeeds and the answer is just vague or wrong.
- Rolling summary: put "Summary of the call so far: ..." in `system` and keep the last few turns word for word.
- Run the summary in the background (an `asyncio` task after a turn ends), off the reply path, so the caller never waits on it. If it isn't ready, that turn uses the old history.
- Trigger it on a token budget (for example 70% via `count_tokens`), not a message count. Each run summarizes the old summary plus the turns being cut, with a small, fast model, and swaps in between turns.

```bash
curl https://api.anthropic.com/v1/messages/count_tokens \
  -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-4-5", "messages": [{"role": "user", "content": "Hi"}]}'
```

```python
n = client.messages.count_tokens(model="claude-sonnet-4-5", messages=history).input_tokens
```

Interview questions
- What happens when the context overflows? A 400 error, and nothing is generated.
- How do you keep a long conversation within limits? Trim whole old turns and keep a rolling summary in `system`.
- What must never be split when trimming? A tool call and its result.
- Trimming broke the next call with a 400, tokens were fine. Why? The cut left the list starting with `assistant` or orphaned a `tool_result`.
- When do you run the summary on a live call? In the background, before you need it, never on the reply path.

## 6. Stop reasons

- `end_turn`: finished normally.
- `max_tokens`: hit the output cap; text is cut off.
- `stop_sequence`: produced one of your `stop_sequences`; the `stop_sequence` field says which.
- `tool_use`: wants a tool run. The loop branches on this.
- `pause_turn`: only with server-side tools (like web search); send the conversation back to continue.
- `refusal`: declined for safety reasons.
- `max_tokens` on voice: raise the cap, ask for short replies in `system`, and check `stop_reason` before speaking; cut back to the last full sentence instead of speaking a broken line.

```python
if resp.stop_reason == "max_tokens":
    text = resp.content[0].text
    speak(text[: text.rfind(".") + 1] or "Let me keep that short.")
```

Interview questions
- A reply stops mid-sentence. Why? `stop_reason` is `max_tokens`: the output cap was reached.
- Which stop reason drives an agent loop? `tool_use`.

## 7. Tool definitions

- Sent in a `tools` list on the request. Each tool has `name`, `description`, `input_schema` (JSON Schema).
- The model picks tools almost entirely from the description, so write it like docs for a new teammate.
- The reply's `content` can hold text and a `tool_use` block together, so never assume `content[0]` is text.
- `tool_use` block: `id` (quote it back in the result), `name`, `input` (parsed JSON, usually but not always valid).
- `tool_choice`: `auto` (default, model decides), `any` (must call some tool), `tool` with a name (must call that one), `none` (no tools this turn).

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-4-5", "max_tokens": 300,
       "tools": [{"name": "get_time",
                  "description": "Get the current local time in a city.",
                  "input_schema": {"type": "object",
                                   "properties": {"city": {"type": "string"}},
                                   "required": ["city"]}}],
       "messages": [{"role": "user", "content": "Time in Bengaluru?"}]}'
```

```python
TOOLS = [{"name": "get_time",
          "description": "Get the current local time in a city.",
          "input_schema": {"type": "object",
                           "properties": {"city": {"type": "string"}},
                           "required": ["city"]}}]
resp = client.messages.create(model="claude-sonnet-4-5", max_tokens=300,
                              tools=TOOLS, messages=messages)
# resp.stop_reason == "tool_use"
```

Interview questions
- Does the model run the tool? No. It asks; your server runs it and sends the result back.
- What decides whether a tool gets called? Mostly its description.
- How do you force a specific tool? `tool_choice: {"type": "tool", "name": "get_time"}`.

## 8. Sending tool results back

- Append the assistant reply exactly as it came back (`resp.content`, `tool_use` block included).
- Then append a `user` turn with a `tool_result` block that quotes the same `tool_use_id`.
- `tools` is resent on every call, like history, because the API is stateless.
- Contrast: OpenAI uses a separate `tool` role; Claude uses a `user` turn holding `tool_result` blocks.

```json
[
  {"role": "user", "content": "Time in Bengaluru?"},
  {"role": "assistant", "content": [
    {"type": "tool_use", "id": "toolu_01A", "name": "get_time", "input": {"city": "Bengaluru"}}]},
  {"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01A", "content": "1:47 PM"}]}
]
```

Interview questions
- Which role carries a tool result in Claude's API? `user`, with a `tool_result` block.
- How does the model match a result to its call? By `tool_use_id`.

## 9. The tool use loop

- Call, run any requested tools, send results back, repeat until `stop_reason` is not `tool_use`.
- Several tool calls can come in one turn; return every result in one `user` turn.
- Errors go back with `is_error: True`, so the model can apologise, retry or ask, instead of crashing the call.
- `max_steps` caps the loop so a confused model can't run up cost and dead air.

```python
def run(question: str, max_steps: int = 5) -> str:
    messages = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        resp = client.messages.create(model="claude-sonnet-4-5", max_tokens=300,
                                      tools=TOOLS, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")
        results = [dispatch(b) for b in resp.content if b.type == "tool_use"]
        messages.append({"role": "user", "content": results})
    return "Sorry, I couldn't finish that."
```

Raw HTTP is the same loop with `httpx.post(URL, headers=HEADERS, json={...})`, reading `data["stop_reason"]` and `data["content"]` as dicts.

Interview questions
- Walk through the agent loop. Call the model; if `tool_use`, run the tools, append the assistant turn and a `user` turn of results, call again; stop on `end_turn` or `max_steps`.
- Why `max_steps`? To stop infinite loops and runaway cost.
- What if the model asks for two tools at once? Run both and return both results in one `user` turn.

## 10. Three-layer dispatch

- Layer 1, unknown tool: name not in `HANDLERS`, return an error result.
- Layer 2, bad input: validate `block.input` with a Pydantic model before running (catches `{"city": 42}`). Done once in the loop, so every tool is checked the same way.
- Layer 3, failure inside the tool: catch it and return a descriptive message the model can act on (e.g. "No time zone data for Lucknow. Supported: Bengaluru, London.").
- Every layer returns `is_error: True`.

```python
class GetTimeInput(BaseModel):
    city: str

SCHEMAS = {"get_time": GetTimeInput}

def dispatch(block) -> dict:
    def result(content, err=False):
        return {"type": "tool_result", "tool_use_id": block.id,
                "content": content, "is_error": err}
    if block.name not in HANDLERS:
        return result(f"Unknown tool: {block.name}", True)
    try:
        args = SCHEMAS[block.name].model_validate(block.input)
    except ValidationError as e:
        return result(f"Invalid input: {e.errors()}", True)
    try:
        return result(HANDLERS[block.name](**args.model_dump()))
    except Exception as e:
        return result(f"Error: {e}", True)
```

Interview questions
- Can you trust the model's tool input? No. The schema guides the model; your server still validates.
- Where should input validation live? In the dispatch layer of the loop, before the tool runs.
- What should a tool return on a business error? A clear, descriptive message the model can relay or act on.

## 11. Production concerns

- Validate inputs (section 10).
- Confirm before side effects: read the action back to the caller and get a yes before booking or sending.
- Timeouts on every tool: a slow tool is dead air; return an error result on timeout.
- Run parallel tool calls together with `asyncio.gather`.
- Keep tool results small: they go into history and are resent on every call.
- Retries: the LLM call on 429/5xx (the SDK does this); a tool only if safe to run twice (reads). Writes need an idempotency key.
- A timeout means the outcome is unknown, not that the request failed. Retrying a read is safe; retrying a write blindly can do it twice.
- On a write timeout: look the record up first (by key, or caller and slot). If you can't check, tell the model the result is unknown and not to retry.
- Idempotency key: your server sends it with the write (often an `Idempotency-Key` header); the receiving server stores seen keys and returns the first result for a repeat.
- No idempotency support in the API: enforce it in your own DB with a unique constraint, for example on (call, slot).
- `tool_use_id` alone is a weak key: it catches your own retry of the same block, but a fresh model call to the tool gets a new id.
- Best key: one per decision. Create `booking_intent_id = uuid4()` when the caller says yes, store it in the call session, reuse it on every retry. A second genuine booking is a new yes and a new key.
- Gap: a dropped call and a quick call back gives a new session and a new key, so also check for an existing booking (same phone and slot).
- Log every step: tool name, inputs, result, latency and tokens per turn.

Interview questions
- How do you make a write tool safe to retry? Send an idempotency key so a repeat does nothing new.
- Why keep tool results small? They are resent on every later call, adding cost and latency.
- What do you log in an agent loop? Each tool call's name, inputs, result, latency, plus token usage per turn.
- A booking API timed out, the code retried, the caller got two bookings. Fix? Idempotency key on the write, and treat the timeout as unknown: check before trying again.
- How do you tell a retry from a genuine second booking? Tie the key to the caller's confirmation, so only a new yes makes a new key.
