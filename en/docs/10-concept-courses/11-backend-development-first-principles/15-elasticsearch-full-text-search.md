<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/15-Elasticsearch全文检索.md sha256:b36ea903ef18856c7210775ecfc60b5e4ab61e6ee32020be8be2a1257c389953 -->
# 15. Elasticsearch full-text search

## One-sentence intuition

`LIKE '%laptop%'` is a librarian flipping through books one by one; an **inverted index** is a catalog built in advance of "word → which documents it appears in" — Elasticsearch (built on Lucene) uses it to deliver relevant search in milliseconds, and uses BM25 and friends to rank "more relevant" first.

## Questions this lesson answers

- Why does `ILIKE` go from 50ms to 30 seconds once the product count grows?
- How does the inverted index flip "scan documents to find words" into "scan words to find documents"?
- What is the intuition behind BM25 / relevance / field weighting?
- What does Fuzzy (typo tolerance) solve? And what does sharding solve?
- When do you use Postgres full-text search, and when do you bring in Elasticsearch?

---

## Core concepts in detail

### 1. The story: an e-commerce engineer's nightmare, circa 2005

At first: five thousand products,

```sql
SELECT * FROM products
WHERE name ILIKE '%laptop%' OR description ILIKE '%laptop%';
```

About 50ms, and all was peaceful.

After the company ballooned to **million-scale** product counts: the same query → **tens of seconds**; and the boss also wanted:

1. **Faster**  
2. **Smarter**: searching laptop should surface a MacBook first, not a laptop bag  
3. **Typo tolerance**: a user typing `lapotp` should still get results  

This is the product motivation for full-text search engines (Elasticsearch included).

### 2. The "librarian" metaphor for Postgres/`LIKE`

A relational database is like a librarian who **knows where every book is but can only flip through them one by one**:

- Ask for "machine learning" → it scans from the first Harry Potter to the last book  
- **No relevance**: the book titled *Introduction to Machine Learning* and a novel that happens to mention "machine learning" on its last page come back in arbitrary order  
- SQL `ILIKE '%…%'` ≈ **character-by-character pattern matching** against every row and every text field — thorough, but slow, and it **doesn't rank by relevance**  

In an era of exploding data (Google's web pages, Amazon's catalog, LinkedIn profiles), **30 seconds is unacceptable**; today even 2 seconds feels long — search has to happen at the **millisecond** scale.

### 3. The key invention: the inverted index

Old idea: document → find the words (forward).  
New idea: **word → find the documents** (inverted).

When a document enters the store (when a book is shelved), you tokenize it and build the catalog, for example:

| Word | Where it appears (documents + pages/offsets) |
|----|---------------------------|
| machine | *Intro to ML* p1,15,23; *The Age of Machines* p5,89; *Coffee Machine Manual* p1 |
| learning | *Intro to ML* …; *Learning to Cook* …; *Foundations of Deep Learning* … |

Query "machine learning" → look it up in the catalog, intersect/merge → **no need to scan the full text of the whole library**.

This is the **inverted index**: turning "find words from content" **inside out** into "find content from words".

### 4. How Lucene and Elasticsearch relate

- **Apache Lucene**: the search library built around the inverted index  
- **Elasticsearch**: a distributed search engine on top of Lucene (with relatives like OpenSearch)  
- Modern **Postgres also has full-text search** (`tsvector`/`tsquery` etc.) — ES isn't the only option  

The course's stance: in day-to-day backend work you **don't need to grind through the scoring formulas before writing business code**; knowing the scenarios, being able to read the docs, and being able to tune the DSL is usually enough. DB knowledge must go deep; for ES, "being able to use it" is enough in most scenarios.

### 5. Relevance: why did the result order suddenly "get smart"?

The inverted index solves "fast"; **relevance scoring** solves "good".

Intuition boosters (course examples):

- The word appears in the **title** → a large boost (versus one mention at the end of the body)  
- **Term frequency (TF)**: more occurrences within the same document → more relevant (with saturation, not infinitely additive)  
- Words rare across the corpus are more discriminative than words everyone uses (see IDF below)  

So *Introduction to Machine Learning* ranks ahead of the book that "mentions ML once on its last page".

### 6. The BM25 algorithm (treat it as a tunable tool)

Elasticsearch commonly defaults to **BM25** for relevance. Treat it as "a scorer with knobs":

| Factor | Intuition |
|------|------|
| **Term Frequency** | How often the word appears in **this document** |
| **Document Frequency / IDF** | How rare the word is across **the whole collection** (too common = low discriminative power) |
| **Document Length** | Discount "accidental multiple occurrences" in very long documents, so long texts don't dominate the rankings |
| **Field Boosting** | Title > summary > body (customizable) |

Queries are declared with the **JSON DSL**: which fields, what weights, what query types. You don't hand-write the formula, but you do need to know how to tune boost.

A searchable record in ES is usually called a **document** (JSON-like, a bit like a Mongo document).

### 7. Fuzzy / typo tolerance

A user searches `what is treading today` (meaning trending) — a good full-text engine can still guess the intent.

- **Fuzzy query**: approximate matching within an edit distance (some number of inserted, deleted, or changed characters)  
- Type-ahead (input suggestions) is also often built on the same family of capabilities  

This is an experience `LIKE` can barely provide but search engines ship as standard.

### 8. Sharding intuition

However fast a single-machine inverted index is, it eventually hits a **data-volume and QPS ceiling**. Elasticsearch splits one index into multiple **shards**:

| Concept | Intuition |
|------|------|
| **Primary shard** | One partition of the data; writes land on some primary shard |
| **Replica shard** | A copy of a primary; shares read load, provides redundancy |
| Queries | Often searched in parallel across shards, then merged/sorted at a coordinating node |

Analogy: split the big library into branches, each keeping the "word catalog" for part of the books; a query goes to all branches at once and the results are merged.

When choosing on the backend: small data can use few shards; estimate growth and node counts and avoid over-sharding (expensive overhead). The course demo is fine on a single cloud cluster; production needs its own shard and replica planning.

### 9. Versus Postgres: how do you choose?

| | Postgres `ILIKE` / built-in FTS | Elasticsearch |
|--|------------------------------|---------------|
| Simple substring matching | Yes, very slow at large data volumes | Doesn't rely on this |
| Inverted index + relevance | FTS has it; different ecosystem and tuning curve | A strong suit, with a rich DSL |
| Typo tolerance / rich search experience | Weak, or requires extensions | Strong |
| Operations | You already have the DB, zero new components | One more cluster (or cloud service) |
| Log analytics | Usually not the primary solution | The classic **ELK** stack (Elasticsearch + Logstash + Kibana) |

**Practical decision-making (course):**

- The company **already has ES** (e.g. ELK managing logs) → using ES for business search comes naturally  
- Only Postgres, moderate search needs → **try Postgres full-text search first**  
- Strong relevance, typo correction, large-scale type-ahead → lean toward ES  

### 10. What the course demo showed (order-of-magnitude intuition)

The same batch of roughly **50,000** comments:

- Neon Postgres: `ILIKE '%term%'` → often in the **multiple seconds** (the examples show ~3s, even ~7.5s)  
- Elastic Cloud in the same region: usually **about 0.5–1s** (still including network; already clearly faster than DB substring scans)  

For fairness: same region, same data, streamed responses so neither drags the other down. The conclusion is not "abandon Postgres forever" but: **a substring scan is not a search architecture**.

Field mapping intuition: `text` for tokenized full text; `keyword` for exact matching (e.g. a sentiment label).

### 11. Where the backend engineer stands

- **Databases**: you must go deep (indexes, transactions, execution plans… the vast majority of everyday code)  
- **ES**: for most CRUD search scenarios, docs + examples + LLM assistance are enough to get started; dig into sharding, analyzers, and relevance tuning only when chasing the extreme  

---

## Checklist

- [ ] Can explain clearly why `LIKE` collapses at large data volumes  
- [ ] Can explain the inverted index as "word → documents"  
- [ ] Knows Lucene is the underlying layer and ES the product on top of it  
- [ ] Can explain the "relevance" intuition with title weighting + term frequency  
- [ ] Knows BM25 cares about TF, IDF, document length, and field boost  
- [ ] Knows the product value of fuzzy / typo tolerance  
- [ ] Can explain sharding and replicas in one sentence  
- [ ] Can state the Postgres FTS vs ES selection heuristics  
- [ ] Knows ELK is the common "we already have ES" reason in log scenarios  

## Common pitfalls

1. **Propping `LIKE '%x%'` up to a million rows** → full-table / wide-range scans, and indexes can't help a leading wildcard  
2. **Thinking "it matched" is enough** → no relevance ranking, poor conversion  
3. **Forcing an ES cluster onto a small project** → ops cost outweighs the benefit; evaluate Postgres FTS first  
4. **Dual writes to ES and DB drifting out of sync** → search returns deleted products; you need a sync strategy (dual writes, CDC, periodic rebuilds)  
5. **Over-sharding** → lots of tiny shards on small data, wasting memory and merge cost  
6. **Treating ES as the primary database** → missing transactions and strong constraints; truth still belongs in the business DB  

## Lessons before and after

| Direction | Content |
|------|------|
| **Before · Lesson 12, Databases** | Databases excel at transactions and exact queries; not at large-scale relevant text search |
| **Before · Lesson 13, Caching** | Results for hot search terms can be cached too; it doesn't replace the index |
| **Before · Lesson 14, Queues** | Bulk indexing and full rebuilds usually run as background tasks |
| **After · Lesson 16, Errors** | A down search cluster calls for degradation (turn search off or fall back to simple queries) |

## References and sources

- Course subtitles: `待整理的后端开发课程/15.md` (Elasticsearch / full-text search)  
- Core concepts: inverted index, BM25, field boosting, typo tolerance, ELK, and the comparison demo against Postgres `ILIKE`  
- Added: the distributed intuition for shards/replicas (must-know in production; the course stays at the intuition and selection level)  
