# Handoff Message — WP-01 dispatch

## Worker name (or role)

Build role.

## Message key

`2026-05-07_examplelib-legacy-format-deprecation`

## Coordination repository

`example-org/examplelib-coordination` (illustrative).

## Review branch

`coordination/main`

## Transport reference

`work-packages/WP-01-examplelib-legacy-format-deprecation.md` (the work-package file in the coordination repository).

## Status

`scope_confirmation_requested`

## Return contract

The build role acknowledges scope by replying at the path under "Expected reply path" with: a confirmation of the owned surface, a confirmation of the forbidden surface, an explicit list of what the deliverable will produce, and any open questions for the review role before execution begins. The build role does NOT begin execution until the review role posts `go_issued`.

## Expected reply path

`work-packages/replies/WP-01-build-scope-acknowledgment.md`

## Direction

Locked context the build role should know before scope acknowledgment:

- The deprecation timeline is fixed: warning in this release, removal in vN+2. The build role does not propose alternatives.
- The replacement function (`structured_format`) is already in the public API and stable. The build role references it but does not modify it.
- The migration guide page is short by design: one paragraph + one code block + one timeline paragraph. The build role does not expand the page.
- The test suite uses `pytest`'s `filterwarnings` markers; the build role's changes should not require new markers, but if they do, the build role surfaces the question in the scope acknowledgment.

The work package's stop-gate is binding: stop at execution-PR open + review-request post. No version bump, no follow-up work packages, no edits outside the locked write set.
