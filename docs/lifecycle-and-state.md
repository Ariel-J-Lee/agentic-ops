# Lifecycle and state

Each work package travels through a small set of named states. Transitions between states are governed by the discipline rules in [`operating-model.md`](./operating-model.md).

## State graph

```
   ┌────────────┐  scope confirmation  ┌──────────────┐  go  ┌───────────┐
   │ ASSIGNED   │ ───────────────────▶ │ SCOPE_       │ ───▶ │ EXECUTING │
   │            │                      │ CONFIRMED    │      │           │
   └────────────┘                      └──────────────┘      └─────┬─────┘
                                                                   │
                                              execution PR open    │
                                                                   ▼
                              ┌──────────────┐    accept   ┌──────────────┐
                              │ MERGED       │ ◀────────── │ REVIEW_      │
                              │              │             │ REQUESTED    │
                              └──────┬───────┘             └──────┬───────┘
                                     │                            │
                              return recorded                revision required
                                     │                            │
                                     ▼                            ▼
                              ┌──────────────┐             ┌──────────────┐
                              │ RECORDED     │             │ REVISING     │
                              └──────────────┘             └──────────────┘
                                                                   │
                                                                   └─▶ back to EXECUTING
```

## Per-state required artifacts

| State | Required artifact(s) | Authored by |
|---|---|---|
| `ASSIGNED` | The work-package file in the coordination repository plus a handoff message in the queue. | Planning role. |
| `SCOPE_CONFIRMED` | A scope-confirmation reply from the worker (acknowledging owned surface, forbidden surface, deliverable, and stop gate); a review-role verdict on the scope confirmation. | Worker (build or publication role); review role. |
| `EXECUTING` | An isolated worker tree on the worker's filesystem; in-progress local work. (Nothing is yet committed to the coordination repository's review branch.) | Worker. |
| `REVIEW_REQUESTED` | An execution PR open against the coordination repository's review branch; a review-request comment posted to the queue. | Worker. |
| `REVISING` | A review-role verdict naming required next actions; the worker tree state set aside for revision. | Review role. |
| `MERGED` | The execution PR is merged into the coordination repository's review branch. Branch protection's review-count requirement is satisfied at this point. | Worker (after review-role acceptance). |
| `RECORDED` | A return artifact accepted into the merged trunk; the work package's lifecycle completes; the handoff queue carries a return-recorded entry. | Review role. |

## Verdict vocabulary

The review role issues verdicts at scope confirmation and at execution-PR open. The verdict words are part of the pattern's vocabulary:

| Verdict | Meaning | Allowed transitions out |
|---|---|---|
| `go_issued` | Scope confirmation accepted; the worker may proceed. | `SCOPE_CONFIRMED` → `EXECUTING` |
| `revision_required` | The artifact (scope confirmation, execution PR, or publication PR) needs changes before it can advance. | `SCOPE_CONFIRMED` → `ASSIGNED` (if scope itself is wrong); `REVIEW_REQUESTED` → `REVISING` |
| `accepted` | The execution PR or publication PR is ready to merge. | `REVIEW_REQUESTED` → `MERGED` → `RECORDED` |
| `held` | The artifact is paused for an external reason (sequencing, dependency on another work package). The worker stops and waits for a fresh ruling. | `*` → held; held → fresh review verdict |
| `superseded` | A different work package replaces this one. | `*` → `superseded`; lifecycle terminates |

The review-response template in [`../templates/review-response-template.md`](../templates/review-response-template.md) carries the verdict field.

## Discipline rules per transition

- **`ASSIGNED` → `SCOPE_CONFIRMED`** requires the worker to have read the work package in full and posted an acknowledgment that names the owned surface, the forbidden surface, the deliverable, and the stop gate.
- **`SCOPE_CONFIRMED` → `EXECUTING`** requires the review role to have posted `go_issued` with any locked defaults the worker should apply.
- **`EXECUTING` → `REVIEW_REQUESTED`** requires the worker to have completed the deliverable, run the worker's pre-push hygiene checks, performed a final-gate refresh against the coordination repository's review branch, and opened the execution PR.
- **`REVIEW_REQUESTED` → `MERGED`** requires the review role to have posted `accepted`. Branch protection's review-count requirement is satisfied at this point.
- **`MERGED` → `RECORDED`** requires the return artifact to land on the merged trunk and the handoff-queue entry to be appended.
- **`REVIEW_REQUESTED` → `REVISING`** is triggered by `revision_required`. The worker reads the verdict's required-next-actions list, applies them, and re-requests review.

## What this document does NOT specify

- The exact wall-clock time spent in each state. The pattern is timing-agnostic.
- The exact number of review-role workers required. The pattern names the role; adopters pick how many people share it.
- Exception paths beyond the named verdicts. Adopters may add `held` for ops-pause reasons or `superseded` for reorganizations; the canonical verdict vocabulary above is the minimum.
