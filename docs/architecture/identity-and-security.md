# Identity and security

The substrate is multi-tenant and multi-principal from inception. Identity, scoping, tenant boundaries, and fail-closed defaults are first-class — not features to be added later when scaling.

This document describes the principal model, capability scoping, tenant authorization, secrets hygiene, and the fail-closed defaults that prevent identity-related drift.

---

## Principals

A principal is an authenticated identity acting on the substrate. The substrate distinguishes three principal classes:

| Principal class | Examples | Authentication |
| --- | --- | --- |
| Human | Review-authority operator, individual reviewers, the human owner | Local credentials today; identity-provider integration in cloud-portable shape |
| Agent | A scoped worker agent bound to one of the four canonical roles (planning, build, publication, or review per [`docs/operating-model.md`](../operating-model.md)); adopters bind these to their own concrete role identifiers | Agent-identity credential issued by the runner, scoped to one queue entry at a time |
| System | The runner itself, audit chain emitters, policy registry | System credential with audit-visible operations |

Every substrate operation is attributed to a principal. There is no anonymous write path.

---

## Scoped capabilities

A capability is a typed permission scoped to a tenant, a resource class, and an operation type. Capabilities are issued by role and bound at agent-activation time.

```text
Capability = (tenant, resource_class, operation, scope)
```

| Component | Examples |
| --- | --- |
| `tenant` | A tenant identifier scoping the capability to a specific tenant context |
| `resource_class` | `candidate_envelope`, `commissioning_envelope`, `graph_node`, `vector_index_entry`, `policy_version`, `audit_event` |
| `operation` | `read`, `write`, `commission`, `rollback`, `override` |
| `scope` | A scope expression (e.g., "only candidates authored by this principal", "only within work package X", "only for tenant T") |

An agent is issued a capability bundle at activation. The runner reads the work-package spec, the role binding, the tenant context, and the policy version, then issues the agent a capability bundle that is the intersection of all four. The agent cannot exceed the bundle.

---

## Capability enforcement

Capability enforcement is a fail-closed check at the substrate API boundary. Every substrate operation:

1. Identifies the calling principal.
2. Identifies the requested operation (resource class + operation type + tenant + scope).
3. Checks that the principal's capability bundle includes the requested operation.
4. If yes, proceeds; if no, emits a `CAPABILITY_INSUFFICIENT` audit event and refuses.

There is no "trusted caller" bypass. The runner itself has a system principal with its own capability bundle. The local-model layer has its own bundle. The Canon Gate has its own bundle. No component bypasses the check.

---

## Tenant model

Every substrate record carries a tenant identifier. Every substrate operation runs in a tenant context. Cross-tenant operations are explicitly blocked except where a capability with `cross_tenant` scope is held by the calling principal.

| Tenant property | Behavior |
| --- | --- |
| Default scoping | Operations run in the principal's authorized tenant context; queries return only same-tenant records |
| Cross-tenant queries | Require an explicit `cross_tenant` scope on the capability; fail closed without it |
| Cross-tenant writes | Are not allowed at the agent level; only the review authority with explicit override can commission cross-tenant canon |
| Tenant isolation in retrieval | Qdrant queries default to the principal's tenant; graph engine traversal respects tenant boundaries unless explicit cross-tenant scope is requested |
| Tenant identifier opacity | Tenant identifiers are opaque to agents; agents work with the tenant context the runner provides, not with the tenant identifier directly |

The tenant model is what makes the substrate enterprise-viable. A team using the substrate for governed workflow knowledge does not want one tenant's candidates leaking into another tenant's review queue. The default-deny + explicit-scope pattern enforces that.

---

## Identity binding

Every audit event names the principal. There is no "agent" or "system" anonymous role.

For agent principals, identity binding includes:

- The role (worker class — for example, the role binding for whichever worker is currently activated)
- The capability bundle for this activation
- The queue entry this activation is bound to
- The work-package identifier
- The runner mode under which the agent is running (DryRun, Shadow, Canary, Live)
- The activation timestamp + expiry

Agent identities are short-lived. An agent activation is bound to a single queue entry and expires when the queue entry transitions to `Done` (or when the runner halts the activation for diagnosis).

---

## Secrets hygiene

The substrate handles tokens, credentials, API keys, customer data, real bank or deal data, and private tenant values. Secrets hygiene is a first-class concern:

| Rule | Behavior |
| --- | --- |
| Secrets never enter audit events directly | The audit chain stores references / pointers to secret material, never the material itself |
| Secrets never appear in candidate envelopes' redaction state must clear them | Redaction rules detect secret patterns; failure to redact fails the Canon Gate with `REDACTION_FAILED` |
| Secrets never appear in proof logs | The proof-tree authoring discipline requires redaction; logs containing secrets are quarantined and not part of the official proof |
| Secrets never appear in PR bodies | Both implementation PR bodies and coordination summary PR bodies pass redaction before opening |
| Tokens for the runner / API key for inter-component calls live in a vault | Component-to-component authentication uses vault-issued, scoped, time-bounded tokens |

Secrets hygiene is enforced at several points — the redaction layer, the Canon Gate's redaction check, the audit-event emitter, the PR-body composer. Each of these is fail-closed.

---

## Anti-replay protection

Replay attacks (same envelope submitted twice, old envelope re-submitted after policy change, candidate cloned across tenants) are caught by:

- Provenance hash (covered in [`audit-and-replay.md`](./audit-and-replay.md))
- Policy version check (operations under stale policy fail closed)
- Tenant boundary check (cross-tenant clone fails closed)
- Once-only commissioning (a candidate cannot be commissioned twice)
- Capability scope check (operations beyond the principal's capabilities fail closed)

Each anti-replay check emits a structured audit event with a specific reason code. A reviewer can ask "what replay attempts have been blocked in the last 7 days?" and get a complete answer.

---

## Fail-closed defaults

The system's default behavior on every uncertain case is to refuse the operation:

| Uncertainty | Default |
| --- | --- |
| Principal not identified | Refuse, emit `IDENTITY_MISSING` |
| Capability bundle missing the operation | Refuse, emit `CAPABILITY_INSUFFICIENT` |
| Tenant boundary unclear | Refuse, emit `TENANT_BOUNDARY_VIOLATION` |
| Policy version stale | Refuse, emit `POLICY_VERSION_STALE` |
| Redaction failed | Refuse, emit `REDACTION_FAILED` |
| Provenance hash matches a prior envelope | Refuse, emit `REPLAY_DETECTED` |
| Evidence insufficient for claimed tier | Refuse, emit `EVIDENCE_INSUFFICIENT` |
| Local-model confidence below threshold (when required) | Defer to human review, emit `LOCAL_MODEL_CONFIDENCE_INSUFFICIENT` |
| Override requested without scope | Refuse, emit `OVERRIDE_SCOPE_REQUIRED` |
| Unknown event type | Refuse, emit `EVENT_TYPE_UNKNOWN` |

Fail-closed defaults are the substrate's posture against unexpected inputs. The cost of refusing a legitimate operation (the reviewer escalates and unblocks) is far lower than the cost of silently accepting an illegitimate one (canon contamination, tenant leak, replayed forge).

---

## Override audit

Overrides are audit-visible (see [`audit-and-replay.md`](./audit-and-replay.md)). The substrate does not allow silent overrides. The review authority can override; the override is logged; the override is reviewable.

This is the difference between fail-closed-with-escape-hatch and silently-allow-when-ambiguous. The escape hatch exists. It is named, structured, audited, and reviewable.

---

## What identity and security do not solve

- They do not catch socially engineered overrides. (The review authority is responsible for using overrides appropriately.)
- They do not catch a compromised review-authority credential. (Credential management is a separate concern.)
- They do not solve identity-provider integration on its own. (Cloud-portable shape extends this model to external identity providers.)
- They do not detect malicious agents inside the capability bundle. (An agent acting maliciously within its bundle is constrained by the bundle; expanded mischief requires a capability the agent does not hold.)

Identity and security are about constraining what can happen, not about predicting every adversarial scenario. The audit trail then provides the inspection surface for everything that does happen.
