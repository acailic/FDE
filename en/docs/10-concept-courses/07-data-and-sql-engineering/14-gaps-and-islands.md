<!-- en-source: docs/10-概念课程/07-数据与SQL工程/14-Gaps-and-Islands.md sha256:e07027e9389ff3dbc038ff0678312a2afb0afbc884390f263c2487262e7a5394 -->
# Gaps and Islands

One-line intuition: collapse the "consecutive runs" in ordered data into islands and mark the holes between them as gaps — window functions are the scalpel, the business definition is the surgical plan.

## Intuition

**Islands**: the maximal stretches on a sequence that continuously satisfy some condition. For example: the period a device stays continuously online; a user's consecutive active days; the interval during which an order status holds at "processing".

**Gaps**: the holes between islands. For example: the stretch when inventory is continuously out of stock; the span with no heartbeat in SLA monitoring.

The classic SQL pattern (build the island key from "value − row number"):

1. Filter out the target rows (e.g. status = online)  
2. Partition by entity, order by time, assign `ROW_NUMBER`  
3. Generate `island_id` from "date − rn days" or a row-number difference  
4. Aggregate by `island_id` to get start and end  

You can also use `LAG` to detect a break from the previous row; a break opens a new island.

```mermaid
flowchart LR
  Seq[Ordered events] --> Flag[Mark target rows]
  Flag --> Brk[LAG detects a break]
  Brk --> Isl[Assign island_id]
  Isl --> Agg[Aggregate start, end, duration]
```

It shares roots with SCD2 validity intervals, sessionization, and operational availability calculations: all of them cut segments on a timeline. Common FDE sightings: device IoT, consecutive membership subscriptions, Agent session splitting, data freshness hole detection.

## Worked example (numbers/scenarios)

**Scenario A: consecutive-active-day islands**

User active dates: 1,2,3,5,6,9  

| Island | Start | End | Length |
|----|----|----|----|
| 1 | 1 | 3 | 3 |
| 2 | 5 | 6 | 2 |
| 3 | 9 | 9 | 1 |

Gaps: 3→5 and 6→9.

```sql
-- Illustrative: build islands from daily activity
WITH days AS (
  SELECT user_id, dt,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY dt) AS rn
  FROM user_active_days
),
marked AS (
  SELECT user_id, dt,
         dt - (rn || ' days')::interval AS island_key  -- dialect-dependent
  FROM days
)
SELECT user_id, island_key,
       MIN(dt) AS start_dt, MAX(dt) AS end_dt,
       COUNT(*) AS streak_days
FROM marked
GROUP BY 1, 2;
```

(Date arithmetic differs across engines; the idea is the same: align ordered position against time and take the difference.)

**Scenario B: data pipeline freshness gaps**

Hourly partitions should be continuous. Use islands to find the longest run of "consecutively missing hours" and alert on "the source has stalled" rather than on a single-point failure.

**Scenario C: Agent sessions**

Sort the event stream by `user_id`; if the gap from the previous event exceeds 30 minutes, start a new session — this is sessionization via the `LAG` break method, Gaps/Islands at its core.

| Pitfall | Handling |
|------|------|
| Mixed time zones | Normalize to UTC |
| Duplicate timestamps | Add a stable tiebreaker order |
| Business days vs calendar days | Define "consecutive" with a calendar table |
| Status flapping back and forth | Smooth first / merge short gaps |

## Trade-offs interviewers ask about

1. **SQL islands vs one pass in application code?**  
   - At the tens-of-millions-of-rows scale, in-warehouse SQL/Spark fits better; small results can stay in application code.  

2. **Should short gaps be merged into an island?**  
   - A product question: does a missed 1-minute heartbeat count as offline? Define a tolerance window.  

3. **How does this differ from sliding window statistics?**  
   - Sliding statistics answer "the nearby average"; islands answer "the boundaries of consecutive runs". Often used together.  

4. **Recursive CTEs?**  
   - Some gap problems can be solved recursively; performance and readability usually lose to the window-function island-key approach.

## How FDEs use this in the field

1. Write the definition of "consecutive" in plain language first (calendar days/business days/with tolerance).  
2. Pin down the expected islands with a small sample table (10 rows) before writing SQL.  
3. For monitoring: gap length goes on the SLA dashboard.  
4. AI: session splits and runs of "consecutive failed tool calls" can serve as trajectory-evaluation features.  
5. Talking point: "Islands are compressed temporal truth; gaps are the shape of the incident."

## Related notes in this knowledge base

- Same track: [SQL window functions](./01-sql-window-functions.md), [data quality and validation](./02-data-quality-and-validation.md), [dimensional modeling and SCD](./09-dimensional-modeling-and-scd.md), [query optimization and execution plans](./05-query-optimization-and-execution-plans.md)  
- Agent trajectories: [Agent trajectory evaluation](../02-retrieval-and-agents/17-agent-trajectory-eval.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: tolerance gaps and performance

### Merging short gaps
Monitoring heartbeats may drop 2 minutes of packets and still count as the same island: either widen the "online" definition up front, or post-process to merge islands whose gap is < τ. τ needs product sign-off.

### Performance at scale
The island-key approach usually needs a single sort; watch for skewed partition keys (outsize users). You can pre-aggregate by day and then build islands.

### Relation to SCD2
SCD2 intervals are themselves a specialization of islands. Gap detection can find the stretches where a dimension table has "no current row" — holes in master data.

### Test fixture
A fixed 10-row event set plus the expected island table, used as a SQL unit test. Far more efficient than reconciling counts in production.

### Recap
Gaps/Islands upgrades window functions from "pick the latest" to "temporal morphology"; only with a clear definition does the SQL mean anything.

## References and sources

- Original synthesis: FDE uses of Gaps/Islands in continuity analysis, freshness, and sessionization (this note).  
- The classic SQL islands patterns (row-number difference / LAG break); dialect details follow the target engine.  
- The window functions note in this knowledge base.  
- Reminder: when the business definition of "consecutive" is unclear, any pretty SQL is wrong.
