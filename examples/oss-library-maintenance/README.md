# Synthetic walkthrough — open-source library maintenance

This directory illustrates one complete cycle through the pattern, applied to a synthetic public-safe scenario: an open-source library maintainer needs to deprecate a public API function and ship a migration guide.

The scenario is fictional. There is no real library, no real maintainer, and no real engagement history. The walkthrough exists to make the lifecycle states inspectable end-to-end.

## Scenario

An open-source library called `examplelib` exposes a public API function `legacy_format()` that has been documented as legacy for two release cycles. The library's maintainers have decided to formalize the deprecation: emit a deprecation warning at runtime, document the replacement, and publish a migration guide.

## Roles in this walkthrough

| Role | Worker (illustrative) |
|---|---|
| Planning role | Authors the work package below. |
| Build role | Adds the deprecation warning, updates the changelog, drafts the migration guide. |
| Publication role | (Not used in this walkthrough; the deliverable does not require a separate publication-surface PR.) |
| Review role | Reviews scope, then reviews the execution PR, then accepts. |

## Files in this walkthrough

| File | Lifecycle stage |
|---|---|
| [`01-work-package.md`](./01-work-package.md) | The planning role's work package, which initiates the lifecycle in the `ASSIGNED` state. |
| [`02-handoff-message.md`](./02-handoff-message.md) | The handoff-queue entry that dispatches the work package to the build role and requests scope confirmation. |
| [`03-return-artifact.md`](./03-return-artifact.md) | The build role's return artifact, authored after the deliverable lands and the execution PR is opened. |
| [`04-review-response.md`](./04-review-response.md) | The review role's verdict on the execution PR (`accepted`), which merges the deliverable. |

The four files together demonstrate the full lifecycle: `ASSIGNED` → `SCOPE_CONFIRMED` → `EXECUTING` → `REVIEW_REQUESTED` → `MERGED` → `RECORDED`.

## How to read the walkthrough

Read the files in order. Each file is a complete artifact (not a transcript); together they span one full lifecycle.

The walkthrough does not describe the operator's tooling, infrastructure, or organization. It describes the pattern's shape, applied to a scenario any reader can verify against the [`docs/`](../../docs/) documentation.
