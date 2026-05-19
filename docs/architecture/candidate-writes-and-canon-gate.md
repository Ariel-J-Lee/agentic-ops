# Candidate writes and the Canon Gate

The most consequential boundary in the substrate is the one between candidate state and commissioned canon. Agent-produced memory is not automatically trustworthy. The substrate makes that distinction first-class.

This document describes the candidate-write path, the Canon Gate policy boundary, the commissioning path, and the fail-closed semantics that prevent silent canon promotion.

---

## The write path

```mermaid
flowchart TB
    action["Agent action"]
    envelope["Candidate envelope: principal + provenance + policy version"]
    pg["Postgres: transactional record + review state"]
    qdrant["Qdrant: vector projection + semantic retrieval"]
    graphEngine["First-party graph engine: typed nodes + edges + traversal"]
    canonGate["Canon Gate: policy + redaction + anti-replay + evidence checks"]
    reject["Fail-closed reject with audit reason"]
    reviewQueue["Human review queue: review authority visible"]
    model["Local model evaluator: score + compare + explain"]
    approve["Accepted commissioning path"]
    canonState["Commissioned canon"]
    audit["Audit / replay trail"]

    action --> envelope
    envelope --> pg
    envelope --> qdrant
    envelope --> graphEngine
    pg --> canonGate
    qdrant --> canonGate
    graphEngine --> canonGate
    canonGate --> reject
    canonGate --> reviewQueue
    reviewQueue --> model
    model --> approve
    approve --> canonState
    reject --> audit
    reviewQueue --> audit
    approve --> audit

    style action fill:#172554,stroke:#60a5fa
    style envelope fill:#172554,stroke:#60a5fa
    style pg fill:#312e81,stroke:#a5b4fc
    style qdrant fill:#312e81,stroke:#a5b4fc
    style graphEngine fill:#312e81,stroke:#a5b4fc
    style canonGate fill:#3f1d1d,stroke:#f97316
    style reject fill:#3f1d1d,stroke:#f97316
    style reviewQueue fill:#3f1d1d,stroke:#f97316
    style model fill:#3f1d1d,stroke:#f97316
    style approve fill:#3f1d1d,stroke:#f97316
    style canonState fill:#123524,stroke:#22c55e
    style audit fill:#123524,stroke:#22c55e
```

---

## The candidate envelope

Every candidate write is wrapped in an envelope that carries everything a reviewer needs to evaluate the candidate without having to reconstruct context:

| Envelope field | What it carries |
| --- | --- |
| Principal | The agent identity that authored the candidate, including role and scoped capabilities |
| Source | The work package the agent was executing, plus pointers to inputs the agent consumed |
| Work package | The work-package identifier and version |
| Policy version | The substrate policy version under which the candidate was written. Used to check that the candidate is not stale relative to current canon policy. |
| Evidence | Pointers to proof artifacts (commands, logs, fixtures, captured outputs) supporting the candidate |
| Redaction state | Whether the candidate has been redacted for secrets / private identifiers / source-account terms, and which redaction rules applied |
| Graph projection | If the candidate has graph implications, the typed nodes and edges it would introduce |
| Vector projection | If the candidate is retrievable, its semantic projection for Qdrant |
| Review state | `candidate`, `under_review`, `accepted`, `rejected`, `blocked`, `superseded` |
| Provenance hash | Stable hash of the envelope used for replay and anti-replay checks |

The envelope is the unit of audit. A reviewer who wants to ask "where did this fact come from?" reads the envelope and gets a complete answer.

---

## The Canon Gate

The Canon Gate is the policy boundary between candidate state and commissioned canon. It fails closed on every uncertain case.

| Gate check | What it asks | Fail-closed reason |
| --- | --- | --- |
| Identity check | Is the principal present, scoped, and authorized for this candidate class? | `IDENTITY_MISSING`, `IDENTITY_OUT_OF_SCOPE` |
| Scope check | Does the candidate fall inside the work package's authorized write surface? | `SCOPE_MISMATCH` |
| Evidence check | Does the envelope carry evidence pointers sufficient for the claimed evidence tier? | `EVIDENCE_INSUFFICIENT` |
| Redaction check | Has redaction been applied? Did the redaction rules clear all required classes? | `REDACTION_FAILED`, `REDACTION_MISSING` |
| Anti-replay check | Has a candidate with this provenance hash already been processed? | `REPLAY_DETECTED` |
| Tenant check | Does the candidate respect tenant boundaries? Is the principal cleared for the tenant context? | `TENANT_BOUNDARY_VIOLATION` |
| Policy-version check | Does the candidate's policy version match the current canon policy version? | `POLICY_VERSION_STALE`, `POLICY_VERSION_UNKNOWN` |
| Local-model check | If the candidate class requires local-model confirmation, did the local model meet the confidence threshold? | `LOCAL_MODEL_CONFIDENCE_INSUFFICIENT` |
| Human-review check | If the candidate class requires human review, has the review verdict landed? | `HUMAN_REVIEW_REQUIRED` |

The Canon Gate is not a vibe check. Every gate check has a deterministic predicate, a specific fail-closed reason code, and an audit-event emission.

---

## Why fail-closed matters

A naive substrate could let candidates promote to canon by default unless something explicitly rejects them. That pattern fails in the agent context because:

- **Silent error promotion.** An agent that writes a hallucinated fact with no evidence pointer should not become canon by inaction. Default-allow promotes the hallucination.
- **Tenant leak.** An agent that writes a cross-tenant candidate should not become canon while the tenant check is being implemented. Default-allow leaks the violation.
- **Stale-policy drift.** An agent that wrote a candidate under an old policy version should not become canon when policy has changed. Default-allow drifts canon out from under the policy.

Fail-closed means: when in doubt, do not promote. The candidate sits in the review queue or is rejected with an audit reason. A human (or the review authority) decides whether to investigate or to update policy to allow the class.

---

## Local models in the commissioning path

Local models and evaluators have a defined seat at the candidate-to-canon table. They do not promote candidates silently; they help humans review.

| What local models do | What they do not do |
| --- | --- |
| Score candidates against evidence | Decide canon promotion |
| Compare candidates against existing canon | Override human judgment |
| Classify candidates into review-queue priority | Bypass the Canon Gate |
| Detect disagreement between candidates and prior canon | Promote on confidence alone |
| Summarize evidence for human review | Erase audit obligation |

The pattern is **model-assisted review, not model-owned truth**. A local model that scores a candidate at 0.99 confidence still requires the human review verdict to commission canon. The model's score is part of the envelope and part of the audit trail; it is not a substitute for the human decision.

---

## Commissioning path

A candidate becomes canon through a defined path:

1. The agent writes the candidate envelope into the substrate.
2. The Canon Gate evaluates the envelope. Pass → review queue; fail → reject with audit reason.
3. The local-model layer (if applicable for the candidate class) produces a score, comparison, classification, and recommendation.
4. The review queue surfaces the candidate to the human reviewer or review authority.
5. The reviewer issues a verdict: accept, reject, defer, escalate, or request rework.
6. On accept, the substrate writes the commissioning envelope referencing the candidate envelope and the verdict.
7. The candidate's review state transitions to `accepted`; canon is updated.

The commissioning envelope carries:

- The candidate envelope reference
- The reviewer principal
- The verdict
- The verdict timestamp
- The policy version active at commissioning
- The local-model evidence (if applicable)
- A commissioning hash linking it to the prior canon state

Canon is therefore replayable: a future reviewer can reconstruct every commissioning event from the audit chain and verify that the canon-as-of-time matches the expected commissioning sequence.

---

## Rollback

Canon is not immutable. The human reviewer can roll back a commissioning. Rollback is itself an event:

| Rollback field | What it carries |
| --- | --- |
| The rollback principal | Who triggered the rollback |
| The rolled-back commissioning reference | Which prior commissioning is being reversed |
| The rollback reason | Why (correction, policy change, evidence retraction, audit finding) |
| The rollback verdict timestamp | When |
| The replacement state | What canon looks like after the rollback |

Rollback is append-only — the original commissioning envelope is not deleted; a new rollback envelope is appended that supersedes it. This preserves the audit chain.

---

## What the Canon Gate does not do

The Canon Gate is a policy boundary, not a logic checker. It does not:

- Validate that a candidate's claim is true in the world. (That requires evidence + human judgment.)
- Re-run the agent's work. (That is the implementation PR's job.)
- Decide whether the work package was well-scoped. (That is the scope-confirmation reviewer's job.)
- Promote candidates that satisfy all checks. (Promotion still requires the human / review-authority verdict.)

The Canon Gate's job is to make sure that no candidate slips through into canon without satisfying the policy boundary. It is a fail-closed admission control, not a quality oracle.
