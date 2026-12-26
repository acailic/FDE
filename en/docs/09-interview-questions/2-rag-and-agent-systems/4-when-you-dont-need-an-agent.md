<!-- en-source: docs/09-面试题/2.RAG和Agent系统/4.什么时候不需要构建agent.md sha256:01b0987cdd9b80f4f6a40fad0f7dd90705bd777a7d665cc8d3daa2cde6d7da62 -->
# When should you not use an agent? Making the case against building one
> Arguing against agents signals engineer seniority; it is an explicit interview scoring criterion at AI labs. Know the cost ladder from a single call to an autonomous loop, and the 3 conditions that genuinely justify an agent.


## 04 When should you not use an agent? Making the case against building one


> **In one sentence: whenever the task's steps are predictable, an agent is the wrong answer. Pick along the technology ladder: prefer single call → fixed workflow → agent loop; choose an agent only when all three hold at once — the task structure is unpredictable, the model has tool feedback to check its own work, and the payoff of autonomy is enough to cover the cost of failure.**

### How to approach it
This question wears the costume of a concept question but actually probes the engineer's level of experience. What the interviewer is really testing is the **bias toward choosing the simplest solution first**: engineers who have been burned by agents in production reflexively reach to reject the agent approach.
In your answer, first define the full spectrum of technical options, then argue that the overwhelming majority of enterprise business problems fall on the low-cost, simple-solution side.

### Strong reference answer
Define the escalation ladder:
1. **A single LLM call**: a high-quality prompt completes the task directly
2. **A workflow**: a fixed DAG — a directed acyclic graph of calls orchestrated by the developer (classify, retrieve, draft, verify)
3. **An agent**: the model itself decides which tools to call and in what order, looping until the task is done.

This matches the guiding idea of Anthropic's official “Building Effective Agents” exactly: **use the simplest thing that solves the problem**.

```mermaid
graph LR
A[Single call] -->|output unreliable / needs multiple steps| B[Workflow DAG]
B -->|steps cannot be enumerated up front| C[Agent loop]
B -->|steps can be enumerated| B
C -->|execution path repeats| B
```

Every rung you climb up the ladder adds a corresponding cost:
1. **Compounding reliability decay**: assume 95% success per step; chained over 5 steps, overall end-to-end success is only about 77%
2. **Latency explosion**: from a single 2-second round trip to multiple loops that can take 30 seconds or longer
3. **Cost amplification**: every loop iteration resends the full context, and token spend multiplies
4. **Debuggability collapse**: failures come from execution paths the model improvised, not fixed code logic, so problems are hard to reproduce and localize
5. **Evaluation difficulty spikes**: the space of the model's possible execution paths explodes, and test coverage can barely be completed.

This compounding decay cannot be intuited — it has to be computed. The table below assumes every step must succeed and the steps are independent, with no retries or failure-recovery logic. Real-world failure recovery and error coupling change the math, so **always measure end-to-end success on the real business task**.

|Steps in the loop|95% per-step success|99% per-step success|
| ---- | ---- | ---- |
|5|77%|95%|
|10|60%|90%|
|20|36%|82%|

Two key insights:
1. At 95% per-step reliability, a 20-step agent task fails with probability close to 2/3. Nobody would ship a scheduled job with a failure rate that high; even if every step looks acceptable on its own, the combination is a product you cannot launch.
2. The table also points at where optimization effort belongs: **raising per-step reliability from 95% to 99% (tightening tool capabilities, adding checks between steps, narrowing the space of executable actions) pays far more than shaving one or two loop steps**.
For agents in production, the core engineering work is building protection around the loop, not wordsmithing the prompt.

### So when is an agent actually the right call? All 3 of the following conditions need to hold at roughly the same time
1. **The task structure is unpredictable**: you cannot enumerate all steps up front — open-ended research, debugging across multiple systems;
2. **The model has tools and feedback**: it can verify its own output, run queries, and see errors;
3. **The value of autonomy exceeds the cost of failure, or failure is cheap** (human review, sandboxed environments, reversible operations).

✅ **A classic good fit for an agent**: chasing down the cause of a customer invoice error across 5 systems
❌ **A classic bad fit for an agent**: ticket summarization, extracting 6 specified fields; a fixed workflow does it cheaper, faster, and easier to test.

> Consultant field technique: when the customer says “we want agents”, translate the request into business outcomes.
> A real request-translation example: “we need an agent to handle refund requests”
> Break down what a refund requires: classify the request, look up the order, check the refund policy, draft the reply, route edge cases to a human.
> Every step is cleanly enumerable — that is a **workflow**. Every stage can be tested, evaluated and debugged independently.
> Only 5% of tickets genuinely need an agent: vaguely defined policy, or multiple systems with conflicting data — and those tickets would be routed to humans anyway.
>
> Typically, one routing component plus two deterministic workflows delivers 95% of the business value at one tenth the system complexity of the agent design. You can still upgrade to an agent later, with the existing workflows as the fallback baseline. The customer gets the business outcome they wanted; “agent” is essentially a demand for the outcome, not a mandated technical architecture.

### High-frequency follow-up questions
1. **The customer insists on an agent, but you judge a workflow is the better fit — what do you do?**
Ship the workflow packaged as Agent V0, bring the eval metrics, and let real data make the case.

2. **How can you tell your agent is over-engineered?**
Log tracing shows that in 90% of cases the agent repeats the exact same tool-call sequence — it is a fixed workflow wearing an agent shell.

3. **Where can agents genuinely shine today?**
Coding with test feedback, research questions, troubleshooting, long-tail support — domains where intermediate results can be verified.

### Common mistakes
1. Chasing the cool factor without a cost-benefit analysis, forcing an agent onto a business that never needed autonomous decision-making;
2. Fuzzy concepts — no clear definition of “agent”, everything by feel;
3. Never mentioning the compounding-decay error rate or the difficulty of evaluation and testing;
4. The core trap: Anthropic, Sierra and OpenAI interviewers score on **preferring the simplest architecture**, not on how much agent jargon you can stack.

### Key takeaways
- Default to the bottom rung of the ladder; every rung up multiplies cost, latency and evaluation difficulty.
- The 3 prerequisites for using an agent: unpredictable task structure, tool feedback, and autonomy whose payoff exceeds the cost of failure.
- If the logs show the same tool-call sequence repeating every time, that is just a workflow disguised as an agent — downgrade it to a plain workflow.

> Anthropic's documentation is explicit: prefer fixed workflows and reach for an autonomous loop only as a last resort; introduce agentic capability only when the task requires dynamic decisions. This interview question tests whether you have internalized that idea. Do not treat agents as impressive-sounding architecture. A strong candidate can describe the same feature as a single prompt, a chain of calls, or a looping agent — and state clearly what triggers each step up.

---

## Discussion



> The 95%-to-the-5th-power reliability math actually understates the real problem, because step failures are not independent of each other.
> If an early retrieval step goes wrong, every downstream step is polluted; errors couple with each other, and real reliability is worse than the simple multiplication suggests. In practice this shows up as agent failures arriving in bursts: once the execution path goes wrong, it goes wildly wrong — not by just 5%.


> One point worth adding to the reference answer: the premise of “tool feedback lets the model check itself” is that the feedback is actually trustworthy.
> If the agent wrote its own test cases, or a tool returns a 200 status code while the logical result is itself wrong, the loop receives false signals and keeps optimizing toward the wrong direction.
> Verifiable feedback must be provided by an external entity the agent does not control.
