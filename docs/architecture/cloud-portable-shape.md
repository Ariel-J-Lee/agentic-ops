# Cloud-portable shape

The substrate runs locally first. Local-first is a deliberate choice, not a temporary state. But local-first is not local-only: the architecture maps to cloud execution without rewriting the operating model.

This document describes what changes between local and cloud execution, what stays the same, and the boundary that keeps cloud portability achievable without forcing premature cloud commitments.

---

## Why local-first

The substrate runs locally first because:

- **The operator uses the system on their own machine.** Ariel's day-to-day workflow is local. Forcing every operation through a cloud round-trip would make the system slower and less convenient than the tools it replaces.
- **Local-first lets the substrate develop without cloud dependencies.** No identity-provider integration, no cloud-substrate provisioning, no remote API surface. The development surface is the operator's filesystem.
- **Local-first makes audit trivially inspectable.** Every audit event, every commissioning envelope, every commit is on the operator's filesystem. A reviewer does not need cloud access to inspect canon.
- **Local-first avoids tenant complexity in the development phase.** A single operator with a single tenant context exercises the substrate without needing multi-tenant infrastructure first.

Local-first is not "local in development, cloud in production." It is "local is the primary operating mode; cloud is an extension when scope requires it."

---

## What stays the same in cloud

The architecture's load-bearing properties do not change when the substrate runs in cloud:

| Property | Local | Cloud |
| --- | --- | --- |
| Code-driven state machine | Local process | Containerized service |
| Handoff queue semantics | Append-only files in repo | Append-only records in a queue surface |
| Work-package authoring | Markdown / YAML in repo | Same |
| Scope-confirmation gate | Same | Same |
| Review-gate go | Same | Same |
| Canon Gate fail-closed defaults | Same | Same |
| Audit-chain append-only | Same | Same |
| Replay determinism | Same | Same |
| Principal identity binding | Same | Same |
| Tenant scoping | Same | Same |
| Capability bundle enforcement | Same | Same |
| Override structure | Same | Same |
| Rollback semantics | Same | Same |
| Human ownership of canon commissioning | Same | Same |

The operating model is what makes the architecture worth porting in the first place. If the model changed between local and cloud, neither half would be trustworthy.

---

## What changes in cloud

Three classes of change happen at the cloud boundary:

### 1. Hosting

| Surface | Local | Cloud |
| --- | --- | --- |
| Substrate (Postgres, Qdrant, graph engine) | Local processes / Docker containers | Managed or self-hosted cloud services |
| Runner | Local process triggered by CLI | Containerized service triggered by API and queue watcher |
| Audit chain | Local Postgres + filesystem | Cloud Postgres + object storage for long-tail audit retention |
| Local model / evaluator | Local model inference | Cloud-hosted inference endpoint (or local) |
| Vault / secrets | Local secrets file or OS keychain | Cloud secrets manager |

Hosting is the obvious change. The substrate components run in a different place. The interfaces between them are the same.

### 2. Identity-provider integration

| Surface | Local | Cloud |
| --- | --- | --- |
| Human authentication | OS user identity | Identity-provider OIDC / SAML / similar |
| Agent identity | Runner-issued credential bound to OS user | Runner-issued credential bound to identity-provider user |
| Review-authority binding | Local operator role | Identity-provider group → review-authority role mapping |
| Tenant assignment | Single tenant or operator-declared | Identity-provider attribute → tenant mapping |

Identity-provider integration is where multi-tenant, multi-user, multi-team operation becomes real. The substrate's principal model and capability bundles do not change; what changes is how principals are authenticated and how tenant assignments are derived.

### 3. Scaling

| Surface | Local | Cloud |
| --- | --- | --- |
| Concurrent agents | One or a handful, bounded by local resources | Many, bounded by cloud-side limits and tenant policy |
| Queue throughput | Operator-driven dispatch | Auto-scaled queue watcher and runner pool |
| Substrate read throughput | Local IO | Managed-service scaling |
| Audit chain retention | Local filesystem | Object storage with retention policy |
| Review queue throughput | One reviewer | Multiple reviewers, routed by work-package class and tenant |

Scaling is what cloud execution actually buys. Local execution can run one or a few agents and produce a manageable audit volume; cloud execution can run many agents in parallel and retain audit history at scale.

---

## What does not become cloud-only

Some surfaces stay local even when the substrate runs primarily in cloud:

| Surface | Why it stays local |
| --- | --- |
| The operator's CLI | Local-first ergonomics; the CLI talks to cloud substrate through API |
| The work-package author's editor | Markdown / YAML authoring is local |
| The reviewer's read-the-PR-and-decide loop | Code review happens where code review happens (GitHub or equivalent) |
| Local development substrate | Continued local substrate for development and testing |

The cloud-portable shape is not "everything moves to cloud." It is "the substrate can run anywhere; the operator's workflow stays accessible."

---

## The portability boundary

The portability boundary is the set of interfaces that local and cloud implementations must both honor:

| Interface | What it carries |
| --- | --- |
| Substrate API | Candidate writes, Canon Gate evaluation, commissioning, rollback, query — same wire shape local and cloud |
| Handoff queue API | Entry posting, status updates, reply posting, watcher polling — same local and cloud |
| Audit-event emission | Same event types, same fields, same chain semantics |
| Capability bundle resolution | Same bundle shape; what differs is how principals are authenticated to receive bundles |
| Local-model API | Same scoring / classification / comparison / recommendation interface |
| Runner policy | Same versioned policy format; what differs is where the policy is hosted |

Both local and cloud implementations must implement this boundary. A cloud-only feature that requires a non-portable interface is a finding; either the feature is wrong or the boundary needs to be extended deliberately.

---

## What cloud-portable does not mean

- It does not mean "cloud is free." Cloud hosting has its own cost, latency, and reliability profile.
- It does not mean "cloud is the production target." Local execution is a perfectly valid steady state for solo or small-team operation. Cloud is an option, not a mandate.
- It does not mean "rewrite for cloud later." If the architecture is portable from inception, the cloud move is a hosting + identity-provider change, not a rewrite. If the architecture is local-only, cloud move becomes a rewrite — exactly the trap the portable shape exists to avoid.
- It does not mean "every component must scale infinitely." Substrate scaling is bounded by tenant policy, audit-retention policy, and operating cost. The portable shape supports scale; it does not require unbounded scale.

---

## Migration path

When the operator chooses to move to cloud:

1. **Set up cloud substrate.** Provision Postgres, Qdrant, and graph-engine instances in the cloud environment.
2. **Set up cloud runner.** Deploy the runner as a containerized service with the appropriate policy version.
3. **Set up cloud audit retention.** Configure the audit-chain backing surface (Postgres + object storage).
4. **Set up identity-provider integration.** Map identity-provider users to principals; map identity-provider groups to roles and capability bundles.
5. **Set up tenant assignment.** Map identity-provider attributes (or external assignment) to tenant identifiers.
6. **Replay or import canon.** If the local substrate has accumulated canon, either replay the audit chain into the cloud substrate or import canon state with a documented migration.
7. **Cutover queue source.** Re-point the operator's CLI and external triggers at the cloud queue + cloud runner.

The CLI does not change. The work-package format does not change. The review process does not change. Only hosting and identity binding change.

---

## What cloud-portable does not solve on its own

- It does not solve cloud-cost management.
- It does not solve cloud-region-specific compliance.
- It does not solve multi-region replication.
- It does not solve disaster recovery beyond the audit-chain replay path.

These are real cloud concerns, but they are operational concerns, not architectural ones. The portable shape ensures that the architecture does not box itself into a single hosting model; it does not pre-solve every operational detail of every hosting model.
