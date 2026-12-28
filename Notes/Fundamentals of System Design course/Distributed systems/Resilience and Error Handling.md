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

Diagrams for the whole lesson (made by Claude, open in a browser): [resilience-diagrams.html](../../../visuals/resilience-diagrams.html)
Claude artifact (private, opens only in my account): https://claude.ai/artifact/CETUW6WxHrg5Rk7KrS3Ftq

### ❓ What problem does this solve?
- If errors aren't handled, the UX is bad and the customer gets stuck on a step.
- Without timeouts, calls that never answer hog the server's resources.
- Retries on payments need an idempotency key.

### 🧠 Core idea (2–3 lines)
- 

### 🏗 Where is this used?
- 

### 🧩 Key concepts
- When a timeout hits, it clears the waiting requests.
- The idempotency key should be created outside the function that sends the request. The same key goes with every retry instead of being regenerated each time.
- A new order needs a new key.
- Keep the key in browser storage (a cookie or session storage), so it is still there after a full page refresh.

### ⚖️ Trade-offs
**Pros**
- 

**Cons**
- 

### 🧪 Failure scenarios
- 80 requests a second with a 3-second timeout is 240 waiting requests, but there are only 200 threads, so the server hogs up. With a 2-second timeout, 40 threads are left over.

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


---

## Lesson reference: 2026-12-28

Written by Claude at Prathamesh's request, after reading the [lesson](https://www.designgurus.io/course-play/grokking-system-design-fundamentals/doc/resilience-and-error-handling). The topics follow the lesson. The examples, numbers and frontend comparisons are Claude's own. This is reading material, not evidence of learning: the headings at the top are still his to fill. Idempotency keys and the retry storm are in the session record above, so they are not repeated here.

### The map

| Technique | Question it answers | Price you pay |
|---|---|---|
| Redundancy | What if a machine dies? | More machines, and copies to keep in sync |
| Timeout | How long do I wait? | Cuts off some calls that would have worked |
| Retry + backoff + jitter | Is it worth asking again? | Slower answer, extra load |
| Circuit breaker | Should I even call right now? | Rejects some calls that might have worked |
| Fallback | What does the user see instead? | Reduced or stale content |
| Bulkhead | How much can one dependency take from me? | Reserved capacity can sit idle |
| Chaos experiment | Does any of this really work? | A small, controlled risk |

### 1. Cascading failure

One sick dependency makes its healthy callers sick, then their callers. Section 2 of the session record is an example: inventory hangs, the thread pool fills, and `/products` fails too.

**Slow can be worse than down.** A dead server usually refuses the connection quickly. A slow one holds the caller's resources the whole time.

**Does this apply to Node?** Yes, in a different form. Async I/O does not block a thread per request, but each waiting request still holds memory, a socket and perhaps a database connection. Those run out instead of threads.

### 2. Fault tolerance

Continuing to work correctly while a part is broken. It comes from redundancy: copies of the data, several instances of a service behind a load balancer, and spare machines.

- Sharding does not add copies. It limits the damage: with 10 equal shards, losing one affects about 10% of users.
- Redundancy mainly handles parts that stop. If all five instances call the same slow dependency, all five get stuck. The techniques below cover that.

### 3. Choosing a timeout

Start from the normal latency, usually p99 (99% of calls finish faster than this), and add some margin. If p99 is 300 ms, a timeout near 1 s is a reasonable first guess. 10 s is not.

- Too short: healthy but slowish calls become errors, and may trigger retries.
- Too long: resources stay held, so the pool can still fill.
- **A timeout does not cancel the work.** It means "I stopped listening", not "it failed". That is why a retried payment needs an idempotency key.

Frontend link: `fetch` has no timeout option. You pass `signal: AbortSignal.timeout(1000)`.

### 4. Backoff, jitter, and what to retry

- **Exponential backoff:** double the wait after each failure, and cap the attempts. Starting at 500 ms with 3 retries: 500 + 1,000 + 2,000 = 3,500 ms of waiting, plus the time of the calls themselves.
- **Jitter:** a random amount in each wait. Backoff alone still leaves clients synchronised: if they all failed at 12:00:00, they all return at 12:00:00.5. Jitter spreads them out.
- **Retries multiply across layers.** If browser, API and service each make up to 4 attempts, one click can cause 4 × 4 × 4 = 64 calls at the bottom. Prefer to retry at one layer.

| Response | Retry? | Why |
|---|---|---|
| Timeout, dropped connection | Yes, if idempotent | Often temporary, but the work may have been done |
| 503 | Yes, with backoff | Temporarily unavailable |
| 429 | Yes, but later | You are being told to slow down. Obey `Retry-After` |
| 408 | Yes | The server gave up waiting for the full request |
| 400, 404, most other 4xx | No | The same request normally gets the same answer |

Frontend link: React Query retries failed queries 3 times by default with exponential backoff. It does not check the status code or add jitter unless you set `retry` and `retryDelay`.

### 5. Circuit breaker

A wrapper around calls to one dependency. It remembers recent results and stops calling when too many fail.

```
          too many failures
 CLOSED ---------------------> OPEN <-----------+
 (calls pass)                  (fail at once)   |
    ^                            |              |
    |                  wait ends |              | a test call fails
    |                            v              |
    +---------------------- HALF-OPEN ----------+
       test calls succeed   (a few test calls)
```

- "Closed" is the healthy state: as in electricity, a closed circuit lets current flow.
- It helps both sides. The caller frees its resources at once, and the dependency gets quiet time to recover.
- Half-open exists so that full traffic does not hit a service that has only just come back.
- Retry or breaker? Retries suit a blip of a second or so. A breaker suits an outage of minutes.

### 6. Graceful degradation and fallbacks

Lose a feature, not the page. Options when a call fails:

- leave the section out
- show something generic instead of personal
- show the last cached value, marked with its age
- use a safe default

Frontend link: an error boundary around one widget is the same idea, and so is stale-while-revalidate.

A fallback is not always right. "Assume the payment worked" or "assume the user is an admin" is dangerous. For money and permissions, a clear error is better.

**Working together:** the timeout ends the wait, the breaker skips calls that will probably fail, and the fallback fills the gap on screen.

### 7. Bulkheads

Give each dependency its own limited pool. In the session record's setup (200 threads), cap inventory at 30. If inventory hangs, 30 threads are stuck and 170 still serve `/products`. Calls beyond the cap are rejected or sent to the fallback.

- Bulkhead: limits how much of **my** resources one dependency can use.
- Rate limit: limits how much traffic a client can send **me**.

### 8. Handling and reporting errors

- Sort first: temporary errors may be retried, permanent ones should fail fast with a clear message.
- Never use an empty `catch {}`. The dashboard stays green while users see wrong data. A fallback should also be logged and counted, or nobody notices it is always on.
- Log the error category, service name and trace ID, so one request can be followed across services. See [Monitoring and Observability](Monitoring%20and%20Observability.md).
- **Dead letter queue:** where a message goes after failing several times. It stops blocking the queue and waits for someone to inspect it.

### 9. Chaos engineering

Break something on purpose to check that the protections work. The loop:

1. Pick a metric that means "healthy", such as checkout success rate.
2. Write down a prediction: "with 2 s added to inventory calls, checkout stays above 99%".
3. Inject that fault into a small slice of traffic, with a quick way to stop.
4. Compare. If the prediction was wrong, fix the weakness and run it again.

Begin in a test environment. Known tools are Chaos Monkey and Gremlin.

### Check yourself

Answer without scrolling up. No answers are given here on purpose.

1. Inventory hangs. Which techniques keep `/products` alive, and what does each one do?
2. Why does backoff without jitter still produce spikes?
3. A payment call times out. What do you know about whether the card was charged?
4. The breaker has been open for its full wait. What happens to the next few calls, and why not let everything through?
5. When is a fallback worse than an error?

---

## Session record: 2026-12-28

Written by Claude from the review session. The points added under "Key concepts" and "Failure scenarios" above are Prathamesh's own answers, lightly tidied. Result: review not passed, because both topics needed help.

### Timeouts

- First problem (200 threads, 50 requests/s, 3 s timeout): he said the pool fills in 4 rounds, and did not count the threads freed at the timeout. He also called the growth exponential; it is linear. The answer, 50 × 3 = 150 busy threads, was explained.
- Second problem (80 requests/s): on his own, he saw that 80 × 3 = 240 overflows 200 threads. He chose 2 s and gave 40 threads left over. The exact limit, 200 ÷ 80 = 2.5 s, was given to him.

### Idempotency keys

- He first called code safe that made a new key inside every attempt. After a hint to trace the retries, he spotted that the key changes, and fixed it himself.
- A key at the top of the file is shared by two different orders. He saw that the key would be the same, but not what happens to the second order.
- His rule was "new key after each success". It breaks when the server succeeds but the response is lost: the next order reuses the old key, gets the old result, and is never placed. This was explained: use one key per order, not per success.
- Page refresh: he first suggested a ref, which is lost on refresh just like state. After a hint, he suggested browser storage.

### Next time

Recheck both topics without hints. Then backoff and jitter, circuit breakers, fallbacks and bulkheads. Review due 2026-12-29.
