# Review schedule

`/learn` opens with whatever is due. Gaps grow 1 → 3 → 7 → 14 → 30 days, and a failed review goes back to 1.

| Topic | Gap (days) | Next review | Last result | What I got wrong |
|---|---|---|---|---|
| Resilience and error handling | 1 | 2026-12-28 | – (diagnostic) | Waiting requests hold threads, not CPU. Retries add load (1000+500+250=1750). Without an idempotency key the payment service can't tell a retry from a new request. |
