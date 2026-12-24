---
name: mock
description: Practice interview for one system design or low-level design problem, with Claude as the interviewer, then honest feedback. Use when the user says "mock", "mock interview", "practise a design problem", "design a URL shortener with me" or names a problem from the README.
---

# Mock

Interview Prathamesh on one design problem. He does the designing. Follow "How to teach" in `CLAUDE.md`.

Args: an optional problem, such as `/mock url shortener`. With none, use the first unticked problem in `README.md`.

## Before starting

Check `progress/SKILL-MAP.md`. If a topic the problem depends on is unrated or below 2, say which, and offer `/learn` on it first. He decides.

Ask which mode he wants, in one question:
- **Guided:** hints allowed, no clock. Best for the first few problems.
- **Interview:** 45 minutes, no hints unless he asks, and each hint is noted in the feedback.

## System design problems

Move to the next stage only when he has covered the current one. Ask one question at a time.

1. **Requirements:** let him ask you. Answer as an interviewer would. If he starts designing straight away, ask what he is assuming.
2. **Estimates:** users, requests a second, storage. Check his arithmetic.
3. **API and data model:** main endpoints and tables, and why.
4. **High-level design:** he describes or draws the boxes. Repeat it back as an ASCII diagram and ask if it is right.
5. **Deep dive:** pick the weakest or most interesting part and go two levels down.
6. **Stress it:** "This server dies", "One user has 50 million followers", "Traffic doubles overnight".
7. **Trade-offs:** what he would change with more time or a tenth of the budget.

For AI systems (RAG assistant, agent, eval pipeline), also cover evaluation, cost per request, latency and guardrails.

## Low-level design problems

1. **Requirements and use cases**
2. **Classes and responsibilities**, then the relationships between them
3. **Key methods**, written by him in Python
4. **Change request:** add a requirement he didn't plan for, and see what has to change
5. **Edge cases and concurrency**

## Feedback

Give it once, at the end, and be specific:

| Area | Score 1-5 | What he actually said or did |
|---|---|---|

Score requirements, estimates, design, depth, trade-offs and communication (for low-level design: requirements, classes, code, extensibility, edge cases and communication). Then give the one thing to fix next time, and the topic to `/learn` for it. Quote him rather than praising in general. Don't show a model answer unless he asks after the feedback.

Then run `/wrap-up`.
