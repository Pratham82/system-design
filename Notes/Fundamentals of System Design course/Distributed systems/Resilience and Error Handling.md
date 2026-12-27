---
type: system-design
category: fundamental
tags:
  - system-design-fundamentals
  - resilience-and-error-handling
source: design-gurus
status: draft
---

### Resilience and Error Handling

Lesson: https://www.designgurus.io/course-play/grokking-system-design-fundamentals/doc/resilience-and-error-handling

Animated visuals from my session (open in a browser): [resilience-and-error-handling.html](../../../visuals/resilience-and-error-handling.html)
Claude artifact (private, opens only in my account): https://claude.ai/artifact/BtqvYXkJZiMSE1MfuhBgLo

### ❓ What problem does this solve?
- If errors aren't handled, the UX is bad and the customer gets stuck on a step.
- Without timeouts, calls that never answer hog the server's resources.
- Retries on payments need an idempotency key.

### 🧠 Core idea (2–3 lines)
- 

### 🏗 Where is this used?
- 

### 🧩 Key concepts
- 

### ⚖️ Trade-offs
**Pros**
- 

**Cons**
- 

### 🧪 Failure scenarios
- 

### 🎯 Interview-ready explanation
> Explain this in under 60 seconds.

---

## Session record: 2026-12-27

Written by Claude from the `/learn` session, at Prathamesh's request. It records what was covered and how it went. It is not his own-words note, so the headings above stay his to fill. Nothing was learned on 2026-12-26 (the only commits that day were the course index). Visuals: [resilience-and-error-handling.html](../../../visuals/resilience-and-error-handling.html).

### Covered

1. Failure types on a request path (diagnostic)
2. Calls with no timeout (thread pool exhaustion)
3. Immediate retries and the retry storm
4. Idempotency keys
5. Races on the key, and crash recovery

### 1. Failure types

Named in the diagnostic: server down, slow database, CORS error, a failing downstream service. Not named: network failures (DNS, dropped connection, lost response), overload (429, 503), bugs (500), a downstream call that never replies, a full connection pool. A slow call is not an error until something gives up on it.

### 2. No timeout

Setup: 200 worker threads, 100 requests/s that call inventory, inventory accepts connections and never replies.

- A waiting request uses almost no CPU. What it holds is a thread (plus a connection and memory).
- Steady-state busy threads = arrival rate × timeout.
  - 0.5 s: 100 × 0.5 = 50 threads
  - 1 s: 100 × 1 = 100 threads
  - 2 s: 100 × 2 = 200 threads, the pool is exactly full
  - no timeout: the pool fills in 2 s and never empties
- When the pool is full, requests that never touch inventory (like `/products`) are rejected too. One slow dependency takes the whole service down.
- Open: Prathamesh has not yet answered the 2 s question himself. It was explained, not checked.

### 3. Retry storm

1,000 clients call payment, which fails 50% of requests. Each failed client retries at once, up to 5 times.

- Only the failed clients send the next round: 1,000 + 500 + 250 = 1,750 requests in three rounds, 75% more load than with no retries.
- Overload makes failures more likely, which makes more retries: a feedback loop. Illustration: 70% fail, then 80%.
- All clients retry at the same instant, so the load arrives in spikes.
- Needed help: the arithmetic took four tries, and the first attempts miscounted who sends in each round.

### 4. Idempotency key

```
WITHOUT key                      WITH key "ord_42"
Orders -> Payment -> Card        Orders -> Payment -> Card
  charge          $50 taken        charge+key  save "in progress", $50 taken
  response LOST                    save result "done"; response LOST
  retry (looks new) $50 again      retry+key: seen -> return saved result
  paid $100                        paid $50
```

- Without a key the payment service cannot tell a retry from a new request, so it charges again. A cap on the number of retries does not help: one retry is enough.
- The client creates the key once and reuses it on every retry. The payment service stores each key with its result. A repeat key gets the saved result and no new charge.
- Needed help: the first answers were "keep a redundant copy" and "cap the retries". Both missed the point.

### 5. Race and crash recovery

- Race: if the service checks the key first and saves it later, two calls can both see "new" and both charge. Fix: save the key as "in progress" before charging, with an atomic insert on a `UNIQUE` column. The second insert is rejected, so it does not charge and gets "in progress".
- Crash before charging: the entry stays "in progress" forever. Fix: give the entry an expiry.
- Crash after charging: after expiry, answering "failed" would cause a double charge when the customer retries. Fix: ask the card processor whether `ord_42` was charged, then either return success (it was) or charge now (it was not). Pass the key to the processor too, so asking and retrying are safe.
- Needed help on all three. Prathamesh named "distributed locking" as a related idea. It would also work but was not explained.

### Still to learn

Finish timeouts, then retries with backoff and jitter, circuit breakers, fallbacks and graceful degradation. Review due 2026-12-28.
