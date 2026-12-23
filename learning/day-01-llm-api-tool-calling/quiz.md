# Day 1 quiz: LLM API basics and tool calling

Scenario questions asked on Dec 23, 2026. Each has the question, a one-line summary of the answer given, the score, and a short model answer for revision.

| Q | Topic | Score |
| --- | --- | --- |
| 1 | Trimming that causes a 400 | 4/10 |
| 1a | Follow-up: when to run summaries | 7/10 |
| 2 | Double booking and idempotency | 7/10 |
| 3 | Model ignores the `lookup_order` tool | Open |

## Q1. Trimming gone wrong

**Question:** A long call made your code drop the oldest 6 messages. The next API call fails with a 400. The token count was fine. What most likely broke, and how should trimming be written instead?

**Answer given:** Dropping messages lost context the current prompt needed; summarize instead of removing messages.

**Score:** 4/10. The summary idea is good, but it answers a different problem: lost context never causes a 400.

**Model answer:**
- A 400 means the request shape is invalid, rejected before the model sees it.
- Cutting a fixed count can leave the list starting with `assistant`, which the API rejects.
- Or it can split a `tool_use` from its `tool_result`, leaving a `tool_result` whose `tool_use_id` matches nothing.
- Fix part 1: trim by whole exchanges, cutting only at a `user` turn with plain text, never one holding a `tool_result`.
- Fix part 2: summarize what you cut into `system` ("Summary of the call so far"), so the topic isn't lost.
- You always remove eventually; a summary is itself a removal. The skill is choosing where to cut and what to keep.

### Q1a. Follow-up: when do you run the summary on a live call?

**Answer given:** Start summarizing in the background before it is needed, once history nears a limit (for example 15 messages), so later calls don't pay for it.

**Score:** 7/10. Right idea; missing the token budget and the mechanics.

**Model answer:**
- Off the reply path: a background `asyncio` task after a turn ends. The next reply never waits; if the summary isn't ready, use the old history.
- Budget in tokens, not messages: trigger at about 70% of your token budget using `count_tokens`.
- Rolling summary: old summary plus the turns about to be cut produce the new summary. Never re-summarize the whole call.
- Use a small, fast model for the summary.
- Swap it in between turns, cutting at a plain `user` turn as in Q1.

## Q2. The double booking

**Question:** Your agent has a `book_slot` tool. The booking API times out, your code retries, and the caller gets two bookings. What went wrong, and what two changes stop it?

**Answer given:** The first request was still processing when the timeout hit, so the retry booked again. Fix with idempotency, keyed on the tool call's id for critical methods like booking or payment.

**Score:** 7/10. Right diagnosis and the right instinct; the key choice needed work. (Small correction: in this case your code retried, not the LLM, though the LLM can cause the same thing if it sees the timeout as an error.)

**Model answer:**
- A timeout means "unknown", not "failed". The first booking most likely went through, or its reply was lost.
- Change 1: an idempotency key on the write. Your server sends it (often an `Idempotency-Key` header); the booking server stores seen keys and returns the first booking on a repeat.
- If the booking API has no idempotency support, enforce it in your own DB: unique constraint on (call, slot), check before calling, look it up after a timeout.
- Change 2: on timeout, look the booking up (by key, or caller and slot) before trying again. If you can't check, tell the model "result unknown, don't retry, tell the caller you're confirming it".

Follow-ups covered:
- **Do you have the `tool_use_id` before the function runs?** Yes. The model only returns a `tool_use` block (with `id`, name, inputs); your server runs the function, then sends a `tool_result` with the same id.
- **Why `tool_use_id` alone is weak:** it catches your own code retrying the same block, but if the model calls `book_slot` again, that is a new block with a new id.
- **What to hash:** `CallSid` (Twilio's per-call ID, starts with `CA`, constant for the call, new on every call), the slot, and the caller's phone. Together: "this caller, on this call, booking this time".
- **Phone vs CallSid:** the phone number says who is booking; CallSid scopes the key to one call, so a new call the next day is a new key.
- **Retry vs genuine second booking:** a different slot is a different key automatically. For the same slot twice (say, for a spouse), add what makes them different, such as the attendee's name.
- **Cleanest design, one key per decision:** read the booking back, caller says yes, server creates `booking_intent_id = uuid4()` and stores it in the call session. Every retry reuses it; a second "yes, book another" makes a new one. The confirmation is the moment the key is created.
- **Remaining gap:** if the line drops mid-booking and they call straight back, the new CallSid gives a new key. Also check for an existing booking (same phone and slot) before booking.

## Q3. Ignored tool (open)

**Question:** You add a `lookup_order` tool, but the model keeps saying "I can't access order details" instead of calling it. Name three likely causes, starting with the one you'd check first.

**Answer given:** Not answered yet.

**Score:** Open.

The model answer is added once this is answered.
