<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/17.提示词和输出包含个人数据.md sha256:078d3cfd432b694311799ed032730a822be9735bb53ae1ab085ccd392ae00be4 -->
# Your prompts and outputs contain personal data. Under the GDPR, what does every call to an external LLM API mean?

Every EU enterprise deal hits this question, and the FDE in the field has to handle it without legal in the room: the controller/processor role split, cross-border transfer mechanisms, and the one GDPR right that is hardest to satisfy for large models.

Your prompts and outputs contain personal data. Under the GDPR, what does every call to an external LLM API mean?


**TL;DR:**
Every call that carries personal data is a processing operation, and a disclosure of data to a processor. The customer is the controller; the model provider is a processor under a GDPR Article 28 data processing agreement (DPA). You need to confirm the lawful basis (usually the underlying business process's own lawful basis covers the LLM call, unless model training adds a new purpose); Chapter V cross-border transfer compliance (an EU-region endpoint, the Data Privacy Framework DPF, or Standard Contractual Clauses SCC backed by an access-rights check); and data minimization and retention controls as the engineering measures you own. The hardest right to satisfy is erasure against model weights, so architect for personal data to live in the retrieval store and never flow into model training.

## How to approach it
You do not have to play lawyer, but the interviewer wants you to push the conversation to the depth a privacy engineer should have: roles and responsibilities, lawful basis, cross-border transfer, retention, data subject rights — while knowing clearly what to hand over to legal. Structure the answer as: how the GDPR sees this one API call, the paperwork needed to secure compliance, the engineering controls that make the paper real, and the single hardest right to handle.

## Strong reference answer
**How the GDPR frames the call:**

Every API call containing personal data is a **processing operation**, and sending the data to the model provider is a **disclosure of data to a processor**. The customer is the controller; in the standard enterprise arrangement, the LLM provider is a processor acting on written instructions.

Before any real personal data flows, both parties must sign a **data processing agreement (DPA)** meeting GDPR Article 28 — every major provider offers one. “The DPA gets signed in week one of the project” must be written into the pilot plan, not discovered by procurement as a gap in month three.

**Lawful basis:**

Determining the lawful basis is the controller's responsibility, but you will still be asked about it in the interview: the underlying business process's lawful basis (contract performance, legitimate interests) generally covers the LLM call, provided this processing stays consistent with the purpose the data was originally collected for.

Name the risk trap proactively: if the provider uses customers' API traffic to train its models, that is a new processing purpose. This is exactly why enterprise API agreements default to forbidding training on customer data — point to the contract terms, not to your own impression.

**Cross-border transfers:**

If the endpoint — or the support chain behind it — sits outside the EU/EEA, the GDPR Chapter V cross-border transfer rules apply.

The industry's usual compliant options: an EU-region endpoint (increasingly common — Azure OpenAI's EU regions, EU-local processing options from the major model labs); the provider's certified EU-US Data Privacy Framework (DPF); or signed Standard Contractual Clauses (SCC) backed by a completed transfer impact assessment.

You must know the provider's official answer, and be ready for this sharp follow-up: **the data sits at rest inside the EU, but can US support staff access it?** That access is itself a cross-border transfer, and a rigorous DPO will always ask about it. Do not improvise an answer on the spot — hold the provider's written statement.

**Retention and data minimization:**


These two are the engineering controls you are responsible for landing:

Data minimization: strip unnecessary PII before the call goes out (turning GDPR Article 5 into an executable operation);

Storage limitation: nail down the provider's retention rules — by default, roughly 30 days at most for abuse monitoring; qualifying enterprise agreements can enable zero data retention; and your own systems' log retention must match your formal privacy policy.

Also: large-scale use of a new technology for this kind of processing will very likely require a data protection impact assessment (DPIA) — sync with the customer's privacy team early. The assessment takes about two weeks and will not be a blocker, but discovering the requirement late will stall the project.

**The architecture behind erasure (the hard part):**

“Personal data lives in the retrieval store and never enters training” sounds abstract, so make it concrete with the erasure-request path. When a user exercises the **right to erasure**:
- In a RAG architecture: personal data sits in the retrieval knowledge base and the logs, all keyed to the data subject ID. Erasure is a delete operation: remove that user's documents, text chunks, embeddings, and call logs — done within minutes and verifiable (you can prove the relevant records were removed).
- In a fine-tuned architecture: the user's data was already fused into the model's weight matrices during training, and no simple delete command can separate one person's information out of the weights. There are only two compliant ways forward: do not use that data and retrain the model from scratch (weeks of work, and the next training run hits the same problem), or admit the erasure request cannot be fully satisfied — which constitutes a regulatory violation.

Same regulation, same erasure demand: one architecture completes it with a single query, the other cannot do it at all. That is why “keep personal data on the retrieval side, out of the training flow”, which looks like an architecture choice, is in substance a GDPR compliance decision.

The hardest rights to satisfy: the right to erasure (Article 17) and the right to rectification against the model. Deleting prompts and logs is achievable engineering work — design the system for “delete by data subject ID” from the very start. But personal data fused into trained weights cannot be surgically removed; as of 2026, machine unlearning has not yet reached production-ready maturity.

The defensible architecture: personal data lives only in the retrieval store and the context (deletable) and never enters training or fine-tuning, which is what makes users' erasure requests answerable. If the customer insists on fine-tuning with personal data, that is the moment to pause the push and bring legal in. Saying that sentence in an interview is senior-engineer caliber, not an admission of defeat.

---
### GDPR concept table
| GDPR concept | What it means for a single LLM call |
| ---- | ---- |
| Lawful basis | Sending this prompt itself needs a lawful basis; user consent is rarely the right one |
| Purpose limitation | Data collected for customer support cannot quietly be reused for model evaluation |
| Data minimization | Send only the text fragments you need, not the entire record; redact before the call |
| Cross-border transfer | Where the endpoint is deployed decides whether this is a transfer; the tracing path counts as a transfer scenario too |
| Processor obligations | The provider is a processor; you need the DPA and the sub-processor list |
| Right to erasure | You must be able to delete from logs, traces, and eval datasets, not just the database |
| Automated decision-making | If model output significantly affects a person, additional compliance obligations trigger |

> Two of these routinely surprise engineers: the right to erasure and cross-border transfer. Because both touch the parts of the system people overlook: tracing logs, benchmark datasets, and backup files all hold prompts, and every one of them is a copy of personal data.

## Follow-up questions interviewers commonly ask
- “Is model output personal data?”: Yes, if the output relates to an identifiable person — including what the model infers about them, or even fabricates about them through hallucination — and it carries an accuracy obligation along with it. Output is logged too, and it is inside erasure scope.
- The DPO's question: what about embeddings? Embeddings generated from personal data are themselves personal data (the original can be recovered by inversion); they are inside erasure scope as well, keyed to the subject ID so they can be deleted; where feasible, chunk-level provenance makes this process workable.
- “Anonymization or pseudonymization?”: token redaction with a mapping table is pseudonymization — the GDPR still applies, with lower risk and compliance pressure. True anonymization is a very high bar; do not casually claim data has been anonymized.

## Common mistakes
1. Calling the provider “a third party we send data to” instead of a processor bound by a DPA. That terminology slip makes a privacy team conclude on the spot that you have never shipped an EU compliance project.
2. Claiming “the data won't be retained, so the GDPR doesn't apply”: any processing is regulated, and even transient data handling falls inside the GDPR's scope.
3. Fobbing the question off with “the endpoint is deployed in Frankfurt” while being unable to answer questions about support-staff access or sub-processors.
4. Promising that user data can be deleted from a fine-tuned model. The right move is to architect so you never end up in that position in the first place.

## Key takeaways
1. Terminology matters: the provider is a processor under a GDPR Article 28 DPA — never just “a third party that receives our data”.
2. “No retention, so no GDPR” is a misconception: transient processing is still processing.
3. Server location alone is not enough; confirm access rights too: data at rest in the EU that US staff can read still constitutes a cross-border transfer.
4. The right to erasure and embeddings are the hardest points on the engineering side: design the architecture so personal data is deletable on the retrieval side, and never let it enter model weights.

---

On erasure at the model-weight level: even once you have achieved “personal data on the retrieval side, never in training”, you are not off the hook. RLHF and evaluation pipelines routinely and quietly take production prompts as training signals.
An architecture that can robustly support the right to erasure must audit the feedback path and the evaluation path too, not just the obvious fine-tuning route — otherwise personal data seeps into the model weights through the back door.
