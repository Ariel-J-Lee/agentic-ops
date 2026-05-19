# State machine

The state machine is the executable center of `agentic-ops`. It enforces the work-package lifecycle, validates state transitions, routes review requests, captures audit events, and prevents drift between chat, the handoff queue, the substrate, and the implementation repo.

This document describes the lifecycle states, the legal transitions, the conditions that trigger each transition, and the enforcement points that the runner uses to keep the system honest.

---

## Lifecycle states

```mermaid
stateDiagram-v2
    [*] --> EntryAbsent
    EntryAbsent --> StatusHold: no formal queue entry
    EntryAbsent --> ScopeConfirmation: entry found / scope requested

    ScopeConfirmation --> GoIssued: review-gate go lands
    ScopeConfirmation --> RevisionRequired: scope reply defective
    ScopeConfirmation --> Done: entry superseded or closed

    GoIssued --> Executing: worker enters scoped worktree
    Executing --> ReviewRequested: implementation PR + coordination summary PR opened
    Executing --> Blocked: blocker artifact filed

    ReviewRequested --> Accepted: review authority accepts
    ReviewRequested --> RevisionRequired: review authority requests revision
    ReviewRequested --> Blocked: evidence or scope cannot satisfy work package

    RevisionRequired --> Executing: worker files Pass-N fix
    Accepted --> Done: private merge + coordination summary fold complete
    Blocked --> Done: review authority closes or rebooks lane
    StatusHold --> Done: review authority resolves entry gap
    Done --> [*]
```

| State | Meaning |
| --- | --- |
| `EntryAbsent` | The agent has been activated but no formal handoff queue entry exists. The agent must either find the entry or file a status hold; it must not improvise from chat. |
| `StatusHold` | The agent has filed a status-hold artifact because no formal queue entry exists or because the entry is in a held state. The agent stops here. |
| `ScopeConfirmation` | The agent has read the work package and onboarding files, files a scope-confirmation reply, and stops at the scope gate. |
| `GoIssued` | The review authority has accepted the scope confirmation and issued a review-gate go. The agent may now execute against the work package. |
| `Executing` | The agent is doing the work inside the scoped worktree. Reads and writes happen here; candidate writes go to the substrate; proof artifacts accumulate in the proof tree. |
| `ReviewRequested` | The agent has opened the implementation PR + the coordination summary PR and filed a review-request entry in the handoff queue. The agent stops. |
| `RevisionRequired` | The review authority requests revision. The agent re-enters Executing for Pass-N, fixing only the named findings, then re-enters ReviewRequested. |
| `Blocked` | The lane cannot proceed: scope or evidence cannot satisfy the work package, or an external dependency is unmet. The review authority closes or rebooks. |
| `Accepted` | The review authority has accepted the lane. Implementation PR merges; coordination summary PR merges; the handoff queue records the return. |
| `Done` | The lane is closed — either accepted, blocked-and-closed, or queue-resolved. |

---

## Why a state machine instead of a script

A naive workflow could be encoded as a sequence of scripts: "run scope-confirm", "run execute", "run review-request". The state machine exists because that pattern fails in three ways:

1. **State validation.** A naive sequence cannot enforce that the agent only takes action appropriate to the current state. If the review authority requests revision but the agent re-runs the full execute step, the agent might re-author content that was already accepted.
2. **Stop conditions.** A naive sequence cannot enforce stop gates. The agent must stop at scope confirmation; the agent must stop at review request; the agent must stop at status hold. The state machine knows which stop applies in which state.
3. **Audit capture.** A naive sequence has no place to record what happened. The state machine emits audit events at every transition — who triggered it, what state preceded it, what state followed, what artifacts changed.

The state machine is the difference between a workflow runner and an operating substrate.

---

## Transition triggers

Every transition has a specific trigger artifact or event:

| From | To | Trigger |
| --- | --- | --- |
| `EntryAbsent` | `StatusHold` | Agent files a status-hold artifact (`*_STATUS-HOLD.md`) in the handoff queue's reply path |
| `EntryAbsent` | `ScopeConfirmation` | Agent finds queue entry + scope-confirmation reply filed |
| `ScopeConfirmation` | `GoIssued` | Review authority files review-gate go artifact in the handoff queue |
| `ScopeConfirmation` | `RevisionRequired` | Review authority files revision-required artifact citing scope defects |
| `ScopeConfirmation` | `Done` | Review authority closes or supersedes the queue entry |
| `GoIssued` | `Executing` | Agent enters the scoped worktree and begins implementation |
| `Executing` | `ReviewRequested` | Implementation PR + coordination summary PR opened; review-request artifact filed |
| `Executing` | `Blocked` | Agent files a blocker artifact citing the blocker class |
| `ReviewRequested` | `Accepted` | Review authority files acceptance verdict |
| `ReviewRequested` | `RevisionRequired` | Review authority files revision verdict citing findings |
| `ReviewRequested` | `Blocked` | Review authority files block verdict |
| `RevisionRequired` | `Executing` | Agent re-enters worktree for Pass-N fix |
| `Accepted` | `Done` | Implementation PR merged + coordination summary PR merged + handoff queue updated |
| `Blocked` | `Done` | Review authority closes or rebooks lane |
| `StatusHold` | `Done` | Review authority resolves the queue-entry gap |

The runner reads the trigger artifact, validates that it corresponds to the current state, applies the transition, and emits an audit event.

---

## Enforcement points

The state machine enforces three load-bearing properties:

### 1. No state transition without the corresponding trigger artifact

The runner does not advance state on chat input. The runner does not advance state on agent self-declaration. The runner advances state when the trigger artifact exists in its canonical location with the expected shape.

This prevents two failure modes:

- **Agent self-advancement.** An agent cannot mark its own work accepted by writing "accepted" in chat. The review authority must file the acceptance verdict.
- **Chat-driven drift.** A human asking "did this work?" in chat does not advance state. The verdict file does.

### 2. Stop conditions are enforced per state

Each state has an explicit stop condition. The runner does not let the agent take action beyond the stop:

- `ScopeConfirmation` stops after the scope-confirmation reply is filed.
- `Executing` stops after the implementation PR + coordination summary PR are opened and the review-request artifact is filed.
- `ReviewRequested`, `Accepted`, `Blocked`, `StatusHold`, and `Done` are all stop states from the agent's perspective.

### 3. Pass-N fixes only address the named findings

When the review authority files revision-required, the artifact names specific findings (R1, R2, R3, ...). The agent's Pass-N fix addresses only those findings. The runner verifies that Pass-N changes match the finding scope; substantive scope expansion in Pass-N requires a new review-gate go.

This prevents Pass-N scope creep — a recurring failure mode in multi-pass review cycles where the agent expands scope while addressing findings and the new scope lands without explicit review.

---

## State-machine audit events

Every transition emits an audit event with:

- timestamp
- principal (agent identity)
- queue entry key
- prior state
- new state
- trigger artifact path + hash
- artifacts changed in the transition (paths + hashes)

The audit chain is append-only. It is part of the substrate (see [`audit-and-replay.md`](./audit-and-replay.md)) and is replayable. A reviewer can ask: "what happened to this work package?" and get a complete chronological answer from the audit chain.

---

## What the state machine does not enforce

The state machine is not infinite. It does not:

- Validate the semantic correctness of the implementation. That is the reviewer's job.
- Detect hallucinated content in candidate writes. That is the Canon Gate's and local-model layer's job.
- Decide whether a work package is well-scoped. That is the work-package author's job and the scope-confirmation reviewer's job.
- Override a review-authority verdict. The review authority is the final acceptance gate.

The state machine is a lifecycle gatekeeper, not a quality oracle. It ensures the lifecycle is followed; it does not guarantee that the work is good.
