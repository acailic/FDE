<!-- en-source: docs/04-面试通关/CASE框架与Delta案例.md sha256:6cb165bb3d6a9732b971bb6630b70b37a0230d2d0aa49ecce260fc302c86976f -->
# The C.A.S.E. framework and the Delta case collection

> Compiled from Awesome FDE's "Interview Blackbook & Case Studies."
> Use alongside [Decomposition](./decomposition-interview.md), [LLM system design](./tech-solution-and-llm-system-design.md), and [the behavioral interview](./behavioral-interview-star-question-bank.md).

FDE interviews (Palantir, Google, Scale, and others) test more than coding — they test **Delta**: the ability to connect the product to the mission.

---

## 1. The four C.A.S.E. steps (don't write code when the case lands)

| Step | English | What to do |
|----|------|--------|
| **C** | Clarify | Data volumes, security (PII/PHI), Definition of Done |
| **A** | Architect | The data flow from source systems to the user interface (you can narrate it in GCP primitives) |
| **S** | Solve (Delta) | What the product is missing out of the box, and how glue fills the gaps |
| **E** | Evaluate | How to prove it doesn't hallucinate, how to monitor |

Grading intuition:

- **Junior**: talks only Python/scripts
- **Senior**: covers security, cost (FinOps), and stakeholder buy-in all at once

---

## 2. The Delta case: hospital readmission prediction (a 30-day narrative)

**Scenario**: a hospital group wants software to predict readmissions; twenty years of on-prem SQL Server; zero cloud; HIPAA at full strength. Walk the first 30 days.

### A reference "strong answer" structure (GCP lens, transferable)

| Phase | Tech | Strategy |
|------|------|------|
| Day 1–7 | Profile the SQL Server; key features | Define the "readmission" window with the CMO; build trust with an IT team that feels threatened |
| Day 8–15 | Landing zone: object-storage ingestion + warehouse storage | VPC SC + DLP de-identification to satisfy HIPAA |
| Day 16–25 | Retrieval/agents grounded in patient history; **Delta**: a Cloud Run-style service pulls real-time vitals to update the prediction | Make the glue boundary explicit |
| Day 26–30 | Pairwise and other evals checked against historical outcomes | UAT with 5 doctors; if behavior doesn't change, the project has failed |

---

## 3. High-frequency questions and how to answer them

### The data-ingestion crisis

"5PB on-prem, into the warehouse in 48 hours for an emergency drill?"
→ Bandwidth is the bottleneck; consider physical transport such as **Transfer Appliance**; design partitions/schemas in parallel so the data is queryable as it uploads.

### A hostile stakeholder

"Their lead hates our product and won't grant the VPC?"
→ A trust problem. Hear the concerns one-on-one (the fear is often being replaced); show how the platform automates the dirty work and lets them focus on architecture; co-write the initial deployment scripts to hand over ownership.

### Real-time latency vs. LLM

"A bank wants <100ms fraud detection + an LLM?"
→ An LLM shouldn't be the main path. Run two tracks: a fast discriminative model makes the 100ms decision; flagged transactions go asynchronously to an LLM agent for deep-dive explanations an analyst can read.

---

## 4. Entry points to real cases worth studying

| Case | Link | What to learn |
|------|------|--------|
| Palantir × UK NHS (the pandemic) | https://www.palantir.com/uk/healthcare/ | Integrating many sources into an "operating system" |
| OpenAI × Morgan Stanley | https://openai.com/customer-stories/morgan-stanley | An assistant over a vast research library, plus compliance |
| Scale × US Army | https://scale.com/blog/scale-ai-dod-expand-army-rd-partnership | The tactical edge and intermittent networks |
| Google Cloud × Ford | https://corporate.ford.com/articles/products/ford-and-google-to-accelerate-auto-innovation/ | AI in manufacturing and supply chain |

Also read: Palantir's [Dev vs Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87).

---

## 5. A second case: visual manufacturing QC + the production-line MES (for practice)

**Scenario**: an auto-parts factory wants vision models to catch defects; the production-line MES is old; data never leaves the plant; the QA lead fears false positives that stop the line.

Practice on your own with C.A.S.E. (reference points — don't memorize):

| Step | Key points |
|----|------|
| C | Defect definition, the cost of misses vs. false positives, shifts, air-gapped or not, who has line-stop authority |
| A | Edge inference → results into the MES; model updates by sneakernet; human-review stations |
| S | Delta: the labeling workflow, a closed loop with MES work orders, a false-positive circuit breaker (N in a row escalates to a human) |
| E | Recall by defect type; production-line UAT; line-down minutes caused by false positives |

---

## 6. The timed drill method

| Round | Duration | Method |
|------|------|------|
| Warm-up | 20min | Write only the C.A.S.E. outline, no code |
| Standard | 30min | Outline + architecture sketch + top-3 risks |
| Under pressure | 15min | Speaking only; replay the recording and check whether you Clarified first |

Partner follow-up bank: permissions? cost? what if the sponsor wants full automation next week? what if the data exists only on paper?

---

## 7. Scoring self-check (tick after each case)

- [ ] Clarified success criteria and constraints within the first 60 seconds
- [ ] Drew the data/control flow (even just boxes)
- [ ] Said **Delta** explicitly (what the product lacks)
- [ ] Mentioned security or compliance at least once
- [ ] Mentioned how you'd prove it works (evals/UAT/metrics)
- [ ] Mentioned adoption or stakeholders at least once
- [ ] Deliberately stated "non-goals" or phasing

Missing more than two → record another take.

---

## 8. Action checklist

- [ ] Run C.A.S.E. on one case inside a 15-minute time box
- [ ] Speak your own version of the hospital case, then compare it against this note
- [ ] Write an outline for the manufacturing case independently
- [ ] Prepare 90-second answers each for "hostile IT" and "the two-track latency"

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| Awesome FDE — Interview Blackbook | Compiled notes | Chinese-language compilation with adapted case retellings |
| The customer stories in the table above | — | Further reading |
| §5–7 of this note | — | Original drill extensions |
