# Homework

Yash writes every file in this folder by hand. Coding agents never write, finish, fix or refactor anything here, unless he asks for that exact change.

## Layout

One folder per study day, named by date and concept:

```
homework/
  2026-12-21-tool-calling/
    main.py
    notes.md        (optional: his own notes or questions)
  2026-12-22-async/
    ...
```

The task for each day is in the study plan: https://claude.ai/artifact/XDmNyE2L85UHiHbEaCpyNN

## How a check works

When Yash asks you to check a homework, do this in order:

1. Read the day's homework task in the study plan, and his code.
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
