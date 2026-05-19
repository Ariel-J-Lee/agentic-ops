# Audit and replay

The substrate's audit chain is append-only and replayable. This document describes the audit-event shape, replay semantics, and the rollback / supersession pattern that lets canon evolve without losing the audit trail.

---

## Why audit must be first-class

A substrate that lets agent-produced memory become canon needs an audit trail that is strong enough to defend the canon retrospectively. A reviewer should be able to ask, at any time:

- Who produced this candidate?
- Under which policy version?
- What evidence supported it?
- Who reviewed it?
- When did it become canon?
- Has it been superseded? By whom? Why?

A weak audit chain leaves these questions unanswerable. An auditor or a future reviewer ends up reconstructing the answer from chat fragments, partially overwritten files, and incomplete logs — which is exactly the failure mode the substrate exists to prevent.

The audit chain is therefore append-only, hash-linked where appropriate, and inspectable after failure or rollback.

---

## Audit event shape

Every substantive substrate operation emits an audit event with at minimum:

| Field | Purpose |
| --- | --- |
| Event identifier | A stable, deterministic identifier for the event |
| Event type | What kind of operation: candidate write, Canon Gate evaluation, commissioning, rollback, runner-state transition, policy update |
| Principal | Who triggered the event (agent identity, review-authority identity, or system) |
| Timestamp | When the event occurred |
| Subject reference | Which substrate record the event acts on (candidate envelope reference, commissioning envelope reference, runner queue-entry reference) |
| Prior state hash | The state of the subject before the event |
| Post state hash | The state of the subject after the event |
| Trigger artifact | The artifact that triggered the event (queue-entry artifact path, verdict file path, runner policy version) |
| Outcome | What happened: accepted, rejected, deferred, fail-closed, retried |
| Reason code | When applicable, a structured reason code (e.g., `EVIDENCE_INSUFFICIENT`, `POLICY_VERSION_STALE`) |
| Audit chain link | Hash of the prior audit event in the relevant chain |

The audit chain is a directed acyclic graph: most events link back to a prior event in the same lifecycle, and rollback events explicitly reference the commissioning they supersede.

---

## Audit event types

| Event type | When emitted |
| --- | --- |
| `CandidateWritten` | Agent writes a candidate envelope to the substrate |
| `CanonGateEvaluated` | The Canon Gate evaluates an envelope and emits accept / reject / defer |
| `CanonGateRejected` | Specifically when the Canon Gate fails closed with a reason code |
| `LocalModelEvaluated` | Local-model layer produces score / classification / recommendation |
| `ReviewQueueed` | A candidate enters the human review queue |
| `Commissioned` | The review authority issues an accept verdict; a commissioning envelope is written |
| `Rejected` | The review authority issues a reject verdict |
| `RolledBack` | A prior commissioning is reversed by a new rollback envelope |
| `Superseded` | A canon record is replaced by a newer canon record |
| `RunnerStateTransition` | The state machine transitions a queue entry from one state to another |
| `PolicyUpdated` | The substrate policy registry receives a new policy version |
| `PolicyVersionApplied` | A specific operation runs under a specific policy version (recorded for replay) |
| `OverrideApplied` | An override is invoked — what was overridden, by whom, why |
| `DryRunObserved` | A runner in DryRun mode simulates an operation without side effect |

Each event type has a stable schema. A future reviewer reading the audit chain can recognize event types and their fields without needing access to the source code that emitted them.

---

## Replay

The audit chain supports replay: given a starting state and a sequence of events, the substrate can deterministically reproduce the resulting state.

Replay is used in three contexts:

### Debugging

When canon looks unexpected, a reviewer can replay the audit chain to reproduce the path to the unexpected state. Replay surfaces the specific event that introduced the unexpected behavior — a misconfigured policy version, a missed Canon Gate check, an unreviewed commissioning, a rollback that didn't propagate.

### Recovery

When the substrate is rebuilt (rebuild from backup, restore after corruption, migrate to a new substrate version), replay reproduces canon from the audit chain. This is what makes the audit chain authoritative: canon is not just "what's in the table"; canon is "what the audit chain produces when replayed."

### Verification

A reviewer can replay a slice of the audit chain and check that it produces the canon state currently in the substrate. Drift between replay output and substrate state indicates either a missed event, an out-of-band write, or a substrate bug. All three are findings.

---

## Anti-replay

The audit chain also defends against replay attacks against the substrate: an attacker (or a buggy retry loop) submitting the same candidate envelope twice, or submitting an old envelope that has already been processed.

Anti-replay uses:

- **Provenance hash.** Every candidate envelope has a stable hash of its content + principal + policy version. A candidate write with a hash that already exists in the audit chain is rejected with `REPLAY_DETECTED`.
- **Monotonic policy version.** Operations must run under a current-or-future policy version. An operation that names a stale policy version is rejected with `POLICY_VERSION_STALE`.
- **Once-only commissioning.** A commissioning event references exactly one candidate envelope. A second commissioning attempt against the same candidate is rejected with `ALREADY_COMMISSIONED`.

Anti-replay is fail-closed. The audit chain refuses the duplicate; the reviewer can inspect the duplicate-attempt event and decide whether the original processing was correct or whether the retry was intended.

---

## Rollback and supersession

Canon is mutable, but only through explicit, audit-emitting events.

### Rollback

A rollback event explicitly reverses a prior commissioning. The rollback envelope carries:

- Reference to the commissioning being reversed
- The rollback principal (who triggered it)
- The rollback reason (correction, policy change, evidence retraction, audit finding)
- The rollback timestamp
- The replacement state (what canon looks like after)

The original commissioning envelope is not deleted. It is marked `superseded_by` the rollback envelope. A replay of the audit chain therefore reproduces: canon was X, then was committed; the commissioning was rolled back; canon became X' after.

### Supersession

A supersession is similar to a rollback but is a forward operation: a newer canon record replaces an older one, not because the older was wrong but because the newer is better. The older is marked `superseded_by` the newer; both remain in the chain.

Supersession is the normal pattern for evolving canon. Rollback is the corrective pattern. The audit chain treats them similarly because both must be inspectable.

---

## Override

There are cases where the review authority deliberately overrides the Canon Gate or the audit chain — for example, in an emergency, to commission a candidate that would otherwise fail a check, or to retire a canon record without going through standard rollback.

Override events are first-class in the audit chain:

| Override field | Purpose |
| --- | --- |
| Override principal | Who invoked the override (must be a review-authority principal) |
| Override target | What is being overridden (Canon Gate check, audit chain link, supersession rule) |
| Override reason | Why (must be structured; not a free-text justification) |
| Override scope | One-time / time-bounded / policy-version-bounded |
| Prior-state snapshot | The substrate state immediately before the override |
| Post-state snapshot | The substrate state immediately after |
| Audit-chain link | Override events link back to the standard chain |

Override is auditable and reviewable. A reviewer can ask "which overrides have been applied in the last 30 days?" and get a complete answer. The system does not allow silent overrides.

---

## Audit-chain storage

The audit chain is stored where it is most defensibly stored — currently, the chain lives in Postgres with append-only constraints and read-only views for inspection. Future moves (e.g., to a separate audit substrate, to an external attestation surface) are planned but not load-bearing for the current operating model.

Pointers to audit events are part of every substrate record. Canon records carry an `audit_chain_ref`; candidates carry a `provenance_hash`; commissioning envelopes link to their candidate and to their audit event.

---

## What audit and replay do not do

- They do not validate the semantic correctness of what was committed. (That requires evidence + human review.)
- They do not adjudicate whether an override was justified. (Overrides are audit-visible; the review authority is responsible for using them appropriately.)
- They do not prevent every replay attack class. (They prevent same-hash replays; novel-content replays of malicious candidates require Canon Gate + redaction + identity checks to catch.)
- They do not replace governance. (A reviewable audit chain plus a missing governance practice still allows bad commissioning; audit is necessary but not sufficient.)

Audit and replay make the system inspectable. They do not make it correct on their own.
