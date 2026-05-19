# Agent handoff queue

The agent handoff queue is the transport layer between the review authority and the agents. It is not chat, email, instant messaging, or a vague inbox. It is an append-only surface where work-package dispatch and worker returns are posted, where every entry has a status field, an owner, and a return contract.

This document describes queue-entry shape, the queue lifecycle, the return contract, and the queue-discipline rules that prevent drift.

---

## What lives in the queue

A queue entry has three artifacts at booking time:

| Artifact | Purpose |
| --- | --- |
| Project / dispatch file | Tells the agent who it is and what its lane is. One-paragraph entry point. |
| Work-package spec | Defines scope, owned read surface, owned write surface, forbidden surface, expected evidence tier, validation commands, stop gate, expected return path. |
| First-boot file | Names the agent, the worktree paths, the branch names, and the read inputs to consume before scope confirmation. |

The agent reads all three. The agent does not improvise scope. The agent does not start work without reading the work-package spec.

Once execution begins, two reply artifacts join the queue entry:

| Artifact | Purpose |
| --- | --- |
| Scope-confirmation reply | The agent's confirmation that it has read the package, understood owned and forbidden surfaces, and intends to deliver against the stop gate. Stops at the scope gate. |
| Review-request artifact | The agent's request for review after the implementation PR and coordination summary PR are opened. Includes PR URLs, head SHAs, base SHAs, evidence pointers, hygiene scan results, residuals, and the stop state. |

The review authority posts:

| Artifact | Purpose |
| --- | --- |
| Review-gate go | Authorizes the agent to begin execution. Includes locked defaults that bound the implementation. |
| Revision-required | Names specific findings the agent must address in the next pass. Does not authorize scope expansion. |
| Accepted | Records merge facts, accepted evidence, carry-forward implications, and the stop state. |
| Blocked / status hold | Records that the lane cannot proceed for a named reason. |

---

## Queue-entry status field

Every queue entry has an explicit status. The status drives state-machine behavior:

| Status | Meaning |
| --- | --- |
| `scope_confirmation_requested` | The agent owes a scope confirmation. The agent reads inputs and replies; no execution yet. |
| `go_issued` | The review authority has accepted the scope. The agent may execute. |
| `executing` | The agent is in the worktree. (This status may be implicit between `go_issued` and `review_requested`.) |
| `review_requested` | The agent has opened PRs and filed the review-request artifact. The review authority owes a verdict. |
| `review_requested_pass_N` | The agent has filed a Pass-N review request after addressing revision findings. |
| `revision_required` | The review authority has filed a revision-required verdict. The agent owes a Pass-N fix. |
| `accepted` | The review authority has accepted the lane. Implementation merge and coordination summary merge are next. |
| `done` | The lane is closed — accepted, blocked-and-closed, or queue-resolved. |
| `status_hold` | The lane is held pending a resolved queue-entry gap. |
| `blocked` | The lane cannot proceed for an external reason. |

The status field is the source of truth for what the agent and the runner should do next. Chat is not the source of truth.

---

## Return contract

Every queue entry names its expected return path. The return contract has two artifacts:

| Return artifact | Where it lives | What it carries |
| --- | --- | --- |
| Queue review-request reply | Handoff queue's replies path | Lane status, PR URLs + SHAs, evidence pointers, hygiene scan results, LD checklist, residuals, stop state |
| Coordination summary return | Control plane's coordination-summary path | Summary of the lane suitable for control-plane traceability: who did what, what merged, what verdict applied |
| Implementation detailed return | `the implementation repository:pr_handoffs/` | Long-form detailed return with evidence anchors and residuals |

The return contract is part of the work-package spec. An agent that returns without the expected artifacts fails the return contract; the review authority will request revision.

---

## Append-only discipline

The queue is append-only. Existing entries and artifacts are not deleted; they are superseded by new artifacts.

Concretely:

- A queue entry's status is updated by appending a new artifact (e.g., review-gate go, revision-required), not by editing the existing project file.
- A scope-confirmation reply that is later revised is superseded by a Pass-2 reply; the Pass-1 reply remains in the queue as part of the audit chain.
- A revision-required verdict that is later answered is followed by a Pass-N review-request artifact; the Pass-1 review request remains.

Append-only is the property that lets the queue serve as audit. A reviewer who wants to understand "what happened to this work package?" reads the queue chronologically and gets a complete answer.

---

## Queue-discipline rules

Five rules prevent queue-driven drift:

### Rule 1: Formal-entry-first

If a formal queue entry exists, it controls. Chat is context. An agent that sees a queue entry must act on it, not on what someone said in chat that contradicts the entry.

### Rule 2: Scope confirmation before go

No work package starts execution before the agent has filed a scope-confirmation reply and the review authority has issued a review-gate go. This prevents wasted execution against a misunderstood scope. The scope-confirmation reply is the agent's chance to surface ambiguity before committing to a build.

### Rule 3: Status hold when no queue entry

When an agent is invoked but no formal queue entry exists, the agent files a status-hold artifact. The agent does not improvise scope; it does not infer permission from chat. It records the gap and waits for the review authority to either book a queue entry or close the activation.

### Rule 4: Pass-N revisions address only named findings

When the review authority files revision-required, the verdict names specific findings (R1, R2, R3, ...). The agent's Pass-N reply addresses only those findings. Scope expansion in Pass-N requires a new scope-confirmation cycle.

### Rule 5: Final-gate refresh before each review request

Before filing the review-request artifact, the agent re-fetches the control-plane branch and confirms the worker tree is not behind. If it is, the agent rebases (or applies the equivalent merge strategy) before requesting review. This prevents review against stale state.

---

## Queue automation and queue watcher

Today, much queue interaction happens through the local operator's CLI: "check the queue", "file a reply", "post a verdict." The queue-watcher activation lane (see runner-modes documentation) automates queue polling and runner triggering.

The watcher does not replace the discipline rules. A queue watcher that auto-promotes status without the appropriate trigger artifact violates Rule 1. The watcher reads queue state and dispatches the runner; the runner enforces transitions; the trigger artifact authorizes each transition.

---

## What the queue does not do

The queue is transport, not policy. The queue does not:

- Decide whether work is accepted. (That is the review authority's decision, posted as a verdict artifact.)
- Validate the semantic correctness of an implementation. (That is the reviewer's job.)
- Authorize scope changes mid-lane. (That requires a new scope-confirmation cycle.)
- Override the state machine. (The state machine reads the queue; the queue does not override the state machine.)

The queue records what happened and what is owed next. It does not adjudicate quality.
