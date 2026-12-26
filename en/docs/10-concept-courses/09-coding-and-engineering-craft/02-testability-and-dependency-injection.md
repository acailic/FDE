<!-- en-source: docs/10-概念课程/09-编码与工程手艺/02-可测试性与依赖注入.md sha256:baae9f6ea02fc71b33feac50fa302a9d4a48083e1573fd89b8a4c4234c4d7660 -->
# 02 · Testability and dependency injection

One-line intuition: code you can't test usually isn't missing a test framework — its **boundaries haven't been cut**. Testability appears once you twist the clock, the network, the model, and clock side effects into replaceable interfaces.

## Intuition

**Testability** is a design property: being able to make repeatable assertions about behavior at small cost. **Dependency injection (DI)** is one way to get there: the caller doesn't `new` the outside world itself — interfaces (clock, HTTP, vector store, LLM client, random source) are passed in from outside.

In FDE settings the "outside world" is especially noisy:

| Dependency | Why it is hard to test | How to test after injection |
|------|----------|--------------|
| LLM API | nondeterministic, expensive, slow | fake with fixed responses / recorded replay |
| Vector store | needs infrastructure | in-memory double or contract tests |
| Clock | flaky | a `Clock` interface that returns fixed values |
| File system/object storage | environment differences | abstract it behind `BlobStore` |
| Customer's permission service | needs real SSO | port + local stub |

```mermaid
flowchart TB
  App[use cases] --> Port[port interfaces]
  Port --> Real[production adapters]
  Port --> Fake[test doubles]
  App --> Assert[assert: state/events/errors]
```

The point is not "turn everything into interfaces", but: **lock uncertainty and I/O inside adapters**, keeping the use-case layer deterministic.

## Worked example (numbers/scenarios)

**Scenario A: a RAG answering service**

Bad structure:

```text
answer() calls openai.chat + pinecone.query + datetime.now directly
```

Unit tests either hit the real network or `monkeypatch` everywhere.  

Good structure:

```text
AnswerUseCase(retriever, llm, clock, id_gen)
```

Unit tests inject:

- a `retriever` that returns 3 fixed evidence chunks  
- an `llm` that returns a fixed string (or looks up by prompt hash)  
- assertions on: the set of cited IDs, refusal conditions, and the timeout error type  

Integration tests then hit the real (or sandboxed) adapters. Once layered, use-case tests run in <50ms; adapter tests can run overnight.

**Scenario B: a rate limiter**

Rate limiting depends on time. Tests that use real `time.sleep` are slow and flaky. After injecting a `Clock`: advance virtual time to verify "does sliding past the window release quota" — a hundred assertions finish in seconds.

**Scenario C: regression at the customer site**

Turn a failed production request from yesterday (sanitized) into a "golden input + expected structured output". DI lets you reproduce it on a laptop — you don't have to connect to the customer's VPC to see red/green.

## Trade-offs interviewers ask about

1. **Over-abstraction vs testability**  
   - An interface for every function = noise.  
   - Extract only boundaries that "cross processes / cross uncertainty".  
   - Talking point: first say which risk you are testing, then discuss which port to extract.

2. **Mock everything vs a few real things**  
   - Pure mocks easily end up testing the fake implementation.  
   - Fakes at the use-case layer; contract/container tests at the boundaries.  

3. **When to use record-and-replay (VCR)**  
   - Fits regression while a vendor API's shape is stable.  
   - Recordings go stale after a model upgrade — version the recordings and bind them to prompt versions.

4. **Is a DI container required?**  
   - Constructor injection is enough for a small service.  
   - Framework DI is a convenience, not testability itself.

## How FDEs use this in the field

- **Walking Skeleton day one**: get use cases + fake adapters green first, then connect the real systems.  
- **Eval sets**: hang golden Q&A on the use-case boundary; don't tie it to one vendor's SDK.  
- **Swapping models/vector stores**: swap only the adapters; keep the use cases and golden data untouched where possible.  
- **Code review question**: "how does this code prove it's correct with no network?" If you can't answer, redraw the boundary.  
- **Demos for the customer**: walk the happy path with a deterministic fake, then connect real dependencies with shadow traffic.

## Related notes in this knowledge base

- Same track: [01 Dirty data parsing](./01-dirty-data-parsing.md), [03 Streaming and backpressure](./03-streaming-and-backpressure.md)  
- Production: [Walking Skeleton thin slices](../04-production-system-design/11-walking-skeleton-thin-slice.md), [Observability for AI systems](../04-production-system-design/06-ai-system-observability.md)  
- Evaluation: [Golden datasets and eval sets](../03-evaluation-and-ml-fundamentals/06-golden-set-and-eval-set.md)  
- Interviews: [Coding and Learning rounds](../../04-interviews/coding-and-learning-rounds.md), [Codebase learning drills](../../04-interviews/codebase-learning-drill.md)

## Going deeper: how the test pyramid changes in AI systems

### Suggested layering

| Layer | Proportion intuition | Contents |
|----|----------|------|
| Unit/use-case | the most | parsing, merging, permission trimming, prompt assembly, refusal rules |
| Contract | medium | JSON schema, tool arguments, retrieval hit shapes |
| End-to-end | few but fierce | a handful of golden paths + known bad paths |
| Live evaluation | continuous | sampling, LLM-as-judge, manual spot checks |

### Anti-patterns

- Testing only whether the SDK returns 200, not the business invariants.  
- Prompt strings scattered everywhere, making regression on "the same use case" impossible.  
- Tests that depend on execution order and a shared global client.

### Minimal interface sketch (illustrative)

```text
protocol LLM:
  complete(messages, tools=None) -> Completion

protocol Retriever:
  search(query, tenant, k) -> list[Chunk]

protocol Clock:
  now() -> datetime
```

Production adapters emit metrics and traces; test adapters hit in-memory tables.

## Recap

Testability is the FDE's accelerator: the messier the site, the more regression depends on replaceable boundaries. DI is the means; **repeatably proving behavior** is the goal. The next note moves to streaming responses and backpressure — another topic you must design at the boundary.

## References and sources

- Original synthesis: ports-and-adapters and golden-data regression in AI/FDE settings (this note)  
- Classic ports-and-adapters / hexagonal architecture ideas (concepts borrowed, external site text not copied)  
- This knowledge base's Walking Skeleton and golden eval data notes
