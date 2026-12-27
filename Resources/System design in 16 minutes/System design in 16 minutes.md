---
type: system-design
category: video-notes
tags:
  - system-design-fundamentals
  - video-notes
source: youtube
status: to-rewrite
---

# System design in 16 minutes

Video: [Give Me 16 Minutes, I'll Give You 1000+ Hours of System Design Knowledge](https://www.youtube.com/watch?v=v3yiCJl77U8) by Eric Tech (17:50). It condenses ideas from *Designing Data-Intensive Applications* by Martin Kleppmann. The sponsor and community segments are left out.

Written by Claude from the video on 2026-12-28, at Prathamesh's request. It is not his own-words note, so the status stays `to-rewrite`.

## In one minute

- Every design starts as user, server, database. Everything else is added for a reason.
- Things will break, so limit how far a failure spreads and how fast you can undo it.
- Choose a database by how the app reads and writes, not by habit.

## Visualizers

| Page | Lessons | Artifact (private to my account) | Local file |
|---|---|---|---|
| System design basics | 1 to 4 | [Open](https://claude.ai/artifact/ViELmgzDkeMyfe98vkqBXg) | [basics.html](basics.html) |
| Scaling out | 5 | [Open](https://claude.ai/artifact/5GqouVKxQrtURPTeSErveb) | [scaling.html](scaling.html) |
| How databases work | 6 to 10 | [Open](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs) | [databases.html](databases.html) |
| How services talk | 11 | [Open](https://claude.ai/artifact/Pe36hrYBZ7rcaeXWXZGek2) | [services.html](services.html) |

The local files work in any browser. Screenshots are stored only on this machine, because this repo is public and the frames belong to the video. On GitHub, use the timestamp links.

## Where I would correct the video

- **"Wrap it in a transaction" is not enough.** Postgres defaults to [Read Committed](https://www.postgresql.org/docs/current/transaction-iso.html), which still lets two transactions act on the same old read. Use one conditional `UPDATE`, `SELECT … FOR UPDATE`, or Serializable with a retry. [Step through all five](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#acid).
- **DynamoDB was not down for 15 hours.** Its own errors lasted about 3 hours. The knock-on effects in other AWS services took the total to about 14.5 hours ([AWS report](https://aws.amazon.com/message/101925/)).
- **Splitting users A to M and N to Z is only an illustration.** Names are uneven, so real systems often hash the key.
- **A queue does not make work safe by itself.** Messages can arrive twice, so the worker needs an [idempotency key](../../Notes/Fundamentals%20of%20System%20Design%20course/Distributed%20systems/Resilience%20and%20Error%20Handling.md).
- **Scale alone is a weak reason to pick NoSQL.** The video links NoSQL with scaling. Relational databases also scale far with replicas and shards. The shape of the data is the better reason to choose.

## The 11 concepts

### 1. Every system starts as the same picture

[Watch at 2:27](https://www.youtube.com/watch?v=v3yiCJl77U8&t=147s) · [Visualizer](https://claude.ai/artifact/ViELmgzDkeMyfe98vkqBXg#diagram) · [local](basics.html#diagram)

![Video frame: Every system starts as the same picture](screenshots/01-basic-diagram.png)

- Start with four things: user, app server, database, and the answer going back.
- Add a piece only when there is a reason. A **cache** (Redis) for repeated reads, a **search engine** (Elasticsearch) for text search, a **queue** (Kafka) for work that can happen later.
- For every box, ask three questions: what if it dies, what else could go here, and how does it work inside? An interview is mostly these three.
- Frontend link: React Query is a cache in front of an API. Redis is the same idea in front of a database, shared by all users.

**Check yourself:** The cache dies. Why might the database die next?

### 2. Three goals: reliable, scalable, maintainable

[Watch at 3:42](https://www.youtube.com/watch?v=v3yiCJl77U8&t=222s) · [Visualizer](https://claude.ai/artifact/ViELmgzDkeMyfe98vkqBXg#goals) · [local](basics.html#goals)

![Video frame: Three goals: reliable, scalable, maintainable](screenshots/02-three-goals.png)

- **Reliable:** keeps working when something goes wrong.
- **Scalable:** copes when users go from hundreds to millions.
- **Maintainable:** easy for the next person, or AI agent, to change.
- The goals compete. More servers help scale but add parts that can fail and parts to look after.
- For any decision, name which goal it helps and which it hurts.

**Check yourself:** Which goal does splitting a small app into microservices hurt most?

### 3. Why systems break

[Watch at 5:51](https://www.youtube.com/watch?v=v3yiCJl77U8&t=351s) · [Visualizer](https://claude.ai/artifact/ViELmgzDkeMyfe98vkqBXg#breaks) · [local](basics.html#breaks)

![Video frame: Why systems break](screenshots/03-why-systems-break.png)

- **Hardware:** disks, power, cables.
- **Software:** a bug that waits for the one input or timing nobody tested.
- **People:** often a bad config change. The video adds AI-written code that looks right but is not.
- A shared dependency widens the damage. In October 2025 a **race condition** (the result depends on which process finishes first) emptied a DNS record for DynamoDB, and services built on it failed too.

**Check yourself:** Name one shared dependency that could take down everything you have built.

### 4. Ship without breaking production

[Watch at 6:58](https://www.youtube.com/watch?v=v3yiCJl77U8&t=418s) · [Visualizer](https://claude.ai/artifact/ViELmgzDkeMyfe98vkqBXg#rollout) · [local](basics.html#rollout)

![Video frame: Ship without breaking production](screenshots/04-safe-shipping.png)

1. **Staging:** a copy of production to test in first.
2. **Gradual rollout:** 5% of users, then 20%, then 50%, watching each step.
3. **Fast rollback:** one action brings the old version back.
4. **Monitoring:** logs and metrics that tell you before users do.

- These work as a set. Stages without monitoring only delay the damage.

**Check yourself:** Stages last 10 minutes and alerts take 45. How many users get the bug?

### 5. Scale out, not up

[Watch at 7:54](https://www.youtube.com/watch?v=v3yiCJl77U8&t=474s) · [Visualizer](https://claude.ai/artifact/5GqouVKxQrtURPTeSErveb#balancer) · [local](scaling.html#balancer)

![Video frame: Scale out, not up](screenshots/05-scale-out.png)

- **Scale up:** a bigger machine. Simple, but it has a ceiling and is still one machine.
- **Scale out:** many small machines behind a **load balancer**, which spreads requests. One can die and the rest carry on.
- **Read replicas:** copies of the database that serve reads. They do not reduce write load. [Try it](https://claude.ai/artifact/5GqouVKxQrtURPTeSErveb#replicas)
- **Sharding:** split the data across databases, which does reduce write load. A poor split makes a hot shard. [Try it](https://claude.ai/artifact/5GqouVKxQrtURPTeSErveb#hotspots)
- Go in levels: one server, then a load balancer, then replicas and shards, with caches and queues on top. Move up when traffic asks for it.

**Check yourself:** Your database is overloaded by writes. Why won't a replica help?

### 6. SQL or NoSQL

[Watch at 9:17](https://www.youtube.com/watch?v=v3yiCJl77U8&t=557s) · [Visualizer](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#models) · [local](databases.html#models)

![Video frame: SQL or NoSQL](screenshots/06-sql-or-nosql.png)

- **Document database** (MongoDB, DynamoDB): one record holds everything a page needs, so one read is enough.
- The cost is copies. If a friend's name sits in 100 documents, a rename is 100 writes.
- **Relational database** (Postgres): store each person once, link by ID, and **join** when reading. A rename is one write.
- Rule of thumb: count the joins. Many relationships, or money and tickets, lean SQL. Self-contained records at large scale lean NoSQL.
- Frontend link: this is the same choice as nested state against a normalised store.

**Check yourself:** Would you store chat messages as documents or rows? What decides it?

### 7. Transactions and ACID

[Watch at 10:44](https://www.youtube.com/watch?v=v3yiCJl77U8&t=644s) · [Visualizer](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#acid) · [local](databases.html#acid)

![Video frame: Transactions and ACID](screenshots/07-transactions.png)

- Two withdrawals read $1,500 at the same moment. Both succeed, and $1,700 leaves a $1,500 account.
- **Atomicity:** all of it happens or none of it.
- **Consistency:** your rules always hold, such as "balance is never negative".
- **Isolation:** transactions running together do not interfere.
- **Durability:** once it says saved, it survives a crash.
- Test two at the same time. This bug never appears when you click around alone.

**Check yourself:** Why does wrapping the code in BEGIN and COMMIT not fix this in Postgres by default?

### 8. Indexes

[Watch at 12:02](https://www.youtube.com/watch?v=v3yiCJl77U8&t=722s) · [Visualizer](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#indexes) · [local](databases.html#indexes)

![Video frame: Indexes](screenshots/08-indexes.png)

- With no index, finding one row means reading the table from the top.
- An index is a sorted lookup from a value, such as an email, to where its row is.
- The price is extra space, and every insert must update every index.
- Index the columns you search by, not all of them. For a slow page, look for a missing index first.

**Check yourself:** A table has 8 indexes and is mostly written to. What would you check?

### 9. LSM trees and B-trees

[Watch at 13:09](https://www.youtube.com/watch?v=v3yiCJl77U8&t=789s) · [Visualizer](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#engines) · [local](databases.html#engines)

![Video frame: LSM trees and B-trees](screenshots/09-b-tree.png)

The video credits this frame to Ben Dicken (PlanetScale).

- **LSM tree** (Cassandra): writes go to a sorted list in memory, which is saved as a sorted file when full. Files are merged later. Writes are cheap, but a read may check several files.
- **B-tree** (Postgres, SQLite): data sits in fixed-size pages arranged as a tree. A read walks down to one page. A write edits that page, and a full page splits in two.
- Both use a **write-ahead log:** write down the change first, so a crash can be replayed.
- Mostly writes, such as event logs: lean LSM. Mostly reads, such as a shop: lean B-tree.

**Check yourself:** Why does an LSM read sometimes check more than one file?

### 10. Special databases

[Watch at 14:37](https://www.youtube.com/watch?v=v3yiCJl77U8&t=877s) · [Visualizer](https://claude.ai/artifact/FDsCuXsoXJFUmTreWPPUUs#special) · [local](databases.html#special)

![Video frame: Special databases](screenshots/10-special-databases.png)

| Question | Kind | Example | Trick |
|---|---|---|---|
| Which documents mention "cat"? | Search engine | Elasticsearch | Stores word to documents |
| What happened in the last 5 minutes? | Time series | InfluxDB | Groups data by time |
| How many customers have over $500? | Column database | ClickHouse | Reads one column, not whole rows |

- Not needed on day one. Reach for one when the same kind of question stays slow.

**Check yourself:** Your dashboard sums one column over 100 million rows. Which one fits, and why?

### 11. How services talk

[Watch at 15:25](https://www.youtube.com/watch?v=v3yiCJl77U8&t=925s) · [Visualizer](https://claude.ai/artifact/Pe36hrYBZ7rcaeXWXZGek2#encoding) · [local](services.html#encoding)

![Video frame: How services talk](screenshots/11-services-talk.png)

- Start with a **monolith**, one app. Split a piece out when it must scale alone or another team owns it.
- **Encoding** turns data into bytes. The same record is 81 bytes in JSON, 33 in Protocol Buffers and 32 in Avro.
- JSON is readable, but large, cannot hold raw binary, and JavaScript loses digits above 2^53.
- Old and new code run together during a rollout, so both must read each other's messages. [Try it](https://claude.ai/artifact/Pe36hrYBZ7rcaeXWXZGek2#versions)
- **REST** for public APIs, **gRPC** for fast internal calls, a **queue** when the work can wait or the other side may be down. [Try it](https://claude.ai/artifact/Pe36hrYBZ7rcaeXWXZGek2#queue)

**Check yourself:** The email service is down for an hour. What does the user see with a direct call, and with a queue?

## In my own words

> Prathamesh fills this in.

- 
