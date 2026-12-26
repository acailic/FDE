<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/11-LLM为何幻觉.md sha256:5da46ecc81792ac946d1fada6fbccdf2822f46758e2d244a7af1d7dd0c50090d -->
# Why LLMs hallucinate

One-line intuition: hallucination is not "an occasional bug of a broken model" — it is the systematic tendency of next-word prediction to keep fluently fabricating plausible-looking content when information is insufficient, the objective is misaligned, or decoding is overconfident.

## Intuition

**Hallucination**, in the LLM context, usually means: output that is inconsistent with facts, the given context, or user constraints while staying surface-fluent and confident in tone. It is not sensor noise; it is a byproduct of the **generative objective**.

Root causes, layered (so they can be governed, not treated as mysticism):

| Layer | Mechanism | Example |
|------|------|------|
| Training objective | Maximizing likelihood does not guarantee truth | Frequent co-occurrence treated as fact |
| Knowledge boundary | Parametric knowledge stale / missing | Fabricating new policy clauses |
| Context use | Not retrieved or not read | Answering wildly while ignoring the material |
| Alignment and decoding | Pleasing the user, temperature too high | Forcing an answer instead of admitting it doesn't know |
| Evaluation misalignment | Fluency gets rewarded | RLHF rewards likable but wrong answers |

```mermaid
flowchart TB
  U[user question] --> G{is the context sufficient?}
  G -->|no| H1[parametric-memory guessing → prone to hallucination]
  G -->|yes| R{faithful to the context?}
  R -->|no| H2[ignoring evidence / over-inference]
  R -->|yes| C[controllable generation]
  C --> V{validation / citation / tools}
  V -->|fail| H3[semantic hallucination still possible]
  V -->|pass| OK[deliverable]
```

Measure "factual hallucination", "faithfulness hallucination", and "attribution hallucination" (fake citations) separately — otherwise optimization aims at the wrong target.

## Worked example (numbers / scenarios)

**Scenario 1: open QA without retrieval**  
Ask: "What was your Q3 2024 return rate?" The model may produce a percentage that "looks professional".  
Governance: with no tool, refuse or route to a query; with a tool, it must go through the data warehouse API.

**Scenario 2: RAG faithfulness**  
The correct policy was retrieved, yet the model still merged in another product's clauses.  
Metric: `groundedness` (whether each assertion is supported by a cited passage). Illustrative: prompting "based on the materials" alone → 78%; forcing citation IDs + "say you don't know when unsupported" → 93%.

**Scenario 3: fake citations**  
The model outputs "see the Safety Handbook, section 14.3" — the handbook has no such section at all.  
Governance: citations must come from the ID list returned by retrieval; free-form book titles and page numbers are forbidden.

**Scenario 4: code hallucination**  
Inventing library functions that do not exist.  
Governance: connect a language server / tests; or retrieve from the internal code index.

## Trade-offs interviewers ask about

1. **Can a "bigger model" eliminate hallucination?**  
   - It usually reduces some factual errors but does not eliminate them, and it may get better at "talking its way around a lie". You need system-level governance.

2. **Refuse vs answer anyway**  
   - Refusing hurts the experience; answering wildly hurts trust and compliance. Tier by risk: high-risk cases default to conservative.

3. **Is temperature 0 hallucination-free?**  
   - No. It just repeats the same possible error more stably.

4. **Can fine-tuning cure hallucination?**  
   - It can improve style and the "willingness to say I don't know"; for dynamic facts it is no match for RAG / tools. Overfitting can also recite training-set noise.

## How FDEs use this in the field

- Build a hallucination typology and an annotation handbook, so reviews have a common language.  
- For high-risk domains, the trio: citations, tools, human gates.  
- In product copy, avoid "AI guarantees correctness"; use "AI drafts + system validates".  
- Dashboards: user reports, sampled hallucination rate, unsupported-assertion rate.  
- Customer expectation management: include one demo case of "should refuse when the materials are insufficient".

### Mitigation toolbox (concept level)

1. RAG + faithfulness constraints  
2. Tool calling for real-time facts  
3. Self-evaluation / second-pass checking (cost↑)  
4. Constrained decoding guarantees structure, not truth  
5. Human review workflows  
6. Calibration: encourage "uncertain" tokens / refusal classes

No silver bullet; configure the combination by risk.

### The boundary with "creativity"

Marketing copy needs imagination; legal conclusions need evidence. Same base model, different product strategies. Don't fight every battle with one temperature and one prompt.

## Related notes in this knowledge base

- Concept notes: [10-Chain-of-Thought (CoT)](./10-chain-of-thought.md), [12-Fine-tuning vs RAG vs Prompt](./12-fine-tuning-vs-rag-vs-prompt.md), [13-RLHF alignment](./13-rlhf-alignment.md)  
- Interview questions: [9. What is LLM hallucination](../../09-interview-questions/1-llm-and-ai-fundamentals/9-what-is-llm-hallucination.md), [14. Hallucination mitigation approaches](../../09-interview-questions/1-llm-and-ai-fundamentals/14-hallucination-mitigation.md), [13. RAG retrieval accuracy](../../09-interview-questions/1-llm-and-ai-fundamentals/13-rag-search-accuracy.md)

## Going deeper: measurement definitions

Track at least these separately:
- unsupported-assertion rate;
- conflict-with-retrieval rate;
- fake-citation rate;
- number / date error rate.

One combined "hallucination rate" is too coarse; optimizing it fixes one thing while breaking another.

### Talking points
To the customer: "We are not eliminating imagination; we forbid unsupported assertions in high-risk channels." That is more credible than "our model doesn't hallucinate".

## Recap

Hallucination comes from the objective and the information conditions, not from mysticism. Layered attribution + citation / tools / refusal + per-type metrics is governance you can deliver.

## Supplement: default policies for high-risk domains

| Domain | Default |
|----|------|
| Medical diagnosis | refuse + human handoff + disclaimer |
| Legal conclusions | retrieval + lawyer review |
| Financial advice | tool-based data pull + disclosure |
| Internal policy | RAG + citations |
| Small talk | can be relaxed |

Write the policies into system configuration; don't rely on the model "being careful by itself".

## References and sources

- Original synthesis: layered root causes and metric separation.  
- Ji et al., the survey paper on hallucination (Survey of Hallucination in NLG).  
- Public RAG / groundedness evaluation frameworks and vendor guardrail documentation.  
- Discussions of sycophancy and overconfidence in RLHF-related papers.
