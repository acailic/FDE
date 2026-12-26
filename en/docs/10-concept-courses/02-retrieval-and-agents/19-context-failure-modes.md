<!-- en-source: docs/10-概念课程/02-检索与Agent/19-上下文失效模式.md sha256:00d370caf68f1a658f2bf686d87896e4540ccda3dfa237581257e4cec4e1fb78 -->
# 19 · Context failure modes

## One-sentence intuition

**Having it "in the window" does not mean the model "uses it well"** — the more you stuff in, the more likely the model ignores the middle, mixes up sources, and gets dragged off course by noise.

---

## Intuition

Failure modes common to long-context and RAG assembly (an FDE argues with cases, not just the word "hallucination"):

| Mode | Symptom | Trigger |
|------|---------|---------|
| Needle-in-a-haystack failure | The key sentence in the middle of a long document gets ignored | Too long, poorly structured |
| Lost in the middle | Remembers start and end, forgets the middle | Position bias |
| Evidence conflict left unresolved | Two contradictory policy passages still get blended | No conflict policy |
| Source mix-up | Citations attributed to the wrong source | Multiple passages stitched without numbering |
| Tool results drowned out | Early observations squeezed out of the window | Trajectory too long |
| Prompt conflict | The system prompt says refuse, later text demands an answer | Template assembly error |
| Duplicate chunk contamination | The same passage appears several times and the model becomes overconfident | No deduplication |

```mermaid
flowchart TB
  Asm[context assembly] --> Risk{risk check}
  Risk -->|too long| Cut[summarize/truncate strategy]
  Risk -->|conflict| Flag[flag conflict and ask back]
  Risk -->|duplicate| Dedup[dedupe]
  Risk -->|OK| Gen[generate]
```

Mitigation does not rest on a bigger window alone: numbered structured evidence, forced citations, explicit conflict prompts, window budgets, reranking to raise the signal-to-noise ratio, divide-and-conquer subquestions.

---

## Worked example

**Case 1**: All 40 retrieved passages dumped in at once. The correct clause was in passage 27; the model cited the outdated policy in passage 2.  
**Fix**: rerank to top-6; add `[[id=27, as_of=2026-01]]` at the head of each chunk; system prompt: "if dates conflict, take the latest and say so".

**Case 2**: After 10 steps the agent forgets the user's initial constraint "read-only".  
**Fix**: write the constraint into a non-truncatable system prefix; repeat "permission mode = read-only" at every checkpoint.

**Case 3**: Three overlapping chunks of the same document sit side by side; the model concludes "all three corroborate it".  
**Fix**: fingerprint deduplication; keep only one of a parent/child pair.

**Mini experiment**: with the same answer, place the evidence at the start/middle/end and measure the hit rate — showing this to a customer beats citing papers.

---

## Trade-offs interviewers ask about

**Q: Does upgrading to a million-token window solve it?**  
A: It mitigates part of it, but does not eliminate it; cost and latency rise, and ignoring evidence and conflicts still happen.

**Q: How do you accept assembly quality?**  
A: Besides answer accuracy, look at citation precision, performance on conflict cases, and performance on over-length cases.

**Q: How does this relate to hallucination?**  
A: Many "hallucinations" are actually context failures or retrieval errors — attribute the cause first, then fix.

| Trade-off | More evidence | Precise evidence |
|-----------|---------------|------------------|
| Coverage | High | May miss |
| Noise | High | Low |
| Recommended | No, not as the default | A tight package after reranking |

---

## How FDEs use this in the field

The bad-case postmortem template forces you to fill in "what was in the context at the time and what the model actually used". Many arguments turn out, three rounds later, to be assembly problems.

Engineering metrics: `context_tokens`, `dup_chunk_rate`, `citation_precision`, `conflict_cases_accuracy`.

---

## Related notes in this knowledge base

- Same directory: `13-FDE-Agent上下文窗口管理`, `01-RAG检索增强生成`, `05-重排与两阶段检索`, `11-Agent记忆`  
- Interview: `12.超出上下文窗口.md`, `16.rag系统上下文组装.md`, `14.幻觉缓解方案.md`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)

---

## Assembly checklist (before release)

- [ ] Evidence carries stable ids and sources  
- [ ] Near-duplicates have been deduplicated  
- [ ] The conflict policy is written into the system prompt  
- [ ] The safety prefix cannot be truncated  
- [ ] There is a clear degradation order when over length  
- [ ] Citation ids can be joined against the chunk table  

## Attribution mnemonic

First tell apart: retrieval error / broken assembly / model ignoring evidence / forcing an answer on insufficient evidence. The four call for completely different remedies.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you do not build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three metrics gate the go-live?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to FDE daily life than just bookmarking the article.

---

## Quick-reference summary

The core of this note compresses into three sentences, ready to call up on the spot in interviews or customer conversations:

1. **The problem**: what failure does this topic address.  
2. **The default play**: what enterprise scenarios usually do first.  
3. **The escalation signal**: which metric or bad case triggers a heavier solution.  

Using the tables and examples above, rewrite these three sentences in your customer's industry language; if you cannot, the concept has not been internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Is the owner and the data/tool boundary written down  
- Is there a regression-capable eval or assertion  
- Are the trade-offs on latency, cost, and permissions explicit  
- Is there failure degradation and auditing  
- Is the terminology consistent with adjacent notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "having read every note, then freezing the moment you open your mouth in the field".

---

## References and sources

- Original synthesis: a catalog of context-assembly failure modes and remedies (this note)  
- Public long-context evaluations of the "needle in a haystack" kind  
- Interview questions in this knowledge base on hallucination and assembly
