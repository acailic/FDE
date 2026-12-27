<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/26-实时后端系统.md sha256:8b868c92f6e70549d874e87a14f91cc9a9e2a056e134530b0638a4674e0abaa4 -->
# 26. Realtime backend systems

## Intuition in one sentence

Request-response only allows "the browser asks, the server answers"; for a multi-user board where "someone drags a task and you see it immediately", the server must be able to speak first too — and you pay only for **events that actually happen**, not for "asking every second whether anything changed".

## Questions this lesson tackles

- Multi-user task management: A drags a task — why must B refresh before seeing it? What is HTTP's fundamental limitation?
- What do polling / long polling / SSE / WebSocket each solve, and what do they still lack?
- How many long-lived connections can one machine hold? Where do file descriptors, the port four-tuple, and memory each bind?
- With multiple instances, connections "stick" in one machine's memory — how does Pub/Sub get events delivered across instances?
- How are at-most-once, catch-up after disconnects, fan-out, and reconnect storms each handled?

---

## Core concepts in detail

### 1. The product scenario: what board "realtime" actually requires

In the earlier lessons the backend was almost always the same shape: **the browser asks → the server answers** (auth, DB, Handler/Service/Repository, caching, background jobs, object storage …).

A very ordinary requirement in a task-management product: two people are watching the same board; A drags a task from "todo" to "in progress"; B, somewhere else in the world, should see the card move **immediately** — not refresh the page, not navigate again, but a **broadcast-style** update.

Once you start thinking about how to implement it, you hit the hard limits of the HTTP model (already stressed in lesson 5):

- **The conversation is always initiated by the client**; the server cannot "speak first".
- The server can only **reply** to questions already asked, or **hold one request for a long time** before answering; but **initiating communication** is something the server cannot do.
- Therefore: if the server already holds new messages the browser never actively asked about, there is **no legitimate channel** to push that information to the browser.

Goal of this lesson: given that "the server should be able to speak first", work out what the network layer looks like, what it costs in resources, and how multiple instances hook up.

### 2. First intuition: polling

Since the server cannot notify on its own, the client's only option is: **keep asking itself, in a loop**.

The typical implementation: ask every 3 seconds — "has board `412` changed in the last 3 seconds?"

- Most of the time the answer is **no**.
- Occasionally (someone moved a task) the answer is **yes**: return the concrete change, or have the client "re-pull the whole board and re-render".

**It works, and it has legitimate scenarios**: internal tools, few users, a few seconds of delay acceptable → polling every few seconds is perfectly defensible.

But for a consumer-facing product that must be "done right and scalable", keep pushing the boundary: find **which layer breaks first**.

### 3. What polling costs

#### 3.1 Latency: on average half the interval

A 3-second interval → the **average wait for a change to appear on the other person's screen ≈ 1.5 seconds** (pure arithmetic: average latency ≈ interval / 2).

Want it to feel snappier? Change the interval to 1 second → better experience, but …

#### 3.2 Cost scales with "who is watching", not with "what happens"

Suppose 10,000 browsers have the board open at once:

| Interval | Rough QPS |
|------|----------|
| Ask every 3 seconds | ≈ 10,000 / 3 ≈ **3,333 per second** |
| Ask every 1 second | ≈ **10,000 per second** |

Every one of them is a full HTTP request: load balancer → auth middleware verifies the token → logging middleware writes a line → the Service queries the DB → JSON gets serialized. Most of the time the answer is still "nothing changed" — yet auth, logging, and the DB are consumed all the same.

Shrink the interval from 3s to 1s: the experience is about 3x better, and **the bill is about 3x worse too**.

A starker contrast: a board **untouched all day** and a board with **changes every second** can consume almost the same server resources under pure polling — because what you pay for is "the request itself", not "valuable events".

#### 3.3 Mobile: the radio and the battery

On a phone, every poll wakes the **radio** — one of the most expensive energy behaviors a phone has. Battery drains and data flows even with no changes.

#### 3.4 What this lesson aims for (design principles)

1. **The server should be able to speak first** → eliminate "idle requests".
2. **Resources should align with real events/changes**, not with "the number of browsers with the page open".

### 4. Long polling

The idea: since HTTP only allows "ask, then answer", make the server **answer a little later**.

The flow:

1. The browser sends a request; the server **does not answer right away** — it holds the request open (for up to nearly a minute), just waiting.
2. The moment there is a change → write it into the response and return → the connection closes.
3. The browser immediately opens another round of long polling.

It was written up in **RFC 6202** (which also documents its problems). The core flaw is the **gap**:

- The server finishes answering → the client processes → it sends a new request; during that window there is **no connection**.
- Average latency is about "one network round trip"; the worst case can reach three or more — and changes can be lost inside the gap.

Conclusion: usable, used for many years, but not the destination.

### 5. Server-Sent Events (SSE)

One step further: long polling "closes once it answers"; what if the **response never ends**?

#### 5.1 The mechanism (still HTTP)

1. The browser sends an ordinary **HTTP GET**.
2. The server replies **200** with `Content-Type: text/event-stream`.
3. **The connection is not closed**; whenever something happens, a little more text is written into the same connection.
4. As long as the tab/network is alive the connection stays open; it breaks only when the tab is closed. The client can reconnect per its retry policy.

**Not a new protocol**: it still travels over HTTP headers and the response body. The browser natively supports reconnection; when reconnecting it automatically sends **`Last-Event-ID`** (the ID of the last event received), so the server can "resume pushing from the breakpoint".

#### 5.2 The event format (about four fields)

The common fields:

| Field | Purpose |
|------|------|
| `id` | Event sequence number; used to catch up after a disconnect |
| `event` | Event name, e.g. `task.moved` / `task.deleted` |
| `data` | Payload, which the frontend can use directly to insert a card / update state |
| `retry` | Tells the browser how long to wait before reconnecting |

#### 5.3 SSE is not second-class

Some people think "real realtime = WebSocket; SSE is a toy" — wrong. Production cases:

- **Uber**'s driver trip-push platform: SSE.
- **LinkedIn** instant messaging (including typing indicators and read receipts): SSE.
- **Token streaming** from almost every LLM API (CLI / browser): the SSE `data` field.

The value: excellent compatibility (it is just HTTP), browser-native reconnection with `Last-Event-ID`. The key is **the choice**: does the scenario only need one-way "server → client" push?

#### 5.4 SSE's hard limit: one direction

The **Server-Sent** in the name: the server can talk all day, but the client **cannot** talk back over the same realtime connection.

A board drag must notify the server → it is still **another POST** and cannot share the SSE push connection. That is entirely sufficient for many products; if you need **both directions on the same connection**, you need WebSocket.

### 6. WebSocket: both directions on one connection

#### 6.1 The handshake — HTTP first, then upgrade

WebSocket does **not** start out as WS: first an ordinary **HTTP GET** is sent, carrying:

- `Upgrade: websocket`
- `Sec-WebSocket-Key`: the Base64 of 16 random bytes

The server:

1. Concatenates that key with the **fixed string** from the spec;
2. Computes SHA-1, then Base64;
3. Puts it in `Sec-WebSocket-Accept`;
4. Replies **101 Switching Protocols**.

That fixed string is **not encryption** (anyone can compute it) — its role is to prove that "the other side really understands WebSocket", rather than being some protocol-ignorant cache replaying an old 200.

Once the handshake completes: the connection is still open, but it is **no longer HTTP** — no methods, status codes, or regular headers; it becomes a **bidirectional frame stream**, writable by both sides at any time.

The benefit of still starting from HTTP: almost every device along the path speaks HTTP, so it traverses well.

#### 6.2 Frames and the mask bit

The RFC describes frames with a bit layout; the essentials:

- **FIN**: whether this is the last fragment of the message;
- **opcode**: 1 text, 2 binary, 8 close, 9 ping, 10 pong, 0 continuation;
- the **mask** bit + payload length (a small message's header can be just **2 bytes** — against the hundreds of bytes of HTTP headers on every long-poll request, a large bandwidth difference).

**Masking**: every frame from browser to server must be masked. Each payload byte is XORed with a 4-byte key (the key itself rides in the frame in the clear — **not encryption**).

Why does it exist? While the protocol was being designed it turned out that a malicious page could perform **cache poisoning** against intermediary caching proxies that don't understand WS — by smuggling bytes into the upgraded stream shaped like "a GET for some popular resource", making the proxy cache the attacker's content. Once the browser masks with a **random key the page's JS cannot guess**, the attacker can no longer precisely control the byte shape on the wire, and the fake HTTP request cannot be constructed. The spec requires a **random key per frame**. Masking protects the arrangement of the communication channel between you and your users — not data confidentiality.

#### 6.3 Ping / pong: telling "idle" from "dead"

Either side can send a ping (opcode 9), and the other side must pong (10) — the **heartbeat**.

The reason lies in TCP: a user steps into an elevator, a phone switches Wi-Fi ↔ cellular, and the connection can die silently — **no close, no error**. The server still holds the socket, believing the person is there. From the outside, an idle connection and a dead one look identical. The only way to tell: send something and see whether anything comes back. Common in production: a ping with no pong for about **30 seconds** → declare dead, close the connection, release resources.

### 7. How many connections can one machine hold?

Experimental context: Linux with 16 cores and about 61 GB of free memory; a minimal Go service that **only accepts and holds connections** (no business logic), measuring "how many it can hold".

#### 7.1 File descriptors

On Unix "everything is a file"; network sockets are files too → each connection occupies one FD. How many connections you can open ≈ how many files you can open.

- The default `ulimit -n` is often **1024**.
- Pushing 2000 connections, it stalls at about **1017** (stdin/out/err, the listening socket, epoll and other overheads also take FDs). On the client side this usually shows up as a **handshake timeout**, not an immediate Connection refused; the server log shows **too many open files**, and health checks may still pass — it is only refusing new connections.

Language differences: in the same shell on the same machine, Python may still see 1024; **the Go runtime raises the soft limit at startup** (because Go does not use the `select`-style FD sets with a hard cap). The "you will hit a thousand FDs" problem **exists but depends on the language**: Node/Python/Java hit it more easily; Go has far more headroom.

#### 7.2 Ports and the four-tuple

With the FD limit raised, the experiment stalls at about **28,190**, and the error becomes **cannot assign requested address**.

Check the kernel's allowed ephemeral port range (e.g. 32768–60999) → about **28,232** ports; subtract the ones already in use on the machine and it matches the measurement.

The common misconception: "the server only has 65535 ports, so at most about 65,000 connections" — **wrong**. A TCP connection is identified by a four-tuple:

**source IP + source port + destination IP + destination port**

On the server side (destination IP, destination port) is fixed; if the load-test client also has only one source IP, then **only the source port can vary** — what gets exhausted is the **client's outbound port pool**, not "the server can only open 65 thousand".

Fixing the load test: have the client dial from **multiple source addresses** (e.g. 25,000 per address × 3 = 75,000) → zero failures. This is also why production load tests often need **multiple machines**.

#### 7.3 Memory: the real ceiling

At about 75,000 idle connections, the increment of the process heap over the idle baseline works out to roughly **9.5–9.9 KB of heap per connection** (on the order of 9750 bytes). A million connections ≈ a heap of **under 10 GB** (kernel socket structures not yet counted). "A million idle connections" is feasible memory-wise on a 61 GB machine.

Note: those ~9 KB are mostly not "the socket itself" but **one goroutine + buffer per connection**. At very large scale, the common practice is **not one goroutine per connection** but watching huge numbers of sockets in one place with **epoll** and friends.

### 8. The second machine: stateless backend vs stateful connections

Production never has just one machine: autoscaling, containers dying and coming back … all of it drops connections and reconnects them.

Scenario: two instances behind a load balancer.

- Browser A → instance 1; browser B → instance 2; both have live WebSockets.
- A drags a task → **B sees nothing**.

Why: the connection state lives in **one process's memory** (the socket, the goroutine, the registry of "who is watching board 412"). Instance 2 has never heard of A — two processes, possibly in two data centers.

The whole course has been making the backend **stateless** (any instance can handle any request); this lesson says: **a persistent connection is itself state**, living in a specific process's memory, **unable to move, unable to be shared**. Once you have accepted a WebSocket, **exactly one instance in the world can talk directly to that user** — in conflict with the earlier architecture principles.

#### Sticky sessions cannot solve "two people watching at once"

Sticky sessions: the LB tries to send the same client back to the same instance (reconnects included). A still lands on instance 1, but **B is still on instance 2** — B still never learns of A's events. Sticky sessions solve "a session sticking to one box", not "broadcasting changes across instances".

#### The right answer: Publish / Subscribe

The instance where a change to board 412 happened: **do not only push locally**; **publish to some topic**; middleware (Redis / NATS / Kafka etc.) hands the event to **every instance subscribed to that topic**; each instance looks through the connections it holds, finds the sockets watching 412, and writes frames.

So: the instance that **received the change** and the instance that **actually pushes to the user** can be different machines.

### 9. At-most-once, catch-up, fan-out, reconnect storms

#### 9.1 Redis Pub/Sub: fire-and-forget

Redis's classic Pub/Sub is **at-most-once**: if some instance is not connected at the instant of publishing → the **message is gone forever** (no queueing, no delayed retry).

Deployment windows: in the few seconds between an instance going down and its replacement coming up, publishes relevant to that instance's users are **all lost**; everyone else has to wait for a refresh to see them. Be clear when choosing: when you need **at-least-once** (persistence + ack), you should consider **Redis Streams / Kafka / queues** etc., not bare Pub/Sub.

#### 9.2 Catch-up strategies

Users disconnect all the time: network switches, closing the laptop, LB idle timeouts … A production-grade realtime system needs **catch-up** in addition to "delivery".

The shape is the same as SSE: **number every message**; when reconnecting, the client declares "the last one I received was ID/sequence N"; the server re-sends starting from N+1. Uber-style platforms: the client reports a sequence, receiving increasing numbers from 0; after a disconnect it reports "I am at 2", and the service continues from 3. This corresponds to SSE's `Last-Event-ID`.

#### 9.3 Fan-out

30,000 people watching the same board → one task move ≈ **30,000 writes**. Work ≈ **events × subscribers**.

Discord has written: with about 30,000 people concurrently online in a large community, the measured fan-out of a single event was about **900 ms to 2.1 s**. The idea: do not do the whole fan-out at a single point; spread the work across the machines that **actually own the recipients' connections**.

#### 9.4 Reconnect storms

An instance holding 50,000 connections dies suddenly → clients reconnect **simultaneously**, and all of them want their initial state (which boards, which tasks, who is online) → **50,000 expensive requests in one second**. Practice from the likes of Slack: make "connecting" cheap — put what clients need at startup in an **edge cache**, so the storm does not punch through to origin/core.

### 10. Directions not expanded here that rest on the same foundation

- **Presence**: who is on the platform right now.
- **Collaborative editing**: two people changing the same content at once (Notion / Google Docs' live cursors) → a whole class of algorithms such as CRDTs.

Each of these could take many more hours; this lesson's content is the **foundation you can keep adding capabilities on top of**.

### 11. The evolution path, summarized

| Stage | Approach | Main problem |
|------|------|----------|
| Starting point | Can only answer questions the client already asked | The server cannot push proactively |
| Polling | The client asks on a timer | Cost ∝ audience size, ≠ event count; latency; battery drain |
| Long polling | Hold the request open waiting for changes | Changes lost in the re-open gap |
| SSE | An HTTP stream that never closes | Server → client only |
| WebSocket | Bidirectional frames after an HTTP upgrade | The connection is state; multiple instances need Pub/Sub etc. |
| Scale | FD → client ports → memory | Load tests need multiple sources; at very large scale, no goroutine per connection |
| Multiple instances | Pub/Sub + sequence-number catch-up | at-most-once, fan-out, reconnect storms |

---

## Checklist

- [ ] Can explain in one sentence why HTTP fundamentally cannot let "the server speak first"
- [ ] Can compute polling's average latency ≈ interval / 2, and "cost scales with users, not events"
- [ ] Can contrast long polling's gap vs SSE never closing vs WebSocket's bidirectionality
- [ ] Knows SSE's `id` / `Last-Event-ID` / browser-native reconnection
- [ ] Can narrate the WebSocket handshake (Upgrade, 101, the intent of Accept) and the **real purpose** of masking
- [ ] Knows ping/pong is for telling idle connections from dead ones
- [ ] Can explain what FDs, the four-tuple, and per-connection heap memory each limit
- [ ] Can explain why sticky sessions are not enough, and how Pub/Sub delivers across instances
- [ ] Can distinguish Redis Pub/Sub's at-most-once from the scenarios that need Streams/Kafka
- [ ] Knows what problem catch-up, fan-out, and reconnect storms each are

## Common pitfalls

| Pitfall | Explanation |
|----|------|
| "Faking realtime" with faster polling | Latency drops; the bill and the DB blow up together |
| Believing SSE is inferior to WebSocket | For one-way push, SSE is often the better fit with better compatibility |
| Treating masking as encryption | The key is plaintext; what it guards against is proxy cache poisoning |
| Long-lived connections without a heartbeat | Dead connections exhaust FDs/memory; the service is "half alive" |
| Believing a server tops out at 65535 connections | Confuses ports with the four-tuple; the load-test client's ports run out first |
| Multiple instances relying only on sticky sessions | Cannot solve "the other user is on another instance" |
| Using Redis Pub/Sub but treating it as at-least-once delivery | Messages are lost in publish windows, discovered only via refresh |
| No edge cache when an instance dies | The reconnect storm punches through to origin |

## Relation to the neighboring lessons

- **Before**: lesson 5's HTTP (client-initiated); auth/middleware; caching and background jobs; object storage; the whole series' emphasis on being **stateless**.
- **This lesson**: on top of statelessness it introduces "the connection is state", completing realtime with Pub/Sub and sequence-number catch-up.
- **After**: the testing lesson uses the same "realtime board" code to practice testing; the twelve-factor lesson revisits the tension between "stateless processes" and WebSocket state; later lessons such as Webhooks and DevOps pick up operations and external integration.

## References and sources

- Course subtitles: `待整理的后端开发课程/26.md`
- Mentioned in passing: RFC 6202 (long polling); Uber / LinkedIn / Discord / Slack engineering-practice narratives (as told in the course)
