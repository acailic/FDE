<!-- en-source: docs/09-面试题/4.生产系统设计/7.为导航设计ETA.md sha256:a4af4a0051817331cfff4a86f2ad8553a51d8f5277aba078d21303e459cb4137 -->
# Designing an ETA (estimated time of arrival) prediction system for a maps/navigation app
> Note: ETA is essentially a promise. What this interview question really tests: whether you model it as a single point estimate (apologize after being wrong) or as a distribution — reading conservative, margin-preserving estimates off the P90 quantile; and how you feed real-time traffic and completed-trip data back into the model.


---
## 07 Designing an ETA prediction system for a maps or navigation app

> TL;DR (one-line summary): predict the distribution of trip duration, not a single number: **P50 drives the displayed ETA, P90 drives promise-type scenarios (delivery time windows, “arrive-by” deadlines)**. An ETA that is accurate on average is late half the time. Do quantile regression on segment and route features, blend live traffic, calibrate the quantiles; and every completed trip becomes a new label, closing the feedback loop.

### How to approach it
The core shift in thinking: do not predict a single point value. An ETA is a promise made to the outside world; the cost of being 5 minutes late and the cost of being 5 minutes early are completely asymmetric. The right modeling target is the **distribution**, and you read the various quantiles off it.

First clarify the use cases: a per-turn ETA updated live during a trip, and a one-shot delivery promise window shown on the order page, are not the same thing. Pin down what the consumer of the estimate is optimizing (driver routing, courier dispatch, the delivery window shown to users) — that decides which quantile you use, and how stale the features are allowed to be.

Then choose the modeling approach: segment-level modeling or whole-route modeling; sort out static features and live features; and define offline evaluation metrics and online circuit-breaker protections.

### Strong reference answer
Model trip duration with **quantile regression**. Train one model (gradient-boosted trees, or a deep network with a route encoder) using pinball loss to output P50, P90 and P10 together.

The ETA displayed externally uses P50; business promise metrics (DoorDash delivery windows, “guaranteed arrival” commitments) use a value close to P90, so arrival beats the promise in roughly 90% of cases. That conservatism is not pessimism — it matches the asymmetric cost: a late courier loses users; an early courier costs nothing.

The most central design tension: **segment-level modeling VS whole-route modeling**

A route is a chain of contiguous road segments. The naive approach predicts each segment's duration independently and sums them all.

Strengths of the segment model: reusable, cacheable, and any route can be composed from parts;
but the flaws: summing independent segment predictions ignores within-route correlation (a single rainstorm slows every segment at once); the extra time from turns, merges and traffic lights belongs to no single segment; **and quantiles cannot be summed directly (the P90 of a total ≠ the sum of the segments' P90s)**.

The better hybrid scheme:

Base layer: a **segment speed model** on the road network graph;

Overlay layer: a **route-level correction model**: it takes a route embedding (segment sequence, number of turns, number of junctions, road-class transitions, and so on) and predicts the residual plus the quantile distribution band of the whole route.

Graph structure matters: segments are nodes, connectivity between segments is edges; a graph neural network, or learned segment embeddings, captures the rule that one segment's speed is influenced by upstream and adjacent segments.

```mermaid
flowchart LR
    A[Live traffic<br/>probe GPS, incidents] --> B[Segment speed model]
    C[Road network data<br/>segments, turns] --> B
    D[Context features: time, day of week, weather] --> E[Route correction model<br/>input: route embedding]
    B --> E
    E --> F[Quantile output head<br/>P50, P90, P10]
    F --> G[External serving<br/>P50 displayed, P90 for promises]
    G --> H[Completed trip = label]
    H --> B
    H --> E
    note[Retrain hourly] -.-> B
```

> “Quantiles cannot be summed directly” is easier to grasp with a simulated example, and this example directly decides the architecture choice (200k simulations, measured data)
Example: 2 segments, each with a mean duration of 300 seconds and identical distributions, each segment P90≈377 seconds.
Summing the two P90s directly: 377+377 = 754 seconds.
- Assume the two segments' delays are independent: the true P90 of total duration is 709 seconds. The summed P90 is conservative by 45 seconds; because the probability of both segments hitting extreme delays at once is low.
- Assume the two segments share a common shock (a rainstorm hitting both at once): the P90 of total duration comes back to around 755 seconds.

This shows: with a pure segment-summing scheme, the error direction changes with conditions — over-conservative in sunny weather, just about right in a rainstorm. No fixed correction coefficient can handle this sign flipping. This is exactly why we need a route-level model — it can see the shared environmental context and directly predict the quantile distribution of the whole route.

Features fall into three classes:

1. **Static road features**: segment length, road class, speed limit, number of lanes, number of stop signs/traffic lights, historical speeds aggregated by day-of-week + time band (the strongest single feature)

2. **Live traffic features**: each segment's currently observed speed from probe GPS, incident and closure data, weather, short-term traffic forecasts. For a 40-minute trip, what we care about is **the speed at the moment the vehicle reaches that segment, not the speed right now**

3. **Trip context features**: transport mode (an e-bike courier and a car follow completely different duration patterns on the same segment), departure time; delivery scenarios also add store prep time and parking/handoff time — these two are often the largest source of variance, entirely independent of the road network itself.

Label source: actual segment/route travel times recorded from completed trips. Labels are nearly zero-cost and endless: every completed trip is a training sample, no manual annotation needed. This is the core of the closed feedback loop.

⚠️ Watch out for survivorship bias: we can only get durations for the routes drivers **actually chose to take**; rarely recommended routes have extremely sparse samples.

**Offline evaluation: evaluate per quantile; a single metric is not enough**

- Median P50: evaluate with MAPE, RMSE;
- High quantiles (P90): the key metric is **calibration**: the share of trips that actually arrive on time should be close to 90%. If it is only 70%, the promise window is three times more likely to be late than it should be.
- Slice the statistics: short/long trips, dense urban/highway, peak/off-peak, each evaluated separately. A model that does very well on highways can fail completely in a city center.

**Online evaluation: run A/B experiments on business outcome metrics, not just error**
Late-delivery rate against the promise window, user reports of lateness, reroutes, order cancellation rate.

**Circuit breakers (automatic rollback guardrails)**
- A sudden spike in the P90 miscalibration rate;
- A large rise in absolute error for one major city;
- Jittery ETAs: an ETA that jumps around destroys user trust faster than one that is stable but slightly biased.
So in-trip updates must be smoothed, with a cap on how far a single ETA update may move.

| Concern | Point (mean) model | Quantile model |
| ---- | ---- | ---- |
| ETA shown to users | No separate P50; the mean is pulled up by long-tail delays | Uses P50, robust to extreme long-tail conditions |
| Delivery promises | Naturally late about 50% of the time | Uses P90, early in about 90% of cases |
| Optimization target | Minimize average error | Calibration coverage of the quantile you promise externally |
| Hidden flaw | The asymmetric cost of lateness is completely invisible | The P90 miscalibration rate works directly as a circuit-breaker metric |

Cold start comes in two scenarios:

1. A new segment with no travel history: fall back to the road-class prior (speed limit × class factor), aided by graph embeddings borrowing the speeds of adjacent segments, until trip samples accumulate.

2. A new city: use a global base model + transfer learning from similar cities, with the city itself as a feature; tighten promise policies (widen the quantile band, add extra buffer time) until local data accumulates.

Latency is a hard constraint: route ETA computation must return within the routing API's timeout, on the order of tens of milliseconds. So segment-level predictions are precomputed and cached on a schedule; only the route correction head runs live at request time.

### Follow-up questions interviewers commonly ask
- Q: My P90 is wrong 25% of the time?
  A: That is **calibration failure**, not just ordinary inaccuracy. Recalibrate the high quantiles using recent held-out trips; at the same time, check whether out-of-network variance terms like prep and handoff were never modeled.
- Q: A sudden accident closes a lane — how do you handle it?
  A: Incident and probe-speed features must flow in near real time and the in-trip ETA gets re-predicted; but smooth the updates — no 12-minute jumps in one step. Use **predicted speed features** instead of reacting only to the instantaneous speed at this moment.
- Q: Why not just sum the per-segment predictions?
  A: It ignores within-route correlation, and quantiles cannot be summed; a route-level correction + route embeddings capture turns, merge delays, and all-segments-slowing-together — information a segment sum cannot capture.
- Q: How often must the model refresh to stay fresh?
  A: Segment live features refresh every 1~2 minutes; the model retrains hourly to daily. Stale data shows up first as systematic bias during morning/evening peaks — a well-calibrated model with fresh data wins.

### Common mistakes and pitfalls
1. Predicting only the mean and sharing it between the displayed ETA and external promises; late half the time by construction;
2. Regressing duration on distance + time band only, without live traffic, incident or weather features; fails completely at rush hour;
3. Summing independent segments' quantiles and treating the result as the route's quantiles;
4. Ignoring out-of-network variance terms (prep, parking handoff) — in delivery ETAs these are often the dominant source of variance;
5. Watching a single global MAPE metric, masking a collapsed model in dense downtown areas;
6. Treating calibration as an optional step: an uncalibrated P90 is just a number that looks like a decimal, not a promise you can rely on.

### Key takeaways
- Use quantiles: P50 for display, P90 for external promises; the asymmetric cost of lateness means a mean-based model is naturally late half the time;
- Hybrid architecture: a cacheable, composable segment speed model + a route-level correction model on route embeddings, to handle correlation and quantile distributions;
- Labels never stop flowing: every completed trip is a new sample; hourly/daily retraining keeps the model calibrated after traffic drifts;
- Offline, watch quantile calibration and per-slice error; online, A/B experiments monitor the P90 miscalibration rate and ETA stability, not just average error.

---

The senior bar: predicting **quantiles, not the mean**. A navigation ETA that is accurate on average is late half the time. Be ready to articulate the trade-off between segment-level and whole-route modeling: segment sums can compose any route but lose route correlation; route-level modeling needs route embeddings. A plausible-sounding but flawed answer: regressing duration on distance + time band only, with no live features and no calibration. Interviewers dig into the feedback loop: every completed trip can serve as a label, so a fresh model wins.


The point most candidates miss: **the out-of-network variance terms are what decide P90, not the road model**. In delivery scenarios, store prep and courier handoff time often dominate the spread of the distribution, and none of it lives in the road segment network. Even if the road model is calibrated perfectly, the P90 promise still fails if prep variance was never modeled. When P90 goes wrong, check the out-of-network variables first, not the traffic features.

ETA stability is a circuit-breaker you must defend, not a nice-to-have. A wildly jittering P50 burns through user trust quickly; by comparison, a slightly biased but stable ETA is better. So the smoothing policy that caps a single ETA's maximum change carries as much product value as the quantile output head.
