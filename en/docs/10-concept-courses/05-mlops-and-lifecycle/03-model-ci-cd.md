<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/03-模型CI-CD.md sha256:bb340f1ce7082df8efa81ed6cb0e4c34933bcddb5ac0099907190003cf10e883 -->
# Model CI/CD

One-line intuition: code has CI/CD; models need it too — every change to weights, prompts, indexes, or tool contracts goes through a "build → test → tiered release → rollback" pipeline, not manual SCP.

## Intuition

**Model CI** answers: is this change "buildable, reproducible, gate-passing"?  
**Model CD** answers: how to push it safely to staging/production, and how to pull it back.

Differences from pure software CI:

| Dimension | Software CI | Model / AI system CI |
|------|---------|-------------------|
| Artifact | binaries/images | weights, adapters, prompt packages, indexes, config |
| Testing | unit/integration | golden-set evals, safety sets, latency/cost probes |
| Non-determinism | low | sampling and vendor model behavior can drift |
| Data dependency | weak | strong (training snapshots, feature versions) |
| Release | blue-green/canary | traffic splitting + shadow + quality gates |

A typical pipeline:

```mermaid
flowchart LR
  A[Change PR] --> B[Build artifacts + lock dependencies]
  B --> C[Smoke eval]
  C --> D[Full regression + safety set]
  D --> E{Gate}
  E -->|pass| F[Deploy to staging]
  F --> G[Shadow/canary]
  G --> H{Quality+SLO}
  H -->|pass| I[Promote to Production]
  H -->|fail| J[Auto rollback]
  E -->|fail| K[Block merge]
```

In FDE projects, "changes" have four common trigger sources: a training job completing, a prompt repo PR, an index rebuild, and a vendor model revision notice.

## Worked example (numbers/scenarios)

**Scenario A: minimal CI for a prompt PR**

| Stage | Content | Duration target |
|------|------|----------|
| lint | template variables, no plaintext secrets | <1 min |
| smoke | 30 golden items, schema + refusal | 3–8 min |
| full | 200 items + 50 safety items | 15–40 min (can run async) |
| deploy | staging automatic; prod needs approval | — |

Failure policy: a smoke failure blocks merge; a full failure blocks promotion but not necessarily merge (mark it `eval-needed`).

**Scenario B: CD for a self-hosted LLM image**

Build: `base image + model weight layer + tokenizer + chat template`.  
Test: generation snapshots under a fixed seed (with a small allowed-difference threshold) + TTFT/throughput probes.  
Release: start with a 5% canary, watching P95 latency and 5xx; run sampled online LLM-as-Judge in parallel (low weight).

**Scenario C: decoupling the training pipeline from the application pipeline**

Wrong: the training job writes directly to the production path.  
Right: training only produces a `Registered` artifact → application CD pulls it and runs the gates. Both sides link on the same `model_version`.

## Trade-offs interviewers ask about

1. **Full evals on every PR vs tiered testing**  
   - Full is accurate but slow/expensive. Trade-off: smoke on PR; full on nightly or before promotion.

2. **Deterministic snapshot tests vs metric thresholds**  
   - Snapshots are brittle; metrics alone can miss structural breakage. Combine: hard assertions on schema/tool calls + score thresholds.

3. **Declarative GitOps vs clicking through the console**  
   - Enterprise customers prefer GitOps (auditable); the console is acceptable during a POC, but set an agreed migration deadline.

4. **CD pushing the model vs CD pushing "routing config"**  
   - When large weights are hard to push, push only the registry URI the route points to and cache the weights on the pull side — more common.

## How FDEs use this in the field

- **Walking Skeleton**: wire up "prompt change → smoke test → staging" in week one, even if the model is still SaaS.  
- **Secrets and data**: CI uses least-privilege service accounts; the golden set is de-identified; raw material never lands in logs.  
- **Cost guardrails**: evals prefer small-model judges or rules first; the full LLM Judge runs before promotion.  
- **Customer alignment**: tick "releases run regression; failures can block" in the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md).  
- **Environments**: dev/staging/prod isolation; GPU queues and quotas written clearly in IaC (see the GCP note).

## Related notes in this knowledge base

- Same track: [02-Model registry and promotion](./02-model-registry-and-promotion.md), [07-Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md)  
- Production: [Walking-Skeleton thin slices](../04-production-system-design/11-walking-skeleton-thin-slice.md), [Containers and K8s for customer deployments](../04-production-system-design/13-containers-and-k8s-for-customer-deployments.md)  
- Infrastructure: [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md)

## Recap

The essence of model CI/CD: **put uncertain intelligent changes inside deterministic engineering gates**. An FDE does not need to build the whole ML platform in a day, but "change a prompt / swap a model" must go through the pipeline. The next note covers continuous monitoring after launch.


## Going deeper: pipeline skeleton (illustrative)

```text
on: [pull_request, workflow_dispatch]
jobs:
  smoke-eval:
    - build prompt/model bundle
    - run smoke suite
    - upload report
  full-eval:  # on merge / nightly
    - run core + safety
    - compare to baseline thresholds
  deploy-staging:
    - needs: smoke-eval
    - apply gitops manifest (bundle uri)
```

### Secrets and data
CI uses short-lived credentials; the golden set lives in a controlled bucket; logs are de-identified. Never pull raw production user text into public CI.

### Field checklist
- [ ] Every PR runs smoke; every promotion runs holdout/safety
- [ ] Failures produce a readable report (which id, which metric)
- [ ] Staging automatic and the Production approval policy written down
- [ ] Rollback is a capability of the same pipeline as deployment
- [ ] GPU/API costs have a daily cap, so evals cannot blow up the bill

### Common misconceptions
"Models are special, so they skip CI"; testing only the happy path; CD done by hand in a console with no image digest; evals green but a different artifact deployed (A was tested, B was shipped).

## References and sources

- Original synthesis: the four change sources of AI systems and tiered eval gates.  
- Continuous delivery fundamentals (build-test-release-rollback) applied to ML.  
- Cloud vendors' Vertex/SageMaker Pipelines concepts (implementation follows the customer).  
- This knowledge base's productionization checklist and eval double loop.
