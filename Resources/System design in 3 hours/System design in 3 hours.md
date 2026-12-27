---
type: system-design
category: video-notes
tags:
  - system-design-fundamentals
  - video-notes
source: youtube
status: to-rewrite
---

# System design in 3 hours

Video: [Literally Everything There Is to Know About System Design (For Sleep)](https://www.youtube.com/watch?v=NXeZgUuAXvI) by Pillow Academy (3:19:03). Sixteen chapters, each built around one real system.

Written by Claude from the video on 2026-12-28, at Prathamesh's request. It is not his own-words note, so the status stays `to-rewrite`.

## In one minute

- Do the sums first. They tell you which parts you need and which you can skip.
- Every design moves the cost somewhere: to writes or reads, to memory or time, to waiting or mistakes. Say where.
- Bursts break systems, not daily totals. Spread them, share the work, or make people queue.
- Avoid making machines agree on every step. Give each one its own numbers, blocks or cells.
- Networks lose replies, so everything gets sent twice sometimes. IDs make that harmless.

## Visualizers

| Page | Chapters | Artifact (private to my account) | Local file |
|---|---|---|---|
| Back of the envelope | 1, 16 | [Open](https://claude.ai/artifact/JDWeN9nNQ58V5WGRqbi1Sb) | [estimation.html](estimation.html) |
| Short links and feeds | 2 to 4 | [Open](https://claude.ai/artifact/6ZmCuL9UMXbhN28CYGjXjL) | [ids-and-feeds.html](ids-and-feeds.html) |
| Messages and alerts | 5 to 7 | [Open](https://claude.ai/artifact/4xFPBfAdfDUuQLSCtNajyr) | [messaging.html](messaging.html) |
| Surviving a crowd | 8, 12 to 15 | [Open](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw) | [crowds.html](crowds.html) |
| Maps, files and films | 9 to 11 | [Open](https://claude.ai/artifact/Hb3bhGNH3dHBKkJkHA4M1w) | [heavy-data.html](heavy-data.html) |

The local files work in any browser. Screenshots are stored only on this machine, because this repo is public and the frames belong to the video. On GitHub, use the timestamp links.

## Where to be careful

The figures I checked against the original posts matched the video. These points need more detail:

- **The two-number rate limiter is an estimate.** It assumes last minute's requests were spread evenly. In the visualizer's burst it lets 102 through instead of 100. On real traffic Cloudflare measured 0.003% wrong decisions over 400 million requests ([post](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)).
- **6 + 3 pieces is a common pattern, not Dropbox's published one.** [Its post](https://dropbox.tech/infrastructure/inside-the-magic-pocket) says it uses erasure coding but gives no numbers.
- **These are old snapshots.** Most figures are from 2012 to 2023. Learn the reasoning, not the counts.

I did not check the figures for Twitter, WhatsApp, YouTube, Netflix or Ticketmaster against their sources.

## 1. Back of the envelope

[Watch at 1:39](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=99s) · [Visualizer](https://claude.ai/artifact/JDWeN9nNQ58V5WGRqbi1Sb#envelope) · [local](estimation.html#envelope)

![Back of the envelope](screenshots/01-envelope.png)

- Do the sums before drawing boxes. The size decides which parts you need, and also which ones you can leave out.
- Work in this order: what it must do, how well it must do it, the numbers, the interface, the data, then the arrangement.
- Worked example: 10 million people × 2 photos a day = 20 million a day, about 230 a second, about 700 at peak. At 2 MB each that is 40 TB a day, or over 40 PB a year with three copies. So the photo files leave the database.
- 50 views a day each is about 5,800 reads a second. That is 25 reads for each write, so copies and caches pay off.
- Uptime: 99.9% allows about 8.8 hours down a year, 99.99% about 53 minutes, 99.999% about 5 minutes.
- Say your guesses out loud. A wrong guess that everyone can see is easy to fix.

**Check yourself:** Your page needs 10 services that are each up 99.9% of the time. How long is the page down each year?

## 2. A short link is a number

[Watch at 13:50](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=830s) · [Visualizer](https://claude.ai/artifact/6ZmCuL9UMXbhN28CYGjXjL#links) · [local](ids-and-feeds.html#links)

![A short link is a number](screenshots/02-counter.png)

- 100 million new links a month is only about 39 writes a second. With 100 clicks each, reads are about 3,900 a second.
- 62 symbols and 7 characters give about 3.5 trillion keys.
- Random or hashed keys repeat far earlier than you expect: around 2.4 million links, even with 3.5 trillion keys. So you must check for clashes.
- A counter turned into base 62 never repeats. Give each server its own block of a million numbers, so they rarely need to talk.
- Counters are easy to guess. Shuffle the number in a reversible way if that matters.
- A permanent redirect saves traffic, because browsers may remember it. A temporary one lets you count clicks.

**Check yourself:** Which redirect would you choose for a marketing campaign, and what does it cost you?

## 3. IDs that know the time

[Watch at 26:36](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=1596s) · [Visualizer](https://claude.ai/artifact/6ZmCuL9UMXbhN28CYGjXjL#snowflake) · [local](ids-and-feeds.html#snowflake)

![IDs that know the time](screenshots/03-snowflake.png)

- A Snowflake ID is 64 bits: one zero, 41 bits of milliseconds, 10 bits of machine, 12 bits of sequence.
- Each machine makes up to 4,096 IDs a millisecond without asking anyone. The machine number keeps them apart.
- Time comes first, so sorting by ID is roughly sorting by time.
- If a machine's clock jumps back, it must stop making IDs until the clock catches up.
- UUIDv7 uses the same idea in 128 bits: time first, then random bits.
- The lesson is bigger than IDs: design so that machines do not have to agree on every step.

**Frontend link:** JavaScript numbers are exact only up to 2^53. That is why APIs from Twitter and Discord send IDs as strings. Parse one with `Number()` and you may open the wrong post.

**Check yourself:** Two servers create an ID in the same millisecond. What stops the IDs from being equal?

## 4. Push or pull a timeline

[Watch at 38:59](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=2339s) · [Visualizer](https://claude.ai/artifact/6ZmCuL9UMXbhN28CYGjXjL#feed) · [local](ids-and-feeds.html#feed)

![Push or pull a timeline](screenshots/04-timeline-merge.png)

- Pull: gather posts when someone opens the app. Following 500 accounts means 500 lookups on every open.
- Push: copy each new post's ID into every follower's ready-made list. Reads become one lookup.
- Twitter's 2012 figures were about 300,000 timeline reads a second against about 5,000 new tweets, so push made sense.
- Push fails for celebrities. 31 million copies at 100,000 a second takes about 5 minutes.
- So use both: push normal accounts, and pull the few celebrities when the timeline opens. Time-ordered IDs make the merge cheap.
- Averages hide this. The burst breaks the system, not the daily total.

**Check yourself:** Which posts would you pull, and how would you pick the follower limit?

## 5. Two million open connections

[Watch at 50:58](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=3058s) · [Visualizer](https://claude.ai/artifact/4xFPBfAdfDUuQLSCtNajyr#connections) · [local](messaging.html#connections)

![Two million open connections](screenshots/05-connections.png)

- A server cannot call a phone that has no open connection. So each phone opens one and keeps it.
- In January 2012 one WhatsApp server held 2.28 million connections in about 35 GB, roughly 16 KB each.
- Erlang gives each phone its own tiny process, so one crash does not touch the others.
- Small heartbeats every few minutes keep a line alive. That is far cheaper than asking for news every few seconds.
- When a big server dies, everyone reconnects together. Each phone should wait a random time first. Two million over 60 seconds is about 33,000 a second.
- You also need a directory: which server is this person connected to?

**Frontend link:** This is your WebSocket reconnect code. Backoff alone keeps clients in step with each other. Add randomness.

**Check yourself:** Your WebSocket server restarts and 50,000 tabs reconnect. What should the client code do?

## 6. What the grey ticks mean

[Watch at 1:03:15](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=3795s) · [Visualizer](https://claude.ai/artifact/4xFPBfAdfDUuQLSCtNajyr#ticks) · [local](messaging.html#ticks)

![What the grey ticks mean](screenshots/06-channel-fanout.png)

- One tick: the server has saved it. Two ticks: their phone confirmed it. Blue: they opened it.
- Confirmations get lost, so senders repeat. The sending phone gives each message an ID, and the receiver drops copies.
- The server gives each chat its own running number. Phone clocks disagree, so they cannot set the order.
- A phone that was offline asks for everything after the last number it has. That also keeps several devices in step.
- Save messages. Do not save "typing…" or "online", because a lost one does not matter.
- For big channels, send one copy to each gateway server and let it hand out copies. 10,000 members on 20 gateways needs 20 long trips instead of 10,000.

**Frontend link:** The ID made on the phone is the same as a temporary ID in an optimistic update. Reconcile with it when the server answers.

**Check yourself:** The confirmation is lost and the server resends. What must the message carry so that the reader sees it once?

## 7. A tap on the shoulder

[Watch at 1:15:28](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=4528s) · [Visualizer](https://claude.ai/artifact/4xFPBfAdfDUuQLSCtNajyr#alerts) · [local](messaging.html#alerts)

![A tap on the shoulder](screenshots/07-lanes.png)

- Apple and Google keep one connection per phone, shared by every app. Your server sends to them, using a device token.
- Check before you send: does the user want it, is it a repeat, have they had too many today, is it night there, is this the right channel?
- Give urgent messages their own queue. In one shared queue, a login code behind 20 million adverts waits 200 seconds at 100,000 a second.
- A big alert brings a crowd to your own app. Send it in waves and fill the caches first.
- Tokens go stale when people delete the app. Remove them when Apple or Google says so.

**Check yourself:** Why does adding more sending servers not fully solve the login code problem?

## 8. Counting the crowd

[Watch at 1:27:37](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=5257s) · [Visualizer](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw#counter) · [local](crowds.html#counter)

![Counting the crowd](screenshots/08-sharded-counter.png)

- `views = views + 1` locks one row. Popular items then form a line behind that lock.
- Split it: 100 counters for one video, each view picks one at random, and reading adds them up.
- Or collect: each server adds up locally and saves every 10 seconds. A crash loses that last piece.
- Or log: write every view as an event and count later. It costs the most, and you can recount.
- Show a fast rough number now and a checked one later. That is why view counts sometimes pause or drop.
- Unique viewers need memory of who came. HyperLogLog estimates it in about 12 KB, with an error near 1%.

**Check yourself:** Which of the three designs would you use for likes, where people expect their own like to show at once?

## 9. The hexagon map

[Watch at 1:39:43](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=5983s) · [Visualizer](https://claude.ai/artifact/Hb3bhGNH3dHBKkJkHA4M1w#hexagons) · [local](heavy-data.html#hexagons)

![The hexagon map](screenshots/09-hexagon-rings.png)

- To find nearby drivers, cut the map into cells and look only in the cells around the rider.
- Squares have two kinds of neighbours: corners are 1.41 times farther than sides. Hexagons have one kind.
- Uber's H3 has 16 sizes. At size 9 there are about 4.84 billion cells, about 0.1 km² each.
- Searching k rings touches 3k(k+1)+1 cells: 7, 19, 37.
- The trade: seven small hexagons do not fill a big one exactly. And 12 cells at every size must be pentagons.
- Moving drivers write a lot. A million drivers reporting every 4 seconds is 250,000 updates a second, so keep it in memory.

**Check yourself:** No drivers are found within one ring. What do you do next, and what limits it?

## 10. Leaving the cloud

[Watch at 1:52:18](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=6738s) · [Visualizer](https://claude.ai/artifact/Hb3bhGNH3dHBKkJkHA4M1w#parity) · [local](heavy-data.html#parity)

![Leaving the cloud](screenshots/10-parity.png)

- Dropbox built its own storage, Magic Pocket, and moved about 90% of its data there by October 2015.
- Files are cut into blocks of up to 4 MB, named by a hash of their content. The same content is stored once.
- Names and folders live in a separate database. The storage only knows blocks.
- Three copies need 3 times the space. Six data pieces plus three parity pieces also survive three losses, for 1.5 times.
- Parity costs work to rebuild. New data is copied first and turned into parity form later.
- They ran old and new side by side and compared before trusting it. Most companies should stay in the cloud.

**Check yourself:** Both 3 copies and 6 + 3 cost disk space. Which one reads faster when a disk is dead, and why?

## 11. Boxes inside the internet

[Watch at 2:04:53](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=7493s) · [Visualizer](https://claude.ai/artifact/Hb3bhGNH3dHBKkJkHA4M1w#film) · [local](heavy-data.html#film)

![Boxes inside the internet](screenshots/11-provider-box.png)

- 10 million people at 5 Mb/s is 50 terabits a second. No single place can send that.
- Netflix puts its own servers inside internet providers. Both sides save on long-distance traffic.
- The cloud part decides (login, choices, which box). The boxes only send bytes.
- A normal CDN stores a file after someone asks. Netflix fills its boxes at night, because it can guess tomorrow's films.
- Video is cut into short pieces at several qualities. The player picks the next piece by network speed and by how much it has saved up.

**Frontend link:** The adaptive part runs in the browser. It is code in the player, such as hls.js, that picks the next chunk.

**Check yourself:** Why can Netflix fill caches ahead of time when a normal website CDN cannot?

## 12. Trillions of messages

[Watch at 2:17:21](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=8241s) · [Visualizer](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw#coalescing) · [local](crowds.html#coalescing)

![Trillions of messages](screenshots/12-coalescing.png)

- Discord moved from MongoDB to Cassandra to ScyllaDB as it grew.
- Messages are grouped by channel plus a time window, so one busy channel cannot grow one group forever.
- Hot channels still hurt: everyone reads the same group at once.
- Fix: a small service in front. If the same read is already running, new requests wait for that answer. 10,000 requests can become a few reads.
- That works only if all requests for a channel reach the same instance, so they are routed by channel.
- After the move, 72 machines did the work of 177, and slow history reads fell from 40–125 ms to about 15 ms.

**Frontend link:** React Query already does this. Two components with the same query key share one request in flight.

**Check yourself:** Why does coalescing fail if requests for one channel are spread over 20 instances?

## 13. Answers as you type

[Watch at 2:29:58](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=8998s) · [Visualizer](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw#autocomplete) · [local](crowds.html#autocomplete)

![Answers as you type](screenshots/13-autocomplete.png)

- Each keystroke is a search. Five billion searches a day at eight requests each is about 460,000 a second.
- Store words in a tree, one letter per step (a trie). Keep the ten best answers ready at every step.
- Then a request is a few steps and one read. The slow work happens offline, and the new tree is swapped in whole.
- Old data misses today's news. Mix in a small fresh layer and let old counts fade.
- Filter bad suggestions on the way out as well as when you build.
- Wait for a pause in typing and cache answers on the client. That can turn 16 requests into 3.

**Frontend link:** You know this side: debounce, cancel old requests with `AbortController`, and never let a late answer replace a newer one.

**Check yourself:** What is the cost of storing ten answers at every step, and why is it worth paying?

## 14. Please wait your turn

[Watch at 2:42:28](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=9748s) · [Visualizer](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw#limits) · [local](crowds.html#limits)

![Please wait your turn](screenshots/14-sliding-window.png)

- A limiter answers 429 when a client asks too often. It protects customers from each other.
- Fixed window: one number, but it lets double through at the edge of a minute.
- Log: exact, but it stores every timestamp.
- Sliding window with two numbers: this minute's count plus a share of last minute's. 0.75 × 42 + 18 = 49.5, just under a limit of 50.
- Stripe described four: requests per user, requests running at once, space kept for critical calls, and dropping the least important work first.
- If the limiter breaks, let traffic through. Test it silently first, then turn it on.
- Clients should wait longer after each failure, with some randomness.

**Check yourself:** A customer has 5 servers behind one address, and an attacker has 5,000 addresses. What do you count by?

## 15. The line for the concert

[Watch at 2:55:00](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=10500s) · [Visualizer](https://claude.ai/artifact/E6ppeGDEWPqoJZ8445q6Jw#queue) · [local](crowds.html#queue)

![The line for the concert](screenshots/15-waiting-room.png)

- Two goals fight: serve a huge crowd, and never sell a seat twice. So split them.
- The waiting room is simple and can take millions. It lets people in at a steady rate: 10,000 a minute means place 600,000 waits an hour.
- The shop is small and strict. Checking a seat and holding it is one step.
- A hold needs a timer, or abandoned carts lock every seat.
- Payment needs an idempotency key, so a second click does not charge twice.
- Give a random place to those who arrive early. Then nobody gains by refreshing.
- Ticketmaster's 2022 sale met about 3.5 billion requests, four times its record. Decide beforehand what happens when your estimate is wrong.

**Frontend link:** Show a real position and time, keep the place after a reload, and never poll faster than you need to.

**Check yourself:** Your hold is 8 minutes and you let in 10,000 people a minute. How many can be holding at once?

## 16. The shape of a good system

[Watch at 3:06:58](https://www.youtube.com/watch?v=NXeZgUuAXvI&t=11218s) · [Visualizer](https://claude.ai/artifact/JDWeN9nNQ58V5WGRqbi1Sb#small) · [local](estimation.html#small)

![The shape of a good system](screenshots/16-cache-layers.png)

- In 2016 Stack Overflow served about 209 million requests a day with nine main web servers, four SQL servers and two main Redis servers.
- It was one program on strong machines, with careful SQL and caching at every level. Once it even ran on a single web server by accident.
- Each extra part has a price: more to run, more to break, more to understand.
- Every design in the video picks where to pay: when writing or reading, in memory or time, in exactness or space, in waiting or mistakes.

**Check yourself:** Pick one design above. What did it make worse on purpose?

## In my own words
