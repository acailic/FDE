<!-- en-source: docs/09-面试题/2.RAG和Agent系统/1.RAG流水线.md sha256:7f274e357ae0b77b4f33ea1f4ae04eb62c70f36d84b11c4a89598355eef7d37d -->
# A complete walkthrough of the RAG pipeline and the places where it usually breaks

This warm-up question filters out candidates who only know the tutorial level. The interviewer is not judging how pretty your diagram is; they are checking whether you know the three common failure points in a real pipeline, and how you would localize a failure.


---

### In short:
Lay out the complete flow (data ingestion → chunking → embedding → index building → retrieval → reranking → answer generation), then show senior-engineer thinking: the vast majority of failures happen in **chunking** and retrieval. There is one core diagnostic question: **“Is the answer present in the context returned by retrieval?”** — that question alone distinguishes a retrieval failure from a generation failure.

### How to approach it
Many candidates rush to act: the moment a customer reports a wrong answer, they immediately start rewriting the prompt. The right move is to classify the failure first. **The correct chunk was never retrieved** and **the chunk was retrieved but the LLM ignored it** are completely different situations; a fix for one does nothing for the other.

Do not parrot a blog tutorial. Walk the complete flow in one pass: data ingestion, chunking, embedding, index building, retrieval, context assembly, answer generation, evaluation. Then call out the failure hot spots: **the vast majority of failures sit in chunking and retrieval, not generation — I would investigate those two first.**

Opening with one clarifying question (“Is this system a chatbot, or a batch workflow? What is the latency budget?”) already separates you from candidates who dive straight into talking about vector databases.

### Strong reference answer
#### [Run once: the document ingestion stage]
Data ingestion: read documents from the various sources (cloud drives, knowledge bases, ticketing systems), convert them uniformly to text, and preserve metadata: source, timestamp, access control list, document ID.
Chunking: split documents into retrievable units, typically 200-800 tokens with 10-20% chunk overlap. Ideally respect document structure (headings, paragraphs) instead of crudely cutting by character count.
Embedding: convert every chunk to a vector with an embedding model (for example text-embedding-3 or a Cohere embedding model).
Indexing: store the vectors in a vector index (pgvector, Pinecone, Elasticsearch with dense-vector support); also build a keyword/BM25 index for hybrid retrieval.

> Diagram description: the RAG pipeline — the ingestion stage runs only once; the query stage runs in full on every question
> Top dashed box, [run only once: document ingestion]: source systems → text normalization → chunking → embedding → index building
> Bottom dashed box, [runs on every user query]: query received → query embedding → retrieve top-k results → rerank → assemble prompt context → the LLM generates the answer

![RAG pipeline](../../../../docs/09-面试题/2.RAG和Agent系统/ragliushuixain.png)


#### [Runs on every user query: the query stage]
1. The user query arrives; convert the question to a vector with the **same embedding model**
2. Retrieval: take the top-k chunks by similarity, with k usually 20-50. **Most failures happen right here: the correct chunk exists but never gets retrieved. When debugging, look at 20 failure cases and inspect the top-k results before touching the prompt.**
3. Reranking: rerank with a cross-encoder and filter down to 3-8 high-quality chunks
4. Prompt assembly: splice the retrieved chunks into the prompt with constraint instructions: **answer only from the provided context and cite your sources**. This set of constraints is the core defense against hallucination.
5. Answer generation: the LLM produces a cited answer grounded in the context.
6. Logging: always record the user's question, every retrieved chunk, and the model's answer. These logs are your evaluation dataset.

> Failure-diagnosis flowchart logic: a wrong answer comes back → ask: is the answer present in the retrieved context?
> → If [yes]: it is a **generation failure**;
> → If [no]: it is a **retrieval/ingestion failure**.


```mermaid
flowchart LR
    A[Data ingestion<br/>Ingest] --> B[Chunking<br/>Chunk]
    B --> C[Embedding<br/>Embed]
    C --> D[Index building<br/>Index]
    D --> E[Retrieve top-K chunks<br/>Retrieve top k]
    E --> F[Reranking<br/>Rerank]
    F --> G[LLM generates the answer<br/>Generate]
    G --> H{Is the answer in the retrieved context?<br/>Answer in context}
    H --yes, but the answer is wrong--> I[Generation-stage problem<br/>Generation bug]
    H --no--> J[Retrieval-stage problem<br/>Retrieval bug]
```


Keep the two stages distinct: the ingestion flow above runs once when a document arrives; the query flow below runs in full on every user question.
So cost and latency problems concentrate in the query stage, while content-quality risks concentrate in the ingestion stage.

The whole diagnostic logic comes down to one yes/no question: **“Is the answer present in the context returned by retrieval?”**
Answer “yes” and the problem is in generation; answer “no” and it is in retrieval or data ingestion. The fixes for the two failure classes do not transfer at all.

#### The three failure types, ordered by frequency
1. **Retrieval miss: the correct document genuinely exists, but retrieval cannot get it**
Common causes: vocabulary/semantic mismatch; chunk boundaries that split a complete answer across different chunks.
> Example: the HR handbook says “annual leave entitlement”, and the employee asks “How much paid time off (PTO) do I have?”. The two share no literal overlap, so exact keyword search fails. Hybrid retrieval (dense vectors + BM25 keywords) and synonym/abbreviation expansion (expanding PTO to paid time off, annual leave) solve this. Pure vector search fails here too.
> Chunk-boundary failure: an eligibility rule's heading is on one page and its three exceptions on the next; the chunk happens to cut at the page break. The retrieved chunk only says “the employee is eligible”, while the exceptions sit in another chunk that was never recalled. Holding a truncated document, the model confidently outputs a wrong answer. This is not a code bug — it is a chunking-strategy quality problem.

2. **Ingestion degradation (index staleness)**
Documents are outdated or deleted but their old chunks remain in the index; document sync connectors drop data; PDF table parsing loses table content. Stale, invalid content still comes back from retrieval. You need incremental sync, tombstones (deletion markers), and source-validation audits.

3. **Generation failure**
The correct context is in hand, but the model ignores it, mixes in its own internal knowledge, and produces hallucinated, contradictory content.
Fixes: strengthen grounding constraints in the prompt, force source citations, shrink the context sent to the model, and improve chunk quality at the same time.

|Failure class|Log signature|Fixes to try first|
| ---- | ---- | ---- |
|Retrieval miss|The correct passage is not in the top-k results|Hybrid retrieval, better chunk boundaries, query rewriting|
|Ingestion degradation|The retrieved chunks themselves are stale or invalid|Incremental sync, deletion tombstones, source-validation audits|
|Generation error|The correct passage was given to the model, but the output ignores or contradicts it|Strong grounding constraints, forced citations, fewer input chunks, better chunking|

> ❌ A common beginner pitfall: changing the prompt the moment something breaks. If the correct material was never put in front of the model in the first place, no amount of prompt tweaking will help.

# Comparison table of common RAG misconceptions
|What people say they do|Why it does not work|The better framing/practice|
| ---- | ---- | ---- |
|**Rewrite the prompt** whenever an answer is wrong|If the correct passage never entered the context, no prompt rewrite can save it|“First pull 20 failure cases and check the top-k retrieval results against the source passages”|
|**Cut the text every 500 tokens on the dot**|Splits eligibility rules away from their exceptions; the model answers with only half the policy in view|“Chunk along document structure, with 10%-20% overlap”|
|**Vector search alone is enough**|Generic embedding models cannot capture the semantics of proprietary information such as part numbers and codes|“Hybrid retrieval: BM25 plus dense search, merged results”|
|**Which vector database is best?**|The vector database vendor barely determines the final result; chunking and retrieval strategy are what actually matter|“State this upfront, then focus the discussion on the golden test set”|

---


> Closing point: measure properly. Build a small **golden test set** (50-100 real questions, each mapped to a known source document), and you can evaluate **retrieval recall (recall@k)** separately from answer quality, pinpointing exactly what needs fixing.


### Frequent interviewer follow-ups
1. A user reports a wrong answer — which step do you check first?
> Retrieval first. Take 20 failure samples and check whether the correct reference passage appears in the top-k results. Tweaking the prompt before confirming that point is wasted effort.

2. Why hybrid retrieval instead of vector search alone?
> Generic embedding models struggle to learn internal jargon, part numbers, and proprietary codes; vector similarity matching fails on that vocabulary. BM25 keyword search is good at exactly matching proper nouns and codes; vectors are good at semantics. Enterprise production systems run both and merge the results — either one alone is not reliable enough.

3. How do you keep the index in sync and fresh against the source documents?
> Prefer listening to change events from the source system for incremental sync; add tombstones for deleted documents so a deleted document is fully removed from the index instead of lingering in it. Keep a set of test questions over content that changes in your eval set to detect content staleness automatically — do not wait for a customer complaint to find out.

> Every one of the interviewer's follow-ups is probing whether you only memorized a tutorial or actually understand real production operations.

### Common mistakes that lose interview points
Spending most of your time on the underlying math of embeddings while barely mentioning failure modes; treating chunking as trivial preprocessing and crudely cutting every 500 tokens; never mentioning logs or an eval set. By AI-lab interview standards: **raising evaluation proactively is a major plus.** Obsessing over which vector database product to pick is misplaced — vector database selection is almost never the core issue.

### Putting it into production
1. Log from day one of the project: user questions, every retrieved chunk, model outputs — the logs double as your evaluation dataset.
2. Build the golden test set from real business traffic: 50-100 items, each question paired with the source passage of its known-good answer.
3. **Evaluate two metrics separately: retrieval recall (recall@k), and final answer correctness.**
4. When a user reports a wrong answer, check failure samples first — did the known-good answer passage appear in the top-k results? — before touching the prompt.
5. Enable hybrid retrieval by default; chunk along document structure first; leave vector database selection for last.

### Key takeaways
1. Recite the full RAG flow end to end and immediately name the failure hot spots: **chunking and retrieval**.
2. Master the core diagnostic question: **“Is the answer in the context returned by retrieval?”** — this is what demonstrates hands-on engineering experience rather than a memorized tutorial.
3. Proactively mention the golden test set and the recall@k recall metric; vector database selection is the lowest-priority decision.

---


In the interview you will naturally be asked: the answer comes back wrong — which part do you suspect first? The senior-engineer move: **first determine whether it is a retrieval failure or a generation failure; do not start changing things.**
“The chunk was never retrieved at all” vs “the chunk was handed to the model but ignored” — their fixes have nothing in common. A candidate who can draw a beautiful diagram but cannot say which log line tells the two failures apart will be judged as tutorial-only.

### Comments
> The vast majority of candidates only describe the ideal happy path. What actually earns points is spelling out where things break: retrieval recall failures, chunking that cuts one answer in half, the model ignoring context it was already given — plus how you would measure and localize each failure class.
> One addition: the most common production failure is not “no answer” but the model confidently producing a wrong answer from plausible-looking yet wrong chunks. That failure is harder to spot than empty retrieval. So recall@k alone is not enough; you also need factual-consistency checks. Present the evaluation plan before the architecture: if you cannot explain how you would score retrieval quality and answer quality offline, everything else is speculation — and strong interviewers will press exactly on that point.
