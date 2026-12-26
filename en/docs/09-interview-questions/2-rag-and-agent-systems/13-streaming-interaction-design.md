<!-- en-source: docs/09-面试题/2.RAG和Agent系统/13.流式交互设计.md sha256:57d7a4e1abe9543470626b0f36e910ab8060299550b2a6036cf1821703c4c6c0 -->
# Your agent workflow takes 30 seconds. Design the streaming user interaction, including handling for failures mid-run.
Perceived latency is a design-level problem, not an infrastructure detail. Covers progressive disclosure, server-sent events (SSE) vs WebSocket, resumability, and the mid-run failure problems most interviewees have never thought about.



**12 Your agent workflow takes 30 seconds. Design the streaming user interaction, including handling for failures mid-run.**

Key points at a glance: do not chase raw low latency; optimize time-to-first-signal and trust in the process. Carry a typed event protocol over server-sent events (SSE) (step events first, then text tokens). The workflow runs server-side with a checkpoint at every step, enabling reconnect-and-resume; even when a failure happens mid-run, never present an answer that looks complete but is actually incomplete.

## How to approach it
Reframe before designing: what users perceive is not total duration but **time-to-first-signal** and **trust in the process**. A workflow that takes 30 seconds but shows visible process state beats a 15-second one that shows nothing but a loading spinner the whole time. Nail down the task shape: a single long LLM generation, or a multi-step agent flow (plan → several tool calls → synthesize results)? The two call for different designs: plain generation streams tokens, while an agent workflow streams **events**.

### Strong reference answer
**Transport**: for one-way streaming from the model to the client, choose server-sent events (SSE) — it is simple, natively HTTP-based, and reconnects automatically via `Last‑Event‑ID`. Choose WebSocket only when the client must send input mid-stream (say, having the user approve an action).
On serverless/edge deployments, watch out for proxy buffering and function timeout limits. One typical trap in Vercel environments: the infrastructure layer silently buffers your stream data, and streaming quietly stops working.

**Event protocol design**: do not push every raw internal token of every step straight to the client. Define a typed event protocol:
`step_started("Searching order history")` (step started (“Searching order history”)),
`tool_result(summary)` (tool result (summary)),
`answer_delta(tokens)` (answer delta (tokens)),
`done(citations, usage)` (done (citations, usage)),
`error(step, recoverable?)` (error (step, recoverable?)).

The UI renders the steps as a live checklist, then streams the final answer text. That is progressive disclosure: **first feedback within 500 ms (“Searching for the relevant information...”), real business information within 2-3 seconds, then continuous progress updates**. Showing the user what the agent is doing (“checked 3 sources”) not only eases the anxiety of waiting but also raises trust in the answer.

![running](../../../../docs/09-面试题/2.RAG和Agent系统/running.png)


## Flow: it takes 30 seconds, and the user must feel the system is still working
1. The request starts; total work is expected to take 30 seconds
2. **First signal out at 500 ms: “Searching for the relevant information...”**
> Optimize time-to-first-signal and trust in the process, not raw latency. Users care that the system has started working, not exactly when the final answer lands.
3. Push a `step_started` event; a live task checklist appears in the UI
4. Push a `tool_result` summary of the tool's findings
5. Push `answer_delta`; answer text starts streaming out
6. **A step fails → retry runs; the page never freezes on a spinner**
> When the upstream service wobbles at second 7, show honestly that a retry is under way instead of freezing the UI; that is the difference between retrying and giving up on failure.
7. **Execution resumes from the checkpoint; the user sees a truthful status message**
8. **done event: citations and resource-usage stats go out**
> This event log kept on the server is both the replay source on reconnect and the record we dig through when a user reports a problem.


![design](../../../../docs/09-面试题/2.RAG和Agent系统/agentserver.png)

### Sequence diagram: client ↔ agent server
The client sends a request → the agent server receives it
The server keeps pushing the event stream;
Mid-run: step N fails → a `step_retrying` event goes out (resume from the checkpoint);
The done event follows, with citation information;
**On network disconnect: the client reconnects carrying `Last‑Event‑ID`, and the server replays the whole event log from that event onward.**
> The workflow always keeps running on the server; never bind the workflow's lifetime to the client connection staying alive.

### Example event log from a real 30-second run
```
t=0.3s    step_started     "Reading your order history"       step started: reads your order history
t=2.1s    tool_result      "Found 3 orders, most recent Aug 12" tool result: found 3 orders, most recent Aug 12
t=2.2s    step_started     "Checking shipping status"        step started: checks shipping status
t=6.8s    step_retrying    "Carrier API slow, retrying (1/2)" step retrying: carrier API slow, retrying (attempt 1/2)
t=11.0s   tool_result      "Package at regional facility since Tuesday" tool result: package sitting at the regional facility since Tuesday
t=11.1s   answer_delta     tokens...                         answer tokens streaming out
t=29.7s   done             citations=[2], usage={...}        done, with citations and resource usage
```

From the user's point of view: feedback within half a second, useful information by second 2, and when an API wobbles mid-run the page shows “retrying” instead of freezing on a spinner.
From the engineer's point of view: this log is also the debugging material.
**One typed event stream delivers three things at once: a good interaction experience, resumability, and observability. This is the core point you must land in the interview.**

### Mid-run failure handling (the differentiator between candidates), handled by failure type
1. **Transient failure (rate limit, timeout)**: retry with backoff server-side at step N, **do not cut the stream**, and emit a `step_retrying` event to tell the front end. The orchestrator needs a durable checkpoint for every step (Redis/Postgres, or a workflow engine like Temporal), and the retry resumes from the failed step N instead of rerunning everything from the start.
2. **Network disconnect**: the client reconnects carrying the last event ID, and the server replays events from the log. **The workflow runs independently on the server and never terminates because the client dropped.**
3. **Hard failure with partial output already produced**: **never leave behind an answer that looks complete but is actually incomplete**. Two options: show an explicit partial-state UI (“Steps 1-2 are done, but shipping status could not be fetched — here is what we have so far; retry?”), or roll back the text already shown. The worst move is silently truncating the output — users will assume the truncated content is the complete result.
4. **Failure after a side effect has fired (for example, the refund was initiated but the confirmation email failed to send)**: tell the user plainly which actions took effect, and retry idempotently — only the failed step.

### Metrics
- Time to first event
- p95 time to completion
- **Stream-abandonment rate (users dropping out mid-run — the core real-interaction metric)**
- Partial-failure rate

Run an A/B experiment: progressive step display vs a plain loading spinner; the visible-steps variant measurably lowers the rate at which users abandon mid-run.

### Follow-up questions the interviewer will most likely ask
> “The user closes the tab at second 20 — does the background task still run to completion?”
A: Yes. The server keeps executing, the result goes into history, and you can also send a push notification.

> “Can the user cancel the task?”
A: Use cooperative cancellation — check for a cancel signal in the gaps between steps; external side effects that already fired either run to completion or get a compensating rollback.

> “How do you stream a structured response like JSON?”
A: Stream display text all the way through and deliver the complete structured payload once everything is done; or do incremental JSON parsing carefully.

### Common mistakes
Answering only “use SSE” — the transport layer is just 10% of the work.
No checkpoint mechanism: the slightest network hiccup reruns the full 30-second flow.
Keeping truncated output after a failure, with no indication.
Exposing internal debug logs straight to the UI; step label copy is written for ordinary users, not debug output for developers.

## Key takeaways
- Perceived latency is a design problem: **first visible feedback within 500 ms; build user trust with a step checklist**.
- The workflow **runs server-side** with a durable checkpoint at every step; reconnects replay by event ID, and the task never terminates because the client closed.
- Handle failures by type: transient failures show a retry; hard failures never silently keep a truncated answer; side effects that already fired are disclosed honestly.
- Prefer SSE for transport; pick WebSocket only when the client must interact mid-stream; watch the proxy-buffering trap in edge/serverless environments.
- Push a **business event protocol** to the front end, not low-level debug logs; the event log doubles as your observability trail.

> One easily underestimated addition: even with every checkpoint implemented, the step label text itself is a leak risk. Pushing internal database table names or column names to the front end as step labels, for example, leaks information. User-facing progress messages must be isolated from internal debug logs and rewritten with sanitization.
> The progress-event channel needs the same content filtering and sanitization as the final answer output — never pass through backend-internal variable names, table names, or sensitive identifiers directly.
