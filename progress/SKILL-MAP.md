# Skill map

How well I know each topic. `/learn` and `/mock` read it, and `/wrap-up` updates it. Say `show progress` in a session to see it as bars.

**Levels:** – unrated · 0 unaware · 1 heard of it · 2 can follow along · 3 can do with help · 4 can do on my own · 5 can teach it and handle edge cases

| Topic | Level | Last checked |
|---|---|---|
| Characteristics of distributed systems | – | |
| Back-of-the-envelope estimation | – | |
| Network essentials | – | |
| Load balancing | – | |
| Rate limiting | – | |
| Caching | – | |
| Data partitioning | – | |
| Redundancy and replication | – | |
| CAP and PACELC | – | |
| Databases | – | |
| Indexes | – | |
| Distributed messaging | – | |
| Resilience and error handling | 0 | 2026-12-28 |
| Running a system design interview | – | |
| Low-level design | – | |

## Evidence

One line per check: `YYYY-MM-DD, topic: what happened (on my own / with help / diagnostic / review pass / review fail)`

- 2026-12-27, Resilience and error handling: diagnostic, weak. Named server down, slow DB, CORS, failing downstream. Missed network and timeout failures. Retry storm arithmetic and idempotency keys needed hints. Race and crash-recovery edge cases needed hints. Started timeouts at level 1 (explained, not yet checked).
- 2026-12-28, Resilience and error handling: review fail, level 1 to 0. Timeouts: missed that a timeout frees threads, then worked out the 80 × 3 = 240 overflow on his own. Idempotency: called a new key per retry safe, fixed it after a hint. One key per order (not per success) was explained. Browser storage for refresh came after a hint.
