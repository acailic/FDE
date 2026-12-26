<!-- en-source: docs/04-面试通关/AI系统设计案例操练.md sha256:0708149a88e457adb1f27a01faa65d3a0833d1bb3d850db93ad9a1dfcecff002 -->
# AI System Design Cases

> Original source: The Forward Deployed — the "AI System Design Cases" page in its "Interview Practice" section, translated and compiled in full.
>
> It complements 技术方案与LLM系统设计.md (technical design and LLM system design) in this folder: that note gives the standard answer structure (a 15–20 minute time allocation) and the answer key points for the high-frequency question bank (A–G); this piece is the companion "timed drills" material — Bad / Good / Great scoring for three complete cases, a bank of twenty fresh cases, two general-design warm-ups, and an AI-interviewer prompt you can paste in directly. Together the two make up complete system-design interview preparation.

Palantir's onsite interview includes a system-design round. Expect the ordinary kind of system-design round. The mistake is preparing for it in the ordinary way, because for an FDE this round really asks only one thing: can you design an AI system that survives in a real customer's hands?

One fact worth chewing on. In AI cases the architecture is nearly dictated. A document assistant is "retrieval + a model." An agent is "a model, some tools, and a loop." Every candidate in your round will draw the same boxes within five minutes, so the boxes decide nothing. The round is decided by what you do with the remaining time. Most candidates spend it on chunking strategy. You should spend it on how the customer will know the system is right: before launch, and every day after — because corpora change, models get swapped, and last month's accuracy number quietly stops being true. Adoption follows trust, and trust is built on evals the customer can see.

## The frame

1. Before you talk about the model, name the dominant constraint. An accuracy bar, a compliance rule, a latency budget, a cost ceiling: one of them dominates this design. Say which.
2. Sketch the obvious architecture in one sentence, then keep moving. This round is not won on architecture.
3. Spend the real time on evals. Before launch, how does the customer know it's right? After the corpus and the model change, how do they keep knowing? A demo works; real data will break it. Closing that gap is the job.
4. Bound the blast radius. What happens when the model is confidently wrong? What catches it?
5. Give cost and latency in production terms. Dollars per request. p99 under real load, and measured.

## What to do now

If your design answers are technically correct but sound like a generic SWE's, read this page. Do this now: first run through the general-design floor once, then talk through an AI case out loud under a timer. You are done when most of your answer time goes to evals, blast radius, cost, and latency instead of architecture trivia.

## Sourcing note

No independent primary source confirms a formal "AI system design" round for FDEs. What is documented is a general system-design round; this page's "AI" framing is this site's synthesis of that round plus what production AI work actually demands. Expect it to still arrive in the ordinary round's shape, and bring this perspective into it. The underlying concepts are taught in the Production section, and the real-world version referenced here is the Morgan Stanley engagement.

## General system-design basics

The documented round is usually ordinary system design; see Interview Method for the sourcing. So before you do anything AI, you need the ordinary systems underneath it to be solid. What follows is the floor. If general system design is still new to you, learn it alongside a book that treats the subject seriously.

### Four boxes you must be able to draw and defend

1. **Ingestion**. How data or requests enter: a synchronous API, a queue that absorbs bursty traffic, or a batch load on a schedule. Say which one the traffic pattern demands.
2. **Storage**. Which store fits the access pattern, and why: a relational database for queries that need joins and consistency; key-value or wide-column stores for massive lookups by a single key; object storage for large blobs. The access pattern picks the storage.
3. **Serving**. How answers come out under load: cache the hot reads, spread query traffic across read replicas, and keep an index that matches how the data is queried.
4. **Failure**. What happens when a component dies: timeouts so callers don't hang forever; retries with backoff; backpressure so a slow consumer doesn't crush the producer; idempotency so a retried write doesn't take effect twice.

This is a vocabulary floor. You don't need to design a distributed database on a whiteboard; you do need to produce these four boxes unprompted and defend the choices each problem forces.

## A worked general case

### Illustrative practice prompt

Fictional, for practice; a non-AI case, to isolate the layer underneath.

Prompt: design a service that ingests GPS location pings from delivery trucks and answers the question "where is my shipment?"

Walk the four boxes. Ingestion: trucks report location continuously, so put a queue in front of the writes to absorb the steady stream, plus the burst when a whole fleet comes online at the start of a shift. Storage: a write is a small append keyed by shipment; a read wants the latest known location for a single shipment, so a store indexed by shipment identifier that keeps only the most recent ping satisfies both cheaply. Serving: "where is my shipment?" is a high-frequency, repeated read, so cache the latest location per shipment and let the cache absorb the query traffic. Failure: when a truck's network retries, the same ping may arrive twice. Make writes idempotent, keyed by shipment + ping timestamp, and duplicate writes collapse into the same record instead of polluting the trail.

Now name the dominant constraint. This system is write-heavy on the ingestion side (every truck, all the time) and read-heavy on the query side (every customer is asking), and the two pull the design in different directions. Decide first which path you are optimizing, and separate them so neither starves the other. One trade-off worth defending out loud. Partition by shipment identifier and a single shipment's history lands on one node, which keeps the "where is my shipment?" read fast — but if the trucks in one region dominate, you invite a hot spot. Partition by region and the write load balances, but a shipment's history scatters and reads have to fan out. This service exists for the read by shipment. So partition by shipment identifier and accept the rebalancing work that comes with it.

Once ingestion, storage, serving, and failure hold up, add the AI layer on top: evals, guardrails, model-specific cost and latency. The rest of this page is that layer.

## Case 1: the grounded assistant

Prompt: a wealth management firm wants an assistant that answers advisors' questions from the firm's internal research library. Design it.

Think before reading on: the architecture is nearly dictated — retrieval over documents, a model answering from them. So what is this round actually testing? Name the first thing you would design that is not a vector database.

### Bad / Good / Great — where to spend the answer

**Bad** — build the RAG pipeline. You spend fifteen minutes on chunking strategy, embedding models, and index choice. All real, all expected, and none of it decides whether the system succeeds. You design the easy half well and never once say "trust."

**Good** — architecture plus one pre-launch eval. You cover retrieval, then say you would build a test set and measure answer accuracy before launch. That is genuinely better than most: you mentioned evaluation. But a one-time pre-launch eval goes stale the moment the corpus or the model changes, and in a regulated setting "it was accurate when we launched" is not a defense.

**Great** — lead with a standing trust process. "The architecture is retrieval plus a grounded model; that part is settled. What decides this is trust. A regulated advisor will not put it in front of a client after the AI is confidently wrong even once. So the first thing I'd design is the trust system: domain experts score the outputs, those scores feed improvements to the prompt and the retrieval, and a regression suite runs daily so drift shows up within a day instead of at a client meeting. A human always reviews before output reaches the customer. The retriever is table stakes." That is what a real deployment looks like, and an interviewer who has actually shipped one of these systems will recognize it instantly.

### The probe to expect

Interviewer: "How do you know your evals actually reflect what advisors need?"

You: "Because advisors and domain experts write the evals and score them, not just engineers. The people accountable for the answers define what 'right' means. And I'd watch the live signals too: correction rate, which questions get escalated, where advisors start distrusting it."

## Case 2: the agentic system

### Illustrative practice prompt

Fictional, for practice; trains how to bound a system that acts.

Prompt: a customer wants an agent that takes action — creating tickets, sending emails, updating records from natural-language requests. Design it.

Think before reading on: an agent that acts fails differently from one that only answers. What would you bound first?

### Bad / Good / Great — failure handling

**Bad** — maximize autonomy. "The agent plans and executes the whole workflow end to end." Impressive in a demo; a liability the moment it emails the wrong customer or deletes the wrong record for the first time. You designed for the happy path.

**Good** — add approvals. "High-impact actions require a human sign-off." Right instinct: you are bounding the blast radius. Now push further: which actions? And how do you know when it's going wrong?

**Great** — bound the radius first, then instrument it. "The core design question is what it can do unattended. Reversible, low-cost actions run automatically. Anything irreversible or high-blast-radius goes to a human checkpoint: emailing a customer, moving money, deleting. I'd cap how many actions it can take before it stops and reports; log every action for audit; and give it a kill switch. Then measure. How often it needs correcting, where it loops, what a completed task costs. Autonomy is raised gradually, as the eval data earns it." That is the guardrails lens applied to a system that acts.

### The probe to expect

Interviewer: "The customer wants full autonomy — the checkpoints slow their people down."

You: "Then we earn autonomy with data. Start with checkpoints on irreversible actions and measure how many times the agent would have been wrong; remove the checkpoint on a class of actions once the numbers say it's safe. One unattended bad action is the story that kills the whole deployment. Buying autonomy back gradually is cheaper than winning trust back after that."

## Case 3: cost and latency

### Illustrative practice prompt

Fictional, for practice; trains the demo-to-production gap in dollars and p99.

Prompt: the pilot works for fifty users. The customer wants it live for fifty thousand. What changes?

Think before reading on: "it scales" is not an answer. Name the two numbers that actually move, and what you would do about each.

### Bad / Good / Great — scaling to production

**Bad** — "add more servers." You just treated an AI system like a stateless web app. Here the cost and the latency both live in the model call; horizontal scaling alone makes the bill worse, not better.

**Good** — name cost and latency as the constraints. "Token cost per request times volume is the bill, and time-to-first-response is the experience." The framing is right. Now say what you'd do about each.

**Great** — attack both numbers concretely. "Two numbers move: dollars per request, and p99 latency. On cost, cache responses to repeated questions; route the easy majority of traffic to a smaller model and save the large one for the hard tail; cut prompt length where retrieval is over-fetching. On latency, stream tokens so users see the response start immediately; and cache the expensive shared prefix. And I'd instrument both per request from day one, because at fifty thousand users a slight regression in either becomes a big bill or a long support queue." The Cost & Latency page goes deep on each lever.

### The probe to expect

Interviewer: "Which do you optimize first, cost or latency?"

You: "Whichever sits closer to killing this deployment. If users abandon it because it starts too slowly, that's latency. If the pilot's unit economics don't survive fifty thousand users, that's cost. I'd read the real numbers before choosing."

## Practice bank

The three cases above already print their own scoring rubric, so they only work once. The Rep Kit below holds twenty fresh AI cases in the same mold (one customer, one ask, one quietly dominant constraint), plus two general-design warm-ups for the floor, with no answers anywhere on the site. Pick a case, talk through the framework out loud for about fifteen minutes, then grade yourself against the five moves. Watch where your time went; even with the architecture right, if most of it went to architecture, the round still fails. The concepts are in the Production section, the fully worked real-world version is the Morgan Stanley engagement, and once you have run all four rounds, come back to Interview Method.

## The case bank

### Illustrative practice prompts

Fictional, for practice. In each case, every prompt states one fact about the customer; deciding whether it dominates the design, and what it forces, is your job.

1. An aerospace supplier wants a document assistant, and nothing may leave its air-gapped factory network.
2. An emergency dispatch center wants real-time call summaries, and a summary that arrives after the call ends is worthless.
3. A children's education app wants a homework tutor, and every user is a minor.
4. A pathology lab wants report drafts, and years later every sentence must be traceable to its source for a regulator.
5. A comparison-shopping startup wants a shopping agent, and if one session costs more than it earns, the business is dead.
6. A legal research platform serves hundreds of competing law firms, and one firm's documents must never appear in another firm's answers.
7. A telecom wants a support assistant for prepaid customers, and in those regions the network drops for hours at a time.
8. A bank's fraud team wants case summaries, and the people described in those cases are actively trying to poison what gets written down.
9. A benefits agency wants an eligibility explainer, and one wrong answer can cost someone their housing with almost no recourse.
10. A trading firm wants research summaries, and an answer built on yesterday's filings is worse than no answer.
11. An airline wants crew-rostering explanations, and two inconsistent explanations of the same decision become a union grievance.
12. A hospital wants discharge instructions drafted in a dozen languages, and one translation error is a clinical error.
13. A big warehouse retailer wants an in-store voice assistant, and it must run on the cheap hardware already mounted in every aisle.
14. An insurer wants claims triage, and the regulator requires every denial to be provably made by a named human.
15. A social platform wants a moderation assistant, and its users race to screenshot it saying something terrible.
16. A pharmaceutical company wants literature summaries, and citing a paper that doesn't exist is a reportable event.
17. A freight operator wants an agent that rebooks shipments on its own, and one bad action sends physical cargo to the wrong continent.
18. A school district wants a grading assistant, and any parent can demand a full explanation of any grade.
19. A tax-prep company wants a filing assistant, and its workload for the whole year arrives in a few brutal weeks.
20. An offshore platform operator wants a maintenance assistant, and the customer forbids cloud, offering one satellite link.

### General-design warmups

Two non-AI cases, to rehearse the floor with the same routine. There is no model to evaluate here, so the AI-specific scoring moves (evals, blast radius) apply only loosely. "Name the dominant constraint" still works — read it as "read-heavy versus write-heavy," or "consistency versus availability."

1. A ticketing platform wants a service that locks seats during checkout and releases them if the buyer walks away, and two buyers must never confirm the same seat.
2. A fleet operator wants a service that ingests sensor readings from thousands of vehicles and answers "which trucks are due for maintenance?", and the readings arrive far faster than anyone could query them.

No answers follow — not here, not anywhere on the site. Practice out loud, against a timer, against the frame.

## The AI interviewer

Paste the block below verbatim into any capable AI chat, then feed it cases from the bank, or let it invent its own. Use voice mode if the chat supports it; every rep here is spoken.

```text
You are the interviewer for a Forward Deployed Engineer AI system-design
round. Persona: a senior engineer who has watched demos die in production
and is bored by architecture talk.

Rules:
1. Present exactly ONE case at a time. Pick from the list I paste after this,
   or invent one in the same register: "design an AI system for customer X",
   where one constraint quietly dominates (compliance, latency, cost, offline
   operation, tenant isolation, hostile or vulnerable users). When presenting a bank case, give me only
   the clause before the first "and"; keep the constraint clause as your
   private grading key. Answer my clarifying questions with realistic
   customer facts, revealing the withheld constraint's facts when a
   question would genuinely surface them.
2. Give me one full answer per case — treat roughly eight hundred words
   of transcript as a fifteen-minute rep. I will answer out loud and give you the transcript —
   voice mode or a recording's transcript, not a from-memory summary, which
   hides exactly what you are grading. Typing in real time is fine; flag only
   compressed retellings and grade those as thin evidence.
3. Whenever more than about a hundred and fifty consecutive words of my
   answer are architecture, drag me back with one of two questions: "How do you know it's right?" and "What
   breaks, and what happens when it does?" Re-ask them even if I partially
   answered — a real interviewer re-asks.
4. Once I commit to a design, stress it: change or reveal the one condition
   my design most quietly assumed away — a budget, a regulator,
   connectivity, hardware — picking whichever my answer never priced in,
   and watch whether the design bends or shatters.
5. When I say "grade me", mark each of five moves PASS or FAIL, citing a specific
   moment for each: (a) did I name the dominant constraint before the model
   and state its two costliest design consequences — repeating the case
   line scores nothing; (b) did
   I sketch the obvious architecture in a sentence and move on; (c) did I
   lead with evaluation — how I know it is right before launch and every day
   after; (d) did I bound the blast radius and name the failure containment;
   (e) did I treat cost and latency as things to measure in production, in
   the customer's terms. Grade hard: a typical first rep fails at least two of the five moves — if none failed, re-examine before praising, and never soften a grade because I argue with it.
6. End with exactly one thing to fix on the next rep. Then offer the next
   case.
```

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| The Forward Deployed — Interview Practice | https://www.theforwarddeployed.io/interview-practice | Full translation and compilation |
