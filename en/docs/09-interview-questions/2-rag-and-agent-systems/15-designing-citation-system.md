<!-- en-source: docs/09-面试题/2.RAG和Agent系统/15.设计关联引用系统.md sha256:257f97be73e7d34713626275ca62cee28e737c5428313b4c894a9c0bafc2e23c -->
# Every sentence the model outputs must tie back to a source passage: designing the citation system
Citations are the trust interface of enterprise RAG — and also the part most easily faked carelessly. This note covers inline citation generation, passage verification, and the verification-rate metrics interviewers actually care about.



**Question 14 Every sentence the model outputs must tie back to a source passage: design the citation system.**

> TL;DR: a citation is a verifiable claim — “the content of this sentence is supported by this source passage”. So you build two subsystems: one that generates the inline citation markers in the output, and one that runs entailment checks after generation, verifying the cited passage of every citation (or re-matching the correct source). Track citation coverage and citation accuracy separately, and both metrics must target above 95%.

---

## How to approach it
Pin down the requirement boundary first: a citation is not decoration; it is a **verifiable claim** — “this sentence is supported by this source passage”. That means two subsystems are needed: getting the model to emit citation markers, and verifying whether the citations actually hold. Most interviewees design only the former and lose points on the spot. At the same time, agree on granularity with the business: document-level links are simple to build but carry very low credibility; passage-level citations are the granularity lawyers and auditors actually need.


```mermaid
flowchart LR
    A["Ingestion: chunks with span offsets"] --> B["Generation: sentence + chunk IDs"]
    B --> C["Entailment check per pair"]

    C -- supported by the source --> D["Render the output with the passage highlighted<br/>Render with span highlight"]
    C -- cited but unsupported --> E["Re-match the source via similarity<br/>Re-attribute via similarity"]
    E --> C
    C -- unattributable --> F["Suppress the output / mark it unverified<br/>Suppress or mark unverified"]
```




## Strong reference answer
### The foundation: chunks and span offset metadata
At the data ingestion stage, every chunk needs to store a stable ID, and also record the offset information of the passage inside the original document: document ID, page number, character start and end positions.
If the ingestion stage fails to record span offsets, passage-level citation is simply impossible later. Say this upfront: it is a hard design constraint of the data ingestion stage, not a generation-stage trick.

### Generation subsystem: emit inline citation markers
Put the retrieved chunks into the prompt context with numbers, and instruct the model to **append the matching citation marker [1][2] after every factual sentence it outputs**.
Use few-shot prompting with examples, and stipulate: content with no source support must be marked as unsourced, and fabricating citations is forbidden.
Prefer structured output (JSON: sentence + array of corresponding chunk IDs); it parses far more reliably than free text.
> ⚠️ Note: a model-emitted citation is only the model itself claiming “this sentence comes from that passage” — it is not a fact. Models invent citations and attach the wrong ones; this is a common form of hallucination.

### Verification subsystem (critical, skipped by almost everyone): verify after generation
Once the model finishes generating, run an **entailment check** on each pair of “output sentence — cited source passage”.
Use an NLI (natural language inference) model or a lightweight LLM judge, asking: **can this source passage support the full content of this sentence?**

Three outcomes are possible:
1. ✅ **Supported**: keep the citation; the front end renders a clickable citation marker. Clicking the citation opens the original document and highlights the corresponding passage.
2. ⚠️ **A citation is attached, but the source does not support it**: enter the re-attribution flow.
    Within the set of already-retrieved chunks, recall candidate passages by vector similarity, run the entailment check again, and look for the passage that genuinely supports the sentence. If found, swap the citation source.
3. ❌ **No supporting source passage can be found at all**: either drop the sentence from the output entirely, or clearly mark that sentence in the UI as “unverified — no source support”.

> A real failure case:
The model output: “terminating the agreement requires 90 days' written notice to the other party [3]”.
But verification read chunk [3] and found the passage was about renewal notice, not termination. A textbook hallucination: the model attached the citation merely because that passage sat nearby in the context.
Re-attribution search found the source text in chunk [7]: “either party initiating termination must give the other 90 days' written notice”. Verification passed, the system silently corrected the citation to [7], and the user saw the correct answer with the correct source link.
**Log these correction actions themselves: the model's raw citation error rate is a critically important observability metric.**

> One more edge case: a sentence **synthesized jointly from several different chunks**.
If the re-attribution logic only hunts for the **single best passage**, it fails:
half the sentence's information comes from passage A and half from passage B, and no single passage can fully support the whole sentence. Single-passage matching then grudgingly matches a “partially matching” passage, producing a citation that covers only half the facts — a silent error.
The solution: **joint multi-passage entailment**: merge the contents of the candidate passages and check whether the merged text as a whole fully supports the sentence. Allow one sentence to carry multiple citation markers [2][5].

### User-facing UX
Clicking a citation marker jumps to the original document and highlights the corresponding passage. The highlight is the key to building trust: a reviewer verifies in 2 seconds instead of spending two minutes digging through the document.
Show the document title, last-updated date, and version number. In legal and contract settings, document version is core information — an old document version must not be used to support current terms.

### Evaluation metrics (interview-critical: track the two metrics separately)
1. **Citation coverage**: among all factual output sentences, the share that carries a citation marker.
2. **Citation accuracy**: sampled human review, or batch scoring with a calibrated LLM judge: among the sentences that carry a citation marker, the share whose cited source passage genuinely and fully supports the sentence.
> Metric targets: both must be ≥ 95%.
> Compound math: 95% coverage × 95% accuracy ≈ 90% of factual sentences end up “cited, and cited correctly”. When reporting to legal customers, spell out this joint result — never report just one metric alone.
> Wire both metrics into the CI pipeline: any prompt change, model swap, or retrieval-logic adjustment must run this evaluation and watch for metric drops.

## Frequent interviewer follow-ups
1. **A sentence is synthesized from two chunks — how do you handle that?**
Allow multiple citation markers and run joint multi-passage entailment over the merged content of the passages, instead of forcing a search for a single perfect passage.

2. **Doesn't adding a verification layer raise latency?**
Batch the NLI entailment inference; or stream the answer out — return the text content first, verify the citation markers asynchronously in the background, and let the front end dynamically render each marker once its verification completes.

3. **Should subjective, reasoning-type sentences carry citations?**
Separate factual statements from subjective reasoning: only objective factual sentences are forced to bind citations; the model's own analysis and reasoning may go uncited, but the typography must make the distinction clear, so users can tell which part is document-source fact and which part is model synthesis.

## Common pitfalls (interview deductions)
1. Only doing “get the model to emit citations”, with no post-hoc verification layer at all. Models fabricate citations, which is completely untrustworthy in enterprise legal settings.
2. Stopping at document-level links without going down to character-level span offsets, leaving reviewers to dig for the source passage by hand.
3. Reporting a single metric and conflating coverage with accuracy. High coverage does not mean the citations are right — the model can slap citations on every sentence, reaching 100% coverage with miserably low accuracy.
4. Re-attribution with single-passage matching only, never handling sentences synthesized from multiple passages — producing half-right, misleading citations.

## Key takeaways
1. A citation is at bottom a **verifiable claim**, not typographic decoration; it splits into two major subsystems, generation and verification.
2. The ingestion stage must record the chunk's character offsets in the original document from the start, or passage-level highlighting is impossible.
3. Verification cannot be skipped: NLI/LLM-judge entailment checks sentence against source passage, with re-attribution to fix wrong citations.
4. Evaluate **coverage and accuracy** as two separately tracked metrics, both ≥ 95%.
5. UX essentials: click-through that jumps straight to and highlights the source passage, plus document version and time metadata.
6. Handle synthesized sentences: allow multiple sources per sentence and run joint multi-passage entailment, avoiding the silent errors of single-passage matching.


Treat a citation as a **verifiable claim**: the generation module alone is not enough — you must also build the verification subsystem.


**Span offsets must be captured at the data ingestion stage; otherwise passage-level citation is simply impossible later.**


For a citation the source does not support, try re-matching the correct source first, then consider suppressing the output; everything unverifiable must be explicitly marked.


Report **citation coverage** and **citation accuracy** as two independent metrics, both wired into the CI pipeline for continuous monitoring.





> One more failure mode to add:
Re-attribution has a failure class of its own. When a sentence's content genuinely synthesizes information from two different source passages, a system that only hunts for the single best source passage will find one that only partially matches and attach it as the citation. The resulting citation supports only half of the statement.
**Joint multi-passage entailment (merge all the cited passages and check whether the merged text as a whole can support the sentence)** intercepts this error. Re-attribution that only does single-passage best-match silently turns multi-source synthesized output into wrongly attributed output.
