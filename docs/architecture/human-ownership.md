# Human ownership

`agentic-ops` is designed to make humans faster and more accurate without pretending humans are optional. Human ownership is not an afterthought; it is a first-class architectural commitment with explicit seats in the work-package lifecycle.

This document describes where humans sit in the substrate, the kinds of decisions humans own, the override and rollback semantics that preserve human authority, and the failure modes the architecture is designed to prevent.

---

## The five seats of human ownership

Humans (and the review authority more generally) own decisions at five points in the work-package lifecycle:

```mermaid
flowchart TB
    workPkg["1. Work-package authorship: human authors scope and surfaces"]
    scopeReview["2. Scope-confirmation review: review authority issues review-gate go"]
    workInProgress["Worker agent executes inside scoped worktree"]
    reviewVerdict["3. Implementation review verdict: accept / request revision / block"]
    canonReview["4. Canon commissioning: human approves candidate to canon"]
    overrideRollback["5. Override and rollback: human invokes audit-visible exception"]

    workPkg --> scopeReview
    scopeReview --> workInProgress
    workInProgress --> reviewVerdict
    reviewVerdict --> canonReview
    canonReview -.->|when needed| overrideRollback

    style workPkg fill:#3f1d1d,stroke:#f97316
    style scopeReview fill:#3f1d1d,stroke:#f97316
    style workInProgress fill:#172554,stroke:#60a5fa
    style reviewVerdict fill:#3f1d1d,stroke:#f97316
    style canonReview fill:#3f1d1d,stroke:#f97316
    style overrideRollback fill:#3f1d1d,stroke:#f97316
```

### 1. Work-package authorship

Humans author the work-package spec. The spec is the contract that bounds the agent's behavior:

- Scope (what to do)
- Owned read surface (what to read)
- Owned write surface (what to write)
- Forbidden surface (what to never touch)
- Expected evidence tier
- Validation commands
- Stop gate
- Expected return path

The work-package author decides what the agent is allowed to do. An agent cannot expand its own scope; if the work-package spec is too narrow or too broad, the human edits the spec.

### 2. Scope-confirmation review

After the agent files scope confirmation, the review authority reviews the confirmation and issues a review-gate go. This is a deliberate, separate review step — it catches misalignment between the work-package spec and the agent's interpretation before execution commits resources.

A common drift pattern in agent systems is "the agent looked like it understood and just started." The scope-confirmation gate exists to prevent that pattern.

### 3. Implementation review verdict

After the agent opens implementation PR + coordination summary PR, the review authority reviews both and issues a verdict: accepted, revision required, or blocked. The verdict is a structured artifact (not a chat opinion) that records:

- What was accepted / what was rejected
- What findings the agent must address in the next pass (if any)
- What evidence persuaded the verdict
- What residuals remain after the verdict

The verdict is the merge gate. Nothing merges without it.

### 4. Canon commissioning

A candidate becomes canon only with a human (or review-authority) commissioning verdict. Local models can score, classify, compare, and recommend; they do not commission. The human:

- Reads the candidate envelope and its evidence
- Reads the local-model recommendation (if applicable)
- Reads the comparisons against prior canon
- Issues the verdict: accept, reject, defer, escalate, request rework

The verdict is recorded in the commissioning envelope. Canon is updated; the audit chain records the commissioning.

### 5. Override and rollback

When the standard flow fails or produces an undesired outcome, the review authority can override or roll back. Both are audit-visible (see [`identity-and-security.md`](./identity-and-security.md) and [`audit-and-replay.md`](./audit-and-replay.md)). The override and rollback envelope carries the principal, the reason, the scope, the prior state, and the post state.

Override and rollback are first-class operations, not patches to be applied out of band. The substrate exposes them as named operations precisely so that the audit chain captures them.

---

## What humans do not have to do

The architecture does not put humans on the critical path for things humans don't need to do:

| Task | Owned by |
| --- | --- |
| Polling the handoff queue for new entries | The runner (queue watcher) |
| Provisioning worktrees and worker identities | The runner |
| Enforcing state-machine transitions | The state machine |
| Validating capability scope | The substrate API boundary |
| Detecting replay attempts | The Canon Gate + anti-replay checks |
| Scoring candidates against evidence | The local-model layer |
| Producing comparisons against existing canon | The local-model layer |
| Drafting structured review summaries for human consumption | The local-model layer (recommendation output) |

The human's seat is for **judgment, approval, escalation, and accountability** — not for ceremony. The runner and the substrate handle ceremony.

---

## Why human ownership shows up in non-obvious places

Two human-ownership commitments are non-obvious but load-bearing:

### Local models recommend; they do not commission

It is technically straightforward to let a local model with high confidence auto-promote a candidate to canon. The architecture deliberately refuses this. Reasons:

- **Accountability.** Canon is the system's trusted state. If a hallucinated candidate becomes canon by silent auto-promotion, there is no human in the loop to be accountable when the hallucination surfaces downstream.
- **Audit defensibility.** A reviewer who asks "who approved this canon?" should get a human (or review-authority) name. "The 0.99-confidence model promoted it" is not a defensible audit answer.
- **Calibration drift.** Local model confidence is calibrated against the training distribution. As work shifts, confidence becomes a less reliable promotion signal. Default-allow on confidence creates a path where canon drifts silently with model calibration.

Local models therefore produce recommendations, scoring, comparisons, and disagreement signals. The commissioning verdict is human.

### Override is named, structured, audited

It is technically straightforward to let the review authority bypass checks by setting a `bypass=true` flag in some envelope. The architecture deliberately refuses this. Reasons:

- **Inspection.** A `bypass=true` flag is invisible after the fact. A structured override envelope with reason, scope, prior state, and post state is inspectable.
- **Calibration.** Repeated overrides for the same reason signal that the policy should change, not that overrides should stay routine. Structured overrides make the pattern visible.
- **Trust boundary.** A `bypass=true` flag can be set by code; a structured override envelope is bound to the override principal's identity and capability bundle.

Override is therefore a first-class, named, structured, audited operation. Not a flag.

---

## How human ownership scales

Today's operating model has one operator (Ariel) sitting in the review-authority seat. The architecture extends to multi-reviewer / team / enterprise without changing the operating model:

| Scale | Review-authority configuration |
| --- | --- |
| Solo | A single human operator is the review authority |
| Pair | Two human operators with overlapping scopes; verdict requires either signature |
| Team | A team of reviewers; verdicts are routed by work-package class to the appropriate reviewer |
| Department | Multiple teams with tenant boundaries; cross-tenant decisions escalate to a department-level review authority |
| Enterprise | Reviewer roles bound to organizational identity-provider groups; capability bundles map to organizational roles |

The substrate does not need to change for these to work. What changes is how the review-authority principal is bound and how verdicts are routed.

---

## Human ownership and agent autonomy

The architecture does not aim for fully autonomous agents. Agents are bounded by:

- Work-package scope (humans author the scope)
- Owned surfaces (humans author the read/write boundaries)
- Capability bundles (humans configure roles)
- State-machine enforcement (the state machine refuses out-of-state transitions)
- Canon Gate (the gate fails closed on uncertainty)
- Review verdict (humans approve canon)

These bounds are deliberate. An agent that is allowed to expand its own scope, write outside its surfaces, override its capability bundle, or promote its own candidates is no longer working inside the substrate's audit and review properties.

The trade-off is intentional. Agents are not autonomous in this substrate. They are governed delegates. The system is designed to scale autonomy where the governance is established, not to extend autonomy where the audit trail cannot follow.

---

## What human ownership does not solve

- It does not solve human bandwidth. (The system relies on the human to be available for decisions; bandwidth limits are a real constraint.)
- It does not solve adversarial review-authority credentials. (Credential management is a separate concern.)
- It does not solve principled disagreement between reviewers. (When multiple reviewers disagree, escalation must be defined per work-package class.)
- It does not prevent decision fatigue. (The local-model layer is designed to reduce review load by surfacing only the candidates that need human attention, but the human is still the final gate.)

Human ownership is the architectural commitment that agent work serves human judgment. It is not a guarantee that human judgment is always available, always fast, or always correct. It is a commitment that the audit trail names a human at every load-bearing decision.
