<!-- en-source: docs/10-概念课程/09-编码与工程手艺/06-图遍历与拓扑排序.md sha256:59dc0614cb2f9396e11985195f4717d06a1730423674f97e1e471560689e93d4 -->
# 06 · Graph traversal and topological sort

One-line intuition: once objects become nodes and relationships become edges, BFS/DFS answers "reachability and layering" and topological sorting answers "who comes first when there are dependencies" — islands, course schedules, and pipeline scheduling are all the same skeleton.

## Intuition

**Graph**: `G=(V,E)`. Dense vs sparse decides adjacency matrix vs adjacency list.  
**BFS**: a queue, expanding layer by layer — shortest paths (unweighted), levels, connected components.  
**DFS**: a stack/recursion, going deep — cycle detection, path existence, connectivity, one way to implement topological sort.  
**Topological sort**: a linear order on a directed acyclic graph (DAG) such that for every edge `u→v`, u comes before v. A cycle exists ⇒ no topological order.

```mermaid
flowchart LR
  A[compile A] --> C[link C]
  B[compile B] --> C
  C --> D[image build]
  D --> E[deploy]
```

The FDE mapping:

| Problem | Graph model |
|------|--------|
| Number of islands | 4-connected grid |
| Permission/group inheritance | reachability on a directed graph |
| dbt/Airflow tasks | DAG topological order |
| Package dependencies / workflows | topological sort + error out on cycles |
| Agent tool-call chains | directed graph; watch out for cycles |

## Worked example (numbers/scenarios)

**Scenario A: number of islands**

`'1'` is land, `'0'` is water. Each time you hit land, DFS/BFS to flood the whole island and count +1. Time O(rows·cols).  
An interview staple; the key is **visited marking** to prevent re-entry.

**Scenario B: course schedule / can the tasks finish**

`n` courses with prerequisite relations. Kahn's algorithm: enqueue nodes with in-degree 0, remove edges to decrement in-degrees; if the number dequeued is `< n`, there is a cycle.  
In the field: for data pipelines, a circular dependency like "table A depends on table B" must fail before deployment, not run until midnight.

**Scenario C: multi-region config expansion**

A service depends on the config center → secrets → model endpoints. Draw the directed graph and topologically sort it to get the startup order; a cycle means startup deadlock. You should draw this graph in the first week of the Walking Skeleton.

**Scenario D: shortest step count on a grid**

For shortest paths in a binary maze, use BFS — don't use DFS to find shortest paths (unless you add extra structure). Recite: "unweighted shortest path = BFS".

## Trade-offs interviewers ask about

1. **BFS vs DFS**  
   - Shortest layer count, level-order traversal: BFS.  
   - Path existence, topological order (DFS post-order), memory (deep narrow graphs): DFS.  
   - Recursion depth: Python's default recursion limit; production prefers an explicit stack.

2. **Kahn vs DFS topological sort**  
   - Kahn more intuitively yields "the layer that can run in parallel".  
   - For DFS topological sort, watch for cycles with three-color "visiting" marking.

3. **Implicit graphs**  
   - Grids and state transitions (word ladder) don't need all edges materialized up front.  

4. **When does union-find replace BFS?**  
   - Only connectivity matters, with many merge queries: union-find; when you need the path itself: traversal.

## How FDEs use this in the field

- **Coding round**: define what nodes and edges mean first, then pick the traversal; walk one layer with an example.  
- **Delivery**: draw deployment/migration dependencies as a DAG; a cycle is a P0.  
- **Agents**: if tool calls may trigger each other, set depth/fan-out caps — the "blast radius" on the graph.  
- **Incidents**: cascading failure analysis = the reachability closure on the dependency graph.

## Related notes in this knowledge base

- Same track: [05 Heaps and Top-K](./05-heaps-and-top-k.md), [10 Big-O: complexity that really matters](./10-big-o-complexity-that-really-matters.md)  
- Production: [Walking Skeleton thin slices](../04-production-system-design/11-walking-skeleton-thin-slice.md), [Message queues and pub/sub](../04-production-system-design/15-message-queues-and-pubsub.md)  
- Agents: [Multi-agent orchestration](../02-retrieval-and-agents/09-multi-agent-orchestration.md)  
- Interviews: [The decomposition round](../../04-interviews/decomposition-interview.md)

## Going deeper: templates and complexity

### BFS template

```text
q = deque(starts); mark starts
while q:
  u = q.popleft()
  for v in neighbors(u):
    if not seen[v]:
      seen[v]=True; parent[v]=u; q.append(v)
```

### Kahn's topological sort

```text
indeg[v] = ...
q = {v | indeg[v]==0}
order = []
while q:
  u = pop; order.append(u)
  for v in outs[u]:
    indeg[v]-=1
    if indeg[v]==0: q.push(v)
if len(order) < |V|: cycle
```

### Complexity

Adjacency list: `O(|V|+|E|)`. In an interview, always ask whether there are multi-edges, self-loops, or bidirectional edges.

### Practical pitfalls

- Grid out-of-bounds; ask whether connectivity is diagonal or 4-directional.  
- Topological uniqueness: with multiple in-degree-0 nodes the order is not unique — say so when scheduling in parallel.  
- Recursive DFS on large graphs blows the stack.

## Recap

In FDE work, graph theory is not a competition curiosity — it is the language of dependencies, connectivity, and scheduling. Being able to draw the graph, detect cycles, and layer nodes works both in the field and in interviews. The next note covers caching and eviction — where system design questions and coding questions meet.

## References and sources

- Original synthesis: BFS/DFS/topological sort in coding and delivery dependencies (this note)  
- Classic problems: number of islands, course schedule, topological sort (public problem statements)  
- This knowledge base's Walking Skeleton and Decomposition documents
