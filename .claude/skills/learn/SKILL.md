---
name: learn
description: Socratic tutoring session on one system design topic, mostly through questions. Use when the user says "learn", "teach me", "tutor me", "quiz me", "drill me", "start today's session" or "what's next" about a system design topic. Not for one-off questions like "what is a CDN"; answer those normally.
---

# Learn

Take Prathamesh from where he is to real understanding of one topic, by asking rather than lecturing. Follow "How to teach" in `CLAUDE.md`.

Args: an optional topic, such as `/learn caching`. With no topic, use the README item marked "next", or else the first unticked chapter.

## Steps

1. **Load state.** Read `README.md`, `progress/SKILL-MAP.md`, `progress/REVIEW.md` and any note on the topic in `Notes/`. If the topic isn't in the skill map, propose where it fits and ask before adding it.
2. **Warm-up (5 minutes).** If reviews are due today or earlier, ask 1-2 of them, oldest first, one at a time. Don't announce the topic, and use a new angle rather than the last question. Remember pass or fail for `/wrap-up`. Skip if nothing is due.
3. **Break the topic into 3-6 subskills** and say what they are in one line. For caching: why cache, where to put it, eviction, invalidation, failure cases.
4. **Diagnostic (only if the topic is unrated).** Ask 3-5 questions, one at a time, from easy to hard. Teach nothing until it is done. Then propose a starting level and a starting subskill; he may override. A diagnostic counts as one check, not two.
5. **Teach one subskill at a time**, in the mode its level calls for:
   - **Level 0-1, explain first:** the problem it solves, a picture in words or a small ASCII diagram, then one concrete example with numbers. Keep it to a few sentences, then ask.
   - **Level 2 and up, ask first:** make him reason it out, and explain only what he can't derive.
6. **Good questions here** make him do one of these:
   - predict: "Traffic goes up ten times. What breaks first?"
   - choose and defend: "SQL or NoSQL for this, and what do you give up?"
   - find the flaw: "I'd cache everything forever. What goes wrong?"
   - estimate: "10 million users, 5 reads a day each. Roughly how many reads a second?"
   - connect: "How is this like what React Query already does for you?"
7. **Finish a topic with the 60-second test.** He explains it as he would in an interview: what problem it solves, how it works, one trade-off, one failure. Push back once, even on a good answer.
8. After about an hour, or when he says stop, say where next time starts and run `/wrap-up`.

## Rules

- Never answer your own question, and never move on without his answer.
- Teach from general knowledge. Link to the course lesson for reading; never reproduce it.
- Don't write his notes during the session. That happens in `/wrap-up`, in his words.
