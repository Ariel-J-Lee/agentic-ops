# Substrate

The substrate is the durable memory and data plane for the agentic system. It is not a single store; it is three coordinated stores plus the local-model layer plus the Canon Gate, working together to support the candidate / canon distinction.

This document describes each substrate layer, what it owns, what it does not own, and how the layers compose.

---

## Substrate stack

```mermaid
flowchart TB
    runtime["Runtime: state machine + runner + agents"]

    subgraph substrate["Substrate stack"]
        pg["Postgres: transactional truth + review state"]
        qdrant["Qdrant: vector retrieval + semantic search"]
        graphEngine["First-party graph engine: typed nodes + edges + traversal"]
        modelLayer["Local model evaluator layer: scoring + classification + commissioning support"]
    end

    canonGate["Canon Gate: policy + redaction + provenance"]
    reviewQueue["Review queue: review-authority visible"]
    audit["Audit chain: append-only"]

    runtime --> pg
    runtime --> qdrant
    runtime --> graphEngine
    pg --> canonGate
    qdrant --> canonGate
    graphEngine --> canonGate
    canonGate --> reviewQueue
    canonGate --> audit
    pg --> audit
    qdrant --> audit
    graphEngine --> audit
    modelLayer --> reviewQueue
    pg --> modelLayer
    qdrant --> modelLayer
    graphEngine --> modelLayer

    style runtime fill:#172554,stroke:#60a5fa
    style pg fill:#312e81,stroke:#a5b4fc
    style qdrant fill:#312e81,stroke:#a5b4fc
    style graphEngine fill:#312e81,stroke:#a5b4fc
    style modelLayer fill:#312e81,stroke:#a5b4fc
    style canonGate fill:#3f1d1d,stroke:#f97316
    style reviewQueue fill:#3f1d1d,stroke:#f97316
    style audit fill:#123524,stroke:#22c55e
```

---

## Postgres: transactional truth

Postgres owns the substrate's transactional state. This is the source of truth for records that require consistency, atomicity, and audit-friendly semantics.

What lives in Postgres:

| Surface | Purpose |
| --- | --- |
| Candidate envelopes | The full envelope record for every candidate write, with principal, source, policy version, evidence pointers, redaction state, review state, and provenance hash |
| Commissioning envelopes | The acceptance record linking a candidate to a review verdict and updating canon |
| Run metadata | Records of agent runs: work package, runner mode, started-at, finished-at, exit status, audit-event pointers |
| Review state | The current review state for each candidate (`candidate`, `under_review`, `accepted`, `rejected`, `blocked`, `superseded`) |
| Policy versions | The substrate policy registry: which policy version was active when, what changed between versions |
| Audit pointers | Pointers to the append-only audit chain (the chain itself lives wherever it is most defensibly stored; Postgres carries the pointer) |
| Operator decisions | The review-authority verdicts and their timestamps |

Postgres uses `pgvector` for embeddings that need to live alongside transactional records (e.g., scoring vectors attached to candidates). The bulk semantic retrieval workload lives in Qdrant.

What Postgres does not own:

- Bulk vector search (Qdrant)
- Typed graph relationships and traversal (first-party graph engine)
- Long-form proof-tree artifacts (those live on the implementation repo's filesystem, with pointers in Postgres)

---

## Qdrant: semantic retrieval

Qdrant owns vector search and semantic retrieval over approved or candidate-indexed material.

What lives in Qdrant:

| Surface | Purpose |
| --- | --- |
| Approved-material index | Vector projections of canon records, scoped by tenant and policy version |
| Candidate index | Vector projections of candidate records, available for retrieval inside the review queue with explicit `candidate` review-state filter |
| Tenant filters | Every index entry carries a tenant identifier; retrieval queries are tenant-scoped |
| Policy-version filters | Every index entry carries the policy version under which it was generated; queries can require a minimum policy version |
| Version-aware embeddings | The embedding model and version are tracked per index entry to allow staged migration when embeddings change |

Qdrant queries are not unconstrained semantic search. They are tenant-scoped, policy-aware, review-state-aware searches. A query that does not specify a tenant defaults to the principal's authorized tenants.

What Qdrant does not own:

- Transactional truth (Postgres)
- Typed relationships (the graph engine)
- Canon promotion (the Canon Gate)

---

## First-party graph engine: typed relationships

The graph engine owns typed nodes, typed edges, audit-aware traversal, and policy-aware graph algorithms. It is a deliberate first-party build, not a dependency on a general graph database.

What lives in the graph engine:

| Surface | Purpose |
| --- | --- |
| Typed nodes and edges | Every node and edge carries a typed schema, provenance, policy metadata, and versioned identity |
| Traversal API | Bounded, policy-aware traversal that respects tenant, principal, visibility, review state, and canon / candidate boundaries |
| Audit chain integration | Graph mutations emit audit events that are linkable to the substrate audit chain; mutations are replayable |
| Algorithm catalog | A configurable suite of graph algorithms (catalog is currently being built out across multiple work packages) — shortest path, subgraph extraction with trace, cycle detection, and others |
| Fail-closed defaults | Expensive traversal, cross-tenant traversal, unreviewed candidate traversal, and stale-policy traversal fail closed |

The graph engine is implemented in Rust. Future algorithm and runtime boundaries can evaluate other languages when the work package authorizes it.

What the graph engine does not own:

- Vector search (Qdrant)
- Transactional acceptance state (Postgres)
- Canon promotion (the Canon Gate)
- Generic graph analytics that are not relevant to agentic workflows (the engine is workload-fit, not general-purpose)

---

## Local model and evaluator layer

The local-model layer is the substrate's evaluator. It does not own canon promotion; it supports the human review path.

What the local-model layer does:

| Capability | Purpose |
| --- | --- |
| Candidate scoring | Produces a confidence score for each candidate against its evidence |
| Classification | Buckets candidates into review-priority classes |
| Comparison | Compares candidates against existing canon, flagging agreement / disagreement / novel material |
| Summarization | Produces a human-readable summary of a candidate's substance and evidence for review |
| Disagreement detection | Flags when a candidate contradicts prior canon |
| Commissioning recommendation | Recommends accept / reject / defer / escalate to the human reviewer |

The local-model layer's outputs are part of the candidate envelope. A reviewer sees the score, classification, comparison, summary, and recommendation alongside the envelope. The reviewer issues the verdict; the local model does not.

---

## How the substrate layers compose

A typical candidate flow touches all four substrate layers:

1. The agent writes a candidate. The envelope lands in Postgres as the canonical record.
2. The candidate's semantic projection is indexed into Qdrant with `candidate` review-state filter.
3. The candidate's graph projection (if applicable) is staged into the graph engine with `candidate` provenance.
4. The local-model layer scores the candidate against its evidence, compares it to existing canon, and produces a recommendation.
5. The Canon Gate evaluates the envelope. Pass → review queue with all four projections + local-model output visible to the reviewer; fail → fail-closed reject with audit reason.
6. The reviewer issues a verdict. On accept, Postgres records the commissioning envelope; Qdrant updates the review-state filter on the relevant index entry; the graph engine promotes the staged projection to canon provenance; the audit chain records the commissioning event.

The substrate is not three loose data stores plus a model. It is a coordinated stack where each layer knows about the others' provenance, review state, and policy version.

---

## Substrate boundaries

The substrate has strict boundaries with the rest of the system:

| Boundary | Rule |
| --- | --- |
| Substrate ↔ implementation code | Implementation code writes candidates through the substrate API only; no direct table writes from agent code |
| Substrate ↔ public repo | Substrate contents never surface in the public repo unless the work package authorizes a sanitized reflection; the substrate is private |
| Substrate ↔ control plane | The control plane's coordination summary repository sees substrate state through pointers and verdicts; it does not carry substrate records directly |
| Substrate ↔ runner | The runner triggers substrate writes through the state machine; the runner does not write canon directly |
| Substrate ↔ local model | The local model reads substrate state through the local-model API; the local model does not promote canon |

These boundaries are what make the substrate auditable. Every write has a known caller, a known policy version, and a known principal.

---

## What the substrate does not solve

The substrate is the data plane. It does not solve:

- Whether a candidate's claim is true in the world (that requires evidence + human judgment)
- Whether the work package was well-scoped (that is the scope-confirmation reviewer's job)
- Whether the runner is in the correct mode (that is the runner-policy versioning)
- Whether the implementation code is correct (that is the implementation PR review)

The substrate's job is to make sure that every piece of memory has a known provenance, a known policy version, a known review state, and a fail-closed admission boundary. Quality of the memory is the responsibility of the agents that produce it and the humans who review it.
