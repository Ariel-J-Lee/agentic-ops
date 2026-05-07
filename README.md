# agentic-ops

A pattern reference for governed multi-agent engineering delivery: scoped work packages, handoff queues, isolated execution trees, review checkpoints, and durable merged state.

## Status

This repository ships the pattern reference: documentation, templates, and one synthetic worked walkthrough. Executable orchestration is not in scope at v1.

## What this repo IS

- A **pattern reference** for a governed multi-agent engineering-delivery workflow.
- Documentation (architecture, operating model, lifecycle, vocabulary, private-vs-public separation) plus four reusable templates plus one synthetic end-to-end walkthrough.
- A supporting repository in a four-repo portfolio. The three flagship repositories named under [Adjacent repositories](#adjacent-repositories) carry their own technical depth.

## What this repo is NOT

- Not the exact internal operating system used in any private work. The repo is a public-safe re-derivation of the pattern, not a snapshot of any real run-state.
- Not a deployed platform or runtime. No customer deployment claim.
- Not a managed service or proprietary SaaS.
- Not a generalized multi-tenant agent platform.
- Not a workshop, training course, adoption field-kit, or facilitator artifact.
- Not a flagship proof repository with captured-run evidence.

## Repository shape

| Path | Purpose today |
|---|---|
| [`docs/architecture.md`](./docs/architecture.md) | The seven-component workflow model and lifecycle diagram. |
| [`docs/operating-model.md`](./docs/operating-model.md) | The four-role table, scopes, and handoff rules. |
| [`docs/lifecycle-and-state.md`](./docs/lifecycle-and-state.md) | The state-transition graph and per-state required artifacts. |
| [`docs/vocabulary.md`](./docs/vocabulary.md) | Vocabulary used across the pattern, plus extension guidance for adopters. |
| [`docs/private-vs-public.md`](./docs/private-vs-public.md) | What stays in an adopter's coordination repository vs what becomes adopter-public. |
| [`templates/work-package-template.md`](./templates/work-package-template.md) | A bounded unit-of-work template with the eight required sections. |
| [`templates/handoff-message-template.md`](./templates/handoff-message-template.md) | The handoff-queue message shape. |
| [`templates/return-artifact-template.md`](./templates/return-artifact-template.md) | The worker return-artifact shape. |
| [`templates/review-response-template.md`](./templates/review-response-template.md) | The review-response shape and verdict vocabulary. |
| [`examples/oss-library-maintenance/`](./examples/oss-library-maintenance/) | One synthetic end-to-end walkthrough applying the pattern to a fictional open-source library maintenance scenario. |
| [`ROADMAP.md`](./ROADMAP.md) | What v1 ships, what does NOT ship at v1, and v1.1+ candidates. |

## Reproduce

There is nothing to run. To use the pattern: read [`docs/operating-model.md`](./docs/operating-model.md) and [`docs/lifecycle-and-state.md`](./docs/lifecycle-and-state.md), then walk through [`examples/oss-library-maintenance/`](./examples/oss-library-maintenance/) for a complete one-cycle illustration.

## License

[Apache-2.0](./LICENSE).

## Adjacent repositories

The three sibling canonical repositories are out-of-scope here. Cross-references are descriptive only; this repository does not import or deploy them.

- [`production-rag-eval-harness`](https://github.com/Ariel-J-Lee/production-rag-eval-harness) — retrieval-quality evaluation (the home for retrieval implementation depth).
- [`agent-runtime-observability`](https://github.com/Ariel-J-Lee/agent-runtime-observability) — governed agent runtime (the home for agent-runtime implementation depth).
- [`aws-bedrock-iac-reference`](https://github.com/Ariel-J-Lee/aws-bedrock-iac-reference) — AWS / Bedrock infrastructure-as-code reference (the home for cloud-side architecture depth).
