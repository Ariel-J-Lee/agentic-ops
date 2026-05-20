# Multi-Agent Architecture Reading Guide

This study guide is a public-safe reading path for **Agentic Architectural
Patterns for Building Multi-Agent Systems**. It does not reproduce the book,
copy diagrams, or summarize proprietary text. It records the chapters that are
most useful for understanding and extending the `agentic-ops` pattern: governed
multi-agent work, scoped execution, human review, durable state, auditability,
and agentic infrastructure.

The guide is intended for builders reading the book while studying this repo.
It answers a practical question: **which chapters matter most if the goal is to
build agentic systems that work like infrastructure instead of loose chat
assistants?**

## Reading Priority

### 1. Chapter 5 — Multi-Agent Coordination Patterns

Read this chapter first. It is the strongest match for the core operating model
in `agentic-ops`.

Focus areas:

- agent routing;
- supervisor-style orchestration;
- shared knowledge hubs;
- guarded capability trees;
- knowledge sharing;
- tool routing;
- consensus and conflict resolution;
- human escalation paths.

Why it matters:

`agentic-ops` depends on many agents working in parallel without sharing a
single uncontrolled scratchpad. The system needs scoped work packages,
authorized surfaces, coordination state, review gates, and clear escalation.
Coordination patterns give language for why the handoff queue, role registry,
state machine, and review authority exist.

What to compare against this repo:

- `docs/architecture/handoff-queue.md`
- `docs/architecture/state-machine.md`
- `docs/operating-model.md`
- `templates/work-package-template.md`

Study questions:

- Where does this repo use a supervisor pattern?
- Where does it intentionally avoid swarm-style autonomy?
- What should count as a shared knowledge hub versus accepted canon?
- Which coordination decisions belong to the system, and which belong to the
  human reviewer?

## 2. Chapter 6 — Explainability and Compliance Agentic Patterns

Read this chapter for the review, audit, and governance side of the pattern.

Focus areas:

- instruction fidelity;
- persistent instruction anchoring;
- shared epistemic memory;
- compliance and explainability patterns;
- reasoning trace boundaries.

Why it matters:

Agent work becomes dangerous when outputs are treated as truth without
traceability. In `agentic-ops`, agent output first becomes a candidate. It only
becomes accepted state through review, evidence, and the Canon Gate pattern.
This chapter gives useful language for why memory, instructions, and review
must be durable and inspectable.

What to compare against this repo:

- `docs/architecture/candidate-writes-and-canon-gate.md`
- `docs/architecture/audit-and-replay.md`
- `docs/architecture/human-ownership.md`
- `docs/architecture/identity-and-security.md`

Study questions:

- What should be persisted as evidence?
- What should be visible to reviewers?
- Which agent outputs are useful but still non-authoritative?
- How should instruction drift be detected before it becomes system drift?

## 3. Chapter 7 — Robustness and Fault Tolerance Patterns

Read this chapter for production behavior: failure, retry, isolation, defense,
timeouts, and trust.

Focus areas:

- watchdog timeout supervision;
- incremental checkpointing;
- causal dependency graphs;
- self-defense and mesh defense;
- execution-envelope isolation;
- rate-limited invocation;
- fallback handling;
- trust decay;
- canary testing.

Why it matters:

The `agentic-ops` pattern assumes agents will fail, drift, retry, hit limits,
produce stale artifacts, or try to act outside scope. The system is designed to
fail closed: a work package can stop, a runner can refuse, a candidate can stay
uncommissioned, and a reviewer can require revision.

What to compare against this repo:

- `docs/architecture/runner-modes.md`
- `docs/architecture/audit-and-replay.md`
- `docs/architecture/identity-and-security.md`
- `docs/lifecycle-and-state.md`

Study questions:

- What should the runner do when an agent stalls?
- What should be checkpointed before a retry?
- What should trigger a refusal instead of a repair attempt?
- How should the system know whether an agent remains trustworthy?

## 4. Chapter 8 — Human-Agent Interaction Patterns

Read this chapter for the human ownership model.

Focus areas:

- agent calls human;
- human delegates to agent;
- human calls agent;
- agent delegates to agent;
- escalation and handoff.

Why it matters:

The pattern is not trying to remove the human. It is trying to make human
decisions faster, better informed, and more accountable. Agents can prepare,
retrieve, compare, draft, validate, and surface risk. Humans still own judgment,
approval, escalation, and accountability.

What to compare against this repo:

- `docs/architecture/human-ownership.md`
- `docs/architecture/candidate-writes-and-canon-gate.md`
- `examples/oss-library-maintenance/README.md`

Study questions:

- Which decisions must remain human-owned?
- When should an agent ask for review?
- What should be automated versus augmented?
- What does a clean handoff look like?

## 5. Chapter 10 — System-Level Patterns for Production Readiness

Read this chapter when thinking about the full operating substrate.

Focus areas:

- production infrastructure;
- security boundaries;
- registries and discovery;
- event-driven behavior;
- system-level operational controls.

Why it matters:

This repo treats agents as infrastructure. That means identity, inventory,
capability bundles, audit trails, policy checks, runtime modes, and durable
state are not optional add-ons. They are the system.

What to compare against this repo:

- `docs/architecture/identity-and-security.md`
- `docs/architecture/substrate.md`
- `docs/architecture/cloud-portable-shape.md`
- `docs/architecture/overview.md`

Study questions:

- How should an organization know which agents are active?
- What should each agent be allowed to access?
- How should agent activity be audited?
- What should happen when an uncommissioned or shadow agent appears?

## 6. Chapter 11 — Advanced Adaptation: Building Agents That Learn

Read this chapter after the governance, robustness, and human-ownership
chapters.

Focus areas:

- self-improvement loops;
- custom evaluation metrics;
- adversarial testing and red teaming;
- cost and token management;
- business-value measurement.

Why it matters:

`agentic-ops` is not just about recording Markdown memory. The longer-term
architecture includes local evaluators, model-assisted review, candidate
scoring, disagreement handling, quality signals, and governed promotion into
canon. Learning loops are useful only when they are bounded by evidence,
review, and audit.

What to compare against this repo:

- `docs/architecture/candidate-writes-and-canon-gate.md`
- `docs/architecture/audit-and-replay.md`
- `docs/architecture/substrate.md`
- `docs/architecture/human-ownership.md`

Study questions:

- Which feedback should train behavior?
- Which feedback should only inform review?
- What metrics are needed before a candidate becomes trusted?
- How should cost and token use become part of system governance?

## 7. Chapter 12 — Practical Roadmap by Maturity Level

Read this chapter for sequencing and maturity framing.

Why it matters:

The repo distinguishes between current pattern-reference status and the larger
target architecture. A maturity roadmap helps keep the language honest: what is
implemented, what is proven, what is candidate design, and what remains outside
the current public artifact.

What to compare against this repo:

- `ROADMAP.md`
- `README.md`
- `docs/private-vs-public.md`
- `docs/architecture/overview.md`

Study questions:

- What is the minimum useful version of governed agent work?
- Which features require runtime proof before being claimed?
- What is the difference between pattern reference, local implementation, and
  enterprise deployment?

## 8. Chapters 13-15 — Loan Processing Case Study and Framework Comparison

Read these chapters for the finance workflow angle and the state-machine
comparison.

Priority:

- Chapter 14 first if you care about multi-agent workflow.
- Chapter 13 if you want the single-agent baseline.
- Chapter 15 if you want to compare framework abstractions and state-machine
  approaches.

Why it matters:

The finance/loan-processing case study is close to the kinds of high-stakes,
human-reviewed workflows this pattern is meant to support. The most valuable
lesson is not the specific framework. The valuable lesson is the shift from a
single agent to specialized roles, observable handoffs, state, tools, review,
and guardrails.

What to compare against this repo:

- `docs/architecture/state-machine.md`
- `docs/architecture/handoff-queue.md`
- `docs/architecture/human-ownership.md`
- `examples/oss-library-maintenance/README.md`

Study questions:

- What roles should be separated into different agents?
- Where should the state machine enforce transition rules?
- What evidence must exist before a decision moves forward?
- Which framework features are useful, and which should not define the
  architecture?

## Four-Chapter Fast Path

If you only read four chapters, read:

| Order | Chapter | Reason |
| --- | --- | --- |
| 1 | Chapter 5 | Multi-agent coordination maps to the handoff queue and role model. |
| 2 | Chapter 6 | Compliance and explainability map to review, memory, and Canon Gate. |
| 3 | Chapter 7 | Robustness maps to retry, isolation, audit, refusal, and safety. |
| 4 | Chapter 14 | Multi-agent loan processing maps to high-stakes team workflows. |

## How To Take Notes

Use this note shape so future work can turn reading into packet-ready design
input without leaking book content:

| Field | What to capture |
| --- | --- |
| Chapter / section | Chapter number and short section label |
| Pattern | Pattern name or concept in your own words |
| Relevance | Which `agentic-ops` component it informs |
| Design implication | What this might change or validate |
| Risk | What could be misapplied or overclaimed |
| Follow-up | Packet, doc, or implementation lane that should use it |

Good reading notes should say things like:

> This pattern supports a scoped handoff queue because it separates routing,
> execution, review, and escalation.

Bad reading notes copy paragraphs from the book or claim the repo implements a
pattern before there is evidence.

## Safe Source Boundary

This guide is intentionally lightweight. It names chapters, maps them to this
repo, and gives study questions. It does not contain book excerpts, copied
tables, copied diagrams, or implementation code from the source.

When a future packet uses the book as source material, cite it as a reference
with chapter/page pointers and paraphrased implications. Treat source-informed
ideas as candidate guidance until implementation, tests, and review prove them.
