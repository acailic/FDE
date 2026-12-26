<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/4.内存合并访问和共享内存体冲突.md sha256:67e8773e880dc8110a81dff4fb4008eae7e8236e16d0b1be1302dfb712c6d5a2 -->
# Explain memory coalescing and shared-memory bank conflicts. If a CUDA kernel has both problems at once, how do you fix it?

> Quick summary: coalescing is whether the 32 global-memory addresses of a warp land in a few contiguous sectors (fast) or scatter into up to 32 independent memory transactions (the same amount of useful data, but 8x the bytes transferred); bank conflicts are whether a warp's 32 shared-memory addresses spread over 32 different banks, or hit the same bank and get serialized into a k-way conflict. Matrix transpose triggers both problems at once; the classic fix is staging through a padded tile[32][33] so column-wise accesses spread across different banks.

## How to approach it
These are two problems with the same origin at different levels of the memory hierarchy: **coalescing describes how a warp accesses global memory (HBM), bank conflicts describe how a warp accesses shared memory**. Explain the underlying cause of each, and memorize the standard parameters: a warp contains 32 threads and shared memory has 32 banks in total; then work through the classic matrix transpose case, which has both classes of problems at once and a very well-known two-line fix.

## Strong answer
### Memory coalescing
When a warp issues a load, the hardware tries to merge the 32 threads' memory addresses into as few memory transactions as possible.
If thread `i` reads `data[base + i]` — 32 consecutive 4-byte floats, 128 bytes in total when aligned, spread over four 32-byte memory sectors — bandwidth utilization is close to the theoretical maximum.
But if the threads stride — `data[i * 1024]` (reading a column of a row-major matrix is exactly this scenario) — each thread's data lands in a different sector, and the warp triggers up to 32 independent memory transactions to fetch the same 128 bytes of useful data: 32 sectors, 1024 bytes moved in total.
It amounts to DRAM running at full speed while most of what it reads is discarded; effective bandwidth can drop by an order of magnitude.
This is also the core argument for why **array-of-structures (AoS) loses to structure-of-arrays (SoA)**: with an AoS layout, a warp reading `particles[i].x` skips the y, z, mass and other fields on every load, and the access cannot be coalesced.

### Shared-memory bank conflicts
Shared memory is divided into 32 banks, each 4 bytes wide, with addresses interleaved across the banks.
Each bank can serve only one access per cycle.
If a warp's 32 threads happen to access 32 different banks (or all threads read **the same address** — that is the broadcast mechanism, which costs nothing), the access completes in one shot with no extra serialization (the load still pays shared memory's inherent latency).
If `k` threads access **different addresses within the same bank**, the access splits into `k` serialized requests.
Classic trigger: column-wise access into a 2D shared array `tile[32][32]` via `tile[threadIdx.x][col]` — addresses 32 floats apart, every address mapping to the same bank, producing a 32-way conflict.

```mermaid
flowchart TD
    A["Global-memory matrix transpose"] --> B["Read by rows (coalescable)"]
    B --> C["32×32 tile stored into shared memory"]
    C --> D["Swap row/column indices inside shared memory<br/>Read by columns: 32-way bank conflict<br/>Pad to [32][33] to remove the conflict"]
    D --> E["Write back to global memory by rows (coalescable)"]
```

### The matrix transpose case
The naive matrix transpose reads by rows and writes by columns: either the reads or the writes to global memory fail to coalesce.
The standard optimization stages the data through shared memory:
read a 32×32 tile by rows (coalescable reads), do the row/column swap inside shared memory, then write the transposed tile out by rows (coalescable writes too).
But **the column-wise reads inside shared memory trigger exactly a 32-way bank conflict**.
The fix changes a single number:
```cuda
__shared__ float tile[32][33]; // 33, not 32: the padding spreads column addresses across different banks
```
That one extra padding column shifts each row's bank mapping by one, so on column-wise access the 32 addresses land on all 32 different banks.

A quick proof with modular arithmetic:
the linear address of element `tile[r][c]` = `r * width + c`; its bank number = linear address `mod 32`
- width=32: bank = `(r*32 + c) mod 32 = c`; fix column c and sweep r from 0 to 31, and every thread maps to the same bank c → 32-way conflict
- width=33: bank = `(r*33 + c) mod 32 = (r + c) mod 32` (since 33 mod 32 = 1); within one column, changing r sweeps the bank across all 32 banks — no conflict

Note: any width **coprime** with 32 achieves this effect; 33 is simply the choice that wastes the least extra space, storing only 32 extra floats per tile.
Naive transpose → tiled transpose through shared memory → padding to remove conflicts is the complete optimization path for this bandwidth-bound kernel.

> Debugging order in practice: use Nsight Compute to check global-memory efficiency first (requested bytes vs bytes actually transferred) for coalescing problems, then look at the shared-memory bank conflict counters. **Fix global coalescing first** — one HBM transaction costs hundreds of cycles while a bank-conflict replay costs only tens, so wasted global accesses are far more expensive.

---

## Follow-up questions interviewers ask
- Q: Why 33 rather than 34 or 64?
  A: Any padded width coprime with 32 breaks the alignment; padding by a single element is the option with the least space cost. 34 shares the factor 2 with 32, so column accesses land on only 16 banks — a 2-way conflict; 64 goes right back to a 32-way conflict.
- Q: Can bank conflicts happen in global memory?
  A: No. Banks exist only in shared memory; the analogous global-memory concepts are memory sectors and coalescing. Conflating the two is a classic misunderstanding.
- Q: What if the data access is inherently strided?
  A: Stage it: run one coalescable pass that rearranges the data into a hardware-friendly layout (or stage each tile through shared memory), then compute, amortizing the reshuffle cost; shuffle instructions are another option.
- Q: How do modern attention kernels dodge both classes of problems?
  A: The FlashAttention family of kernels uses coalescable tiled loads and conflict-free shared-memory layouts; on Hopper, swizzling is preferred over padding, because TMA wants regular, unpadded tiles.

## Common mistakes
1. Concept confusion: saying “global memory has bank conflicts” or “shared memory needs coalescing” shows the memory hierarchy has been muddled.
2. Forgetting broadcast: 32 threads reading the same shared-memory address is a broadcast, **not a conflict**, not a 32-way conflict; candidates who miss this over-engineer their reduction kernels.
3. Only memorizing the `[32][33]` trick without being able to explain why padding works: padding fundamentally changes each row's address-to-bank mapping.
4. Wrong order: optimizing shared-memory conflicts while the global accesses do not coalesce in the first place. The wasted global-memory bandwidth is the real bottleneck.

## Key takeaways
1. Coalescing belongs to **global memory** (the sector mechanism); bank conflicts belong to **shared memory** (32 banks) — do not mix the terms.
2. Matrix transpose needs two optimizations: shared-memory tiling to fix global-memory coalescing, and `[32][33]` padding to fix shared-memory bank conflicts.
3. Multiple threads reading the same shared-memory address is a broadcast and costs nothing; **fix global coalescing first, then handle bank conflicts**.

---

> One-line misconception check: saying “global memory has bank conflicts” or “shared memory does coalescing” immediately reveals a flawed grasp of the memory hierarchy; banks belong only to shared memory, and global memory's counterpart is the sector. Broadcast is another high-frequency trap: all 32 threads reading the same shared address is a free broadcast, not a 32-way conflict — missing this leads to over-complicated reduction code. If you give the `[32][33]` transpose fix, be ready to explain why padding works: its core job is to offset each row's address-to-bank mapping.


More on broadcast: conflict counting is done per 32-bit bank, based on the access width. Double-precision and float2 accesses span two bank positions; so a column-wise read of `double tile[32][32]` still conflicts even though the float version has none.
As mentioned above, Hopper prefers swizzling over padding for a fundamental reason: the TMA unit needs regular, unpadded tiles, and swizzling remaps banks by changing the access index pattern rather than reshaping the array with padding.


The width principle also explains why padding a single column (33) is sometimes not enough: if accesses are vectorized to float4, a one-element pad may not break up the alignment of the 32 memory-access lanes. After padding, the array's total width (after vectorization) must be coprime with 32 — it is not always enough to just add one element.
