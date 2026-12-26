<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/18.数据安全问题.md sha256:ea7224a5f61305eac71cdbcc650cf11b721a84e262e2a2d0a1e109fe25f55875 -->
# The customer asks: “Will you train your models on our data?”
Give a precise answer and explain **zero data retention (ZDR)**

This is the most-asked question in every enterprise AI deal, and the precision of the answer decides the outcome: the contract-level answer, what ZDR actually changes, and the nuances in retention rules that separate an FDE from a demo engineer.

## Question 18: The customer asks, “Will you train your models on our data?” Give a precise answer and explain zero data retention.


> TL;DR: the answer has three precise layers: training (the enterprise/API service terms forbid it contractually — unlike consumer products); retention (not used for training ≠ not stored; by default there is short-term retention of roughly 30 days for abuse monitoring); and the upgrade (zero data retention, ZDR, negotiated separately, with nothing persisted at all). The trick in a strong answer is to raise ZDR proactively and never guess a number off the cuff; one confident but wrong retention figure can stall the entire deal.

## How to approach it
Answer this question in three layers: the contractual commitment, the default data flow, and the optional upgrade (ZDR), with **precision** as the thing being tested. The CISO has heard forty vendors say “your data is safe”; what actually builds trust is hop-by-hop detail, plus the discipline to say, about anything uncertain, “I will confirm that for you in writing.” The interviewer simulates this scene precisely because one imprecise sentence can stall a real deal for months.

### A strong answer
On the training question, speak in the register of contractual commitments, not vague assurances:
> “Under the enterprise/API service terms, your data is not used to train models. That is a contractual commitment in the agreement — not a toggle option, and not a policy page that can change at any time.”

As of 2026, every major provider's commercial offering follows this default rule, and the distinction is critical: consumer products have historically used conversations for training by default unless the user opted out — which is exactly the risk the CISO carries in their head. Point out the difference proactively: **“You may be thinking of the consumer product; the API service terms are different, and here is the contract language itself”** — that kills the concern at the root.

Three things get conflated constantly; keep them separate:
```mermaid
flowchart TD
    A["Customer question: will you train on our data?"] --> B["Training<br>API/enterprise terms: no, contractually"]
    A --> C["Retention<br>short retention, about 30 days, for abuse monitoring<br>ZDR mode removes that retention"]
    A --> D["Your own application logs<br>a separate track, owned by the customer"]
    B & C & D --> E["One logically consistent data-flow answer"]
```
The orange node (the customer's own logs) is the point many candidates miss, and it deserves emphasis: plenty of answers are correct on their own and still die here, losing the deal. Picture this conversation: you state precisely that “the provider does not train on your data, and supports ZDR — nothing is persisted,” and the CISO relaxes; three weeks later, their security reviewers press: so where do all these prompts end up?
It turns out **the customer's own observability platform, their own SaaS systems, hold a record of every prompt and every response, retained for 13 months, entirely separate from everything you just promised**. Everything you said about the provider was true, but you missed the customer's own logging, and the deal stalls over trust.
The core conclusion: “Will you train on our data?” is really three independent questions disguised as one: whether the provider trains on the data, the provider's retention policy, and **your own side's logging**. The last one is controlled by the customer and is the part the customer is accountable for. Answer only the two provider-related points and the answer sounds professional, but the audit will find the gap.

Now the retention logic: **“not used for training” is not the same as “not stored”**, and conflating the two is the most credibility-damaging mistake of all. The default on major providers' APIs: prompts and model outputs are retained short-term, usually up to about 30 days, for abuse monitoring and security incident investigation, then deleted.
**The customer's own application logs** belong to a separate, independent retention regime; the provider's commitments do not cover them, and professional security reviewers check both. You need to know each side's retention period cold.

**Zero data retention (ZDR) is the corresponding upgrade**: once a ZDR agreement is signed, qualifying API traffic is not persisted at all after the request completes; nothing is left for abuse review, no subpoena can produce data, and that class of breach risk disappears.
The cost: ZDR is a separately negotiated agreement, not a checkbox you tick; some features that depend on persistent storage get restricted, and abuse-monitoring responsibility shifts to the customer. The FDE's bonus move is to raise the plan proactively:
> “Given your data classification requirements, we can start the ZDR agreement process in parallel with this pilot.”
That line changes what you are — from a vendor passively explaining default rules into an engineer designing around the customer's security constraints.

Close with the deliverables: a data-flow diagram (what leaves the tenant, where it goes, what is retained where, and for how long), the data processing agreement (DPA), and the relevant specific clauses — offered in writing before anyone has to ask.
The answer that kills the deal in this scene is a vague “we take privacy very seriously”; the answer that stalls the deal is confidently quoting a wrong retention figure — three weeks later, when the vendor's claims get re-checked, that number resurfaces with your name attached to it.

## Follow-up questions interviewers commonly ask
- Q: “Does ‘not used for training’ also cover the fine-tuning we do ourselves?”
  A: Yes — make it explicit: the customer's own fine-tuning data belongs to the customer and is not used to update the base model. Flag separately: the fine-tuned model itself now has customer data embedded in it and needs its own dedicated access control policy.
- Q: “What about feedback we submit, thumbs-down ratings, or support tickets with prompts pasted in?”
  A: Stricter than it looks: the terms governing proactively submitted feedback often differ from ordinary API traffic, and a prompt pasted into a ticket is a genuine data leak path. Handle it by checking the specific terms and advising the customer's team not to paste raw data into support tickets.
- Q: “If retention is 30 days, who can access the data during that window?”
  A: Only the provider's access-controlled abuse/security reviewers. If the customer needs a precise answer, say so: a written inquiry to the provider is required — do not guess on your own.

## Common mistakes
1. Blending training, retention, and logs into one vague “we don't keep your data”; the three are three separate matters and must be answered separately.
2. Not knowing ZDR, or treating it as a special premium feature; for regulated-industry customers, ZDR is a baseline must-have, and they expect you to bring it up first.
3. Guessing numbers off the cuff. “Probably about 30 days?” is far weaker than “I will give you the exact figure in writing tomorrow”.
4. Ignoring your own side's log risk: pushing the whole question onto the model provider while your own application's debug bucket holds logs with no retention policy. The security review will find that bucket.

## One detail to surface proactively up front
One trade-off must be disclosed early: ZDR typically disables outright every feature that depends on persistent storage — server-side session context, asynchronous batch endpoints, and parts of the abuse-protection capability — and that risk-control responsibility passes to the customer.
Promise ZDR without telling the customer which features they lose, and surprises will erupt during implementation; explain this trade-off in the same week you start the agreement process.
