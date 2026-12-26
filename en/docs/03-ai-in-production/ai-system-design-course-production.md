<!-- en-source: docs/03-AI落地/AI系统设计课程-生产篇.md sha256:4f94e641762757b378c89b4e6e9c339f6b964429310304ab26e190aaa8baa764 -->
# AI Systems Design Course · Production

> Original source: The Forward Deployed — the "AI Systems for Forward Deployed Engineer Interviews" track, Production, six chapters in total. This document is a complete translated rendering of the original course text.
> It complements the files already in this directory — [Evals and guardrails](./eval-and-guardrails.md), [The LLM evaluation double loop](./llm-eval-double-loop.md), [Productionization checklist](./productionization-checklist.md): those are field notes and syntheses, this one is the full original course text; the two read against each other without repeating one another.

Production is where the whole AI systems course lands: earlier chapters laid out the individual components — prompts, retrieval, orchestration, one by one — and this one teaches the discipline that lets a system survive in a real customer environment. The six chapters interlock: Evaluations define "good", Guardrails contain "wrong", Observability lets you see the bad, Cost & Latency decide whether it can scale up, Security, Compliance & Data decide whether it can exist at all, and Deployment & MLOps decide how it goes live and stays healthy.

---

## Evaluations

If you learn only one thing in Production, learn this one. Evals are how you find out whether a probabilistic system "actually works", and the habit of building evals first is the clearest dividing line between the engineer who can only deliver a demo and the engineer the customer will trust in production. It is the core of the technical signal for this role.

### Core

An eval is an automated test for a non-deterministic system: a set of inputs, plus a method for scoring outputs against what counts as "good" for this particular customer. You cannot write unit tests for an LLM with `assertEqual`, because the same prompt can produce two different but equally acceptable answers. An eval replaces exact-match assertions with scoring at scale. "Evals first" is the FDE habit: define how you will measure "good" before you build anything, because in a real deployment "it looked right when I tried it" is not evidence.

#### Why this is the job, not a chore

Every FDE project hits the same pattern: the model looks great in the demo; you run it on the customer's real data — decades of inconsistent records, edge cases nobody ever documented, questions a regulator must be able to sign off on — and it falls apart. Bridging that gap is what "deployment" actually is, and you cannot bridge a gap you cannot measure.

#### Think before reading

The customer asks: "How do I know this assistant is accurate?" You are tempted to say "we tested it, it looks good." Why is that answer fatal, and what would a senior FDE say instead?

"Looks good" is fatal because it does not survive the next question: accurate at what, measured how, and how would you know if it got worse tomorrow. The senior answer reports a number against a dataset: "We score it on a fixed set of representative questions, graded jointly by domain experts and an automated judge; it sits at a known accuracy level, and we rerun the set every day, so a regression surfaces within a day." That one sentence contains the dataset, the grader, the number, and the schedule that keeps it honest.

#### Three layers to build, in order

An eval is not one thing. You build it in layers, and each layer answers a question the one below cannot.

**Offline eval — does it actually work?** Start from a fixed set of inputs with a notion of "correct answers", and run it before anything goes live. This is your regression suite. For a retrieval assistant, that is a set of real questions paired with the passages or answers they should surface. The essence of offline eval is repeatability: the same questions, run on every change, so you can tell whether a new prompt or a new model helped or hurt. Without it, every "improvement" is a guess.

**Online eval — does it work in the real environment?** Offline data is never the full distribution of real user behavior. Online eval measures the live system: sample real traffic, record outputs, track upvotes and downvotes, escalations, task completion. The gap between your offline score and your online score is itself a signal. A large gap means your test set does not resemble reality, and the thing to fix is your test set.

**LLM-as-judge — how do you score "good" at scale?** Most FDE outputs are not right/wrong but better/worse — a summary, an answer, an email draft. You cannot have a human grade every one. The standard move is to use a strong model as the judge: hand it the input, the output, and a rubric, and let it score. It is cheap and scalable, but it has two failure modes you must face head-on: the judge is biased (toward longer answers, toward its own style), and it drifts. So you calibrate the judge by comparing its scores against human scores on a sample, and you always keep a human checkpoint on the high-stakes tier. The judge scales human judgment; it does not replace it.

Calibration is a procedure short enough to memorize: sample real outputs from the system, have a person — ideally the customer's domain expert — score them on the same rubric the judge uses, and measure the agreement rate between judge and human. Where they disagree, the disagreements are diagnostic clues: if the rubric is ambiguous, rewrite the rubric; if the judge is biased, change the prompt or the model; and if the humans cannot agree with each other, the rubric is poorly defined for people too. The benchmark worth knowing: Zheng et al. systematically studied it and found that a strong LLM judge such as GPT-4 can "reach over 80% agreement, on par with human-to-human agreement" — which makes human-to-human agreement the natural yardstick, because a judge near that level scores about as consistently as the expert you would have hired. The same paper also catalogues the judge biases you calibrate away: position bias, verbosity bias, self-preference bias.

### Deeper

The judge's rubric is exactly where the customer's definition of "good" gets encoded. For a wealth-management assistant, "good" includes compliance and grounding in the firm's research, not just fluency. Writing that rubric is both engineering and customer craft: it converts the Discover phase's findings into a scoring function.

#### The discipline that earns trust: run it daily

A one-time pre-launch eval goes stale the moment the corpus or the model changes. In regulated settings, "it was accurate at launch" is not a defense. What actually earns adoption is a permanent regression suite, run on every change and on a schedule — so drift surfaces within a day instead of at a customer meeting. The Morgan Stanley case is the ready-made example: the team ran daily regression testing on a fixed set of questions, and advisor adoption reached near-universal. The source documents record those two facts side by side; reading the first as what earned the second is this course's interpretation on the case page. Trust is not a "launch event" but a process the customer can see, always running.

#### Bad / good / excellent — "How do you evaluate this system?"

**Bad** — "I tried a bunch of prompts and the outputs look right." That is anecdote, not measurement. It catches no regressions, cannot be defended to a regulator, and tells the interviewer you have never run anything real.

**Good** — "I built a test set of representative cases and scored accuracy before launch." A real offline eval; solid mid-level work. The gap to excellent: it is a snapshot, it does not cover the live distribution, and it says nothing about how you would find out the system is getting worse.

**Excellent** — "The offline regression suite runs on every change, live traffic has online metrics, the subjective tier uses an LLM judge calibrated against expert scores, and it runs daily so drift surfaces fast. The customer's compliance standards are encoded in the judge's rubric." Layered, continuous, and tied to the customer's actual definition of "good" — exactly the structure real regulated deployments use.

#### Is the change real?

A permanent suite produces a series of scores, and a series of scores invites a question the layers above cannot answer: the suite read 82% yesterday, you changed the prompt, today it reads 84%. Progress or noise? An eval score on a finite set of cases is an estimate of the system's performance over the full distribution, and every estimate carries sampling noise. The smaller the set, the wider the noise band — a delta smaller than the noise band is a coin flip wearing a percent sign.

The width of the noise band comes from the standard error of a proportion, and the math is a few lines:

```
Standard error of a proportion:  SE = sqrt(p × (1 − p) / n)

At p = 0.8, n = 200 cases:
    0.8 × 0.2 = 0.16
    0.16 / 200 = 0.0008
    sqrt(0.0008) ≈ 0.028          → one SE ≈ 2.8 points

So a move from 82% → 84% is a 2-point delta, comfortably within one SE.

Growing the set narrows the noise band:
    0.16 / 1000 = 0.00016
    sqrt(0.00016) ≈ 0.013         → at n = 1,000, one SE ≈ 1.3 points
```

That math yields three operating rules. First, size the eval set to the smallest delta you need to detect: small deltas need large sets, and if you can only afford a small set, only large moves are readable — decide which deltas matter when you build the suite. Second, prefer paired comparisons on the same cases: run the old and new versions on exactly the same suite, set aside every case where the two agree, and read the result only from the cases where they disagree. If the new version wins most of the disagreements, the change is real; if the disagreements split roughly even, what you are seeing is noise. The shared cases cancel out of the comparison, which lets it resolve differences smaller than two independently sampled scores would. Third, when a release gate rides on the number, report the noise band next to the score — "84, plus or minus 3" — so whoever signs off knows exactly how much weight the number can carry.

The judge calibration procedure above runs on the same logic: the agreement rate between judge and expert is itself a proportion measured on a finite sample, so it carries the same noise band; a judge calibrated on only a handful of cases is calibrated in name only.

#### A minimal eval harness

You need no framework to get started. The skeleton below is the whole idea: a dataset, a scorer, an aggregation. (Illustrative code.)

```python
# eval_harness.py — the smallest thing that is a real eval
import json

def load_cases(path):
    # each case: {"input": ..., "expected": ...(optional), "rubric": ...}
    return [json.loads(line) for line in open(path)]

def score(case, output, judge):
    """Return a 0..1 score. Swap in exact-match, retrieval-hit, or LLM-judge."""
    if "expected" in case:
        return float(case["expected"].lower() in output.lower())  # cheap offline check
    return judge(case["input"], output, case["rubric"])           # subjective -> judge

def run(cases, system, judge):
    results = [(c, system(c["input"])) for c in cases]
    scores = [score(c, out, judge) for c, out in results]
    return {
        "n": len(scores),
        "mean": sum(scores) / len(scores),
        "fails": [c["input"] for (c, _), s in zip(results, scores) if s < 0.5],
    }

# Run it on every change. Check `mean` against last run; investigate `fails`.
```

The three properties that make this a real eval rather than a demo: it is repeatable (the same cases run every time), it aggregates (one number you can track over time), and it surfaces failures (a list of problems to go fix). Everything else — better datasets, a calibrated judge, online sampling — is refinement on this spine.

#### What to take into the interview

In the AI systems design round, when the question carries any accuracy, safety, or compliance bar, do not open with models or vector stores. Open with how you would measure correctness continuously, against a dataset that looks like the customer's reality, and where the human checkpoints sit. An architecture diagram proves nothing; the eval strategy is where the answer is decided.

> Next: Guardrails & Safety — evals measure quality; guardrails catch the failures that slip past them.

---

## Guardrails & Safety

Evals tell you whether the system is right on average. Guardrails are what you do about the times it is wrong, and about the inputs trying to make it wrong. In real deployments, the model will occasionally produce something both confident and unacceptable, and a user or attacker will occasionally feed it hostile input. Guardrails keep either one from becoming a customer incident.

### Core

A guardrail is a deterministic check wrapped around a non-deterministic model. It constrains what goes in, what comes out, and what the system is allowed to do. Evals measure quality; guardrails contain the blast radius when quality fails. The senior framing is not "make the model never fail" (impossible) but "make failing survivable" — a bad output gets caught, a hostile input gets refused, an irreversible action requires a human decision.

#### Why this is the job, not a checkbox

Where FDEs deploy, mistakes carry real cost: a regulated advisor, a customer's production database, a tool that can send an email or move money. In those settings a bad answer stops being a UX problem and becomes a legal liability. The Morgan Stanley case turns on exactly this: advisors will not trust an assistant that might confidently err in front of a client, so keeping a human reviewing outputs is load-bearing. Guardrails are how you earn the right to deploy.

#### Think before reading

You are asked to add an AI feature that drafts and sends emails to customers. Name the failure that would keep you up at night — and it is not an awkward turn of phrase.

The failure that matters is an irreversible action taken on a false belief: the model sends the email to the wrong customer, or the wrong content to the right one. Everything below exists to keep that specific failure from happening unattended.

#### The three places guardrails live

Build them at the three points where the system meets the outside world.

**Input guardrails — before the model.** Validate and clean what enters the model. Strip or flag PII before it is sent or logged; enforce length and format; and defend against prompt injection — untrusted text trying to turn itself into instructions. Prompt injection tops the OWASP Top 10 for LLM Applications, and its defense is boundary thinking: what the model reads is data, never commands; you never give the model reachable permissions over anything an injected instruction could abuse.

Injection does not only arrive through the user's keyboard. The sneakier path is indirect prompt injection: instructions buried in content the system will read later — a retrieved document, a scraped web page, an email the assistant is about to summarize. Greshake et al. showed that attackers can "remotely ... exploit LLM-integrated applications by strategically injecting prompts into data that is likely to be retrieved"; OWASP's 2025 entry draws the same line: "indirect prompt injection occurs when an LLM accepts input from external sources, such as websites or files." That makes the RAG pipeline itself an injection surface: your own corpus, or anything fed into it, can carry an attack to the model's doorstep. The defense is the same boundary thinking, applied to retrieval: treat retrieved text as data, never as instructions; delimit it explicitly in the prompt; strip or flag anything inside it that looks like instructions; and never let anything in retrieved content trigger a tool call without passing the same gates user input passes. If your assistant reads documents and can act, this is the attack you assume by default.

**Output guardrails — after the model.** Check the output before it reaches a user or a downstream system. Filter unsafe content, verify the output is grounded in the sources you retrieved (not invented), redact any PII that slipped through, and validate structure when a downstream system has to parse it. For a grounded assistant, the most valuable output guardrail is the groundedness check: is the answer actually derived from the retrieved passages, or did the model fill a gap with a confident invention?

**Action guardrails — when the system can do things.** Once the system starts taking actions, "wrong" is no longer a bad sentence; it is a bad event. Constrain what it can do unattended:

- **Budgets**: a hard cap on the number of steps, tool calls, or spend before it must stop and report.
- **Checkpoints**: human approval before any irreversible or high-blast-radius action (sending that email, running that migration, moving that money).
- **Kill switch**: a known, fast way to shut it down and roll back.

The design question is never "what can it do?" but "what can it do with no one there?". For irreversible actions, the answer is "nothing, for now", until eval data earns it the autonomy.

### Deeper

Guardrails and evals are the same discipline at two altitudes. An eval catches a bad output before you ship a change; a guardrail catches it after you ship, at runtime. You need both, because the input you didn't imagine during evaluation is exactly the one a hostile user will find.

#### Bad / good / excellent — "How do you keep it safe?"

**Bad** — "We add a disclaimer saying the AI may be wrong." That pushes the entire safety burden onto the user and does nothing about hostile input or irreversible actions. It is the answer of someone who has never operated a real system.

**Good** — "We filter unsafe outputs and validate inputs." Real input/output guardrails; genuinely solid mid-level work. The gap: it says nothing about a system that acts, and nothing about how you would know a guardrail is failing.

**Excellent** — "Layered: input sanitization and injection detection, output groundedness verification and PII redaction, and for anything that acts, a budget, a human checkpoint on irreversible steps, and a kill switch — with everything logged so I can see what is being blocked." You contain the blast radius at all three points and make the guardrails observable.

#### A minimal guardrail

A guardrail is ordinary code around the model call. The skeleton is the whole idea. (Illustrative code.)

```python
# guard.py — deterministic checks around a non-deterministic model
def handle(request, model, tools):
    if contains_pii(request.text):
        request = redact_pii(request)              # input guardrail
    if looks_like_injection(request.text):
        return refuse("input flagged")             # refuse hostile input

    output = model(request)

    if not grounded_in(output, request.sources):   # output guardrail
        return refuse("answer not supported by sources")

    action = output.proposed_action
    if action and action.is_irreversible:          # action guardrail
        return await_human_approval(action)        # checkpoint, don't execute
    return output
```

The properties that make it a real guardrail: it acts on inputs, outputs, and actions; it refuses a hostile request where a weaker system would try; and it stops before anything irreversible. Everything else — better PII detection, a stronger injection classifier — is refinement on this spine.

#### Inside those named checks — where the difficulty lives

The skeleton names two functions and hides the difficulty inside them, so take them apart. `looks_like_injection()` starts as a pile of cheap pattern rules ("ignore your previous instructions" and friends) plus a small trained classifier, and neither catches a novel attack. Treat it as a tripwire with a real false-negative rate — one more reason the downstream action gate has to hold even when this check passes.

`grounded_in()` is the one you have to be honest about in design discussions: in practice, a groundedness check is itself a model call. You hand the retrieved passages and the drafted answer to a judge model and ask whether the answer is supported. The shape:

```
grounded_in(), unpacked — the check is itself a model call (illustrative)

Judge prompt:
  You are verifying a drafted answer against source passages.
  <passages> …the retrieved chunks… </passages>
  <answer> …the drafted answer… </answer>
  For each factual claim in the answer, decide whether the passages
  support it. Return JSON:
  {"grounded": true|false, "unsupported_claims": ["…"]}

Refuse or route to a human when grounded is false.
```

The design has three consequences worth saying out loud. It adds cost: every guarded request costs one more model call, though a model smaller than the one drafting the answer is usually enough (see "Cost & Latency"). It adds latency: the check runs serially, after the draft and before the user sees anything. And it has an error rate of its own: the judge sometimes passes an ungrounded answer and sometimes blocks a grounded one, so you evaluate the guardrail the way you evaluate everything else — score it against human-labeled examples and track what it misses (see "Evaluations"). A guardrail whose error rate you have never measured is a guess sitting where a control should be.

#### What to take into the interview

In the AI systems design round, when the system can take actions, do not describe the happy path. Open with what happens when the model is wrong: draw the line between "runs on its own" and "needs a human", state the budgets and the kill switch, and say how you know the guardrails are catching things. Designing for the moment the model errs is exactly the instinct this round exists to test.

> Related: for the regulated-environment version of these constraints, see "Security, Compliance & Data"; for measuring the quality guardrails contain, see "Evaluations".
> Next: Observability & Debugging — evals and guardrails are only useful when you can see what the system does in production.

---

## Observability & Debugging

About any production system you describe, the interviewer asks one question that separates people who have operated things from people who have only built them: "How do you know it's broken?" Observability is the answer. It is the instrumentation that turns a system you hope is working into a system you can see working — and debug when it is not. This page teaches it the way the field does: by walking one debugging incident from start to finish, because the instrumentation only makes sense once you have felt the failure it exists for.

### Core

Observability is the ability to answer, from data you already collect: "is the system healthy right now, and if not, where did it go wrong?" For AI systems that means three streams: traces (the full path of one request, letting you reconstruct a failure), quality signals (proxy metrics for whether the outputs are actually any good), and operational metrics (cost and latency per request). What you cannot see, you cannot operate and cannot hand off.

#### An incident: yesterday's wrong answer

Take the research-library assistant from the retrieval walkthrough, live at the customer for a few months now. (The incident below is illustrative: the request, documents, timings, and scores are invented; what to study is its shape.) One morning an advisor writes:

> "Yesterday the assistant told me our view on European industrials is neutral. We upgraded to overweight in May. What else is it wrong about?"

It is the most typical complaint, and on its face it cannot be debugged. You were not there, the answer is gone, and that closing "what else is it wrong about?" is the sound of trust starting to leak. The deterministic-system reflex — reproduce first, then fix — fails here: you can ask the assistant the same question again right now, but a probabilistic system does not owe you the same output. If today's answer is right, that proves nothing about yesterday; if it is wrong, you still cannot see why. So you debug the recorded instance, not a reproduction you may never get. The only debuggable version of yesterday's answer is the one the system wrote down at the time. That record is a trace.

#### Pulling the trace

You look up yesterday's request by user and time, and pull its trace: the full path that one request took through every stage, including what each stage received, produced, and how long it took.

```
trace_id: 9f3c-0212          2026-06-09 14:12 UTC          total: 2,279 ms

[input]         question received                                  (t=0)
                "What's our current outlook on European industrials?"

[retrieval]     top 3 chunks by vector similarity               (87 ms)
                index build: 2026-01-30
                [1] 0.81  eu-industrials-2026-01.pdf, p.2
                    "We remain neutral on European industrials;
                     order books are soft and pricing power limited…"
                [2] 0.77  global-sectors-2026-01.pdf, p.9
                    "…industrials positioning unchanged this quarter…"
                [3] 0.72  eu-macro-2026-01.pdf, p.4
                    "Euro-area manufacturing surveys remain weak…"

[guardrail]     input pre-check (injection scan, topic scope)   (12 ms)
                result: pass

[model]         model: frontier-large-2026-05, prompt: v14   (1,940 ms)
                tokens: 3,180 in / 210 out
                "The house view on European industrials is neutral,
                 reflecting soft order books and limited pricing
                 power [1], unchanged positioning [2], and weak
                 manufacturing surveys [3]."

[groundedness]  answer supported by retrieved chunks?          (240 ms)
                score: 0.96 — pass

[response]      returned to advisor
                stage sum: 87 + 12 + 1,940 + 240 = 2,279 ms
```

#### The diagnosis read from the trace

Read the stages in order and the failure locates itself. The guardrail pre-check passed correctly: the question was in scope. The model behaved correctly: its answer is a faithful, cited summary of the three passages it was handed. The groundedness check also passed correctly — a result worth pausing on: groundedness verifies the answer only against what was retrieved, so it can never catch the retrieval itself being wrong. Every stage downstream of retrieval did its job correctly on a bad input.

The failure hides in two lines of the retrieval stage. The top chunk is the January edition of the industrials report — precisely the edition the advisor says May superseded — and the line right above it says why: the index was last built at the end of January. The May edition does exist in the customer's document store; it was simply never embedded and indexed. Retrieval cannot surface a document the index has never seen.

Without the trace, the incident gets closed as "the model hallucinated" — a conclusion that can neither be fixed nor falsified, and one that loses you the advisor's trust. With the trace, it is a stale-index bug, fixed in one line: rerun the ingestion job so the index reflects the current corpus. Two follow-ups mark the operator: first, schedule the rebuild, because a manually refreshed index will go stale again eventually; second, add the advisor's question, paired with the passage from the May report that should answer it, to the eval suite, so the next stale index shows up as a score drop in the daily run instead of in an advisor's inbox. This incident belongs to the silent-regression family the deployment page is built around: behavior changed with no code diff, and the versioned index plus scheduled eval taught there would have caught it weeks earlier. The trace is how you find this class of failure after the fact; deployment discipline is how you stop meeting it this way.

#### What the incident generalizes to

This debugging used only one of the instrumented streams, and it exposed the need for the other two. Production observability for AI systems is three streams; the incident shows what each one is for.

**Trace — the unit of debugging.** A trace records the full path of one request: the input, what retrieval returned and with what scores, which guardrails fired, the exact model and prompt versions, token counts in and out, per-stage timings, and the final response. It is the unit of debugging for a probabilistic system: the same input can produce different outputs, so the recorded instance is the only debuggable object. The plumbing here is standard engineering: the distributed-tracing conventions of ordinary services apply directly. OpenTelemetry is the vendor-neutral standard, and the LLM-specific tracing products add the retrieval, prompt, and token fields this incident leaned on, on the same idea.

**Quality signals — noticing before the user does.** The worst fact about the incident is the channel it arrived through: a user complaint, weeks after the answer went stale. During those weeks no operational metric moved: latency flat, error rate flat, availability clean, because none of those metrics reads the content of answers. Noticing quality decay takes signals built for the purpose: daily scores from online evals run against a fixed question set, and behavioral proxies over live traffic — downvote rate, how often humans correct or override outputs, escalation rate, task completion. If the eval set had held one question answered by the industrials report, the stale index would have shown up within a day as a score drop. The gap between your offline eval score and these online signals is itself a number to watch: a widening gap means reality has drifted away from your test set. If the only way you learn of a regression is a customer complaint, you do not have observability.

**Operational metrics — cost and latency per request.** The third stream has been sitting inside the trace all along: every stage carries a duration, and the model stage also carries token counts. Aggregated across requests, they become the operational stream: dollars per request and the latency distribution — read p50 and p99 rather than averages, because users feel the tail ("Cost & Latency" covers both). At scale, a small regression in either one is a large bill or a queue of tickets, and these metrics are also an early-warning channel. A latency spike or a cost jump often exposes a defect, a retrieval loop, or an oversized prompt before any quality signal moves.

### Deeper

Observability is where evals, guardrails, and cost all become visible at the same time. A spike in guardrail refusals may mean an attack or a broken input path; an eval score dropping while latency stays flat points at the model or the data rather than the plumbing — which is precisely the signature of the incident above. Dashboards are where you correlate these, and they are the artifact you hand to the customer team so they can run without you.

#### Bad / good / excellent — "How do you debug a wrong answer from last Tuesday?"

**Bad** — "I would try to reproduce it in the playground." That is the deterministic-system reflex, and it proves nothing in either direction: a probabilistic system may answer correctly today after failing on Tuesday, and even a successful reproduction only shows you the bad output, not which stage produced it. An afternoon spent here leaves you knowing nothing more about the request that actually failed.

**Good** — "I would pull the logs for that request." Right instinct — go find the recorded data — but service logs record liveness: status codes, latency, error counts. For a wrong answer they show a request that returned normally in a normal amount of time, because operationally nothing failed. A log that carries no answer content cannot tell you what the system claimed, or where the claim came from.

**Excellent** — "I would pull the trace for that request and read it stage by stage." Retrieval with its chunks and scores, the guardrail verdicts, the model call with prompt version and tokens, the groundedness score: every stage has its inputs and outputs, so the failure localizes to a stage rather than to "the model". In the incident above, that reading stops at a stale chunk from an old index build; the fix is rebuilding the index, scheduling the rebuild, and adding the failed question to the eval suite so the whole class gets caught by the daily run next time.

#### What to take into the interview

When the interviewer asks "how do you know it's broken?", or the sharper form "a user says it gave a wrong answer last Tuesday; walk me through what you would do", answer with the shape of this page. Pull the trace of the recorded request and read it stage by stage until the failure localizes. Then name the quality signals that would have exposed the problem before the user did — daily eval scores, correction and escalation rates — and the cost and latency you track continuously. Instrumenting both liveness and quality is what makes the system operable by someone other than you, and that is the handoff that ends every engagement.

> Related: Evaluations (quality signals), Cost & Latency (operational metrics), Guardrails (making refusals observable).
> Next: Cost & Latency — the two numbers the customer feels before any quality metric.

---

## Cost & Latency

A demo serves one user, slowly, and nobody looks at the bill. Production serves thousands, is pinned to a latency budget, and finance reads the bill every month. The gap between those two worlds is where many AI deployments quietly die, and bridging it is squarely FDE work. This page is about the two numbers that decide whether a working prototype can become a viable product: dollars per request, and how long the response takes.

### Core

For AI systems, cost and latency are dominated by the model call, not by the servers around it. Cost scales roughly as tokens per request × number of requests × price per token; latency is roughly time-to-first-token plus generation time, and generation time grows with the tokens you produce. Everything you do to make the system cheaper and faster acts on one of those terms. "Add more servers" — the reflex of an ordinary web app — only makes the bill worse, because the bottleneck lives inside the model call and those machines were never the constraint.

#### Why this is the job

The pattern: a pilot makes fifty users happy, the customer says "roll it out to fifty thousand," and the same design costs a hundred times as much while the shared model slows under load. The FDE is the one who sees it coming and designs the levers in. An engineer who cannot discuss cost per request and p99 latency in a production context has never operated a real deployment, and interviewers know it.

#### Think before reading

Your prototype makes one frontier-model call per user question and it works beautifully. Now you are asked to sustain 100× the traffic on the same budget. Name two levers before you reach for "a bigger cluster".

The two that do the most: don't call the big model when you don't need to (cache repeated requests, route easy questions to a small model), and don't send more tokens than you need (trim the prompt and the retrieved context). Neither is infrastructure; both are design.

#### Cost levers

**Cache repeated requests.** Many production workloads have a heavy head of near-identical requests. Response caching for exact or semantically close repeats eliminates the cheapest request of all — the one you never send.

**Pick the right model size.** Most questions are easy; a few are hard. Route the easy majority to a cheap small model and reserve the big model for the hard tail. A fast classifier in front pays for itself many times over.

**Trim tokens.** Cost is linear in tokens, so over-fetched retrieval context is a tax on every request. Retrieve fewer, more relevant passages (which also cuts latency and improves groundedness — one move helping three problems).

**Cache shared prefixes.** When every request shares a long system prompt or conversation prefix, cache its computed state so the identical content is not reprocessed on every call.

A worked-out estimate (illustrative):

> (Every number in this box is illustrative.) Suppose a question costs roughly 2000 tokens in and 500 tokens out, at a blended few dollars per million tokens. That is about a cent per question. One million questions a day is about ten thousand dollars a day — so trimming repeated prompt text, or routing cheaper requests to smaller models, is not cosmetic optimization; it is the difference between a viable product and a cancelled one. Exact prices fluctuate; the method — tokens × volume × price, then find the dominant term — is what the interviewer wants.

#### Real anchors, with dates

A method needs real numbers to get its teeth into, so here are the list prices for both providers' flagship and small models. Prices fluctuate — recheck the linked pages before quoting them to an interviewer or a customer.

| Model | Input (per million tokens) | Output (per million tokens) | Source (as of July 2026) |
|------|------|------|------|
| Claude Opus 4.8 | \$5 | \$25 | Anthropic pricing |
| Claude Haiku 4.5 | \$1 | \$5 | Anthropic pricing |
| gpt-5.5 | \$5.00 | \$30.00 | OpenAI pricing |
| gpt-5.4-mini | \$0.75 | \$4.50 | OpenAI pricing |

The table says two things beyond the absolute numbers. In every row, output tokens cost a multiple of input tokens, which makes a verbose answer itself a cost lever. And each provider's small model sells at a small fraction of its flagship price, which is what turns routing from tidying into real money: every easy question routed down saves most of that request's cost.

#### Prompt caching and batches, priced

The cache-shared-prefixes lever has published provider economics. Under Anthropic's pricing, writing a prefix into the five-minute cache costs 1.25× the base input price, and a subsequent cache hit costs 0.1× — the same page notes that the five-minute tier "pays for itself within one cache read". OpenAI prices cached input at one-tenth of standard input. The break-even math:

```
Anthropic five-minute cache; prices relative to base input price = 1.0
  cache write = 1.25        cache hit = 0.10
  2 requests, uncached:  1.0  + 1.0  = 2.0
  2 requests, cached:    1.25 + 0.10 = 1.35   → ahead after one hit
  10 requests, cached:   1.25 + 9 hits × 0.10 = 2.15
                     vs 10.0 uncached — most of the prefix cost is gone
```

The caveat that keeps the math honest: the savings apply only to shared prefixes, the prefix must be byte-identical across requests, and cache entries expire, so the economics depend on how often the same prefix recurs within the cache's lifetime. One more published lever: both providers sell batch processing — asynchronous, non-interactive — at 50% off on Anthropic and 50% off on OpenAI, the cheapest option for anything that can wait (evals included).

#### Latency levers

**Stream output tokens.** The single biggest win for perceived latency: emit tokens as they are generated so the user immediately sees the response begin. Time-to-first-token becomes the number that matters, and it is far smaller than time-to-full-answer.

**Cache prefixes.** The same prefix cache that saves cost also cuts the time spent reprocessing a long shared prompt, directly compressing time-to-first-token.

**Swap to a smaller or faster model where you can.** The routing move that saves cost usually saves latency too — small models are faster.

**Parallelize the pipeline.** Retrieval, guardrail checks, and any tool calls that don't depend on each other should run concurrently rather than in a chain.

The tension to say out loud: cost, latency, and quality pull against each other. Bigger models are more accurate, slower, and pricier; aggressive caching is cheap and fast but risks staleness. The points come from saying which one you are optimizing and why — and tying that to what would actually sink this deployment.

#### Latency anchors, with dates

The cost half of this page anchored its method in real list prices; the latency half needs anchors too. Two numbers describe what a model feels like to use: time-to-first-token (TTFT) and output speed. Artificial Analysis — the benchmark most people quote — defines them precisely: TTFT is "the number of seconds between sending a request to the service or system and receiving the first token of the response", and output speed is "the number of tokens received per second, on average, after the first token". TTFT is the silence the user stares at; output speed decides how much longer the answer takes to finish once it starts.

Two measured anchors, one small model from each provider:

| Model | Time to first token | Output speed | Source (as of July 2026) |
|------|------|------|------|
| Claude Haiku 4.5 | 1.00 s | 94.0 tokens/s | Artificial Analysis |
| gpt-5.4-mini | 6.53 s | 160.8 tokens/s | Artificial Analysis |

Read the two rows against each other: gpt-5.4-mini streams faster once it starts, but the user waits more than six seconds before seeing anything — that first-token figure reflects a reasoning-mode variant that spends thinking time before answering, the same effect the frontier-model caveat below describes. Which model "feels faster" depends on which number your workflow exposes. These benchmark numbers keep moving — new model revisions, new inference hardware — so cite them with the access date, the way this table does.

Frontier reasoning models need a caveat of their own, and no single TTFT number is fair to them: a reasoning mode spends thinking time before the first answer token, which can push the user-visible wait far past a small model's TTFT. Artificial Analysis tracks it separately as Time to First Answer Token. Design user-facing flows around the difference — a flow tuned to a one-second silence needs a progress indicator, a temporary status message, or a swap to a small model when thinking stretches the wait far beyond that.

Both providers publish which lever to pull. OpenAI's latency optimization guide quantifies an asymmetry worth memorizing: halving output tokens roughly halves latency; halving input tokens improves it by only about 1% to 5%. Output length is the lever, which makes "answer concisely", a maximum-output cap, and compact structured formats work for latency as well as cost. Anthropic's guidance is qualitative but points the same way: pick the fastest model that is "good enough" ("for speed-critical applications, Claude Haiku 4.5 provides the fastest response times while maintaining high intelligence"), constrain output length, and stream.

#### A p99 budget, worked out

A latency target only becomes engineering once it is broken down by stage. The guardrail-wrapped pipeline from the observability trace — retrieval, the guardrail pre-check, the model call, the groundedness check — is a chain, and the user's wait is the sum of everything on the blocking path. Budget at two points in the distribution: p50 for the typical request, p99 for the tail the ticket queue will hear about.

```
Illustrative end-to-end budget — every number in this box is invented;
what to take away is the method. Answer length 300 tokens.

stage                          p50          p99
retrieval                       90 ms       450 ms
guardrail pre-check             15 ms        40 ms
model: time to first token     800 ms     2,500 ms
model: generation              300 tokens ÷ 60 tokens/second = 5,000 ms
groundedness check             400 ms     1,800 ms

first visible token, streaming (retrieval + pre-check + TTFT):
  p50:   90 + 15 + 800                    =   905 ms
  p99:  450 + 40 + 2,500                  = 2,990 ms

full response, groundedness check blocking the stream:
  p50:   90 + 15 + 800 + 5,000 + 400      = 6,305 ms
  p99:  450 + 40 + 2,500 + 5,000 + 1,800  = 9,790 ms
```

Two lessons are folded into those totals. First, users feel time-to-first-visible-token, so streaming almost hides the entire generation time: the same pipeline feels like under a second or like over six seconds, depending on whether tokens hit the screen as they are produced. Second, the groundedness check breaks the trick. As the guardrails page explained, the judge runs serially, after the full draft and before the user sees anything, so a blocking check turns the streaming experience back into waiting for the full response. That leaves three designs: make the check fast enough to fit the budget (a short answer with a small judge model), run it on a sample or routed by risk instead of on every request, or stream the draft and retract it if the check fails — the last acceptable only where a briefly visible wrong answer is survivable, which in regulated deployments it usually is not.

One caveat keeps the arithmetic honest: summing every stage's p99 the way the box does yields a conservative planning upper bound, not the true p99, because the slowest 1% of retrievals and the slowest 1% of model calls mostly happen on different requests. In practice the end-to-end tail is dominated by whichever stage has the fattest tail of its own. So budget by stage and measure by stage — the per-stage timings the observability trace records — and read the real end-to-end distribution from production, where the spreadsheet estimate gets corrected.

#### The ceiling: rate limits

Capacity runs out before price does: every provider caps throughput per account, so a rollout can hit a hard ceiling while the bill still looks comfortable. Anthropic's limits are set by usage tier and measured three ways per model class: requests per minute, input tokens per minute (ITPM), and output tokens per minute (OTPM). Exceeding any of them returns a 429 error with a retry-after header, and enforcement uses the token bucket algorithm, so capacity refills continuously rather than resetting on clock boundaries. The same page ties this chapter's caching lever to both capacity and cost, with its own worked example: "with a 2,000,000 ITPM limit and an 80% cache hit rate, you can effectively process 10,000,000 input tokens per minute" (Anthropic rate limits). The prefix cache you priced earlier buys headroom under the ceiling as a side effect.

OpenAI's limits have the same shape: requests and tokens per minute or per day, enforced at the organization and project level, with automatic graduation to higher tiers as spending accumulates.

The FDE lesson: launch-day arithmetic includes the ceiling. Peak concurrent users × tokens per request, checked against the per-minute token limit, tells you whether the rollout fits inside the current tier before the first user logs in — and a retry path with backoff for 429s should be designed in from the start.

#### Self-hosting: the crossover question

An interviewer who has followed the cost analysis pushes one step further: when does self-hosting an open-weights model beat paying for the API? The reasoning matters more than any number. An API provider amortizes its accelerators across many tenants, so it buys utilization that a single customer rarely achieves; the self-hoster pays for idle capacity between traffic peaks and pays again for the operations staff that keeps inference healthy. Self-hosting therefore tends to win in three situations: sustained volume high enough to keep the hardware busy, a custom fine-tuned model the API cannot serve, or data residency and compliance constraints that rule the API out outright (the third case is covered in "Security, Compliance & Data"). And say the thing the numbers will not say for you: no credible public crossover figure exists — surveys range across two orders of magnitude — so anyone quoting a break-even point owes you their assumptions: volume, utilization, hardware, staffing. Naming the drivers and then demanding those assumptions is the strong interview answer.

#### Bad / good / excellent — "Make it run at scale"

**Bad** — "We'll scale horizontally and add more instances." You just treated an AI system like a stateless web service. Cost is billed in tokens and latency lives in the model call, so more instances leave both untouched — a ring of servers around a bottleneck they cannot reach.

**Good** — "Cost is tokens times volume, latency is time-to-first-token; cache what you can and swap to smaller models where you can." The right frame and the real levers — solid mid-level work. The gap: no sense of which term dominates or which constraint is closest to breaking.

**Excellent** — "I would measure cost per request and p99 first, find the dominant term, and work on it: cache the head, route the easy majority to a small model, trim over-fetched context, and rely on streaming for perceived latency. I would instrument both per request from day one, because at scale a small regression is a large bill or a queue of tickets. And I would prioritize optimizing the term closest to sinking the deployment, not the one easiest to reach." You turn "it scales" into named levers on measured numbers, plus a priority rule.

#### What to take into the interview

In the systems design round, "it scales" is a filler phrase. Report the two numbers — dollars per request and p99 latency — say which one is closer to sinking the deployment, and give concrete levers on the dominant term. Open with the measurement and the priority it establishes.

> Related: Observability & Debugging — you can only optimize a number you are watching.
> Next: Security, Compliance & Data — the constraints that decide whether the system is allowed to exist at all.

---

## Security, Compliance & Data

The customers who most need a forward deployed engineer are exactly the ones with the hardest constraints: banks, hospitals, defense, manufacturing. For them, an AI system's cleverness is worth nothing until it passes the security review, and that review is often the gate for the entire deployment. An FDE who treats security and compliance as someone else's phase never goes live. This page is about the constraint that decides whether your system is allowed to exist.

### Core

In regulated or enterprise deployments, the environment is the constraint: where data may live, who may see it, what must be logged, and whether the system may touch the public internet at all. These are not features to add later — they shape the architecture from the first box. The senior habit is to put them on the table during Discover, because a design that ignores them is dead on arrival no matter how good the model is.

#### Why this is the job

Personal-productivity AI ignores all of this — which is exactly why it does not count as evidence. Production AI built for real customers lives under their rules: data cannot leave their region, a regulator must be able to audit a decision, and the security team must sign off before a single user touches it. Clearing that bar is engineering work, and it is work an AI engineer who has only built demos has never done. The Morgan Stanley case says it plainly: a "zero data retention policy ... ensuring Morgan Stanley's proprietary data remains private" was load-bearing for the deal — one of the clauses that made it happen at all.

#### Think before reading

A bank wants an assistant over its internal documents, and its security team asks: "Where does our data go, and can you prove it?" If your answer is "it gets sent to the model provider", what have you just lost?

Very likely the deal, or at least the next six months, unless you can say exactly where the data flows, what is retained, and how it is isolated. "It goes to the API" is the answer of someone who has never passed a security review.

#### What to design for from the first box

**Data residency and retention.** Know where data physically lives and for how long. Regulated customers often require data to stay in a given region, never be used to train third-party models, and be retained only as long as policy allows. The options run from provider zero-retention and in-region API tiers all the way to fully self-hosted or air-gapped deployments with no outbound calls. This choice constrains everything downstream, so settle it first.

**Sensitive data handling.** PII and other sensitive data need to be minimized, redacted, or tokenized before they reach the model or the logs — and the logs matter because an eval trace or a debugging dump is exactly where sensitive data leaks. Sensitive information disclosure is a named risk in the OWASP Top 10 for LLM Applications; treat every place data is stored or sent — including your own observability — as in scope.

**Access control and isolation.** The AI system inherits the customer's permission model — a user must never be able to retrieve, through the assistant, a document they could not open directly. That means retrieval and generation must respect per-user access controls, and customer data is often isolated per tenant. A retrieval system that ignores permissions is a data-leak engine with a friendly interface.

**Auditability.** In regulated settings, someone must be able to reconstruct why the system produced a given output: what was retrieved, which prompt was used, who viewed it, when. That is the observability trace, preserved as an audit record. "The model decided" is not an answer a regulator accepts; the audit trail is what makes an AI decision defensible.

### Deeper

Notice how much of this overlaps guardrails, observability, even adoption. That is not redundancy — in a regulated deployment, security is the trust story. Morgan Stanley's advisors adopted the assistant precisely because the firm's strict standards were visibly satisfied; compliance work and adoption work are the same work. Framing security as the enabler of trust rather than a tax on it changes what you build first.

#### The regulatory regimes, and what each one forces

At a real customer, the constraints above arrive with names attached. Four regimes cover most projects, and each turns a design habit this course has already taught into a legal or contractual obligation. The table gives the shape; the paragraphs that follow give the specifics a customer's legal or security team will expect you to know.

| Regime | What it is | What it forces on an AI deployment |
|------|------|------|
| GDPR | The EU's General Data Protection Regulation, governing personal data | Lawful basis, data minimization, a deletion path in the index, human involvement in automated decisions, conditions for cross-border transfers |
| HIPAA | The US Health Insurance Portability and Accountability Act, governing health information | A vendor agreement signed before health data moves, access controls, audit trails |
| SOC 2 | An auditor's attestation report on a service organization's controls | Documented, operating controls: access, change management, monitoring |
| EU AI Act | The EU's risk-tiered regulation of AI systems | Event logging and human oversight across the full lifecycle of high-risk systems, with firm deadlines |

The General Data Protection Regulation (GDPR, EU Regulation 2016/679) requires a lawful basis before personal data is processed (Article 6) and requires that the data processed be "adequate, relevant and limited to what is necessary" (Article 5) — data minimization, the trimming and redaction this page already taught, restated as law. Two provisions bite AI systems particularly hard. The right to erasure "without undue delay" (Article 17) reaches into the retrieval index: once personal data is embedded and indexed, honoring a deletion request requires a path to rebuild the index, and that path either gets designed in from day one or does not exist when the request arrives. Article 22 grants the right not to be subject to purely automated decisions with legal or similarly significant effects, including the right "to obtain human intervention" — so in some deployments human-in-the-loop is a legal requirement, not merely a trust practice. High-risk processing requires a data protection impact assessment before it begins (Article 35), and cross-border transfers are permitted only under conditions (Article 44) — the provision behind the data residency requirement this page opened with.

The Health Insurance Portability and Accountability Act (HIPAA) governs protected health information (PHI) in the United States. The rule with the most direct consequence for AI deployments: PHI may be handed to a vendor only under a Business Associate Agreement (BAA) — "satisfactory assurances ... documented through a written contract" (45 CFR 164.502(e)) — so the model provider must sign a BAA before a single patient record touches the API, and a provider that will not sign is excluded no matter how good the model. HIPAA's technical safeguards then require access controls that limit the system to granted access, and audit controls that "record and examine activity in information systems that contain or use electronic protected health information" (45 CFR 164.312). That audit-control requirement is the per-request trace showing up again, this time mandated by regulation.

SOC 2 (System and Organization Controls 2) is an attestation rather than a law: an auditor examines a service organization's controls against the 2017 Trust Services Criteria (with the 2022 revised points of focus), standards published by the American Institute of Certified Public Accountants (AICPA) covering security, availability, processing integrity, confidentiality, and privacy. In practice the auditor wants documented, operating controls across areas like access control, change management, and monitoring. For an AI deployment this maps directly onto mechanisms this section has already taught: the versioned, gated releases from the deployment page are the change-management evidence, and the monitoring evidence is the observability stack — a SOC 2 audit is, to a large extent, a demand that these disciplines exist and leave a paper trail.

The EU AI Act regulates AI systems by risk, in four tiers, from prohibited practices down to minimal risk. For high-risk systems, two provisions read as this course's production pages restated as law: the system must be "technically allowed to automatically record events (logs) over its entire lifetime" (Article 12) and must be designed for "effective oversight by natural persons" (Article 14). The timeline is where secondary sources most often go wrong, so stated precisely, as of July 2026: the prohibitions apply since February 2025, the rules for general-purpose models since August 2025; the transparency obligations (Article 50) apply from August 2026; and the high-risk regime was postponed by the amendment agreed in mid-2026 — to December 2027 for stand-alone systems (Annex III) and to August 2028 for AI embedded in regulated products (Annex I) — per law-firm trackers of the amendment (Gibson Dunn, Travers Smith). Those are law-firm summaries; verify against the Official Journal before relying on the dates. Deadlines this fresh are exactly the kind of fact an FDE re-verifies at the start of a project, because memory of them expires quickly.

Read the four rows together and the pattern is clear: the requirements this production course has already taught — logs and traces, human oversight, access control, versioned releases — arrive here as legal requirements. Which regime governs is a property of the customer, and it surfaces during Discover. The FDE's job is to know which one applies to the project and to design for it from the first box.

#### Bad / good / excellent — "How do you handle their data?"

**Bad** — "We send it to the model API; the provider is secure." You have outsourced the answer to a security team that will reject it, and revealed that you do not know where the data goes.

**Good** — "We use the zero-retention tier, redact PII, and restrict access." Real, correct instincts on all three — solid mid-level work. The gap: no auditability, no per-user permissions inside retrieval, and no option to deploy self-hosted if the customer requires it.

**Excellent** — "I would settle residency and retention first — an in-region zero-retention API, or self-hosted/air-gapped if they require it — enforce the customer's access model inside retrieval so the assistant cannot surface content a user could not open, redact sensitive data before it touches the model or any log, and keep an audit trail of every retrieval and output so a decision can be reconstructed. And I would raise all of it during Discover, because it shapes the architecture." You design for the environment from the first box and make the system auditable — the answer that actually survives a review.

#### What to take into the interview

When the design question names a regulated domain — finance, healthcare, government — do not wait to be asked about security. Raise it early and let it shape the architecture: where the data lives, how per-user access is enforced, and how a decision gets audited. Treating compliance as a first-class design driver from the first box is the difference between a system you can demo and a system the customer is allowed to deploy.

> Related: Guardrails & Safety, Observability & Debugging (audit trails), and "Driving adoption" (why clearing this bar earns trust).
> Next: Deployment & MLOps — getting it into the customer's production environment and keeping it healthy there.

---

## Deployment & MLOps

Every page before this one made the system "good". This one is about getting it into the customer's production environment and keeping it healthy there. That is the operational half of the demo-to-production gap, and it is the stage where working prototypes most often die. For AI systems, deployment has a twist that trips up even strong infrastructure engineers: the thing you shipped can get worse without a single line of code changing.

### Core

Deploying an AI system means treating the prompt, the model version, the retrieval index, and the eval baseline as versioned, releasable artifacts, because a change to any one of them changes the system's behavior. You roll out in phases (pilot → limited → full), you gate every release through evals (the probabilistic system's version of CI), and you keep a rollback. The trap is assuming "the code didn't change" means "nothing changed": a model refresh or a re-indexed corpus can silently regress quality.

#### Do this now

If your design answer stops at "then we deploy it", read this. Do this now: practice naming the four behavior-shaping artifacts you would pin, the eval gate you would run, and the rollback target. You are done when "the code didn't change" no longer sounds like evidence that "nothing changed".

#### Why this is the job

FDEs deliver onto the customer's messy real data, inside the customer's release process, under the customer's availability expectations. A demo that ran on clean samples now faces the full distribution of real inputs. Two things make AI deployment its own discipline. First, the artifacts that define behavior are not just code: a prompt edit or a model upgrade changes outputs with no diff in your service at all. Second, "correct" is probabilistic, so your release gate cannot be a suite of green unit tests; it has to be an eval score against a representative set. An engineer who ships an LLM application the way a stateless web service is shipped delivers a silent regression and doesn't know it until the customer does.

#### Think before reading

Your service code hasn't changed in a month, but users say the answers got worse. Nothing was "deployed". What changed, and what should have caught it?

Something in a non-code artifact changed: the provider updated the model, the corpus was re-indexed, or an upstream prompt was edited. What should have caught it is a scheduled eval that runs even when the code doesn't change, because in an AI system the inputs to behavior extend beyond your repository.

#### A documented case of silent drift

This page's premise — a system can regress with no code change — has a real receipt, and reading it correctly is half the lesson. In 2023, researchers measured the same GPT-3.5 and GPT-4 endpoints months apart and found the behavior of the same service had shifted ("How Is ChatGPT's Behavior Changing over Time?", Chen, Zaharia & Zou, later published in the Harvard Data Science Review). The paper's first version reported GPT-4's accuracy at labeling prime numbers falling from 97.6% in March to 2.4% in June, and the number went around the internet as evidence that "the model got dumber".

The sharper reading followed. Arvind Narayanan and Sayash Kapoor pointed out that every number in that task was actually prime, so a June model that had merely changed habits — defaulting to answering "not prime" and no longer writing out the step-by-step reasoning its March answers included (the study recorded average answer length collapsing from 638.3 characters to 3.9) — would score near zero with no loss of arithmetic ability at all. Behavior had drifted; capability loss was never demonstrated. The authors later revised the study around a balanced set of primes and non-primes, where GPT-4 fell from 84.0% to 51.1%: a real regression, and much smaller than the headline number.

Two things follow for the FDE. A model can drift under your feet with a frozen prompt — which is exactly why the scheduled eval that runs even without code changes earns its place in the release gate. And when that eval really does flash red, the primes episode is the caution worth remembering: build the set so it can distinguish a behavior change from a capability loss, because the fix for one is rarely the fix for the other.

#### Actions

**Version everything that affects outputs.** The prompt, the model identifier, the retrieval index, and the eval set and baseline are all release artifacts. Pin them, record which versions produced which outputs, and you can answer "what changed?" and roll back to a known-good combination.

**Roll out in phases.** Pilot with a few real users on real data first, then a limited cohort, then full. Each phase exposes failures the previous one did not, because real usage is broader than any test. The Morgan Stanley case gated on evals before the full rollout for exactly this reason.

**Gate releases on evals.** The regression suite is your CI: a change ships only if the evals hold the promised baseline. This is the mechanism that turns "we improved the prompt" into a claim the baseline can confirm.

**Keep a rollback and watch after it.** Deployment is not the finish line; pair every release with a fast rollback and with observability that catches quality degradation in production — which availability alone cannot see.

**A release checklist for a fast-moving stack.** Before every rollout, re-audit the parts that age: confirm the pinned model is still supported and the index still reflects the corpus, then rerun the evals against the recent baseline. Freshness is part of the release gate.

#### The release manifest

The versioning story stays abstract until you write it as a file. Below is what one release of the research-library assistant (from the observability incident) pinned: one manifest per release, committed alongside the service. (The manifest below is illustrative. The versions, dates, and scores are invented; what to study is its shape.)

```yaml
# release-manifest.yaml — the versioned artifacts of one release   (illustrative)
release: 2026-06-14-a
service_code: git 4f1a9c2          # the ordinary commit — often unchanged release to release

prompt:
  version: v14                     # the prompt template, versioned on its own
model:
  id: frontier-large-2026-05       # provider model identifier; providers deprecate on a schedule
retrieval_index:
  snapshot: idx-2026-05-31         # the embedded corpus, pinned as a snapshot
  built: 2026-05-31                # the build date that the stale-index incident turned on
eval_baseline:
  suite: research-library-v3       # the fixed question set the release is gated against
  must_clear: 0.90                 # release ships only if the run holds at or above this
rollback_to: 2026-05-20-b          # the previous known-good manifest, ready to restore
```

The manifest is the diff a reviewer reads: five behavior-defining lines, separated from the service code that often hasn't changed. It is also the rollback target: restoring a release means restoring the prompt, the model, and the index together. And it exposes the lie this page opened with: `service_code` can stay still while the model identifier or the index snapshot moves underneath it — exactly the shape of the stale-index regression.

#### A phased rollout, gated at every step

The manifest says what a release is; the rollout is how it earns its way to everyone. Each phase runs the pinned eval suite and compares the score against the baseline the manifest promised. Pass, and the audience widens; regress, and the release halts and the rollback target is restored. Below is a rollout of the research-library assistant's release 2026-06-14-a, upgraded to frontier-large-2026-05; read it top to bottom. (The trace is illustrative. The cohorts, scores, and timings are invented.)

```
release 2026-06-14-a  ·  baseline research-library-v3 @ 0.90        (illustrative)

[pilot]          8 advisors, real questions, 2 days               (t=0)
                 handpicked users on live data — the first contact with reality

[gate]           eval research-library-v3 after pilot
                 score 0.93  vs baseline 0.90   → PASS
                 widen: pilot cleared, open to the limited cohort

[limited]        120 advisors, one desk, 3 days
                 a broader slice — questions the pilot never asked

[gate]           eval research-library-v3 after limited cohort
                 score 0.86  vs baseline 0.90   → FAIL  (−0.04)
                 the new model regressed on the fixed suite; below the line

[halt]           rollout stops here — full audience never reached
                 restore rollback_to: 2026-05-20-b
                 prompt, model, and index revert together to the last known-good manifest
                 cost of the regression: one desk for part of one day, no wider
```

The eval score is the gate a probabilistic system reads, the way a deterministic system reads a suite of green tests. It runs at every phase because the cost of failure grows with the audience: the pilot's 0.93 would have passed, but the limited cohort's 0.86 halts the release before every advisor inherits the regression.

#### Bad / good / excellent — "How do you deploy it and keep it running?"

**Bad** — "We deploy the service and monitor availability." You just treated it like an ordinary web app. Availability says nothing about whether the answers are still good, and you never versioned any of the artifacts that actually drive behavior. The first silent regression is invisible to you.

**Good** — "We roll out in phases and test quality before launch." Real deployment hygiene: pre-launch quality checks plus a staged rollout is solid. The gap: a one-time pre-launch test misses post-launch drift in the model or the corpus, and the non-code artifacts have no versioning story at all.

**Excellent** — "Everything that shapes outputs is a versioned artifact — prompt, model, index, eval baseline — I roll out pilot to limited to full, gate every release on 'the evals hold the baseline', keep a rollback to a known-good set of versions, and run evals on a schedule so a change with no code diff still gets caught. Deployment is a continuous gate, not a launch event." You made behavior versioned, made evals the gate, and designed for the silent-regression failure.

#### What to take into the interview

When the design reaches "then we launch", do not stop at the rollout. Name what you would version (the prompt, the model, the index, the baseline — not just code), how you would phase the rollout on real data, and that your release gate is "evals on a schedule, backed by a rollback". Treating AI deployment as a continuous, eval-gated process — one that keeps running long after the code first ships — is the operational spine every real project runs on.

> Related: Evaluations (the release gate), Observability (catching regressions), and deployment onto real, messy data.
> Next: Customer Outcomes — Overview — the production toolkit is now complete; what remains is the customer craft that decides what you build with it.

---

## References and sources

| Source | Link | Use in this document |
|------|------|----------|
| The Forward Deployed — AI Systems | https://www.theforwarddeployed.io/ | Full translated rendering of the original: the six Production chapters |
