<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/20.医院搭建LLM.md sha256:03a17ea8ba700bfe893d6760b2468c67537b486706c36839932a54e7367217da -->
# A hospital wants to build LLM features on top of patient medical records. What does HIPAA (the Health Insurance Portability and Accountability Act) actually require of your design?



> 20. A hospital wants to build LLM features on top of patient medical records. What does HIPAA actually require of your design?

>
> TL;DR: four gates, ordered by implementation priority:
> 1. a business associate agreement (BAA) — the agreement chain must cover every subprocessor, including the model provider;
> 2. the minimum necessary standard, enforced through field-level filtering and role-scoped retrieval;
> 3. audit controls meeting 45 CFR 164.312(b), recording **who accessed which patient's protected health information (PHI), and when**;
> 4. a data breach response plan that can pinpoint which patients' information a misbehaving feature exposed.
>
> A model provider that will not sign a BAA cannot be wired in; **there is no such thing as “HIPAA certification”**.

---
### How to answer
Turn the HIPAA regulation into engineering requirements, laid out in implementation order: **who is allowed to receive the data (BAA), how much data they may get (minimum necessary), how you keep evidence afterward (audit controls), and what you do when something goes wrong (breach notification)**. What the interviewer is really testing: whether you can sit down with the hospital's compliance officer and translate compliance language into an architecture, rather than recite regulations.

### A strong answer
The first gate, before any architecture exists: **the BAA**.

Medical records are protected health information (PHI); any vendor that touches PHI on the hospital's behalf is a business associate and must sign a BAA, taking on HIPAA's obligations directly. The agreement has to cascade down the whole chain: your company signs a BAA with the hospital, and every downstream provider that will read PHI — **including the model provider** — must be covered by the agreement chain.

In the project's first week, nail down this practical question that determines the shape of the architecture: which LLM services are willing to sign a BAA for this use? Azure OpenAI, Bedrock-hosted models, and the enterprise offerings of the major labs have workable options; consumer-facing API endpoints are absolutely out. Alongside it, agree on terms that **forbid data retention and forbid training on the data**, closing the compliance loop around the data flow.

The second gate: **the minimum necessary standard** — HIPAA's data-minimization rule — has the biggest impact on the architecture design.

Do not take the shortcut of stuffing the entire record into the context window: a discharge-summary feature needs this encounter's notes, medications, and lab results — not the 2014 psychiatric history. This is not only a compliance requirement; it is usually the better engineering choice too, and clinicians will agree: a complete record can run to hundreds of pages and tens of thousands of tokens. Pushing only the segments relevant to the current encounter satisfies minimum necessary, cuts cost dramatically, and directly improves output quality — because of the “lost in the middle” effect: burying the key lab values inside 40,000 tokens of historical noise measurably degrades the summary's quality.

Concretely: **field-level filtering** in the tool/retrieval adapter; de-identification where the business process allows it (use the Safe Harbor method, removing the 18 identifier categories, or use Expert Determination — if encounter dates and age are clinically necessary information, they cannot be removed, which is exactly why a pure Safe Harbor approach often damages the clinical usability of the record; spell this point out); and **role-scoped retrieval**: a billing assistant and a clinical assistant see different slices of the data.
This also answers a common question: **why does per-user authorization inside RAG matter so much?** When a nurse queries this assistant, it must not retrieve records of patients outside that nurse's care relationship — the LLM assistant inherits the access-control obligations of the record system it reads from.

The third gate: implementing the Security Rule: encryption in transit and at rest (baseline), access control with unique user identification, plus the item teams most often forget when an audit comes around: **audit controls under 45 CFR 164.312(b)**: you must be able to prove **who accessed which PHI belonging to which patient, and when**.
For an LLM feature that means logging every request: user identity, what patient data entered the context, retrieval sources, and how the model's output was handled; logs must be tamper-proof, retained per policy (the industry norm is a 6-year horizon), and queryable by patient — because patients have the right to request an accounting of disclosures. **Build this logging into the architecture on day one; retrofitting provenance logs onto an LLM pipeline afterward is extremely painful.**

The fourth gate: the breach response plan:

Any impermissible disclosure of unsecured PHI — including the model showing patient A's data to user B, or PHI landing in unprotected debug logs — triggers notification obligations (notify the affected individuals, report to HHS, with a 60-day upper limit). So your incident response runbook needs a dedicated chapter for AI scenarios: how to determine which patients' data a misbehaving feature leaked. **And that is only possible when the audit logs described above exist.**

| HIPAA requirement | Design implication |
| ---- | ---- |
| Sign a BAA with every partner that touches PHI | If the model provider will not sign a BAA, it cannot be allowed to read PHI. This one point can decide the whole architecture |
| Minimum necessary | Retrieve and send only the relevant segments, not the complete record |
| Access control | Every retrieval carries a permission check, per clinical user, enforced at the index layer |
| Audit controls | Log every PHI access, including everything shown to the model |
| Data integrity and transmission security | Encryption in transit and at rest, with keys held by the customer |
| Breach notification | You must be able to state exactly which patients' PHI was exposed, which depends on end-to-end traceability logs |

The requirement in the first row eliminates many options before the architecture work even starts: without a BAA you cannot send PHI to that endpoint, which pushes you toward in-VPC deployment or self-hosted weights.

**Raise this in the very first conversation — do not wait for the security review to find out.**

### Follow-up questions interviewers commonly ask
- “Could they sidestep this whole apparatus by using de-identified data?”
For analytics and eval datasets, usually yes, and it is the first thing to recommend for a pilot. But the de-identification standard must be formally verified (Safe Harbor or Expert Determination); remember that free-text clinical notes hide identifiers easily, and simple scrubbing will not remove things like names.
- “Does HIPAA prohibit training models on PHI?”
The regulation does not prohibit it outright; it requires patient authorization, or a compliance-permitted business purpose. Practical advice: do not fine-tune on identifiable PHI — identifiers are very hard to scrub completely and the authorization process is extremely burdensome. De-identify first, or use PHI only for retrieval and never in training.
- “What if PHI shows up in application logs?”
This is the most common violation in the wild: a prompt containing PHI forwarded to a SaaS observability platform that has not signed a BAA. The logging architecture itself sits inside HIPAA's control boundary: either scrub PHI out of the logs, or keep the logs strictly inside the compliance boundary.

### Common misconceptions
1. Opening with the architecture and never mentioning the BAA. The BAA is the first hard gate the compliance officer cares about, not a paper formality.
2. Treating de-identification as a checkbox task, assuming “remove the names and it's done,” not knowing the 18 identifier categories under Safe Harbor, not knowing that dates also count as identifiers.
3. No per-patient audit capability. “We logged the requests” is not the same as “we can produce the disclosure record for Ms. Alvarez.”
4. Promising “HIPAA certification”: no such certificate exists; compliance is proven through controls, BAAs, and audit records. The moment you say “certified,” the interviewer knows you have never shipped a project like this.

### Key takeaways
- The BAA is the first gate, ahead of all architecture design; the agreement chain must cover the model provider as a subprocessor;
- Minimum necessary lands as field-level filtering and retrieval scoped to the care relationship, not pushing the complete record;
- Design per-patient-queryable audit logs from day one of launch; retrofitting the provenance chain later is very hard;
- There is no “HIPAA certification”; compliance is proven with controls and BAAs — never say “certified.”

---
### Translation of the final supplementary paragraph
The minimum necessary standard is in a conflict with RAG retrieval that deserves to be called out:

Semantic retrieval returns the top-K most relevant chunks, but **“relevant” is not the same as “necessary”**; a broad query can retrieve PHI from other encounters, outside the current scope of work. Field-level filtering in the tool adapter alone is not enough; the retrieval query itself must carry a **care-relationship scope restriction**, or you will over-retrieve PHI that the minimum necessary rule forbids sending into the context.
