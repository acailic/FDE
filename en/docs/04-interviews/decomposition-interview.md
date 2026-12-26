<!-- en-source: docs/04-面试通关/Decomposition拆解面.md sha256:478d3347dce2cf8eaa8d72f8c0ce259e37ae97be96f28b8a921774df1c7c8ea5 -->
# The Decomposition interview

**Decomposition** is the signature round of the FDE interview: the interviewer hands you a vague business ask — often disguised as a solution — and tests whether you can decompose it in a structured way under pressure. Field work exercises the same muscle every day.

This note aligns with the publicly documented five-step scoring approach (see The Forward Deployed on Decomposition) and provides practice methods in Chinese.

---

## 1. The five-step framework (internalize it)

| Step | Move | What passing looks like |
|----|------|----------|
| 1 | **Users and outcome** | Say first who it's for and what metric they're measured on; don't open with the app/chatbot |
| 2 | **Assumptions and scope** | Make assumptions out loud and confirm them with the interviewer; mark out non-goals |
| 3 | **Decompose into sub-problems** | 3–5 **problem components** (not "research → build → launch" phases) |
| 4 | **The hard part** | Point at the piece that sinks the outcome if done wrong, and defend why it's hard |
| 5 | **A concrete next step** | Actionable and falsifiable; say how you'd know you were wrong |

### The fastest ways to lose points

- Opening with the tech stack or the product shape in the first minute
- A long "architecture" stretch with nothing concrete
- Sub-problems written as project-management phases
- The hard part stated as empty talk like "we need microservices"
- Explaining how you'd validate only after the interviewer asks

---

## 2. The opening 60-second script

```text
Let me first confirm the users and the success criteria, then decompose the problem.
My assumption is ... (assumption) — does that sound right?
On that basis, I will avoid ... (non-goals).
The key sub-problems are: 1... 2... 3...
The hardest is ... because ...
My next step is ...; if I see ..., the assumption is wrong.
```

Practice until you don't need the script.

---

## 3. When the interviewer interrupts

Common interruption types from public practice advice:

| Interruption | Your response |
|------|----------|
| "Who is this for? What are they measured on?" | Supply the users and the metric immediately; don't defend the feature you were just describing |
| "Too much structure — give me something concrete" | Give an example user story or one action for this week |
| "What's hardest?" | Answer the hard part directly + why + the first cut |
| "Keep talking — I can only score what you say out loud" | Don't go silent; think out loud in a structured way |

---

## 4. Practice question bank (answer on your own first, then check the hints)

For each prompt, take **8–10 minutes out loud**, record yourself, and self-check with the scorecard at the end.

1. "Build us an employee ChatGPT."
2. "Use AI for smart customer support — it goes live next week."
3. "Automatically review all of our contracts."
4. "Build a sales forecasting dashboard." (a solution disguised as a need)
5. "We want to raise our NPS."
6. "Our internal knowledge is too scattered — build a search."
7. "Warehouse picking gets things wrong all the time — put a vision AI on it."
8. "Build an anti-fraud platform for the government."
9. "Agentify all of our Excel processes."
10. "The boss wants generative BI — everyone querying data in natural language."

**Hint directions (excerpt)**

1. The users may be new hires; the hard part is usually permissions and stale knowledge; next step: a pilot for expense-policy Q&A in one department.
2. Is the metric first response or one-touch resolution? Hard parts: writing back to tickets and hallucinations facing customers; next step: shadow mode for an agent assistant.
3. Split "automatic review" by clause type; hard parts: labeling and accountability; next step: one high-risk clause type + HITL.
4. Ask first whose decision and what forecast horizon; you may not need AI at all.
5. NPS is an outcome metric; decompose the drivers; the hard part is attribution.
10. The hard parts are semantic-to-SQL correctness and permissions; next step: restrict to one subject area + mandatory explanation and approval.

---

## 5. A complete demo (abridged)

**Prompt**: "Build a bot that can answer questions for the whole company."

**Answer (structure)**:

1. **Users/outcome**: assume the primary users are store operations, and success is the "self-service resolution rate for policy questions" plus "fewer escalations to specialists"; please confirm whether there are also legally mandated scenarios.
2. **Assumptions/scope**: assume for now no open-domain chit-chat and no automatic system changes; knowledge is mainly the retail operations manual.
3. **Sub-problems**: (1) the source of truth and versioning for policies; (2) store role permissions; (3) which questions must escalate to a human; (4) how to measure self-service success; (5) governance of stale content.
4. **The hard part**: permissions + versioning — a wrong policy answer carries compliance cost; retrieval without ACLs must not go live.
5. **Next step**: pick 1 region and 20 stores, a subset of the manual, and build an 80-item golden set (including should-refuse items); over two weeks measure "suggestions accepted/resolved"; if the permission model can't be enforced, stop generation and serve only in-permission search.

---

## 6. Scorecard (PASS/FAIL)

Self-check each prompt, citing the **specific sentences** from your recording:

| Criterion | P/F | Evidence sentence |
|------|-----|--------|
| Stated users and outcome before talking features | | |
| Made assumptions out loud and confirmed scope | | |
| 3–5 problem components (not phases) | | |
| The hard part was real and defended | | |
| Concrete next step + how you'd know you're wrong | | |

Public practice advice: first attempts usually fail at least two — **grade hard**.

---

## 7. Training plan

| Cadence | Action |
|----|------|
| Daily | 1 prompt out loud + self-score |
| Every three days | Have a friend play interviewer using the "interruption script" |
| Weekly | Review your mistake log: which step you most often miss |

You can use an AI to play the interviewer, but require it to grade strictly against the five steps (see the drill idea on the source site).

---

## 8. Mapping to field work

The interview's five steps = [Requirement discovery and problem decomposition](../02-delivery-methodology/discovery-and-problem-decomposition.md). Write real projects up as Decomposition spoken reps, and the behavioral interview and the decomposition round can reuse them.

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| The Forward Deployed — Decomposition | https://www.theforwarddeployed.io/rounds/decomposition | Close-reading key points on the five-step scoring and interruption practice |
| Exponent FDE Guide | S01 | Overview of the rounds' relative importance |
| Example questions and the Chinese-language expansion | — | Original |
