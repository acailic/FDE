<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/12-微调vs-RAG-vs-Prompt.md sha256:3de25078b689a3cc4be14aa2e5c272e7697bcc3702bf3bdfc4dcd48f31ecaac4 -->
# Fine-tuning vs RAG vs Prompt

One-line intuition: Prompt tunes behavior, RAG adds knowledge, fine-tuning changes the distribution — the three solve different pain points; stacking them is common, replacing one with another is rare.

## Intuition

Facing "the model won't do things our way / doesn't know our private facts", there are three main levers:

| Lever | What it changes | Good at | Not good at |
|------|--------|------|--------|
| **Prompt** | The runtime input | Format, roles, procedures, fast iteration | Massive private knowledge, extremely tight steady-state latency |
| **RAG** | Retrieved content injected into the context | Updatable facts, citable, auditable | Fails when retrieval fails; limited transfer of deep skills |
| **Fine-tuning** | The weights | Style, format, domain vocabulary, specific reasoning formats | New facts still go stale; high training and governance costs |

```mermaid
flowchart TB
  Need[need] --> Q1{knowledge changes often / spans documents?}
  Q1 -->|yes| RAG[RAG first]
  Q1 -->|no| Q2{mostly instruction / format?}
  Q2 -->|yes| PR[Prompt / few examples]
  Q2 -->|no| Q3{need a stable style or special output habits?}
  Q3 -->|yes| FT[consider fine-tuning / LoRA]
  Q3 -->|no| PR
  RAG --> Mix[usually combined with Prompt]
  FT --> Mix2[usually still keeps RAG to look up facts]
```

Decision rule: **dynamic facts → RAG; behavior and format → Prompt; systematic distribution shift with enough data → fine-tuning**.

## Worked example (numbers / scenarios)

**Scenario A: internal policy QA**  
Policies update monthly. Choose RAG + citations. Fine-tuning bakes the policy into the weights — stale the next month, and hard to audit.

**Scenario B: always output the company XML dialect**  
Few-shot already hit 95% compliance, but every request carried an extra 2k tokens of examples and latency suffered. After LoRA fine-tuning the examples went away, compliance hit 97%, and it got cheaper — fine-tuning wins on **steady-state cost**.

**Scenario C: medical advice**  
Even if fine-tuning makes the tone sound like a doctor's, you still need guideline retrieval + a disclaimer + a human. The three are not either/or; they are layers.

**Rough cost comparison (illustrative)**

| Approach | One-time cost | Marginal cost | Updating facts |
|------|------------|----------|----------|
| Prompt | person-days | tokens | edit the text and it's updated |
| RAG | indexing pipeline | retrieval + longer context | re-embed / update the store |
| Fine-tuning | data and training | usually shorter prompts | needs retraining / realignment |

## Trade-offs interviewers ask about

1. **With long context available, do you still need RAG?**  
   - Depends on store size, TTFT, effective length, and citation needs. Large stores still want RAG.

2. **Can fine-tuning replace Prompt?**  
   - Not completely. Safety policies and product terms should stay explicit; even after fine-tuning, the prompt still frames the task.

3. **When do you move to fine-tuning?**  
   - Prompt/RAG at a plateau; stable data available; metrics you can quantify; versioning and rollback in place. See the interview question "when fine-tuning beats few-shot".

4. **Is Agent a fourth lever?**  
   - Agent is orchestration; underneath it still comes down to tools, RAG, prompts, and possibly fine-tuning. Don't use the Agent label to skip the selection decision.

## How FDEs use this in the field

- Within the first week of a project, produce the "lever map": tag every requirement with Prompt/RAG/FT/engineering rules.  
- Exhaust the eval gains from Prompt+RAG before asking for a fine-tuning budget.  
- Fine-tuning data governance: privacy, consent, contamination, eval isolation.  
- Explain to procurement: RAG operating cost vs GPU training cost are different budget lines.  
- Write the success criteria first, to avoid "we want all of it".

### Combination patterns

- **RAG + Prompt**: the default for enterprise search QA.  
- **FT + RAG**: domain language + fresh facts.  
- **FT + constrained decoding**: extremely stable structured output.  
- **Rules engine + LLM**: rules decide the compliant action, the model decides the language layer.

### Anti-patterns

- Fine-tuning the weekly price list into memory.  
- Cramming the whole library into an overlong prompt.  
- Fine-tuning with no golden set, on "feels better".  
- Blaming retrieval failures on "the model isn't big enough".

## Related notes in this knowledge base

- Concept notes: [09-Prompt Engineering](./09-prompt-engineering.md), [17-LoRA and parameter-efficient fine-tuning](./17-lora-and-parameter-efficient-fine-tuning.md), [03-Embeddings and vector representations](./03-embeddings-and-vector-representations.md)  
- Interview questions: [11. Choosing between prompt, RAG, and fine-tuning](../../09-interview-questions/1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md), [15. When fine-tuning beats few-shot prompting](../../09-interview-questions/1-llm-and-ai-fundamentals/15-when-fine-tuning-beats-few-shot.md), [16. Assembling context in a RAG system](../../09-interview-questions/1-llm-and-ai-fundamentals/16-rag-context-assembly.md)

## Going deeper: a 30-minute agenda for the decision meeting

1. 10 minutes: stick requirements as sticky notes into the three lever columns;
2. 10 minutes: write cost and risk for each column;
3. 10 minutes: set a two-week evidence plan.

If the meeting opens with an argument about model brands, pull it back to the lever map first.

## Recap

Prompt changes behavior, RAG adds knowledge, fine-tuning changes the distribution. Exhaust the eval gains of the first two before spending the fine-tuning budget; combinations beat either/or choices.

## Supplement: a counterexample library (for design reviews)

1. "Fine-tune the encyclopedia in to replace search" — update costs explode.  
2. "Paste a 200-page PDF into the system prompt" — window and dilution, a double kill.  
3. "Fine-tune first without a golden set" — the gain cannot be proven.  
4. "The Agent can decide by itself whether to fine-tune" — a category error.  

Pin the counterexample library in the meeting room; it cuts pointless arguments in half.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flow diagram three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial / boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream / downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the terms that first appear in this note into the team glossary, so the same concept doesn't end up with several renderings (e.g. "hallucination / hallucination generation" or "alignment / calibration" used interchangeably). Unifying terminology is itself a collaboration-efficiency problem.

## References and sources

- Original synthesis: how the levers divide the work, and combination anti-patterns.  
- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP*, 2020.  
- Public papers on instruction tuning / LoRA and cloud vendors' fine-tuning documentation.  
- Common decision trees from internal enterprise architecture reviews (abstracted into a generic version here).
