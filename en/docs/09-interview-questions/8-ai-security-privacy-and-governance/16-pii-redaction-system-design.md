<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/16.PII脱敏系统设计.md sha256:5ee128bf3dadac50acc4c2dfe2148f24e6146fd9dbbcd92359771ec7f0f2d805 -->
# Design a PII redaction system for an LLM pipeline
Personal data flows into the system from four places — user input, retrieved context, tool results, and model output — and all four entry points must be protected.

This four-entry-point redaction design is becoming the standard privacy play for FDEs facing regulated data environments. Most candidates harden only the user-input entry point and ignore the other three. Below is the complete design, including the **de-redaction mapping table** — the core of keeping the system usable.

> In short: give the four entry points differentiated controls instead of copying the same filter everywhere; redact user input synchronously, redact retrieved context at indexing time, scan tool results mid-conversation (after field-level data minimization first), and do permission-aware de-redaction at the output stage. The heart of the whole design is the **per-session, permission-bound token map**: it keeps entity identifiers consistent across the conversation while supporting restoration of the original content in authorized flows; without it, the privacy feature you build will sink the product itself.

## Design approach
The question already gives you the four-entry-point architecture, and you can reuse it; what marks out a senior answer is nailing two decisive design choices:

1. Run detection **at each entry point separately, each with its own policy**, rather than copying one filter and reusing it in all four places;

2. Redaction must support **reversible restoration in authorized scenarios**, otherwise the product is completely unusable and the customer will abandon the system outright.

Pick a concrete scenario to anchor the answer (say, an intelligent customer-service assistant for a financial-services client) so your policy choices have a clear rationale.

## A strong worked answer
### Shared underlying components
Build a detection service: regex plus the Luhn algorithm to catch structured PII; entropy checks to catch secrets and credentials; an in-house NER model for person names and addresses. In heavily regulated deployments you cannot call an external DLP API — calling an external service would itself leak the very data you are trying to protect. Detection outputs entity types with confidence scores.

Redaction uses **format-preserving placeholder substitution**, e.g. `<PERSON_1>`, `<SSN_1>`; at the same time a **per-session mapping table** is maintained in encrypted storage, bound to the current conversation, given a TTL so it is destroyed on timeout, with every access logged.
This mapping table is the linchpin of the whole design: it keeps the same entity identified consistently across turns so the model can reason normally (for example, understanding that “`<PERSON_1>` called twice with questions about `<ACCOUNT_1>`”); and it lets downstream steps restore the original content for users who have permission. **Without it, your privacy feature will wreck the entire product**.

---
### Four entry points + the session token map (flow diagram)
**The four gates where PII flows in**
1. Gate 1: user input → redact before the prompt is assembled
2. Gate 2: retrieved text → **redact at index time** (the most easily missed gate, and the one with the most obvious payoff)
    > Example: a high-traffic chunk gets pulled by ten thousand queries a day. Scan at query time and you scan ten thousand times; scan at index time and you scan once.
3. Gate 3: tool results → minimize returned fields first, then scan and redact
    > If the agent only needs balance and status but the tool returns the full customer profile, the risk is created at the source
4. Prompt assembly → everything has already been redacted
5. LLM → reasons over placeholder identifiers
6. Gate 4: model output → scanned with a sliding buffer during streaming
7. Selective de-redaction → **restore only the entities this user is allowed to see**

> The map itself is encrypted, bound to the session, destroyed automatically on timeout, and every access leaves a trace. This makes “restoring the original data” a permission decision, not merely a convenience feature.

---
### Four gates, four independent policies
Copying one filter across all four entry points is the classic failure; gate 2 is especially high-risk: retrieved content contains other people's PII, and those third parties never consented to this processing at all.

```mermaid
flowchart LR
    subgraph meta
        A0["consistency + reversibility<br/>consistency + restorability"]
        A1["Per-conversation, permission-aware token map<br/>per-session, permission-aware token map"]
    end

    A0 -.-> B1
    A1 -.-> B1
    A1 -.-> B2
    A1 -.-> B3
    A1 -.-> D

    B1["1. User input<br/>user input<br/><small>redact sync ~50ms<br/>synchronous redaction, ~50ms</small>"]
    B2["2. Retrieved context<br/>redacted at INDEX time<br/>retrieved context: redact at index time"]
    B3["3. Tool results<br/>minimize fields, then scan<br/>tool results: minimize fields, then scan"]

    B1 --> C["Prompt assembly<br/>prompt assembly"]
    B2 --> C
    B3 --> M["Model<br/>LLM"]
    C --> M

    M --> D["4. Output scan<br/>sliding buffer in streaming<br/>output scan: sliding buffer while streaming"]
    D --> E{De-redact only<br/>entities this user may see<br/>restore only what this user may see}
    E --> F["Response<br/>response"]
```


![pii](../../../../docs/09-面试题/08-AI安全隐私与治理/pii.png)

1. **Gate 1: user input**

Synchronous redaction before prompt assembly (about 20–80 ms).

Policy: high-confidence structured PII and secrets are always redacted; person names use a context-based policy. Take a customer-service example: the agent often legitimately needs to address the customer by name, so the name-redaction policy follows the data classification rules agreed with the customer rather than redacting everything indiscriminately.

2. **Gate 2: retrieved context (the easiest gate to miss)**

Documents contain **other people's PII**, third parties who never authorized this processing.

👉 **Redact at index time, not at query time**.


**Point 2: retrieved context is the gate almost every design misses**
Documents contain **other people's personally identifiable information (PII)** — third parties who never consented to this processing.
**Redact at index time, not query time**, and the cost difference is directly quantifiable: if a frequently used chunk is pulled by 10,000 queries a day, query-time redaction means running 10,000 NER scans; index-time redaction means scanning once.
In other words, the same detection cost gets paid ten thousand times over. Worse, that detection lands on the **latency-sensitive request path**, adding tens of milliseconds to every query, whereas in an offline indexing job no user is waiting.

Scan once when the documents are embedded; the vector store keeps only redacted chunks, and the original documents stay in the trusted source system, protected by their own ACLs.
Index-time redaction also keeps PII out of the vector store in the first place, which is critical: **embeddings generated from unredacted text can themselves be inverted to recover the PII, and they inherit the sensitivity classification of the source data**.



3. **Gate 3: tool results**

Once the agent calls an API and gets a customer profile back, fresh PII flows in mid-conversation — long after the user-input filter has run.

Every tool result goes through the detection service, using the same session token map to keep identifiers consistent.

And put **field-level data minimization** first: if the flow only needs balance and status, the tool adapter should not return the entire customer record. **Fetching less data beats redacting it afterwards**.

4. **Gate 4: model output (the safety net)**

The model can emit PII: memorized from training, reassembled from scattered context, or missed by the first three filters.

Model responses must be scanned; for streaming output, use a sliding buffer that accumulates 50–100 tokens before scanning.

Then de-redact: **restore to original content only the placeholders the current user is allowed to see**.

The output stage is where the redaction system meets the permission system; that is why the map is bound to a single session and tied to permissions, rather than being one globally shared dictionary.

### Cross-cutting control requirements
- Tamper-evident audit logs: record every detection and de-redaction event (entity type, operation, acting user, request ID) to satisfy GDPR and HIPAA audit-evidence requirements, and to map onto the NIST AI Risk Management Framework;
- Metrics broken out by entity type: seed “canary PII” into test traffic to measure **recall**;
- Per-customer, per-data-classification policies that can be tuned flexibly.

---
## Follow-up questions interviewers commonly ask
- “What is your detection recall, and how do you verify it?”
Inject synthetic canary PII into the test environment continuously, measure detection performance, and report metrics by type (99%+ recall on SSNs; a realistic band of 85%–95% for person names). Telling the CISO “100% recall” to their face destroys your credibility on the spot; honest numbers plus layered defenses is the solid answer.
- “What is the total latency budget across the four points?”
User input: about 50 ms synchronous; retrieved context: zero cost at query time (the cost is pushed forward to indexing); tool calls: about 30 ms each; output scanning cost is amortized across the stream. In a multi-second conversational call, the total user-perceived latency is roughly 100 ms.
- “Why not just block requests that contain PII?”
Blocking on detection makes customer-facing business flows completely unusable; the “redact → model → restore after authorization” pattern is what preserves business value. Only content with no legitimate use — secrets, plaintext card numbers — is blocked outright.

## Common pitfalls
1. Filtering user input only and calling the job done; the question lists four points deliberately, because in real systems the other three all leak;
2. Redacting retrieved text at query time (a cost and latency disaster); worse still: embedding unredacted text and then claiming the vector store is already anonymized;
3. Using irreversible redaction throughout: the design collapses the moment the agent needs to send the customer an email;
4. No audit trail: in heavily regulated projects, **provable records of redaction operations are a hard requirement in themselves**; design the logs, not just the filters.


**Redacting retrieved context at index time has a versioning trap:**
Once you upgrade and improve the detection model, every document indexed with the old detector ends up under-redacted, and re-indexing the entire corpus is extremely expensive.
The fix: stamp every chunk with **the version of the detector that processed it**. Then you can re-scan only the affected chunks instead of rebuilding the whole index, without having to accept that stale, incomplete redaction coverage.

### Key terms (for interview understanding)
1. **versioning trap**: the classic flaw of index-time redaction — the redaction logic is baked into the index artifacts, so a detector upgrade silently invalidates the existing index
2. **under-redacted**: the new detector catches PII the old one missed, and that sensitive data was never scrubbed out of the old chunks
3. **corpus**: the full collection of documents
4. **stamp**: to tag, to mark with a version stamp
5. **target re-scans at the gap**: re-scan only the chunks with gaps (missed redaction), repairing incrementally instead of rerunning everything
6. **stale coverage**: outdated detection coverage — the security policy lags behind the new detector version
