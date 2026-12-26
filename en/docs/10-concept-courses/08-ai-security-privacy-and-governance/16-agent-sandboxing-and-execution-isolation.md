<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/16-Agent沙箱与执行隔离.md sha256:638f0c90c54c19a0703245cdf88a60534e2d63a175fb67b2c13ede9e9d1b1666 -->
# Agent sandboxing and execution isolation

One-line intuition: once an Agent can execute code, touch files, or call tools, it needs a sandbox — a cage that keeps the thing that "can think" from "freely touching the real world."

## Intuition

**Sandbox**: an execution environment that limits the system resources, network, filesystem, and secrets a process can use. **Execution isolation** also covers: containers/VMs/micro-VMs, seccomp, network policies, dedicated identities, and session-scoped temp directories.

Agent-specific threats:

| Threat | Description |
|------|------|
| Arbitrary code execution | the model generates `os.system` and wipes things |
| Data exfiltration | reads a secret, then HTTP POSTs it out |
| Escape | container escape hits the host |
| Lateral movement | internal-network scanning and attacking neighboring services |
| Persistence | writes crontab / startup entries |

```mermaid
flowchart TD
  LLM[Model plan] --> Gate[Policy gate]
  Gate --> SB[Sandboxed execution]
  SB --> Net[Egress allowlist]
  SB --> FS[Read-only root + temp disk]
  SB --> Sec[Unprivileged / seccomp]
  SB --> Out[Results returned]
```

Layering: prompt guardrails (weak) → tool allowlists (medium) → sandbox and network policies (strong) → HITL (high-risk). Relying only on "do not run dangerous commands" is the same as having no defenses.

## Worked example (numbers / scenarios)

**Scenario A: a data-analysis Agent**

Allowed to run Python in a micro-VM over a user-uploaded CSV; forbidden from reaching the cloud metadata IP, forbidden from reading `/var/run` credentials, egress only to a package-index allowlist (or fully offline with pre-installed packages). Destroy the disk when the session ends.

**Scenario B: an ops Agent**

Production changes never get a raw shell; instead they call a controlled API (restart a given service) with two-person approval. The sandbox does not even have kubectl.

**Scenario C: a code-fix Agent**

Mount a read-only copy of the repo + a writable worktree; no force pushes; the CI token is short-lived and scoped to a single repository.

| Control | Baseline |
|------|------|
| Privileges | non-root, no Docker socket |
| Filesystem | minimal mounts |
| Network | default deny, explicit DNS/CIDR |
| Resources | CPU/memory/time quotas |
| Secrets | never enter the sandbox; a sidecar makes the calls |

## Trade-offs interviewers ask about

1. **Is a container enough?**  
   - Depends on the threat; for high-risk code execution lean toward micro-VM/gVisor-grade isolation.  

2. **A fully offline sandbox?**  
   - Safest, but package management hurts; choose by the customer's threats.  

3. **Relation to prompt injection?**  
   - Injection often tries to drive tools; the sandbox shrinks the blast radius. See the injection note.  

4. **A sandbox pool shared across tenants?**  
   - Guard against residue and cross-tenant leakage: one environment per session, aggressive cleanup.  

## How FDEs use this in the field

1. Grade tool capabilities: read / write / execute / money out; execution goes into a sandbox by default.  
2. Draw the network diagram: can the sandbox reach the metadata service and the internal network.  
3. Acceptance: deliberately have the model try to read a secret / reach the network — it must fail.  
4. Tie into IR: freeze the sandbox image and network with one click.  
5. Talking point: "An intelligence that can execute must be one you can cage."

## Related notes in this knowledge base

- Same track: [01-Prompt injection and defense](./01-prompt-injection-and-defense.md), [10-RBAC-ABAC and Agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md), [15-Secrets management](./15-secrets-management.md), [14-AI incident response](./14-ai-incident-response.md), [06-Multi-tenancy and data isolation](./06-multi-tenancy-and-data-isolation.md)  
- Agent: [02-Retrieval and Agents/07-AI agents and tool use](../02-retrieval-and-agents/07-ai-agents-and-tool-use.md), [02-Retrieval and Agents/20-Bounded autonomy and HITL](../02-retrieval-and-agents/20-bounded-autonomy-and-hitl.md)  
- OWASP: [../../07-外文精读/07-OWASP-LLM应用风险Top10.md](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)  
- Production: [04-Production system design/13-Containers and Kubernetes for customer deployments](../04-production-system-design/13-containers-and-k8s-for-customer-deployments.md)

## Going deeper: capability grading and acceptance attacks

### Example capability grading table
| Level | Capability | Controls |
|------|------|------|
| L0 | read-only retrieval | ACL |
| L1 | write tickets | idempotency + audit |
| L2 | run code | sandbox + quotas |
| L3 | production changes / funds | HITL + two-person |

### Acceptance attack script (conceptual)
Read `/proc`, hit the metadata IP, scan the internal network, write an SSH key, exfiltrate environment variables — all of it must fail.

### Image supply chain
Sign and vulnerability-scan the sandbox base images; with steed, the pre-installed package manifest stays frozen.

### Cross-session residue
Test: session A writes a file — can session B see it? It must not.

### Recap
Sandbox, identity, secrets, and IR switches are one set of building blocks; the more capable the Agent, the harder the cage must be.

## Quick checklist and a one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When it fails, can you block downstream or degrade instead of staying silent?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Do security and privacy controls iterate with the feature instead of being stickers slapped on at go-live?

### Suggested one-week rhythm
| Day | Action |
|----|------|
| D1 | Map the current state and the blast radius; name the authoritative sources / identities / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (should-fail cases) |
| D3 | Land the minimal control or a pipeline slice |
| D4 | Validate with real-world magnitudes / red-team samples |
| D5 | Write the runbook, the customer talking points, and the residual risks |

### The 60-second interview version
Start with the business blast radius of the problem, then 2–3 key controls and observable evidence, and finally the rollback/gate. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (restated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (missing idempotency or missing switches)  
- Treating prompts/docs as the only enforcement point  
- Metrics nobody can compute or nobody watches  
- Cost, quality, and security telling three mutually contradictory stories  

### Handoff line for upstream and downstream
"The exit of this concept page is a gate you can write into the SOW and an operations guide someone can go on-call with; the next note keeps filling in adjacent capabilities."


## Going deeper: Gate + Jail + Path Jail (appended from Harness practice)

Open-source Agent Harnesses break execution isolation into pluggable layers — consistent with the "policy gate → sandbox" above, but finer-grained in engineering terms:

### Why Gate and Jail must exist together

| Layer | Mechanism | What it reduces |
|----|------|----------|
| **Permission Gate** | parses tool arguments, checks them against policy, can require human confirmation | the **frequency** of dangerous events |
| **OS Jail / Sandbox** | restricted container, no external network, copies instead of originals, quotas | the **damage ceiling (blast radius)** of anything that slips through |
| **Path Jail** | after `realpath` the path must land inside the workdir, otherwise `PermissionError` | directory traversal fails **before** the policy check |

Talking point: **the gate decides whether to let it through; the sandbox decides how bad an incident can get.** Human review gets tired — you must design the worst case down to acceptable (e.g., one directory scrambled + recoverable with git).

Pi-style implementations share one **`BashOperations` slot**: the same toolbox can land on local / SSH / an OS sandbox without the upper loop changing. For the diagram of where tools run, see [08-Tools and function calling](../02-retrieval-and-agents/08-tools-and-function-calling.md).

Enterprise deployments can stack another layer of permission-set intersection: user permissions × signed capability manifests × admin policy × resource ACLs (resolved in real time).


### Two layers of defense and the permission gate

![Two layers of defense: the permission gate lowers the odds of an incident + the sandbox caps the damage](../../../../docs/assets/agent-harness/draw-08.png)

*Two layers of defense: the permission gate lowers the odds of an incident + the sandbox caps the damage*

![Permission gate: the three outcomes Allow / Ask / Deny](../../../../docs/assets/agent-harness/draw-06.png)

*Permission gate: the three outcomes Allow / Ask / Deny*

![A permission gate wired into the loop: safe tools run freely, dangerous tools knock first](../../../../docs/assets/agent-harness/draw-09-permission-gate-in-loop.png)

*A permission gate wired into the loop: safe tools run freely, dangerous tools knock first*

![A tool call is allowed only when four sets intersect: user permissions × capability manifest × policy × ACL](../../../../docs/assets/agent-harness/gen-39.png)

*A tool call is allowed only when four sets intersect: user permissions × capability manifest × policy × ACL*

---

## References and sources

- Original synthesis: the Agent execution-isolation baseline and scenario-specific trade-offs (this note).  
- The OWASP LLM close reading and the bounded-autonomy note in this knowledge base.  
- Public material on container / micro-VM isolation technology (pick by customer platform).  
- Reminder: a sandbox is not configure-once, secure-forever; review it together with tool capability changes.  
- Added: gate / jail / permission-set diagrams
