---
name: wrap-up
description: Record a finished system design session, including his note, skill levels, review dates and progress. Use when the user says "wrap up", "log this", "save this session", or at the end of /learn or /mock.
---

# Wrap up

Write down only what really happened. Dates use Asia/Kolkata.

1. **His note.** Ask him to explain the topic in his own words, one heading at a time, using the headings already in `Notes/`: the problem, the core idea, trade-offs, a failure, and the 60-second explanation. Fix facts by asking about them, then write what he said, lightly tidied. Leave a heading empty if he didn't cover it.
   - Topics: update the existing file in `Notes/`, or add one beside it with the same front matter. Set `status: draft`, or `done` once every heading is filled.
   - Mock interviews: `Notes/Problems/<problem>.md`, with his requirements, estimates, design, trade-offs, the score table and the one thing to fix. Add a dated section if the file exists.
2. **`progress/SKILL-MAP.md`:** add one evidence line per topic touched, update "Last checked", and change levels only as `CLAUDE.md` allows.
3. **`progress/REVIEW.md`:**
   - new topic: interval 1 day, next review tomorrow
   - review passed: next step of 1, 3, 7, 14, 30 days (stays at 30)
   - review failed: back to 1 day, and write down the gap
4. **`README.md`:** tick a chapter or problem only if he says he has finished it. For a chapter, that means the course chapter too. Then move the "next" marker, in the form `(TCP vs. UDP next)`, to where he will continue.
5. Show what changed in a few lines, including any level change and what is due tomorrow.
6. **Commit and push only if he asks.** If this folder is inside the hub, the command is `../hub save system-design "sd: <topic>"`. Otherwise commit with `sd: <topic>` and push.

Never invent an answer, raise a level or tick a box he didn't earn.
