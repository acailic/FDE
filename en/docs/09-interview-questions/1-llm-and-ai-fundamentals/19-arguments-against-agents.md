<!-- en-source: docs/09-面试题/1.LLM和AI基础/19.反对使用智能体理由.md sha256:3aaa56187a2536a190b9d2485796965eb1a7c78f8af967b7d48f01f98079f653 -->
# When should you not use agents? Argue the case against agents
Arguing against agents is the answer that shows senior-engineer level in AI lab interviews. The math of compounding errors, decision rules, and the spectrum of trade-offs between workflows and agents — everything you need to answer this contrarian-reasoning question well.


**19 When should you not use agents? Argue the case against agents.**


> **At a glance: if you can draw the flowchart, implement the flowchart. Use an agent only for the boxes in the flowchart you genuinely cannot fill in.**
> Because autonomous control flow compounds errors, drives up cost and latency, and turns troubleshooting into a forensic archaeology of the full conversation transcript.

## How to approach it
This question exists to sort engineers into levels. Companies that sell agent solutions ask it because half of their forward deployed engineers' work is talking customers out of agent architectures that are destined to fail.
Get into the question proactively: argue the drawbacks of agents with concrete evidence, then give the decision rule for when agents do fit.

---

## Strong reference answer
Definitions first: an **agent** lets the LLM dynamically and autonomously decide the control flow — which tools to call, in what order, and when to stop. A **workflow** hard-codes the control flow in code and uses LLM calls only as steps inside that flow. The core difference is who holds the steering wheel.

### The case against agents
1. **Errors compound**
If each step is 95% reliable, running 10 steps autonomously in a row gives an overall success rate of $0.95^{10}$ — only about 60%. Agents chain many decisions together; every step can fail, and one small early error (say, a search query slightly off) snowballs into a final result that looks confident and is wrong.
A workflow built on the same per-step model capability, with deterministic glue and validation logic between the steps, does not compound errors this way.

2. **For tasks with a known process, there is no decision space worth delegating to the model**
If the task is “extract invoice fields, check them against the purchase order, write into the ERP system, flag mismatches”, every step is fixed. Giving the model freedom to choose its execution path only injects nondeterminism into a process that never needed any. The vast majority of enterprise back-office work is essentially a pipeline wearing an agent costume.

3. **Cost and latency multiply**
Every turn of the reasoning loop is one model call, and the context keeps swelling. This multiplication deserves quantitative treatment, not just a qualitative assertion.
Assume each step's transcript is one context unit larger than the previous step's (tool calls and their results are all appended to the context). A 10-step agent consumes $1+2+\dots+10=55$ input context units in total. By contrast, 10 validated independent calls consume only 10 units, and a single structured call consumes 1 unit.
This is the quadratic cost blow-up that long conversations suffer, except it now happens inside a single task rather than across a conversation; add dozens of seconds of serial round-trip latency on top, which is fatal for interactive product experiences and hard to accept even in batch scenarios.

4. **Debugging difficulty and business trust**
When a workflow breaks, you can go straight to the failing step; when an agent breaks, you have to replay the entire conversation transcript to troubleshoot. Nondeterministic execution paths also make evaluation hard: a pipeline can be unit-tested step by step, but an agent's space of trajectories is enormous.
For enterprise processes that need an audit trail (“why did the system issue this refund?”), an explicit, hard-coded control flow gives a clear, inspectable answer.

5. **The side effects of autonomy**
An agent that acts mid-run and then fails leaves the world partially changed. When the order of actions was never known in advance, compensation logic, approvals, and idempotency all become more complicated.


### When an agent is the right call: the execution path genuinely cannot be enumerated in advance
Good fits: open-ended research and troubleshooting, debugging code, exploratory coding — tasks where what to do next cannot all be listed up front.

> The core decision rule: **if you can draw the flowchart, implement the flowchart; use an agent only for the boxes in the flowchart you genuinely cannot fill in.**

In reality, most excellent production systems are hybrid: a deterministic workflow skeleton with constrained agent modules nested locally; and the agents themselves must be constrained too.

## The decision flowchart, translated





New task begins
├─Can every execution step be enumerated in advance?
│  ├─No, the result depends on intermediate outputs → **an agent is a good fit**
│  │  ↓
│  └─Yes → Is every step fully fixed?
│     ├─Yes → **workflow: the code owns the entire control flow**
│     └─Mostly fixed, but one step is unknown → **hybrid architecture: workflow skeleton + a locally constrained agent module**
         ↓
**Every option must be constrained: step limits, cost limits, approval gates, trajectory logging**

---

The client-facing reality: many projects wrap their pilot demos as “agents”, and the demo dazzles; but what actually goes to production is an honest workflow. A forward deployed engineer's real job is converting the flashy agent demo into a stable workflow — without letting the customer lose enthusiasm for the project.

## Follow-up questions interviewers often ask
- “The CEO has hard-mandated agentic AI this year.”
> Find the genuinely open-ended, unplannable slice of the business process and make that part an agent; implement everything else as workflows. You can still call it an “agent system” externally while keeping the system usable.

- “If the business insists on agents, how would you make them safer?”
> Set a maximum step count and a maximum cost budget; least privilege for tools; human approval gates for irreversible operations; log the full execution trajectory; build an eval set covering complete scenarios.

- “Where is the line between a workflow with embedded LLM steps and an agent?”
> They are two points on one continuum of routing freedom, not a black-and-white binary. The design question is really: how much control flow do you intend to hand to the LLM, and how much stays in code.

## Common wrong answers
1. Rejecting the question's premise and defending agents at all costs. This question tests engineering judgment about trade-offs, not devotion to agent technology.
2. All impressions, no quantitative analysis. The $0.95^{10}$ compounding calculation is the dividing line between subjective opinion and rigorous engineering analysis.
3. Only criticizing agents and never mentioning where they fit. The goal is to produce a decision rule, not to vent.
4. Never mentioning hybrid architectures, when the vast majority of systems actually deployed in production are hybrid, not pure agents.

## Key takeaways
1. Quantify error compounding with math: an autonomous agent over a long chain sees its overall success rate decay fast.
2. The decision rule: **if you can draw the flowchart, implement the flowchart; agents are only for the parts the flowchart cannot define.**
3. The optimal production answer is a hybrid architecture: budgets, step limits, approvals, and logging as constraints — not a pure agent.

> A footnote on the $0.95^{10}$ calculation: it is a powerful argument, but one detail belongs in the fine print — per-step failures are not independent events; they correlate, and both directions are possible:
> once the model misunderstands the task, subsequent steps keep being wrong, and the real result is worse than the independence assumption predicts;
> if the model has strong error recovery, it can recognize and correct its own mistakes midway, and do better than the independence assumption.
> “Failures on each step are independent” is a reference assumption for bounding the worst case, not a precise forecast; strong interviewers will press exactly on this point.

---
### Terminology table
| English | Meaning |
| ---- | ---- |
|agent|agent (AI agent)|
|workflow|workflow|
|control flow|control flow|
|error-compounding|error compounding / error accumulation|
|trajectory / transcript|execution trajectory / conversation transcript|
|idempotency|idempotency|
|least-privilege|principle of least privilege|
|hybrid system|hybrid architecture|
