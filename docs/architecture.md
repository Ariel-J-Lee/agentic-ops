# Architecture

The pattern this repository documents is a governed workflow for delivering engineering work across multiple workers. The seven components below are the model. The lifecycle diagram below shows how they connect.

## Seven components

1. **Work package.** A bounded unit of work with explicit scope, owned surface, deliverable, and stop gate. Authored by the planning role; consumed by a build or publication role.
2. **Handoff queue.** A documented surface where work packages are dispatched and worker returns are posted. Each entry has a status field and a return contract. The queue is append-only by convention and reviewable by the review role.
3. **Isolated worker tree.** A separate Git worktree per work package, distinct from the coordination repository. Workers commit to the worker tree; they do not share a single trunk while work is in flight.
4. **Execution PR.** A pull request from the worker tree's branch into the coordination repository's review branch. Each PR carries one work package's deliverable and is review-bounded.
5. **Review checkpoint.** Review happens at two points: at scope confirmation (before the worker begins execution) and at execution-PR open (before merge). Each checkpoint has a verdict vocabulary documented in [`lifecycle-and-state.md`](./lifecycle-and-state.md).
6. **Merged trunk.** The branch into which accepted execution PRs flow. This is the durable shared-state surface; once a return is recorded here, it is canon for downstream work.
7. **Role registry.** The documented mapping from worker name to role. The four canonical roles are described in [`operating-model.md`](./operating-model.md).

## Lifecycle diagram

```
   work package authored
            │
            ▼
   handoff queue (dispatch)
            │
            ▼
   worker scope confirmation ──▶ review checkpoint #1 (go / revision required)
            │
            ▼
   isolated worker tree (execution)
            │
            ▼
   execution PR open ──▶ review checkpoint #2 (accept / revision required)
            │
            ▼
   merged trunk (durable state)
            │
            ▼
   handoff queue (return recorded)
```

## Component relationships

- The work package is the unit. Every other component exists to dispatch, execute, review, or record a single work package's lifecycle.
- The handoff queue is the system of record for every dispatch and every return. The queue's history is the audit trail.
- The isolated worker tree is the unit of execution. One work package per tree; the tree is destroyed or set aside after the return is recorded.
- The execution PR is the unit of review. One PR per execution lifecycle.
- The two review checkpoints exist because review-at-scope catches misalignment before execution wastes effort, and review-at-PR catches misalignment before merge contaminates the trunk.
- The merged trunk is the unit of durable state. State that is not on the merged trunk is not yet shared system memory.
- The role registry is the unit of accountability. Every action in the lifecycle has a named role.

## What this document does NOT specify

The implementation of any specific tooling — Git provider, repository hosting, CI provider, message-queue technology — is out of scope. The pattern is tooling-agnostic. Adopters pick concrete tools that satisfy the seven-component shape; the pattern does not commit to any specific vendor.
