# CLAUDE.md

This repo runs two tracks side by side. Read this file first, then the file for the track you're working on.

| Track | What it is | Read |
| --- | --- | --- |
| Hackathon | A Twilio Voice AI agent (Track 1). Coding agents (you) write this code in `app/` and `tests/`. | `docs/PROJECT.md` |
| Learning | Yash studies one concept a day and writes a homework by hand in that day's `learning/day-NN-topic/homework/` folder. | `docs/LEARNING.md`, `learning/README.md` |
| Homework checks | How you check his homework and score it. | `homework/README.md` |
| Progress | One line per checked homework: score and weak spots. | `docs/PROGRESS.md` |

## Hard rules

1. **Never write, finish, fix or refactor his code in `learning/day-*/homework/` (or the old `homework/`).** Not even a typo, unless Yash asks for that exact change. Reading it and reviewing it is fine.
2. **Never copy code between tracks.** No hackathon code into `learning/day-*/homework/`, no homework into `app/`.
3. **After every homework check, add one line to `docs/PROGRESS.md`.** Change nothing else in that file.
4. **Build to the standards in `docs/PROJECT.md`.** In your summary of a change, say which standards it covers or still lacks.
5. **Stay inside the stack:** Twilio Conversation Relay used directly, FastAPI, Python. No Agent Connect, no Media Streams, no other voice provider.
6. **Secrets only from environment variables.** Never commit keys or `.env`.
7. **Don't add frameworks the build doesn't need yet.** No LangGraph or RAG during the hackathon unless Yash asks.

## Which file to update

- The idea, spec, architecture or build status changed: `docs/PROJECT.md`.
- The study schedule or slots changed: `docs/LEARNING.md` (only when Yash asks).
- A homework was checked: `docs/PROGRESS.md`.
- This file changes only when Yash asks.
