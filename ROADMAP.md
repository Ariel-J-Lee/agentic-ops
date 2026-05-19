# ROADMAP

## What v1 ships

- A pattern reference for governed multi-agent engineering delivery.
- The v1 framing documents under `docs/`: `docs/architecture.md`, `docs/operating-model.md`, `docs/lifecycle-and-state.md`, `docs/vocabulary.md`, `docs/private-vs-public.md`.
- The long-form architecture expansion under `docs/architecture/`: overview, state machine, runner modes, handoff queue, candidate writes and Canon Gate, substrate, audit and replay, identity and security, human ownership, cloud-portable shape, glossary.
- Professional Mermaid diagram sources under `docs/diagrams/` used across the architecture documents.
- Four reusable templates under `templates/`: work package, handoff message, return artifact, review response.
- One synthetic end-to-end walkthrough under `examples/oss-library-maintenance/`.
- Apache-2.0 license.
- Repository description and topics applied.
- Branch protection at v1: at least one approving review on PRs to `main` plus linear history. **No status-check requirement at v1**, because the v1 shell ships no `.github/workflows/`. Status-check enforcement is added when the CI workflow lands at v1.1+.

## What v1 explicitly does NOT claim

- Not the exact internal operating system used in any private work. The architecture documents describe the pattern; they are not a snapshot of any real run-state.
- Not a deployed platform or runtime; no customer deployment.
- Not a managed service or proprietary SaaS.
- Not a generalized multi-tenant agent platform.
- Not a workshop, training course, adoption field-kit, or facilitator artifact.
- Not a flagship proof repository; no captured-run evidence ships here.
- No claim of any specific tooling vendor or commercial integration.
- **No claim that cloud deployment has been performed or proven.** The cloud-portable architecture documented under [`docs/architecture/cloud-portable-shape.md`](./docs/architecture/cloud-portable-shape.md) describes the design commitment to a cloud-portable shape, not any actual deployment.
- **No claim of real-provider-live autonomous dispatch.** The runner-mode promotion ladder (DryRun → Shadow → Canary → Live) is documented as a discipline; this repository does not assert that any real adopter has reached Live mode against real provider endpoints.
- **No claim of full local-model commissioning.** The local-model layer is documented as a recommendation surface, not as an autonomous canon-promoting component. Canon promotion always belongs behind the Canon Gate and the accepted human review path.
- **No claim of production substrate operation.** The substrate is documented as an architecture target; production-grade operation requires merged accepted evidence outside the scope of this pattern reference.
- **No claim of broad live autonomous local-use.** Bounded local-use authorization is a path that requires its own validation gate; the architecture documents describe the discipline but do not authorize broad live autonomous operation.

## v1.1+ candidates (visible-but-not-shipped, not silently dropped)

| Element | Type | Release condition |
|---|---|---|
| Second synthetic walkthrough in a different domain | Documentation | Adopter feedback shows the pattern needs more illustrative coverage |
| Vocabulary-extension guide for adopters | Documentation | Adopter feedback shows specific extension classes are recurring |
| Workflow-pattern failure-mode catalog | Documentation | Adopter-feedback-driven; documents recurring pattern misuses (e.g., scope confirmation skipped, execution PR opened with banned vocabulary, review verdict missing) |
| Public CI workflow (`license-check` + `link-rot-check`) | CI | When the shell extends and CI utility crosses the bar; status-check enforcement on `main` branch protection lands together with the workflow |
| Adopter case studies | Documentation | Community contribution policy settles; never sourced from any operator's private engineering history |
| Optional `Makefile` invocation that emits a deterministic example handoff trace | Tooling | A recruiter-clickable demo target lands only if it does not pull this repo across the no-executable-scripts line |

## v1 explicit non-goals

The repository at v1 must not pursue any of the following:

1. Executable orchestration. No `src/`, `tests/`, `Makefile`, or runnable code.
2. CI workflow. v1 ships no `.github/workflows/`; status-check enforcement is paired with CI presence.
3. Dependency manifests (`pyproject.toml`, `requirements.txt`, etc.). No runtime dependencies.
4. Customer deployment claims; production deployment claims; multi-tenant platform claims.
5. Workshop / training / adoption field-kit content.
6. Direct quotation, paraphrase, or diagram lift from any private input.
7. Real work-package content, handoff message content, return artifact content, or review response content from any operator's private coordination repository.
8. Hard cross-links to specific captured-run identifiers in the three flagship repositories.
9. Any vocabulary that exports an internal control-plane lexicon.
10. Cloud-deployment claims, real-provider-live autonomous-dispatch claims, full-local-model-commissioning claims, or production-substrate-operation claims.

## Open decisions

| ID | Decision | Status |
|---|---|---|
| Q1 | Whether to ship a second synthetic walkthrough at v1.1 | open — adopter-feedback-driven |
| Q2 | Whether to ship a `Makefile` invocation that emits a deterministic handoff trace | open — depends on whether the demo target stays inside the no-executable-scripts line |
| Q3 | Whether to accept community-contributed adopter case studies | open — contribution policy is a v1.1+ concern |
| Q4 | Whether to extend the vocabulary translation table beyond the v1 baseline | open — depends on adopter feedback |
| Q5 | When to add the public CI workflow | open — CI presence is paired with status-check enforcement on `main` |
