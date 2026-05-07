# Handoff Message Template

> Template for a single entry in the handoff queue. Copy this file, replace placeholder values, and append the filled-out version to the queue (or equivalent surface in your coordination repository) at dispatch time.

## Worker name (or role)

The named worker or role taking on the work package.

## Message key

A unique stable identifier for this handoff. Convention: `<YYYY-MM-DD>_<work-package-slug>`.

## Coordination repository

The repository name (and optionally the URL) that hosts the work-package file and the review branch this lifecycle targets.

## Review branch

The branch in the coordination repository that the eventual execution PR will target.

## Transport reference

The path to the work-package file inside the coordination repository (e.g., `work-packages/WP-NN-slug.md`).

## Status

One of:

- `scope_confirmation_requested` — initial dispatch; worker is expected to acknowledge scope before execution.
- `go_issued` — review role has accepted the scope confirmation; worker may execute.
- `revision_required` — review role has returned the artifact for revision; worker fixes and re-requests review.
- `review_requested` — worker has opened the execution PR and posted the review request.
- `accepted` — review role has accepted the execution PR; merge proceeds.
- `merged` — execution PR is merged into the review branch.
- `recorded` — return artifact is on the merged trunk; lifecycle complete.
- `held` — lifecycle is paused for an external reason.
- `superseded` — a different work package replaces this one; lifecycle terminates.

## Return contract

What the worker must return at the current state. For `scope_confirmation_requested`, the return is a scope-acknowledgment reply. For `go_issued`, the return is the eventual execution PR plus a return artifact. The contract is what the worker is on the hook for at this state.

## Expected reply path

The path or location where the worker's reply should land (e.g., a reply file in the queue, a PR comment, a dedicated reply directory).

## Direction

Free-form prose from the dispatcher: locked defaults, scope-boundary list, sequencing notes, anything the worker should know before they begin. Keep this section short; the work-package file carries the full scope.
