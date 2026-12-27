<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/14-后台任务与队列.md sha256:072019e7a0534e6f1c0d1cda7a56bd71c35114f045ba7f0640441e3c5361a452 -->
# 14. Background tasks and queues

## One-sentence intuition

A background task = any work that **doesn't have to block the synchronous "request→response" path**: let the API reply to the user quickly, and hand sending email, transcoding, data cleanup and the like to workers in a queue that take their time — with retries on failure.

## Questions this lesson answers

- Why can't sending a verification email sit in the synchronous path of the registration API?
- What do Producer / Broker / Worker each do?
- What task shapes fit email, images, post-payment-callback processing, data cleanup, and reports?
- How do retries, idempotency, visibility timeouts, priorities, and scheduling work together?

---

## Core concepts in detail

### 1. Definition: running outside the request-response cycle

A single HTTP interaction between client ↔ server is the **request-response lifecycle**.

**Background job / task**: any logic executed **outside** this synchronous chain — it isn't required to "finish within milliseconds at call time"; it can be offloaded to another process and completed however you configure.

Keywords: **no blocking of the critical path**, **can be async**, **can be deferred**.

### 2. Motivation: nailing the problem down with "registration sends an email"

The synchronous way:

1. Validate email and password → write the DB → generate a verification code  
2. Call the email API (Resend / Mailgun / Brevo etc.) **on the spot**  
3. Wait for the third party to return success/failure before responding to the frontend  

Disaster scenarios:

| Situation | User experience |
|------|----------|
| Sending fails and you don't handle it | The whole registration API 500s; the user thinks registration failed |
| Sending fails but you swallow the error | The frontend says "email sent" when it wasn't → the user waits dumbly, clicks resend, fails again… |
| The third party is slow or jittery | The registration endpoint times out; the gateway cuts it off |

You don't control the third party's traffic spikes or outages — **synchronous coupling = writing someone else's stability into your P99**.

The asynchronous way:

1. Synchronous path: validate, write the DB, generate the verification code, **serialize the "data needed to send the email" (e.g. JSON) and push it into the queue**  
2. Return 200/201 immediately: "We've sent your verification email…"  
3. A **Worker** in another process picks up the task → deserializes → calls the email API  

Verification codes are usually valid for 15–20 minutes; an email delivered within milliseconds to a few seconds is entirely good enough. When the queue backs up it can stretch to the 5–10 second range — still far better than dragging registration down.

### 3. The second-biggest dividend on failure: retries

The Worker fails to send → the task fails → the framework (Celery / BullMQ / asyncq etc.) **re-enqueues** the task:

- Common **exponential backoff**: 1 minute → 2 → 4 → 8…  
- Configure a maximum number of attempts (e.g. 5)  
- Big email services rarely stay down for several minutes straight → it usually succeeds on attempt 2–3  

Inside a synchronous path it is hard to do this "try again in a few minutes" dance gracefully without dragging the user down.

### 4. Core architecture: Producer / Broker / Worker

Think of the queue as the backend's **to-do list**:

```
[Producer]  --enqueue-->  [Broker / queue]  --dequeue-->  [Worker / Consumer]
 your API process           RabbitMQ / Redis PubSub / SQS…      separate process
```

| Role | Responsibility |
|------|------|
| **Producer** | Application code: assembles all the information the task needs → serializes → **enqueues** |
| **Broker** | Holds tasks until a worker comes to take them; commonly RabbitMQ, Redis, **AWS SQS**, etc. |
| **Worker / Consumer** | A separate process (same repo different process, or a separate service): watches the queue → **dequeues** → deserializes → runs the registered handler |

On the Worker side you typically configure:

- Which queue to listen to (email queue vs push queue…)  
- The expected data structure (the deserialization contract)  
- The function that does the real work (the piece that used to live synchronously in the API)  

With multiple nodes: you can have multiple groups of Producers and multiple groups of Consumers — scale the workers horizontally and throughput doubles.

### 5. ACKs and visibility timeouts: tasks must not "evaporate"

When a worker finishes, it should send the queue an **ACK (acknowledgement)**: "done, this one can be deleted."

If the worker crashes, hangs on an external call, or times out without ACKing:

- **Visibility timeout**: the task is "invisible" to other workers until the timeout (treated as in progress); if there is still no ACK when it expires → it becomes visible to other workers again, so the task isn't lost  

Design goal: **at-least-once** delivery is common → the same task may be executed more than once → it must be **idempotent** (see below).

### 6. Typical scenario list (almost every SaaS backend hits these)

| Scenario | Why it leaves the synchronous path |
|------|----------------|
| **Sending email** | Depends on external SMTP/APIs; retryable |
| **Image/video processing** | Scaling, multi-resolution encoding; CPU-heavy and slow |
| **Generating reports** | PDF/HTML weekly and monthly reports; often paired with scheduling |
| **Push notifications** | Calls Apple/Google push services; send async after storing the device token |
| **Post-payment work** | After a successful payment: bookkeeping, granting access, sending receipts — usually async, and must be idempotent |
| **Data cleanup / account deletion** | Crosses tables and shards, deletes object storage; can take tens of seconds to minutes |
| **Cleaning up orphaned sessions** | Periodically scan the DB and delete expired sessions to free space |

### 7. Task shapes: one-off / recurring / chained / batch

#### One-off

Triggered once by a request: registration verification emails, welcome emails, password resets, notifications when someone messages you. The most common.

#### Recurring / Scheduled

By cron or in-library scheduling: send the daily report at midnight, weekly rollups on Sunday, end-of-month cleanup.

Celery / BullMQ etc. have **scheduled / cron-like** capabilities built in; you can also use system cron to trigger "enqueue".

#### Chained (parent-child dependencies) — an LMS video upload as the example

1. Upload completes (can be a presigned direct upload to S3) → the API ACKs quickly  
2. **Parent task**: transcode the video into multiple resolutions  
3. On success, in parallel:  
   - Generate thumbnails → then process them into multiple sizes  
   - Transcribe speech into captions  
4. The thumbnail task depends on the transcode; transcription and thumbnail generation can run in parallel, but both depend on "transcoding complete"  

Key point: **dependencies → chain/orchestrate; no dependencies → go parallel**. Don't knead it all into one giant task.

#### Batch

- **Account deletion**: the API returns 200 immediately + logs out (you may offer a 3–7 day cooling-off period); a Worker scans project memberships, assets, avatars, finally deletes the user and sends the "account deleted" email — one task fans out into multiple subtasks  
- **Sending the weekly report to every user in the middle of the night**: one schedule fans out into thousands of identical tasks  

### 8. Retries and idempotency — the design red line

Queues are often **at-least-once**: failed retries, visibility-timeout redelivery → **the same business operation may run twice**.

**Idempotency**: executing once and executing many times have the same side effects (or the second run safely becomes a no-op).

The account-deletion example:

- The application does multi-step DB deletes + external calls; a mid-way failure → the retry starts over from zero  
- Wrap the critical writes in application **transactions**; roll back on failure to avoid the dirty state of "half deleted"  
- For external calls (deleting from S3, sending email) use idempotency keys / check-then-act, to avoid double charging or double pinging  

Payments, inventory deductions, coupon issuance: **without idempotency, do not turn on retries**.

### 9. Priority

In real systems tasks are not equal:

| Priority intuition | Examples |
|------------|------|
| High | Fulfillment after payment confirmation, security-related alerts, password reset emails |
| Medium | Ordinary verification emails, engagement notifications |
| Low | Bulk reports, cold-data cleanup, non-critical statistics |

How to do it:

- **Multiple queues**: `critical` / `default` / `bulk`, with worker counts skewed per queue  
- Or broker-native priorities (RabbitMQ priority queues etc.)  

Avoid low-priority bulk work starving out high-priority work (starvation). Rate limiting and separate worker pools usually go in together.

### 10. Scheduling

- **Delayed tasks**: 24 hours after registration, send the "still unverified" reminder  
- **Cron expressions**: `0 0 * * *` enqueues the cleanup task at midnight every day  
- **Punctuality windows**: reports can tolerate minute-level drift; payment reconciliation needs to be stricter  

The scheduler is only responsible for "dropping the task into the queue at the appointed time"; execution still happens in the Worker — keep **scheduling and execution separated**.

### 11. Design considerations and best practices (the course checklist)

| Item | Key point |
|----|------|
| Idempotency | Safe to retry |
| Error handling and logging | It happens in another process; mishandled = business silently dropped |
| Monitoring | Queue depth, success/failure counts, failure causes; Prometheus + Grafana etc. |
| Horizontal scaling | Add workers (more Consumer nodes) |
| Ordering | If the business needs order, confirm the framework supports ordered delivery |
| External rate limits | Workers calling third parties need backoff too, to avoid 429s/bill explosions |
| **Keep tasks small and single-purpose** | One task, one responsibility; one failure must not drag down the whole big pipeline |
| **Avoid overly long tasks** | If long, split into chunks or chain them |
| Alerting | Overlong queues and dead Workers must be able to wake someone up |

Framework examples: Python **Celery**, Node **BullMQ**, Go **asyncq**; brokers: **RabbitMQ**, **Redis**, **SQS**.

### 12. The benefits, summarized

- The API is **faster and more stable**, with fewer timeouts  
- External dependency failures can be **retried**, without hijacking the user's request  
- CPU-heavy / batch / scheduled maintenance work has somewhere to live  
- User experience: the success page appears first and the email arrives shortly after — matching users' mental model  

---

## Checklist

- [ ] Can sketch the "synchronous email vs queued email" comparison  
- [ ] Can label Producer / Broker / Worker and enqueue/dequeue  
- [ ] Can explain ACK and visibility timeout  
- [ ] Can list at least 5 kinds of work suited to the background  
- [ ] Can tell one-off / cron / chain / batch apart  
- [ ] Understands that at-least-once delivery → idempotency is mandatory  
- [ ] Knows exponential backoff and maximum retry counts  
- [ ] Can design high/low priority queue separation  
- [ ] Knows to monitor queue depth and Worker health  

## Common pitfalls

1. **Putting email sending in the synchronous path** → registration success rate chained to the email vendor  
2. **Retries on non-idempotent tasks** → double charges, repeated email bombardment  
3. **Giant tasks** → one small failure redoes everything, wasting CPU  
4. **No monitoring** → the queue silently piles up; you find out when users haven't received email for a week  
5. **Worker and Web fighting over the same process** → they drag each other down; isolate processes/containers  
6. **Ignoring 429s** → a retry storm flattens the third party  
7. **Synchronously scanning the whole DB for account deletion** → gateway timeout, frontend assumes failure  

## Lessons before and after

| Direction | Content |
|------|------|
| **Before · HTTP/API** | Requests should return fast; heavy work gets dequeued |
| **Before · Lesson 12, DB** | Transactions and constraints still have to be used correctly inside tasks; account deletion is often bulk DB writes |
| **Before · Lesson 13, Caching** | Scheduled tasks can refresh trending/leaderboard caches |
| **After · Lesson 15, Search** | Index rebuilds and bulk imports can run as background tasks |
| **After · Lesson 16, Errors** | Worker error handling, degradation, and alerting matter just as much as the API's global handler |

## References and sources

- Course subtitles: `待整理的后端开发课程/14.md` (Background jobs / task queues)  
- Technologies mentioned: Celery, BullMQ, asyncq, RabbitMQ, Redis Pub/Sub, AWS SQS, Prometheus/Grafana  
