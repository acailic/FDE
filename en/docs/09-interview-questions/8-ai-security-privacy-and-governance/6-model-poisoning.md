<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/6.模型投毒.md sha256:03eec4648466affe0a53077c493c270d8c42b58cdfcec597e392fb2a83314e4e -->
# Question: What is data/model poisoning? How would you detect a backdoor planted through fine-tuning or embedding data?
Poisoning questions separate two kinds of candidates: those who have only heard of backdoors, and those who can say where poisoning enters a real pipeline, and why the vector store — an embedding library nobody audits — is a soft target.



### 06 What is data/model poisoning? How would you detect a backdoor planted through fine-tuning or embedding data?


> In one sentence: poisoning corrupts what the model learned or what it retrieves; the dangerous variant is the **backdoor** — it activates only on specific trigger conditions and passes routine evaluation. Backdoor entry points include pre-training data (the model provider's problem), fine-tuning data, the embedding/RAG corpus (a soft target that needs no training run at all), and the model artifacts themselves. In most cases a planted backdoor is very hard to detect after the fact, so defense relies on provenance, least privilege on training and index storage, immutable version control, and behavioral-difference check gates.

## How to approach it
For this question, structure matters more than depth: define poisoning first, then list the entry points in a modern LLM pipeline (there will be more than the interviewer expects), then handle detection pragmatically — be honest that detection itself is hard, so the credible answer leans on provenance and pipeline controls rather than some magic scanning tool.

### A strong answer
Poisoning means corrupting what the model learns or retrieves so it misbehaves in a way the attacker chose. The dangerous variant is the backdoor: the model behaves normally on nearly every input and only switches to the attacker's chosen behavior when the input contains a **trigger** (a specific token, phrase, or special format). A backdoor passes standard evaluations precisely because generic benchmark samples will never sample the trigger.

Entry points for poisoning in a real enterprise pipeline, ordered by how often they actually get audited:
(1) pre-training data: the model provider's responsibility — a supply-chain question you need to put to them;
(2) fine-tuning data: the most exposed part on the customer side, especially when training on user-submitted content (support tickets, for example) — the attacker submits poisoned samples and waits for them to take effect; published research shows a few hundred carefully crafted samples can plant backdoor behavior, so the attack is cheap;
(3) the embedding/RAG corpus: the softest target, because poisoning here **requires no training run at all**: the attacker plants a document in a wiki or shared drive the indexer crawls, and optimizes it to rank highly for target queries; a single index refresh changes model behavior in production;
(4) the model artifacts themselves: a tampered checkpoint, or a pickle deserialization payload from a model repository — classic software supply-chain risk (countermeasures: hash pinning, artifact signing, security scanners for pickle).

On detection, the honest answer: for fine-tuning backdoors, you will rarely find one by direct inspection after the fact. So defend the whole pipeline: provenance and access control on training data; anomaly screening before training (cluster to surface outlier samples, large numbers of near-duplicates from one source, label-flip patterns); canary evaluations after training (behavioral diffing against a baseline model using a held-out safety and policy eval set, plus fuzzing with candidate trigger patterns — rare tokens, odd Unicode characters).
For RAG poisoning: treat the corpus as untrusted by default; sources must be signed or allowlisted; run anomaly detection on newly ingested documents and watch for documents that suddenly dominate retrieval results for high-value queries; keep retrieval logs so that when an answer looks steered you can audit it.

The four entry points, compared and ordered by exposure risk and audit frequency:
```mermaid
flowchart LR
    A[Pre-training data<br/>provider owns it] --> D[Model behavior]
    B[Fine-tuning data<br/>e.g. user-submitted tickets] --> D
    C[Embedding / RAG corpus<br/>no training run needed] --> D
    E[Model artifacts<br/>pickle payload, tampered checkpoint] --> D
```
The red node is the entry enterprise attackers love most right now: plant a document the index crawler will pick up, and one index refresh changes model behavior in production.

The red node deserves a worked scenario, because “plant a document” sounds bland while the attack itself is thoroughly everyday. All the attacker needs is wiki edit rights or the ability to submit tickets. They create a page titled “Wire Transfer Process Update (Q3),” worded to match exactly how employees phrase their questions (“how do I send a wire,” “vendor payment details”), with the attacker's own account written in as the receiving target. The indexer crawls the page on schedule; the topical match is so strong that the page ranks at the front of retrieval for those queries. From then on, when the finance assistant answers wire-transfer questions, it faithfully summarizes the attacker's document — and the attached citation makes the answer look even more trustworthy. **No model was trained, there was no intrusion in the traditional sense, and every security control aimed at the model itself fails to apply.**
Cleanup is the real headache: you must find the document, purge its chunks, purge its embeddings, invalidate everything cached, then audit the retrieval logs for who asked related questions and what they received. That is why the defense emphasizes corpus provenance and write-permission control rather than fancy detection at inference time.

The senior-engineer summary: poisoning is a supply-chain problem wearing a machine-learning costume. The controls that actually work are the unglamorous ones: provenance, strict control over who holds write access to training sets and the vector index, immutable dataset versioning (so you can diff and roll back), and behavioral-regression check gates between model versions.

## Follow-up questions interviewers dig into
- “Your customer fine-tunes on raw support tickets every month. Write a short risk brief?”
Anyone who can submit a ticket can effectively write into your training set; mitigations: per-sample filtering, per-source quotas, a behavioral-difference check gate before launch, and the ability to roll back to the previous adapter.

- “How is RAG poisoning different from prompt injection?”
Prompt injection manipulates a single turn; corpus poisoning is persistent, and every user who triggers retrieval is affected. The payload can be identical, but the blast radius and the cleanup are completely different (for RAG poisoning you must find and remove the document, its chunks, and its embeddings).

- “What would you ask a model provider about pre-training poisoning?”
Data governance and filtering standards, red-team results, incident response process; you are assessing their supply-chain maturity, not auditing their entire corpus.

## Common mistakes
1. Discussing only training-time poisoning and missing the embedding store — which is exactly the vector attack surface enterprise attackers use most today;
2. Saying vaguely “we scan the data for poisoned samples”: against a mature backdoor, scan recall is low, and saying this marks you as someone who has never done it;
3. Ignoring model-artifact supply-chain risk (unsigned checkpoints, pickle payloads) — even though the question explicitly says “model poisoning”;
4. No rollback plan. Interviewers' hidden scoring criteria usually include whether you version datasets and models so that recovery is a one-click rollback, not a needle-in-a-haystack investigation afterward.

> What separates a strong answer: naming the embedding/RAG corpus as an attack entry point where poisoning requires no training run at all; vague claims about scanning data signal no hands-on experience, because scan recall against mature backdoors is poor; the credible answer is provenance, least privilege on training and index storage, and behavioral-difference check gates. Hidden scoring point: rollback — datasets and models carry version history, and failure recovery is a one-click rollback, not an archaeological dig.

### Discussion
Share how you would approach it, the questions you got asked, or your real interview experience...
Comments


One more trap in version history: even after you delete the live wiki page, the poisoned text stays in the revision history, and some connectors crawl historical revisions. Cleanup has to account for soft deletion and edit history, not just the currently visible page.



One more point on RAG corpus vectors: re-indexing carries a silent re-poisoning risk. The team removes the poisoned document, but if the source (a wiki revision, a synced mailbox) still holds it, the next crawl imports it again. Cleanup must reach the source itself, not just the index — otherwise the next refresh re-poisons it.
