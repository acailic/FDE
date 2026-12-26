<!-- en-source: docs/10-概念课程/09-编码与工程手艺/04-双指针与滑动窗口.md sha256:82807f7a216e023fa7a73492571030f0466e75c89213ea0aacd19fa73dba1f33 -->
# 04 · Two pointers and sliding windows

One-line intuition: on a sequence that is sorted, or can monotonically expand/contract, use two bounds instead of a brute-force double loop — compress the O(n²) intuition into O(n), and map it directly to field problems like rate limiting, deduplicated substrings, and two-sum.

## Intuition

**Two pointers**: two indices moving in coordination over an array/string (opposite ends, same-direction chase, fast and slow).  
**Sliding window**: a specialization of same-direction two pointers — maintain an invariant over the interval `[L, R]` (sum, character set, counts); R expands and L contracts so the window stays "legal" or approaches optimal.

Signals that it applies:

- the sequence can be scanned in order; the optimal interval/pairing doesn't require jumping back  
- expanding the window monotonically makes some metric "more illegal", so you can shrink greedily  
- you need the longest/shortest qualifying subsegment  

```mermaid
flowchart LR
  L[left bound L] --> W[window state]
  R[right bound R] --> W
  W --> Inv[invariant: counts/sum/set]
  Inv -->|invalid| Shrink[L++ shrink]
  Inv -->|valid| Expand[R++ expand and update answer]
```

It often partners with a hash table: the in-window frequency table updates in O(1), and the whole thing stays O(n).

## Worked example (numbers/scenarios)

**Scenario A: two-sum (sorted version)**

Find two numbers in a sorted array that sum to the target. Opposite-end pointers: `i=0, j=n-1`; if the sum is too big, `j--`; too small, `i++`. One pass, O(n).  
For the unsorted version, hash once — in the interview, be clear about **where the sorted assumption comes from**.

**Scenario B: longest substring without repeats**

`"abcabcbb"` → longest is 3. The window keeps each character's last position; on a repeat, jump L to one past the repeated character. Classic O(n).  
Field analogy: log dedup — counting "unique sessions within the recent window".

**Scenario C: sliding-window rate limiting**

A fixed window of 100 req/min lets a spike through right at the boundary; a sliding window uses a timestamp queue or an approximate multi-bucket scheme:

- exact: a queue of request timestamps; pop `< now-60s`; the queue length is the count  
- approximate: sum across several sub-buckets; saves memory  

The coding round often asks you to turn a fixed window into a sliding one — the invariant is "count inside the window ≤ quota".

**Scenario D: minimum window substring / shopping list**

The window must cover the required multiset of characters. Keep `need`/`have` counts; when `have==need_types`, contract to find the shortest.  
Business analogy: find "the shortest time slice of a log stream that contains error codes A, B, and C simultaneously".

## Trade-offs interviewers ask about

1. **When should you not slide a window?**  
   - Monotonicity fails: expanding doesn't necessarily get closer to legal (you need backtracking/DP).  
   - "Sum"-type problems with negative values often break — maximum subarray uses Kadane's, not a casual sliding window.

2. **Two pointers vs binary search**  
   - A monotonic answer space can be binary-searched over "length" + a feasibility check; a sliding window often passes in one go with a better constant.  
   - Talking point: compare the complexity and the implementation risk.

3. **Fast and slow pointers**  
   - Cycle detection, midpoint, deleting the k-th from the end — part of the two-pointer family, but with different invariants.

4. **Implementation traps**  
   - Closed vs open interval mix-ups; forgetting to update frequencies while contracting; multi-byte characters/token boundaries (don't assume ASCII for business strings).

## How FDEs use this in the field

- **Coding round**: write the invariant and walk an example table before writing code; state the O(n)/O(1) or O(k) extra space.  
- **Production rate limiting**: choosing between sliding window and token bucket is covered in the production track; this note drills **correctness of state updates**.  
- **Data scanning**: find the shortest qualifying segment of a large file — a streaming window avoids loading the whole file into memory.  
- **Combined with dirty data**: normalize characters before window statistics; BOMs/full-width characters break the "unique characters" assumption.

## Related notes in this knowledge base

- Same track: [05 Heaps and Top-K](./05-heaps-and-top-k.md), [10 Big-O: complexity that really matters](./10-big-o-complexity-that-really-matters.md), [01 Dirty data parsing](./01-dirty-data-parsing.md)  
- Production: [Rate limiting](../04-production-system-design/05-rate-limiting.md)  
- Interviews: [Coding and Learning rounds](../../04-interviews/coding-and-learning-rounds.md)

## Going deeper: solution templates

### Same-direction sliding window skeleton

```text
L = 0
init state
for R in 0..n-1:
  expand_with(a[R])
  while state_invalid and L <= R:
    shrink_with(a[L]); L += 1
  update_answer(L, R, state)
```

### Opposite-end skeleton

```text
i, j = 0, n-1
while i < j:
  if ok(i,j): record; move_by_rule()
  else: move_to_restore_monotonicity()
```

### The complexity sentence to recite

"Each element enters the window at most once and leaves at most once, so time is O(n); the window state is a hash table, so extra space is O(Σ)."

### Practice priority (FDE coding)

1. Two Sum (hashing + contrast with sorted two pointers)  
2. Longest substring without repeats  
3. Minimum window substring / find all anagrams  
4. Sliding window maximum (can extend to monotonic queues, bridging to the next note on heaps)  

## Recap

Two pointers and sliding windows are the craft of "linear scan + invariant": faster in interviews, and in production they map onto rate limiting and streaming statistics. The next note uses heaps for Top-K problems that "don't need a full sort".

## References and sources

- Original synthesis: two-pointer/sliding-window invariants, rate limiting, and coding-round transfer (this note)  
- Roundups of classic algorithm problem types (public problem statements such as Two Sum, longest substring without repeats, minimum window substring)  
- This knowledge base's rate-limiting and coding-round documents
