# Vocabulary

The pattern uses a deliberate, public-engineering-language vocabulary across documentation, templates, and the worked walkthrough. This file documents the canonical terms and the discipline that adopters apply when they extend the pattern.

## Section 1 — Canonical terms

| Term | Meaning | Used in |
|---|---|---|
| **work package** | A bounded unit of work with explicit scope, owned surface, deliverable, and stop gate. | [`templates/work-package-template.md`](../templates/work-package-template.md); [`docs/architecture.md`](./architecture.md). |
| **handoff queue** | The append-only surface where work packages are dispatched and worker returns are posted. Each entry has a status field and a return contract. | [`templates/handoff-message-template.md`](../templates/handoff-message-template.md); [`docs/architecture.md`](./architecture.md). |
| **isolated worker tree** | A separate Git worktree per work package, distinct from the coordination repository. The unit of in-flight execution. | [`docs/architecture.md`](./architecture.md). |
| **execution PR** | A pull request from the worker tree's branch into the coordination repository's review branch. One PR per work package's deliverable. | [`docs/architecture.md`](./architecture.md); [`docs/lifecycle-and-state.md`](./lifecycle-and-state.md). |
| **review checkpoint** | A point in the lifecycle where the review role inspects an artifact and issues a verdict. The pattern has two: at scope confirmation and at execution-PR open. | [`docs/architecture.md`](./architecture.md); [`docs/operating-model.md`](./operating-model.md). |
| **merged trunk** | The branch into which accepted execution PRs flow. The durable shared-state surface. | [`docs/architecture.md`](./architecture.md); [`docs/lifecycle-and-state.md`](./lifecycle-and-state.md). |
| **role registry** | The documented mapping from worker name to role. Four canonical roles: planning, build, publication, review. | [`docs/operating-model.md`](./operating-model.md). |
| **return artifact** | The worker's structured documentation of what landed in the execution PR, validation results, sources read, and stop gate. | [`templates/return-artifact-template.md`](../templates/return-artifact-template.md); [`docs/lifecycle-and-state.md`](./lifecycle-and-state.md). |
| **review response** | The review role's structured verdict on a scope confirmation, execution PR, or publication PR. | [`templates/review-response-template.md`](../templates/review-response-template.md). |
| **scope confirmation** | The worker's explicit confirmation that they have read the work package, understood owned and forbidden surfaces, and intend to deliver against the stated stop gate. Pre-execution gate. | [`docs/lifecycle-and-state.md`](./lifecycle-and-state.md). |
| **final-gate refresh** | The worker's pre-push step that re-fetches the coordination repository's review branch and confirms the worker tree is not behind. Prevents review against stale state. | [`docs/operating-model.md`](./operating-model.md). |
| **coordination repository** | The central repository where work packages live, where execution PRs target a review branch, and where the handoff queue is hosted. | [`docs/architecture.md`](./architecture.md). |
| **review branch** | The branch in the coordination repository that execution PRs target. The merge gate; once review-role accepted, the PR merges here. | [`docs/lifecycle-and-state.md`](./lifecycle-and-state.md). |

## Section 2 — Extension guidance for adopters

Adopters extending the pattern may rename roles, lifecycle states, and templates to fit their organization, with one rule:

**Renaming is documented inline in the adopter's coordination repository, not silently applied.**

The canonical terms above are this repository's example of the discipline. They are not a one-size-fits-all mandate. An adopter using a different industry's vocabulary may swap, for example, "work package" for a domain-specific equivalent — provided the adopter's vocabulary file documents the swap and the operating-model file uses the swapped term consistently.

The recommended approach is to keep the canonical terms unless an adopter has a specific reason to change them. Consistency across organizations using the pattern is a benefit; vocabulary fragmentation is a cost.

## Section 3 — Forbidden vocabulary

The pattern's public surface deliberately avoids the following classes of language. Adopters extending the pattern are expected to apply the same discipline.

- **Marketing superlatives.** Phrases like "audit-grade," "compliance-ready," "production-grade," "regulator-acceptable," "best-in-class," "state-of-the-art," "outperforms," "industry-leading." The pattern documents itself in plain engineering language; superlatives misrepresent what the pattern guarantees.
- **Tier-5+ outcome language.** Claims like "deployed in production at company X," "running for N months," "trained N engineers," "customers see Y outcome." These are claims the pattern cannot substantiate from a public artifact alone.
- **Reverse-identifiable outcome strings.** Specific dollar amounts, percentages, headcounts, system counts, or latency claims that could map back to a specific employer, customer, or private engagement.
- **Internal control-plane lexicon.** Vocabulary that exports a specific organization's coordination terminology onto a public surface without adapting it to public-engineering language. The translation discipline in [`docs/private-vs-public.md`](./private-vs-public.md) covers this in detail.
- **Workshop / training / adoption language.** This repository is a pattern reference, not a workshop curriculum. Phrases that imply delivered training or adoption outcomes are out of scope.

## Section 4 — Review role responsibility

The review role applies the vocabulary discipline at PR-review time:

1. Verifies that committed prose uses the canonical terms from Section 1 consistently.
2. Verifies that no Section 3 forbidden vocabulary appears in the diff.
3. Verifies that any newly introduced terms are documented in this file before they appear in other surfaces.
4. Verifies that adopter-specific renames (if applied) are documented in the adopter's coordination repository before they appear on a public surface.

The discipline is not a style guide. It is a publication gate.
