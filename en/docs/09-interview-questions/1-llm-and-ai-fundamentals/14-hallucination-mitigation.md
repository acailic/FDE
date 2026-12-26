<!-- en-source: docs/09-面试题/1.LLM和AI基础/14.幻觉缓解方案.md sha256:82fb88da2c4ed067064abbcd109ca0f91b1e8297013e74c6beac3e6307afd422 -->
# Give me three concrete hallucination mitigation techniques and the cost of each
Anyone can list mitigation techniques; what this question really tests is the cost: latency, dollars, and recall loss. Answer in three layers and label every cost honestly — that is the high-scoring answer pattern AI-lab interviewers reward.

**Question 14: Give me three concrete hallucination mitigation techniques and the cost of each.**


**In one sentence:**
Pick three techniques from different layers and price their costs honestly:
1. Retrieval-augmented generation (RAG) with mandatory citations (requires engineering work, adds latency, and introduces a new retrieval-failure risk);
2. Calibrated abstention (costs recall — every wrong refusal throws away one answer the system could have given correctly);
3. Human review for high-risk outputs (humans become the throughput ceiling of the entire system).

You cannot drive hallucinations to zero; you choose where on the **cost-error curve** you want to sit.

---

### About the chart
| RAG (retrieval-augmented generation) | Fine-tuning | Constraints + verification |
| ---- | ---- | ---- |
| ✅ Pros: grounded in retrieved source documents, so answers are backed by evidence | ✅ Pros: instills domain facts and output style | ✅ Pros: forces compliant output and refuses when uncertain |
| ❌ Cons: needs retrieval infrastructure and adds latency | ❌ Cons: data and training cost; knowledge goes stale | ❌ Cons: limited applicability and a heavy engineering effort |




> Every technique pays a different cost; the vast majority of production systems stack several of them in layers.

On a cost-benefit plane: RAG adds latency but pays off hugely; constraint-style techniques are cheap; and **fine-tuning barely moves the needle on factual hallucination**.

```
Hallucination reduction ↑
 High |        ● RAG + citations
      |
      |    ● Constraints + verification
 Low  |
      |                    ● Fine-tuning (weak on facts)
       ———————————————————————————→ Extra cost / latency
           Low                  High
```

|Approach|Y-axis: hallucination reduction|X-axis: cost and latency|Note|
|----|----|----|----|
|RAG + citations|High|Medium|The best hallucination suppression|
|Constrain + verify|Medium|Lower|Second best, and cheap|
|Fine-tune (weak on facts)|Low|Very high|Weak at suppressing hallucinations, yet the highest cost and latency|



> Y-axis: degree of hallucination reduction; X-axis: extra cost / latency
> RAG + citations: high reduction
> Constraints + verification: medium reduction
> Fine-tuning (weak on facts): low reduction

---

## How to approach it
The question deliberately says “cost” — that is the crux. Most candidates can recite mitigation techniques but cannot say what each one sacrifices; explaining exactly this kind of trade-off to clients is a Forward Deployed Engineer's core job.
Pick three techniques from different layers with real effect, and write down their costs honestly.
Bonus point: open by stating **“it depends on the failure mode”**, because fabricated facts, distorted summaries, and plausible-but-wrong reasoning each call for different fixes.

### Strong reference answer
Pick three mitigation techniques from three different layers:

1. **Grounding via RAG with mandatory citations**
For every query, retrieve authoritative reference material; instruct the model to answer only from the retrieved content and to tag the passage numbers it used; and verify that every cited passage actually exists and actually supports the conclusion the model gives (a simple string match or an entailment check).
This turns what was an open-ended internal knowledge-recall problem into a reading-comprehension task, and it is the most effective hallucination mitigation for knowledge workloads.

**Cost:**
Substantial engineering investment (index building, document chunking, retrieval tuning — measured in weeks, not days); extra latency on every query (retrieval plus reranking, roughly 100-500 ms more), plus more tokens spent filling the context;
and it introduces a brand-new failure scenario: the moment retrieval fails to surface useful material, the model either refuses outright (the user gets nothing) or falls back to its native knowledge and hallucinates anyway.
In essence you have moved the problem onto retrieval quality — and retrieval quality itself must be evaluated continuously.

2. **Calibrated abstention: engineering “I don't know”**
Explicitly grant the model permission to refuse, via the prompt; set a retrieval-confidence threshold below which the system declines to answer and hands off to a human or an escalation path;
post-hoc verification: re-check every output, verifying each claim against the source material; or use self-consistency sampling — call the model several times on the same question and flag a risk when the answers disagree.

**Cost:**
You lose recall. Every wrong refusal means a user asked something the system could have answered correctly and walked away with nothing.
Set the threshold too strict and the product becomes hard to use; the miserable experience of “over-conservatism” is every bit as destructive as hallucination itself and can sink a product pilot all the same.
The verification step adds another model call; on that path latency and cost rise 50%-100%.
And threshold tuning needs a labeled dataset; like it or not, you are resourcing an eval-set project.

3. **Human review for high-risk outputs**
Route low-confidence, high-impact outputs (legal text, refunds above the limit, medical content) through human review before they reach the end user; sample-audit the rest.

**Cost:**
This one's cost is the most blunt of the three. Humans are slow and expensive, review capacity directly becomes the system's throughput ceiling, and that ceiling can be computed.
Example: the system produces 10,000 outputs a day and 5% go to human review — 500 review tasks per day; at 5 minutes per review that is about 42 labor-hours, roughly 5 full-time reviewers, plus hiring, training, and retention. That is what a product's safety net costs.
Every additional 1 percentage point routed to human review costs roughly one more reviewer.
This number turns a breezy “we'll add human review” from a checkbox item into a staffing-level discussion — which is exactly the standing it deserves.

Weigh the ROI against the cost of an error: paying \$2 for a paralegal review that avoids a five-figure legal mistake is obviously worth it; human review for a restaurant-recommendation feature is a net loss.
Reviewer fatigue matters too: when only 2% of items are genuinely problematic, reviewer attention drops, and the safety net fails.

> Strong-answer framing: you cannot get hallucinations to zero; you can only choose where on the cost-error curve you operate, and you need an eval set that measures how well answers track the facts so you can make the trade-off rationally. Raise this point before discussing hallucination mitigation with the client.

---

## Follow-up questions interviewers will likely ask next
- **“For a support-chatbot pilot, which one comes first?”**
RAG with citations first; then an abstention threshold; human-in-the-loop only for irreversible actions. The deciding factor is how much damage an error does.

- **“Does fine-tuning reduce hallucinations?”**
Fine-tuning can teach the model how to phrase a refusal and cut format-style fabrications, but it cannot inject reliable facts; against hallucination it is the weakest tool in this set.

- **“How do you measure whether the mitigation is working?”**
On a fixed eval set, track factual-alignment scores and hallucinations per 100 answers, and watch the abstention rate to see whether you are trading recall for safety.

## Common mistakes
1. Listing 5 mitigation techniques with no mention of cost: that answers an easier question.
2. Listing several techniques from the same layer (say, three prompting tricks) with no layered defense in depth.
3. Believing RAG fully solves hallucination: even with retrieved context the model still outputs content that contradicts the source — a real, quantifiable failure mode.
4. Ignoring the cost of abstention: users really do ask reasonable questions and get wrongly refused. Interviewers appreciate candidates who count “wrong refusals” as a cost.

## Key takeaways
1. This question tests trade-offs, not recitation; state the latency, dollar cost, and recall loss for each technique.
2. Layer the defenses (grounding, abstention, human review) instead of stacking more techniques from the same tier.
3. Abstention is fundamentally trading recall for safety; monitor the abstention rate and factual alignment together to see the trade-off clearly.

> Citation checking has an easily overlooked cost of its own: an entailment check is itself an LLM call, and it can hallucinate too, mis-judging whether the source supports the claim.
> A crude “does this passage support this claim: yes/no” check sets a lenient bar, and weakly related passages get waved through. You end up with answers carrying citation markers whose passages do not actually support the claim.
> The checking logic itself needs calibrating; otherwise it manufactures false confidence instead of actually improving how well answers track the facts.
