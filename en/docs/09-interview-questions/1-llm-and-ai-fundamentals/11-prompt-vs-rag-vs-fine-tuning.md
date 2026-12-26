<!-- en-source: docs/09-面试题/1.LLM和AI基础/11.prompt-rag微调选择.md sha256:a3d701a5ed20474fdb2d5aa2c1f07d0895216c2bfc927b0fdccacaaa193b5dda -->
# The client wants the model to “know our documents”: prompt engineering, RAG, or fine-tuning — how do you choose?
This is the most frequently asked FDE concept question in every AI interview. Interviewers do not want term definitions; they want to hear a **decision framework, cost estimates, and a senior-engineer-grade recommendation with priorities**.



**Question 11**: The client wants the model to “know our documents.” Prompt engineering, RAG, or fine-tuning — how do you choose?
> Difficulty: medium | Core must-know question | Tags: OpenAI, Anthropic, Cohere
> TL;DR (in one sentence): **Prompt engineering injects instructions, RAG injects knowledge, fine-tuning injects behavior**. “Knowing our documents” is a knowledge problem at its core, so RAG is almost always the first choice; evaluate upward from the simplest option — prompt stuffing — and consider fine-tuning last, layered on top to polish tone and output format.

## How to approach it
A typical wrong instinct: the client's CEO has heard “fine-tune on our documents and the model will understand them.” It sounds like RAG costs more — this is the number-one misconception in FDE interviews. The interviewer wants to see you dismantle it. This question tests a decision framework, not term recitation.

Open with clarifying questions: How large is the document library? How often does it change? Do answers need cited sources? Are there per-user permission boundaries? Is the root cause missing knowledge, or output behavior that misses expectations? Then evaluate from the simplest option upward.

### Excellent answer
The framework I use: prompt engineering injects instructions, RAG injects knowledge, fine-tuning injects behavior. “Knowing documents” is almost always a knowledge problem, so RAG comes first — but evaluate the options level by level.
```mermaid
flowchart TD
    A{What does the client actually need?} -->|Knowledge: facts from documents| B{Document volume & update cadence?}
    A -->|Behavior: tone, format, output style| C[Fine-tuning]
    B -->|Small, stable content, no per-user permission isolation| D[Prompt / context stuffing]
    B -->|Large volume, real-time updates, cited sources, permission control| E[RAG]
    E -.Layered on top.-> C
```
> The dashed arrow in the flowchart is the key point most candidates miss: RAG and fine-tuning are not mutually exclusive. The answer interviewers expect: retrieval fetches the facts, fine-tuning layers on top to polish output style, and the two work together — a common production pattern.

#### 1) Prompting and context stuffing
If the documents total roughly 50k-100k tokens or less and rarely change (a pricing table, fixed policies), stuff them straight into the system prompt. **No extra infrastructure needed**: editing the file updates the content, and prompt caching lowers the cost of repeated calls. In many scenarios this is the optimal answer, and a senior engineer evaluates this simplest option first.
Drawback: once the total corpus exceeds the context window, the documents change frequently, or you need per-user permission isolation, this approach breaks down.

#### 2) RAG (retrieval-augmented generation)
Vectorize the documents and build an index; on every user question, retrieve the relevant passages, hand them to the LLM, and generate the answer from what was retrieved.
For enterprise scenarios where the model must know internal documents, RAG is the default first choice.
Advantages:
1. Handles massive document collections (millions of documents)
2. Knowledge stays fresh: update the vector index and new documents are live within minutes — no retraining
3. Supports cited sources: retrieved passages become the answer's sources, which raises user trust
4. Permission control: filter at retrieval time so each user only reaches documents they are allowed to. Fine-tuning cannot do this — model weights cannot “selectively forget” knowledge per user.

Cost: real engineering work is required — document chunking, retrieval-quality tuning, building an eval set; and the retrieval stage adds a new failure surface.

#### Why fine-tuning cannot reliably inject factual knowledge (the core interview scoring point)
Facts learned in pretraining (say, “the capital of France is Paris”) only set into the weights because the model saw them repeatedly across tens of thousands of independent documents. Your contract termination clause, by contrast, may appear only a handful of times in the fine-tuning dataset. A few gradient updates only nudge the weights — they **cannot reliably etch that fact into the model**.
The model may recite it correctly, rewrite it wrongly, or confuse it with similar clauses seen during pretraining. The training process itself cannot tell the right outputs from the wrong ones.

RAG sidesteps the problem: at generation time the raw document passages go straight into the context window, where the model's attention reads the original text.
This is also the root reason RAG can cite sources and fine-tuning cannot: retrieval knows which document each passage came from; the model's weights carry no provenance.

> Supporting research: Ovadia et al., 2023, “Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs” — on knowledge-intensive tasks, RAG consistently outperforms unsupervised fine-tuning; for fine-tuning to reliably memorize one fact, you need many differently worded samples repeating the same fact, and enterprise documents rarely have that many variants.

#### When fine-tuning fits
Fine-tuning teaches the model **style, format, and task behavior** through examples; it is poor at instilling brand-new facts.
A model fine-tuned on your documents can learn your industry jargon and tone, but it still hallucinates specific business facts and still cannot cite sources; and once the documents change, it must be fine-tuned again.

✅ Good fits for fine-tuning: fixed output formats and domain-specific tone that few-shot prompting cannot achieve; distilling a large model's capability into a smaller, cheaper model.

### Production advice for the client
Build RAG first, with prompt engineering layered on for tuning; **fine-tuning is not a replacement — layer it on top of RAG later to polish tone and output format**. The combination — retrieval fetches document passages and hands them to a fine-tuned model — is the standard industry implementation.

## Follow-up questions interviewers ask next
1. >The client insists on fine-tuning; it is what their CEO read about.
Dig for the underlying need, then propose a low-cost controlled experiment: stand up a RAG prototype in a week, agree on evaluation metrics together, and let the measured results speak. Position yourself as a consultant, not an order-taker.

2. >In which scenarios does fine-tuning beat RAG?
Highly constrained format/style tasks; distilling the model to cut latency and cost; tasks with no retrievable material at all, where only output behavior matters and no external facts are involved.

3. >The documents update every hour — how does the plan change?
Drop fine-tuning entirely; move the RAG side to incremental indexing and add knowledge-freshness monitoring.

4. >How do you validate that the choice was right?
Build an eval set from real business user questions before development starts, and validate against it.

## Common misconceptions: comparison table
|What people tend to reach for|Where it goes wrong|What to say in the interview|
| ---- | ---- | ---- |
|“Fine-tune directly on the documents and the model will know them”|Fine-tuning cannot reliably learn new facts, cannot cite or enforce permissions, and needs retraining when documents change|**Prompt engineering injects instructions, RAG injects knowledge, fine-tuning injects behavior**|
|“Jump straight to RAG”|For a small, stable document set, stuffing the prompt is enough — no need to build the whole RAG apparatus|Evaluate upward from the simplest option, context stuffing|
|“If the context window is big enough, you don't need RAG”|Long context cannot deliver knowledge freshness, permission isolation, or cited sources|Long context only relaxes the per-turn input length; it does not change the overall architecture choice|
|“Either/or: RAG or fine-tuning”|Production systems often combine them: RAG fetches the facts, fine-tuning polishes output style|RAG first; layer fine-tuning on top for tone and output format|

### Frequent pitfalls
1. Explaining the three terms without giving a decision process. This question tests the selection decision, not term recitation.
2. Claiming fine-tuning can reliably learn brand-new business facts — the number-one misconception deduction in this interview.
3. Ignoring real enterprise constraints: document freshness, cited sources, per-user data permissions.
4. Black-and-white thinking that RAG and fine-tuning are either/or.

## Edge case: retrieval-augmented fine-tuning
> The “RAG injects knowledge, fine-tuning injects behavior” framework has one edge case: retrieval-augmented fine-tuning.
That is, fine-tuning the model to be **better at reading and comprehending the context passages retrieval returns** (learning to cite them correctly, learning to decline to answer based on the retrieved content).
⚠️ Key point: in this scenario fine-tuning optimizes the ability to **read and use retrieved content, not to store document facts in the weights**.
The rule itself stands; many clients just misunderstand it as “fine-tuning can directly memorize document facts.” Fine-tuning improves how well the model reads the retrieved passages; the facts still come from retrieval.

## Putting it into production: summary
1. First confirm: document volume, update frequency, whether answers need cited sources, whether multiple users need permission isolation.
2. Small document set, rarely changing: use prompt / context stuffing directly with prompt caching enabled — zero extra architecture.
3. Enterprise scale, large libraries, frequent updates, cited sources, permission control: implement RAG, and build the business eval set early.
4. If output format and tone never hit the mark: **do not replace RAG — layer fine-tuning on top of it**.
5. If the client insists on fine-tuning, run a quick prototype comparison and let the evaluation metrics persuade them.

---
### Key takeaways
1. First separate the need: **acquiring external factual knowledge**, or **adjusting the model's output behavior and style**.
2. Knowledge needs, in priority order: prompt stuffing → RAG; fine-tuning must not be used to instill business facts.
3. Behavior, format, and tone needs: fine-tuning.
4. Production best practice: RAG fetches the document facts, fine-tuning layers on to polish output style — combine the two; never make them a mutually exclusive either/or.
5. Three hard constraints in enterprise settings: **knowledge freshness, cited sources, per-user permission isolation** — almost only RAG can solve all three.

> Edge case: retrieval-augmented fine-tuning — fine-tuning improves how well the model reads and comprehends retrieved passages; the facts still come from retrieval, not from being stored in the weights. > The widely circulated line “**RAG injects knowledge, fine-tuning injects behavior**” has one edge case worth noting: retrieval-augmented fine-tuning. The goal of this kind of fine-tuning is to help the model make better use of the retrieved context (for example, citing sources properly, or abstaining when the context is thin).
>
> This kind of fine-tuning serves knowledge retrieval. Fine-tuning on knowledge tasks is itself a legitimate practice, but it confuses clients who have heard “never use fine-tuning to instill factual knowledge.” The core principle still holds; the crucial nuance is that here fine-tuning optimizes **reading comprehension**, not the facts themselves.

### Terminology notes
1. **RAG (Retrieval-Augmented Generation)**: retrieval-augmented generation
2. **fine-tuning**: fine-tuning a model
3. **retrieval-augmented fine-tuning**: retrieval-augmented fine-tuning
4. **abstain when context is thin**: refusing to produce an answer when the context lacks information (a common phrase in the LLM field)
5. **reading comprehension**: reading comprehension (the model's ability to understand and follow retrieved text, not to rewrite facts)
6. **facts**: factual knowledge

### Plain-language background
The original line is a classic distinction from the LLM engineering community:
- The common understanding: do not force facts in through fine-tuning — leave facts to RAG; fine-tuning changes how the model speaks: style, format, behavioral habits.
- The exception: you can fine-tune the model to teach it **how to read what RAG brings back** (learn to cite the original, don't make things up when there is no material), but still do not rely on fine-tuning to “etch” facts into the model weights.
