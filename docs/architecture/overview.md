# Architecture overview

`agentic-ops` is a governed operating substrate for multi-agent engineering delivery. This document is the long-form architecture entry point: it explains how the system fits together end to end, names every major component, and points the reader to the deeper per-component documents under [`docs/architecture/`](./).

This doc is for someone who has read the [README](../../README.md) and wants to understand the whole system at architecture depth — not a chat user, not a reader of a single PR body, but a reviewer or future maintainer who has to reason about the substrate as a whole.

---

## What the substrate does

The substrate runs serious agent work with durable state, scoped work packages, isolated execution, governed memory writes, review gates, audit trails, and human ownership.

A typical end-to-end cycle:

1. A human owner books a work package.
2. The work package lands as an entry in the agent handoff queue.
3. The runner reads the queue entry and provisions a scoped worker agent with an isolated worktree.
4. The agent reads the work package, files scope confirmation, and stops at the scope gate.
5. The review authority accepts the scope confirmation, issuing a review-gate go.
6. The runner re-enters the state machine; the agent executes inside the worktree.
7. The agent writes candidate records to the substrate as work proceeds, with full provenance.
8. Candidates pass through the Canon Gate; failing candidates stop fail-closed with an audit reason.
9. The agent opens an implementation PR against the target implementation repo.
10. The agent opens a coordination summary PR against the control plane.
11. The agent files a review request entry in the handoff queue.
12. The review authority reviews; verdict is accepted, revision required, or blocked.
13. On acceptance, the implementation PR merges into the target repo; the coordination summary PR merges into the control plane.
14. The handoff queue records the return; the substrate audit trail records the lifecycle.

The system never finishes a cycle without explicit human acceptance of canon.

---

## The seven major surfaces

`agentic-ops` has seven surfaces that every reviewer should be able to name:

1. **Control plane** — coordination summary repository. Owns work-package registry, tracker, backlog, project board, handoff queue, review verdicts.
2. **Handoff queue** — append-only transport for work-package dispatch and worker returns. Every queue entry has a status, an owner, an expected return contract, and a stop gate.
3. **Runner** — the agent runner. Reads queue entries, provisions worker identity, sets up the worktree, enters the state machine.
4. **State machine** — code-driven lifecycle enforcement. Validates state transitions, enforces stop conditions, routes review requests, captures audit events.
5. **Implementation plane** — `the implementation repository` (this repo) when this repo is the authorized target, or another explicitly authorized implementation repository. Owns code, proof trees, research roots, runtime evidence, detailed return artifacts.
6. **Substrate** — Postgres + Qdrant + first-party graph engine + local-model / evaluator layer. Owns durable state, semantic retrieval, typed relationships, candidate scoring, and audit projections.
7. **Review and integration plane** — Canon Gate, review queue, review-authority decision, implementation PR merge, coordination summary PR merge, control-plane fold. Owns acceptance, audit, and the transition from candidate to canon.

Each surface has its own detailed document:

- [`state-machine.md`](./state-machine.md) — state machine deep dive
- [`runner-modes.md`](./runner-modes.md) — CLI and API runner; mode boundary doctrine
- [`agent-handoff-queue.md`](./agent-handoff-queue.md) — queue semantics, queue entry shape, return contract
- [`candidate-writes-and-canon-gate.md`](./candidate-writes-and-canon-gate.md) — candidate write path, Canon Gate, commissioning
- [`substrate.md`](./substrate.md) — Postgres, Qdrant, first-party graph engine, substrate boundaries
- [`audit-and-replay.md`](./audit-and-replay.md) — append-only audit chain, replay determinism, envelope semantics
- [`identity-and-security.md`](./identity-and-security.md) — principal identity, scoped capabilities, tenant authorization, fail-closed denials, secrets hygiene
- [`human-ownership.md`](./human-ownership.md) — review-authority controls, commissioning, rollback, override
- [`cloud-portable-shape.md`](./cloud-portable-shape.md) — local-first execution, cloud-portable target
- [`glossary.md`](./glossary.md) — every architecture term defined

---

## Why the boundary between control plane and implementation plane matters

The previous shape of the project had the coordination summary repository carrying implementation payload: full proof trees, research dumps, generated runtime output, build artifacts, target-repo documentation. The coordination summary PR grew into an oversized everything-branch where governance and implementation competed for the same surface.

The architecture now enforces separation:

- The control plane carries scope, status, summaries, links, verdicts — everything a reviewer needs for governance and traceability, none of the heavy payload.
- The implementation plane carries the heavy payload — code, proofs, research, runtime evidence — where it can be reviewed in depth without polluting the control surface.

The handoff queue is the bridge: it dispatches scope from control to implementation and routes verdicts and returns back. The runner is the executor; the state machine is the gatekeeper.

This separation lets the control plane stay readable as the system scales. A reviewer can read a coordination summary PR and know what merged, when, against what verdict, with what evidence pointer — without scrolling through hundreds of unrelated implementation files.

---

## Why the candidate / canon split matters

Agent-produced memory is not automatically trustworthy. Agents can be wrong. Agents can hallucinate. Agents can be tricked. Agents can write something that is locally consistent but globally incorrect.

The substrate therefore separates candidate writes from commissioned canon:

- A **candidate** is a record an agent has produced with full provenance — principal, source, work package, policy version, evidence, redaction state, projections — but it is not yet trusted state.
- **Canon** is the commissioned, accepted state that downstream agents and humans can rely on.
- The **Canon Gate** is the policy boundary that decides whether a candidate may become canon. It fails closed when identity is missing, scope is wrong, evidence is insufficient, redaction fails, replay is detected, tenant boundaries are unclear, policy versions do not match, local-model confidence is insufficient, or human review is required.

Local models and evaluators can score, classify, compare, summarize, and explain candidates. They can recommend canon promotion. They do not get to silently promote. The human or review-authority decision is the final gate.

Detailed treatment lives in [`candidate-writes-and-canon-gate.md`](./candidate-writes-and-canon-gate.md).

---

## Why human ownership is first-class

The substrate is not designed to replace humans with agents. It is designed to make humans faster and more accurate without pretending humans are optional.

Agents prepare the work, surface context, check consistency, draft artifacts, run proofs, and write candidates. Humans decide, approve, correct, escalate, and own the outcome.

Human ownership shows up in five places:

1. **Work-package authorship.** Humans author the work-package spec. The spec defines scope, owned surfaces, forbidden surfaces, expected evidence tier, validation commands, and the stop gate.
2. **Scope confirmation review.** Humans (or the review authority) review the scope confirmation before issuing a review-gate go. This prevents wasted execution on a misunderstood scope.
3. **Review verdict.** Humans (or the review authority) issue the verdict on implementation PRs and coordination summary PRs. Verdict is accepted, revision required, or blocked.
4. **Canon commissioning.** Humans (or the review authority) approve canon commissioning. Local models can recommend; they do not commission silently.
5. **Override and rollback.** Humans can override and roll back. Override events are audit-logged with the principal, the reason, and the prior state.

Detailed treatment lives in [`human-ownership.md`](./human-ownership.md).

---

## Why the local-first, cloud-portable shape matters

The substrate runs locally first because:

- The operator (Ariel) needs to use the system on their own machine.
- Local-first execution lets the substrate develop without depending on cloud provisioning, identity providers, or remote API surfaces.
- Local-first execution makes the audit trail trivially inspectable: every record, every envelope, every commit is on the operator's filesystem.

But local-first is not local-only. The architecture maps to cloud execution without rewriting the operating model. The same state machine, the same handoff queue, the same substrate boundaries, the same Canon Gate. What changes at the cloud boundary is hosting, scaling, tenant management, and identity-provider integration — not the operating model.

Detailed treatment lives in [`cloud-portable-shape.md`](./cloud-portable-shape.md).

---

## How to read the rest of the architecture docs

| If you want to understand... | Read |
| --- | --- |
| The lifecycle of a single work package, end-to-end | [`state-machine.md`](./state-machine.md) |
| How agents are triggered | [`runner-modes.md`](./runner-modes.md) and [`agent-handoff-queue.md`](./agent-handoff-queue.md) |
| How agent-produced memory becomes canon | [`candidate-writes-and-canon-gate.md`](./candidate-writes-and-canon-gate.md) |
| The data plane | [`substrate.md`](./substrate.md) |
| How audit and replay work | [`audit-and-replay.md`](./audit-and-replay.md) |
| Security model | [`identity-and-security.md`](./identity-and-security.md) |
| Human-in-the-loop semantics | [`human-ownership.md`](./human-ownership.md) |
| Cloud portability | [`cloud-portable-shape.md`](./cloud-portable-shape.md) |
| Term definitions | [`glossary.md`](./glossary.md) |

For a reviewer who wants to read a specific PR or artifact rather than the whole architecture, see [`docs/reviewer-guide/`](../reviewer-guide/).
