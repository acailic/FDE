<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/12-数据库基础.md sha256:ac70db4d449a1761c9d5e2f66a8bde4c5af98c94617f75f70fe3c13ec3becbc4 -->
# 12. Database fundamentals

## One-sentence intuition

A database is the persistence system behind "the program shut down and the data is still there": trading disk for capacity and price, and schema, constraints, indexes, and transactions for correctness and queryability — almost all of a backend's business state ends up here.

## The problems this lesson addresses

- Why can't business data live only in memory or text files?
- What does "persistence" actually guarantee?
- How do you choose between relational and non-relational? Why does the course recommend Postgres?
- What pain points do schemas, foreign keys, constraints, indexes, and migrations each solve?
- How do JOINs, parameterized queries, and transactional concurrency land in a real API?
- Where do ORM, connection pools, and ACID/CAP each sit in the first-principles picture?

---

## Core concepts in detail

### 1. Why a database: starting from "shut it down and it's gone"

Imagine a to-do app: you check off a task, close the app, and the next time you open it the list is still there — that is **persistence**: data must survive process exit, machine restarts, even moving across locations, still in "the state you expect".

Without persistence, every opening is a blank world: progress, orders, accounts all vanish. Behind almost every everyday "I can see it again next time" experience sits some kind of persistence.

### 2. "Database" is a broad word: from a contacts list to a disk-backed store

Broadly, **any structured storage** can be called a database:

| Example | Explanation |
|------|------|
| A phone's contacts | Structured data organized by person |
| Browser Local Storage / Session Storage / Cookie | Key-value style persistence |
| A notes file in a notepad app | A minimal "store" |

The common thread: a persistence layer providing **CRUD** (Create / Read / Update / Delete).

But in a **backend context**, "database" usually means specifically: **a large-scale, disk-based (HDD/SSD) persistence system managed by a DBMS** (Postgres, MySQL, MongoDB, and the like).

### 3. Why disk instead of putting everything in RAM?

|  | Main memory (RAM) | Secondary storage (disk) |
|--|-------------|--------------|
| Speed | Extremely fast | Comparatively slow |
| Capacity | Expensive, small (commonly 8–64GB) | Cheap, large (512GB–several TB) |
| Power loss | **Volatile** (wiped on shutdown) | **Non-volatile** (written to the disk) |

- **Caches** (Redis and the like) lean RAM: speed, at the cost of capacity and volatility.
- **Traditional databases** lean disk: capacity and durability, at the cost of a bit of latency.

Backend engineers should remember the layering: hot data can go into a cache; the truth and the history mostly live in the disk-backed database.

### 4. A DBMS is not just "writing files to disk"

**DBMS (Database Management System)** responsibilities:

1. **Data organization**: keeping create/read/update/delete acceptable at the GB-to-TB scale  
2. **An access interface**: efficient CRUD  
3. **Integrity**: types, constraints, and relations stay correct; it refuses dirty data like "a string stuffed into the amount field"  
4. **Security**: users, roles, permissions, guarding against unauthorized access  
5. (Advanced) operational capabilities such as scaling and load balancing  

**Why not just use text files?** History and reality both run into this:

| Pain point | Explanation |
|------|------|
| Parsing is slow and error-prone | Every customer lookup means splitting lines and comparing by hand; JS/Python and the like suffer even more |
| No structure | You cannot enforce "the amount must be a number" |
| A concurrency disaster | Two people read the balance 40 at the same time; one adds 20, the other subtracts 20, and in the end you may be left with 60 or 20 — a **lost update** |

A DBMS exists precisely to stay correct and efficient once things scale.

### 5. Relational vs non-relational

#### Relational

- Data goes into **tables**: rows + columns  
- **A predefined schema**: column names and types are fixed in advance; you cannot stuff in oddly shaped documents at will  
- Tables relate to each other through **foreign keys** and the like  
- Query language: **SQL**  
- Examples: MySQL, **PostgreSQL**, SQL Server  

**The dividend:** strong integrity — at any moment you can trust the consistency of "column types, relations, constraints".

#### Non-relational (NoSQL)

- Taking MongoDB as an example: a table ≈ a **collection**, a row ≈ a **document**  
- **A flexible schema**: documents in the same collection can differ in structure  
- Suits: fast prototyping, CMS content of shifting shape (image-text, code blocks, embedded video — hard to fix in advance)  

**The cost:** integrity is mostly the **application layer's** job → code misses cases and inconsistencies creep in.

#### Selection intuition (the course's examples)

| Scenario | Better fit |
|------|--------|
| CRM: customers, deals, and contacts must be accurate and joinable for analysis | Relational (such as Postgres) |
| CMS / blog content of shifting shape | Non-relational (such as Mongo), or relational + JSON fields |

### 6. Why the course defaults to PostgreSQL?

1. **Open source and free**, self-hostable  
2. **Close to the SQL standard**, so migrating to MySQL or others later costs less  
3. **Extensible**: extremely thorough documentation, a rich extension mechanism, covers most SaaS scenarios  
4. **Reliable and scalable** (on the operations side)  
5. **First-class JSON / JSONB**: dynamic content does not force a separate Mongo — when the CRM needs strictness and the CMS needs flexibility, one Postgres often covers both  

The instructor's view: until you are at "million-user scale, grinding on one specific bottleneck", **pick Postgres first** and don't agonize over MySQL vs Postgres too early.

> SQL is a query language; Postgres is the DBMS that executes SQL. This lesson skips SELECT/GROUP BY-level basics, assuming you have learned SQL/Postgres fundamentals elsewhere.

### 7. Common data types (the layer a backend actually needs)

| Type family | Key points |
|--------|------|
| **SERIAL / BIGSERIAL** | Auto-incrementing integers; production primary keys often use **BIGSERIAL** (larger capacity) |
| Integers | smallint / integer / bigint — pick by range |
| **decimal / numeric** | Exact decimals; **always use for prices and amounts**, never float |
| real / double / float | Fast but imprecise; fine where "a tiny error is acceptable", such as area |
| **char(n)** | Fixed length, padded with spaces — almost never use it in modern code, except fixed-length codes (such as weekday abbreviations) |
| **varchar(n)** | Variable length with an upper bound; writing `255` in Postgres is mostly a leftover MySQL habit, with no special meaning |
| **text** | Text of any length; **both the docs and the instructor recommend text by default**, validating length in the application layer, sparing you pointless migrations |
| boolean / date / time / timestamp / timestamptz / interval | Time-related; use `timestamptz` when a time zone is involved |
| **UUID** | Excellent for primary keys (globally unique, hard to guess) |
| **JSON / JSONB** | JSONB stores binary, with stronger query/index support — **prefer JSONB** |
| Arrays, network addresses, geometry, XML, and so on | Occasional use; consult the docs |

**The money iron rule:** accuracy first → `decimal`/`numeric`; floating point only suits scientific-computing-style fields where "error does not hurt the business".

### 8. Migrations: version control for the production database

In production you cannot "open TablePlus and casually edit the schema" — nobody can say what changed, you cannot roll back, you cannot reproduce.

**A migration** = ordered SQL files (usually timestamped or numbered) + a CLI tool (such as **dbmate**, golang-migrate):

```
db/
  migrations/
    20240101_create_users.up.sql   (or split -- migrate:up / down inside the same file)
    20240102_add_indexes.sql
```

| Concept | Meaning |
|------|------|
| **Up** | Apply the changes: create tables, indexes, types… |
| **Down** | Undo the Up: drop tables, indexes… (handy for rollback; some teams rarely use Down, but the classic practice remains) |
| **The schema_migrations table** | The tool records "the current version", avoiding repeated execution |

**Why is it needed?**

1. **A trackable change history** (goes into Git alongside the code)  
2. **Rollback** to a known-good schema  

Relational databases have strict schemas → every structural change should go through a migration.

**Seeding**: separate migrations or scripts that stuff test data into the development database (production user flows never do this). A CTE can chain inserts readably, such as user → profile → project.

### 9. Schema modeling intuition: the project-management platform example

The course demonstrates with a **project-management** database (matching the previous lesson's API modeling):

#### Enums: integrity + documentation

Such as `project_status = {active, completed, archived}`, with the column type bound to the enum:

- the DB layer rejects illegal strings  
- a newcomer can scan the migration file and know the allowed values — **no need to dig through the whole application** (the documentation value is often as good as the constraint)

#### Tables and relations

| Relation | How to build it |
|------|--------|
| **1:1** (users ↔ user_profiles) | The profile table's primary key = `user_id`, which is also the foreign key pointing at users |
| **1:N** (project → tasks) | A `project_id` foreign key on tasks; one project, many tasks |
| **N:M** (users ↔ projects) | A **link table** `project_members`: a **composite primary key** `(project_id, user_id)` + attributes such as role |

Foreign-key **referential integrity** behavior (the course stresses this):

| Strategy | Meaning |
|------|------|
| `ON DELETE RESTRICT` | Forbid deleting a user who still has projects |
| `ON DELETE CASCADE` | Delete a project → cascade-delete its tasks / members |
| `ON DELETE SET NULL` | Delete a user → the task's `assigned_to` becomes null |

There are also **CHECK** (priority can only be 1–5, say), **UNIQUE**, **NOT NULL**, and defaults (status defaulting to pending), and so on.

**Why split basic user info from the profile?** Profile fields bloat and change often — splitting them makes evolution easier (a common motive for 1:1).

Naming habits (the course): plural table names, `snake_case`.

### 10. Queries and JOINs

Listing users with their profiles attached, so the frontend does not need a second request:

- Start from `FROM` (first get clear where the data comes from), then `SELECT`  
- **LEFT JOIN** user_profiles: return the user row even without a profile  
- Use `json_build_object` and the like to nest the profile as a JSON field, so one API response carries it all  

**Parameterized queries**: dynamic values go in placeholders (`$1` / `:user_id`), **string concatenation is forbidden** — it prevents SQL injection and is the correct way to use drivers/ORMs.

Common list-API capabilities:

- Filtering (such as by name initial with `ILIKE 'J%'`)  
- Sorting (an allowlisted field + ASC/DESC, a default such as `created_at DESC`)  
- Pagination (`LIMIT` / `OFFSET`; note the UI page numbers start at 1 while the DB offset starts at 0)  

Dynamic SQL is usually assembled in the application layer/ORM: a clause joins the `WHERE` only when its parameter exists, and is skipped otherwise.

The CRUD equivalents: `INSERT ... RETURNING *`, `UPDATE ... SET` for partial fields, `SELECT` by id, and so on.

### 11. Indexes

The analogy is **the index at the back of a book**: looking up "chapter 4" does not mean flipping from page 1 to page 54.

Without an index, finding rows by a condition ≈ a **sequential scan** of the whole table (rows sit scattered across the disk) — extremely slow at a million rows.

With an index: a lookup structure of "field value → row position" is maintained (commonly a **B-Tree** underneath — this lesson does not dig into it), so values locate rows fast.

**When to consider an index?** (rule of thumb)

The field appears frequently in:

1. `WHERE`  
2. `JOIN` conditions  
3. `ORDER BY`  

and the query is **called often and latency-sensitive**.

Caveats:

- **Primary keys get an index automatically** — no need to build one again  
- **Foreign keys are not indexed automatically by default** — `tasks.project_id`, `tasks.assigned_to` usually need a manual index, otherwise the "all tasks under a project" JOIN crawls  
- Indexing in the default sort direction (such as `created_at DESC`) avoids a re-sort  
- **Indexes have write amplification**: every INSERT/UPDATE must maintain them → don't blanket-index everything; build, monitor, and drop indexes for cold queries  

### 12. Triggers

`updated_at` should refresh to "the current time" on every row update:

- The clumsy way: hand-write it into every UPDATE statement  
- The good way: a database-level **BEFORE/AFTER UPDATE trigger** calls a function that updates `NEW.updated_at` automatically  

Write it once, and every path (including the SQL someone forgot to update) stays consistent.

### 13. Transactions and concurrency (the course's context + the first-principles completion)

The text file's "two people editing the balance" problem is at heart a lack of **concurrency control**. Relational databases use **transactions** to make multi-step writes an atomic unit: all succeed or none do.

#### ACID (must know)

| Letter | Meaning | Intuition |
|------|------|------|
| **A** Atomicity | Everything in the transaction succeeds or everything rolls back | A transfer: the debit and the credit cannot half-succeed |
| **C** Consistency | Constraints/business invariants hold before and after | A balance never goes negative; foreign keys still hold |
| **I** Isolation | Concurrent transactions do not dirty-interfere with each other (there are isolation levels) | Avoid dirty reads, non-repeatable reads, phantom reads |
| **D** Durability | Once committed, data survives a crash (logs written / flushed to disk) | "Commit succeeded" must survive the machine going down |

The course's CHECK, UNIQUE, foreign keys, and enums are the concrete grips on "consistency"; transactions are the shell that preserves ACID under concurrency.

#### CAP (the distributed view, for selection time)

During a **partition (network split)**, a system struggles to satisfy all of these perfectly:

|  |  |
|--|--|
| **C** Consistency | Every node sees the same latest data |
| **A** Availability | Every request receives a (non-error) response |
| **P** Partition tolerance | The system keeps operating despite network partitions |

In reality: **P is almost mandatory**, so the trade happens between C and A. Single-node / primary-replica strongly-consistent Postgres leans **CP**; some large-scale distributed NoSQL leans **AP** (eventual consistency). Don't recite slogans — ask: "during a partition, do I fear reading stale data more, or do I fear the service being unavailable more?"

### 14. Connection pools

Opening a fresh TCP connection to the database on every request makes the handshake cost add up. A **connection pool** pre-opens a set of connections on the application side; requests borrow one and return it when done.

The benefits: lower latency, bounded concurrent connections.  
The risk: an exhausted pool → new requests stall or 500 (lesson 16 will mention this too). Size the pool, set timeouts, and detect leaks.

### 15. ORM trade-offs

When covering dynamic filtering/sorting, the course notes: a real backend assembles queries with an **ORM** or hand-written SQL.

|  | ORM | Hand-written SQL / query builder |
|--|-----|---------------------------|
| Pros | Fast CRUD, painless object mapping, migrations often integrated | Complex JOINs/reports under control, easy to inspect the execution plan |
| Cons | N+1 problems, terrible generated SQL, leaky abstraction | More boilerplate, easy to mis-assemble, injection risk (if not parameterized) |

First principles: **understanding SQL and indexes comes first**; the ORM is an accelerator, not a replacement. Hot paths, reports, and multi-table JOINs often force you back to SQL or to scrutinizing the ORM's generated statements.

### 16. What does 80% of a backend's day look like?

1. Look at the API inputs → dynamically assemble a **parameterized** query  
2. Execute → serialize into JSON and return  
3. Evolve the schema with migrations; tune correctness and performance with indexes/triggers  

There are many advanced features, but this loop covers most of the daily work.

---

## Checklist

- [ ] Can explain "persistence" clearly using a to-do app  
- [ ] Can compare the trade-offs of a RAM cache vs a disk-backed database  
- [ ] Can name text files' three fatal weaknesses (parsing, structure, concurrency)  
- [ ] Can tell relational from non-relational, with CRM vs CMS examples  
- [ ] Knows why the course defaults to Postgres (JSONB especially)  
- [ ] Amounts use decimal; long text leans text; dynamic data leans JSONB  
- [ ] Can explain up/down migrations and schema_migrations  
- [ ] Can draw 1:1, 1:N, and N:M (link table + composite primary key)  
- [ ] Understands the three common ON DELETE foreign-key strategies  
- [ ] Can write LEFT JOIN + parameterization + the pagination/filtering/sorting approach  
- [ ] Knows when to index, that foreign keys usually need manual indexes, and that indexes cost writes  
- [ ] Can recite ACID's four-word intuitions and discuss the CAP trade-off in one sentence  
- [ ] Knows what a connection pool solves and what exhaustion does  
- [ ] Can lay out the ORM vs hand-written SQL trade-off  

## Common pitfalls

1. **Storing money as float** → systems disagree on the books  
2. **Treating varchar(255) as gospel** → meaningless in Postgres, and it forces pointless migrations  
3. **Hand-editing the schema in production** → irreproducible, unrollbackable  
4. **No index on foreign-key columns** → JOIN-heavy list APIs drag the database down  
5. **Too many indexes** → slower writes, high maintenance cost  
6. **Concatenating SQL strings** → injection + hard to maintain  
7. **Unpaged list APIs** → dragging the whole table in one call  
8. **Reading Mongo's "flexibility" as "no constraints"** → dirty data enters the store and the application patches holes everywhere  
9. **Ignoring the connection pool** → the first traffic spike takes you down by yourself  
10. **Trusting the ORM alone** → first look at the SQL only when N+1 hits production  

## Relation to the previous and next lessons

| Direction | Content |
|------|------|
| **Before** | API modeling, routing, serialization, authorization, validation — this lesson adds "where state lives and how to query it" |
| **After · 13 caching** | The DB is the truth; the cache is an accelerated subset and cannot replace persistence |
| **After · 14 queues** | Heavy work and external IO leave the request path; but you still often need reliable DB writes |
| **After · 15 search** | When a `LIKE` full-table scan is not enough, bring in an inverted index / Elasticsearch |
| **After · 16 errors** | Connection failures, constraint conflicts, deadlocks — all must turn into user-friendly errors |

## References and sources

- Course subtitles: `待整理的后端开发课程/12.md` (Databases / PostgreSQL first principles)  
- Suggested self-study: any "SQL Basics" / "Postgres Basics" intro course (this lesson deliberately skips syntax basics)  
- Tools mentioned: TablePlus, dbmate; the official Postgres docs (types, indexes, JSONB)
