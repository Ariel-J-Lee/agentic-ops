# Return Artifact Template

> Template for a worker's return artifact. The worker authors this file inside their isolated worker tree, commits it on the worker tree's branch, and the file is included in the execution PR. Copy this file, replace placeholder values, and commit the filled-out version when the deliverable is ready for review.

## 1. Header

- Worker name (or role).
- Work-package id.
- Worker tree path.
- Branch name.
- Upstream base (the review branch and the exact commit the worker tree last refreshed against).
- Evidence tier (the strength of evidence the deliverable can stand on; describe in plain language).
- Lane (the work package's slug).

## 2. Intent

One paragraph restating what the work package was for and what changes once this return lands.

## 3. Public action executed

If the deliverable involved a public-surface action (a public PR, a repo creation, a metadata change), describe the action here. Include:

- the public PR URL or repo URL
- the head SHA
- the file inventory landed
- any verification commands run after the action

If the deliverable is planning-only or coordination-side only, state explicitly: "no public action; planning-only return."

## 4. File inventory landed in scope

Table of files added, modified, or deleted in the deliverable, with line counts. Used by the review role to spot-check that the deliverable matches the work package's owned-write surface.

## 5. Validation summary

How the deliverable was validated against the work package's validation rules. One row per rule. Examples:

- "Banned-vocabulary regex scan returned zero hits."
- "All structural-shape tests pass."
- "Schema validator confirms the new file matches the documented contract."

## 6. Forbidden-surface compliance

Confirm that the deliverable did not touch any path or behavior named in the work package's forbidden-surface section. One row per forbidden item.

## 7. Open questions for the review role

If the worker noticed something during execution that the review role should consider — a deviation, a tradeoff, a request for clarification — surface it here. Each question carries a recommended default and a brief rationale.

## 8. Mapping back to the work package's deliverable list

Confirm that every numbered deliverable item in the work package is satisfied. One row per deliverable item, with a pointer to the section in this return artifact (or the file in the deliverable) that satisfies it.

## 9. Sources read

In order, with usage. Helps the review role audit the worker's research path.

## 10. Local config drift notes

Any local-only configuration changes made during execution (worker-tree git config, environment variables, locally installed dependencies). The review role checks these for drift sources.

## 11. Explicit non-actions

Restate every action the worker did NOT take, even if forbidden by the work package. Helps the review role confirm scope discipline.

## 12. Stop gate

State the stop condition. Confirm the worker has stopped per the work package's stop-gate rule.
