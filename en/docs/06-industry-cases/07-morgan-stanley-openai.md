<!-- en-source: docs/06-行业案例/07-Morgan-Stanley-OpenAI.md sha256:41be3c170cc9538d2eca57c8c3d4305be2b343b172be77dbeb0e695c6dd731c8 -->
# Morgan Stanley × OpenAI: internal knowledge access for financial advisors

> Original source: The Forward Deployed — https://www.theforwarddeployed.io/. This note is a complete translation and adaptation of the Morgan Stanley × OpenAI case (including the section guide) from its "Real Deployments" section; company and product names are kept in English.

## Section guide: Real Deployments overview

Use this section to ground your interview prep in public examples of deployed AI and data systems.

These pages are not confidential interview leaks; they are sourced case studies of what FDE-shaped work looks like when it reaches real users and real organizations. Read each case for what it is: Airbus comes closest to the deeply embedded forward-deployed model, Morgan Stanley is a vendor-to-customer AI deployment, and John Deere is a generative AI production case a company built with a team it acquired — every page opens by stating clearly what it is and what it is not.

**Case list**

- Morgan Stanley × OpenAI — internal knowledge access for financial advisors.
- John Deere & Blue River — See & Spray — computer vision and precision agriculture in the field.
- Airbus × Palantir — operational data integration at industrial scale.

**How to use this section**

Read one case after finishing the relevant technical or client-facing chapters. As you read, ask:

- Who depends on this system?
- Which failure modes are critical?
- What made adoption hard?
- What evidence shows it actually works?

**Best next step**

If you want the clearest AI knowledge-work case, start with Morgan Stanley × OpenAI.

## How to read a deployment case

Don't read these cases as architecture recipes. What to read is the constraint that organized the whole effort inside each organization: for Morgan Stanley, advisor trust under a compliance bar; for John Deere, real-time performance in the physical world; for Airbus, multi-party data governance. Architecture follows constraints, not the other way around.

Each case separates verifiable public facts from interpretation. Not every company calls this work forward deployed, and public material rarely exposes team structures or internal failures. The value lies in learning to reconstruct customer outcomes, technical bottlenecks, evaluation methods, adoption barriers and transferable patterns — not in inventing the missing details.

## Questions to bring into the interview

- What customer outcome made this deployment worth doing, and who owns that metric?
- Which constraint dominated the design, and which tempting approach did it rule out?
- How is correctness measured before and after go-live?
- What made users trust and adopt the system, and what would have led to rejection?
- Which parts became reusable product capabilities rather than permanent customer-specific work?

## About this case (source quotes and honest disclaimers)

Real and sourced. This case is reconstructed from public material (links noted inline). One honest word up front: neither Morgan Stanley nor OpenAI calls this an "FDE" engagement. The public material describes close customer collaboration, not a staffing model. We include it because it is the best-documented example of the work FDEs do: taking a general-purpose model to production grade under one customer's demanding constraints, and earning enough trust that people actually use it. Wherever public material does not disclose internal process, this page says so and keeps the gap visible.

## Concepts covered in this case

Retrieval (RAG) · Evaluations · Guardrails and safety · Security and compliance · Driving adoption. Brush up as needed; don't fall down the rabbit hole.

## Customer background

Morgan Stanley's wealth management business runs on its research reports — by OpenAI's description, a corpus of 100,000 documents. Before the assistant existed, a financial advisor answering a client's question could actually reach only a small slice of it: OpenAI puts the pre-launch document reach rate at just 20%. In March 2023, the company named OpenAI a strategic partner for its wealth management business (OpenAI). In September of the same year, it rolled out AI @ Morgan Stanley Assistant firm-wide, an internal chatbot built on top of that document base.

Key result: the system went from "able to answer 7,000 questions" to "now effectively able to answer any question from the 100,000-document corpus" (David Wu, Head of Firmwide AI Product and Architecture Strategy), and more than 98% of the advisor teams adopted it.

## The core tension

Every case on this site revolves around one thing candidates usually underestimate. Here, it is adoption under a compliance bar.

A wealth advisor is personally accountable to clients and regulators. If there is even one chance the AI could produce an answer that sounds confident but is wrong or non-compliant, they will not let it stand between themselves and the client. In financial services, a bad output doesn't just annoy a user — it is a liability. So that adoption number is not a usage statistic; it is a trust statistic. The whole engineering effort leans toward earning trust. A team that treats this as "putting a RAG bot on top of PDFs" will deliver something that, even if correct, nobody uses. The real work is making it credible enough that advisors are willing to rely on it.

## Before Reading On

Before reading on: someone hands you "build an assistant on top of our research library." Name the first thing you would worry about — it should not be the vector database.

If your first worry is retrieval quality or chunking, you are thinking like an AI engineer. An FDE's first worry is: what has to be true for a risk-averse, regulated professional to trust this in front of a client? Everything below is derived from that question.

## Stage 1: Discovery

The real problem was not "search is too slow"; it was that advisors could not reliably reach the firm's intellectual capital at the moment they needed it. And any tool that occasionally fabricates an answer would be worse than the status quo, because it would "confidently get it wrong" on questions about money. Discovery here means naming both halves at once: the value (instant access to the firm's expertise) and the constraint sitting on top of it (it must meet the firm's "rigorous quality and reliability standards").

## Stage 2: Solution Architecture

The shape of the solution is RAG: embed and index the research corpus, retrieve relevant passages for a question, then let GPT-4 answer from them. The choice was nearly forced. The firm needed answers grounded in its own vetted research, not in the memory of model parameters — and grounding is exactly what retrieval buys you. The real architectural decisions sat elsewhere: how to keep proprietary data confidential (OpenAI's "zero data retention policy ... ensures Morgan Stanley's proprietary data stays private" is a load-bearing wall here), and how to keep a human between the model and the client (advisors "review and adjust the AI-generated outputs before finalizing them").

## Stage 3: Build

The build was less "train a model" and more "tune retrieval until accuracy crosses the bar." The firm put its own advisors and experts in the loop to shape the assistant's behavior (the scoring process detailed in stage 4), while the team worked closely with OpenAI to fine-tune the retrieval approach:

> "Based on all the questions we put in and the outputs we got, we would sit down with OpenAI and ask: 'What can we change about the retrieval approach to reach the accuracy Morgan Stanley needs?'" — Kaitlin Elliott, Head of Firmwide Generative AI Solutions

That quote is the closest public material comes to a glimpse of how FDE work actually runs: a tight loop between the customer's accuracy bar and the levers the model team can adjust, running until the number is good enough.

## Stage 4: Deployment

Deployment was gated by evaluations, not by a launch date. Morgan Stanley built an "eval framework, testing every AI use case before deployment." Specifically:

- Advisors and prompt engineers "score the accuracy and coherence of the AI's answers," and the team uses those scores to improve the prompts.
- They ran summarization evals and translation evals for multilingual clients, fine-tuning retrieval together with OpenAI.
- A daily regression set of sample questions keeps hunting for weaknesses and pushes the system toward compliant outputs.

Note what "production" means here. The system is re-tested every day against a fixed set of questions, so no model or data change can silently break compliance.

## Bad / Good / Great: how you win an advisor's trust

**Bad** — ship it with a disclaimer. "We'll add 'the AI may be wrong, please verify yourself' and let advisors decide for themselves." That pushes the entire compliance burden onto the user, whose rational response is to not use the tool. Adoption stalls, and you cannot explain why the demo wowed everyone yet nobody logs in.

**Good** — test accuracy before launch. You assemble a set of questions, measure answer quality, fix the worst cases, and cross a threshold before rollout. That is solid, and most teams stop here. But a one-time pre-launch eval goes stale the moment the corpus or the model changes — and in a regulated environment, "it was accurate at launch" is not a defense.

**Great** — make evaluation a standing, daily, expert-in-the-loop gate. Domain experts score the outputs, the scores feed improvements to prompts and retrieval, and a regression set runs daily so any drift surfaces within a day, before it walks into a client meeting. Advisor trust is built on a process they can watch working; every day the test set passes, that trust is earned again. The near-universal adoption rests on exactly that.

## Stage 5: Adoption

Adoption is the goal, and it follows directly from the trust work. Once advisors trusted the answers, use became daily and near-universal, and document reach reportedly "jumped from 20% to 80%." A second tool, AI @ Morgan Stanley Debrief (Whisper + GPT-4 writes meeting summaries into Salesforce, with client consent), went live in June 2024, extending the same trust to a new workflow. One advisor reported it "saves about half an hour per meeting."

## Deeper

Both numbers — the adoption rate and the document reach rate — come from the two partners, not from a third-party audit, so treat them as vendor-reported figures (see the links). In an interview, cite the shape of the results confidently and label the sources honestly; an interviewer respects "these are the companies' own reported numbers" far more than a candidate who presents them as audited fact.

## Stage 6: Handover & Scale

Once the pattern was validated, it became a platformization push: Morgan Stanley set out to extend the Assistant from the advisor population to the Institutional Securities division.

## Transferable patterns

In a high-stakes regulated domain, adoption is a trust problem, and trust is an evaluation problem. The most defensible move is not a better retriever; it is a standing evaluation-and-review process that users can see running at all times. Bring this into the AI system design round: when the prompt contains a compliance or safety bar, answer first with "how do we keep measuring correctness and keep humans in the loop," not with model architecture.

---

## Quick-use interview card (added by this knowledge base)

| Follow-up question | What you should answer first |
|------|----------|
| How do you structure the architecture? | Constraints first: compliance, advisor trust, corpus changes |
| How do you prove accuracy? | A standing eval + experts in the loop, not a one-time launch score |
| Are the numbers real? | Label them vendor-reported; talk about the shape, don't pretend they're audited |
| How is it different from an ordinary RAG demo? | Adoption comes from a visible quality process |

**90-second spoken structure:** user (the advisor) → constraint (regulation) → action (the eval gate) → shape of the result (the adoption jump) → transferable point (trust = evaluation).

---

## Timeline supplement (from public interviews)

> Source: [OpenAI FDE interview](https://www.youtube.com/watch?v=cBD7_R-Cizg) (Colin Jarvis). Complements the theforwarddeployed narrative above; for numbers, each party's public disclosure is authoritative — cite the source when quoting.

- The technical pipeline (retrieval tuning and the like) was described as workable in about **6–8 weeks**.  
- Piloting, labeling and iterating until advisors "actually use it" was described as taking **several more months**.  
- Selection principle: aim it at the **core high-stakes business** (wealth management), not at peripheral demos.  
- Compare with this knowledge base's [dual evaluation loop · evaluation-driven development](../03-ai-in-production/llm-eval-double-loop.md): trust comes from a continuous evaluation framework, not a single launch score.

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| The Forward Deployed | https://www.theforwarddeployed.io/ | Full translation and adaptation |
| This note's quick-use interview card | — | Original addition |
| YouTube — OpenAI FDE interview | https://www.youtube.com/watch?v=cBD7_R-Cizg | Timeline and technology-choice supplement |
