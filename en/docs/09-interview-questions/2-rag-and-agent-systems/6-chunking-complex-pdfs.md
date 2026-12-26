<!-- en-source: docs/09-面试题/2.RAG和Agent系统/6.复杂pdf分块.md sha256:155bc850979ce8943b2111c890b9d52716c9c2cce62de7d254eea4aada76f9ce -->
# How would you chunk text from contracts, Slack threads, and table-heavy PDFs: one pipeline or several different ones?
This is an FDE interview design question built to punish “one size fits all” answers. Each corpus has a different **semantic unit**: you need to give three designs, the parsing tools that go with them, and an evaluation plan proving the split is worth it.

> **06 How would you chunk text from contracts, Slack threads, and table-heavy PDFs: one pipeline or several different ones?**
>

>
> TL;DR: **several different ingestion pipelines, all converging into one index. Each corpus has its own semantic unit (contract clauses, threads, tables), so build per-source ingestion adapters that emit one common data structure; validate the design with a separate recall@10 (top-10 retrieval recall) metric per corpus.**

## How to approach it
The trap: proposing a single universal chunker. Establish the core principle first: **chunk along the semantic unit the user's question actually points at, and that unit differs by corpus — contract clauses, conversations, tables.**
The design: build multiple per-source ingestion adapters that all emit one unified index structure.

### Strong reference answer
#### Contracts
The semantic unit users' questions aim at is the **clause** (e.g. “what is the termination notice period in the ACME master service agreement?”).
Chunk by clause/section along the numbered hierarchy (11, 11.1, 11.2 and so on). Every chunk must be fully self-contained and carry a metadata header: document name, contracting parties, effective date, section path.
Use parent-child retrieval: embed at clause granularity but stay able to return the whole section, because clauses cross-reference each other (“see the definitions in section 3”).

Definition sections need special handling: either attach the definition whenever you retrieve a clause that cites it, or inline the definition into the chunk outright.
**Never cut a clause in half**; in a legal setting, returning half a sentence destroys legal users' trust in the system on the spot.

#### Slack threads

A single Slack message is too small (out of context, embedding a sentence like “sounds good, that works” only produces noise), while a whole channel is far too large. The semantic unit is the **thread** or **a bounded conversation**:
- Where threads exist, chunk by thread;
- For ordinary channels without threads, split conversations on time gaps (silence longer than 30 minutes starts a new conversation).

Keep speaker names and timestamps in the text; prepend the channel name and topic at the top of the content.
Conversation quality is uneven, so consider an LLM pass: generate a title or summary per thread, **embed that summary for retrieval, but still return the original full thread in the results**.

Watch the ACLs: private channels carry permission information, and those permissions must travel with every chunk.


#### Table-heavy PDFs
The risk: layout-blind plain-text extraction shreds a table's rows and columns into a jumble of text.
Use a **layout-aware parsing tool** (Docling, unstructured.io, Azure Document Intelligence, or a multimodal LLM) to detect tables.
Make each table its own chunk, serialized as Markdown, with the table caption and the surrounding paragraphs attached.
For extra-wide or very long tables, also generate row-wise text descriptions (e.g. “Region: EMEA; Q3 revenue: \$4.2M”) so retrieval can match precisely at the row level.

For numeric table questions, in many scenarios skip vector retrieval and use **Text-to-SQL** to query the extracted tables directly — it beats embedding-based retrieval.

> A table-handling failure case (visual example): a two-row revenue table, and layout-blind parsing outputs a blob of text
> ```
> Region Q2 Q3 EMEA \$3.8M \$4.2M APAC \$2.1M \$2.6M
> ```
> You then ask: “What was the EMEA region's Q3 revenue?”
> Nothing in that string binds `$4.2M`, `EMEA` or `Q3` together. Handed this blob, the model can only guess how the numbers correspond.
> Reformatted as one record per line, every field's binding is explicit and retrieval is no longer ambiguous.
> In the interview you cannot just list tool names — walking through this format transformation is what proves you actually understand the problem.

```
Region: EMEA | Q2 revenue: $3.8M | Q3 revenue: $4.2M
Region: APAC | Q2 revenue: $2.1M | Q3 revenue: $2.6M
```



```mermaid
flowchart LR
    A[Contract adapter<br/>split by clause] --> C[Unified index structure]
    B[Slack adapter<br/>split by thread/conversation] --> C
    D[PDF table adapter<br/>layout-parsed tables] --> C
    C --> E[Unified hybrid retrieval]
```

All three sources end up in the same index structure:
`{text,embedding,source type,document ID,section path,ACL,timestamp}`
Retrieval logic is unified; ingestion logic differs per source.

Validate with a separate **golden set** per corpus: track recall@10 (top-10 recall) separately for contract questions, Slack conversation questions, and table questions.
The naive one-size-fits-all baseline usually drops below 40% recall on tables; after the tailored pipelines, table recall improves by more than 30 percentage points — that is the proof the added complexity pays for itself.

|Corpus|Semantic unit|Chunking strategy|Parsing notes|
| ---- | ---- | ---- | ---- |
|Contracts|Clauses|Chunk by clause/section number; parent-child retrieval; never truncate a clause|No cutting clauses mid-sentence; special handling for definitions; metadata with contracting parties and effective date|
|Slack threads|Threads / conversation segments|Full threads; time-gap conversation splitting for channels without threads; optional LLM-generated conversation summaries|Keep speakers and timestamps; carry ACL permissions; time-based splitting has limits — topic segmentation is the alternative|
|Table-heavy PDFs|One table (down to individual rows)|Layout-aware parsing, tables to Markdown; row-level descriptions for very long tables; Text-to-SQL first for numeric queries|Keep the row/column structure intact; keep captions and surrounding context|

## Follow-up questions (high-frequency)
> Q: Of the three pipelines, which do you build first?
A: Look at the distribution of real user questions in the pilot, check the query logs, or just ask the customer.

> Q: How do you handle scanned PDFs?
A: OCR first; multimodal vision models handle layout but cost roughly 10x more, so route parsing by document type.

> Q: How do you handle a 400-page contract's chain of amendments?
A: Add amendment-aware metadata and effective-date filters; otherwise retrieval will serve superseded clauses.

## Common mistakes
1. One chunker for every document type.
2. Ignoring tables until a customer demo, when someone asks “what was Q3 revenue” and the system returns a pile of unmoored numbers.
3. Dropping speaker and timestamp metadata from Slack content, so answers cannot be traced to their source.
4. **No per-corpus evaluation**: reporting one overall recall number cannot prove the extra complexity of the tailored pipelines is worth it.

## Key takeaways
- **One index structure, three ingestion adapters**: the semantic units are contract clauses, conversation threads, and tables.
- Tables are where interviewers dig in: layout-aware parsing, Markdown plus row-level records, Text-to-SQL first for numeric questions.
- Metadata carries ACL permissions and effective dates; **evaluate recall per corpus separately, never as one blended metric**.

---

### Editor's note
Tables are where most candidates wave a hand — and exactly where interviewers dig in. Chunk a PDF table as plain text and the row/column relationships are simply gone. Ask “what was Q3 revenue for region X” and you get a pile of unrelated numbers.
Naming layout-aware parsing tools, and explaining that tables should be converted to Markdown or row records before embedding, is what separates candidates who have actually processed real enterprise contract documents from those who have only read about it.

### Comments

> A Slack-specific addition: time-gap conversation splitting fails on exactly the most important channels.
> Incident channels, for example, see continuous messages for hours with no 30-minute silence at all; while slow architecture-decision channels can pause for days in the middle of the same logical topic.
> Where native thread metadata exists, prefer threads; for plain channels without threads, LLM-based topic segmentation usually beats fiddling with time-gap thresholds, and the cost is worth it.

