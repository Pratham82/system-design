# Review schedule

`/learn` opens with whatever is due. Gaps grow 1 → 3 → 7 → 14 → 30 days, and a failed review goes back to 1.

| Topic | Gap (days) | Next review | Last result | What I got wrong |
|---|---|---|---|---|
| Resilience and error handling | 1 | 2026-12-29 | fail (2026-12-28) | A timeout frees threads, so busy threads = arrival rate × timeout (50 × 3 = 150). One idempotency key per order: same on every retry, new for the next order, even if no success was seen. State and refs are both lost on a page refresh. From 12-27, not rechecked: retry load (1000+500+250=1750). |
