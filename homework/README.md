# Homework

Homework code now lives inside each day's folder under `learning/`. Yash writes every homework file by hand. Coding agents never write, finish, fix or refactor anything in those folders, unless he asks for that exact change.

## Layout

Each study day has its own homework folder, next to that day's notes and quiz:

```
learning/
  day-01-llm-api-tool-calling/
    homework/
      README.md     the day's task
      main.py       his code
  day-02-async-python/
    homework/
      ...
```

The task for each day is in that folder's `homework/README.md`, copied from `docs/LEARNING.md` under Day by day. The index of days is `learning/README.md`.

## How a check works

When Yash asks you to check a homework, do this in order:

1. Read the day's homework task in `docs/LEARNING.md`, and his code.
2. Run it if it runs. Say plainly whether it does what the task asks.
3. Review correctness first: bugs, edge cases, wrong behaviour.
4. Review code cleanliness every time: naming, structure, small functions, error handling, type hints, readability.
5. Give a score out of 10 and a one-line reason.
6. Ask 2 or 3 follow-up interview questions on the concept, one at a time, and wait for each answer.
7. Add one line to `docs/PROGRESS.md`.

Keep the review short: what works, what's wrong, the score, then the questions.

## Hints, not answers

For anything wrong, give a hint or point at the line. Do not hand over the fixed code unless he asks for it.

## Scoring

| Score | Meaning |
| --- | --- |
| 9 to 10 | Correct, clean, would pass an interview as is |
| 7 to 8 | Correct, with small cleanliness or edge-case gaps |
| 5 to 6 | Works for the main case, misses edge cases or is hard to read |
| 3 to 4 | Partly works, a real bug or a misunderstood concept |
| 0 to 2 | Doesn't run or doesn't address the task |
