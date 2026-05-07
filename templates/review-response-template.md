# Review Response Template

> Template for a single review-role response to a scope confirmation, execution PR, or publication PR. Copy this file, replace placeholder values, and post the filled-out version as the review-role's verdict at the appropriate review checkpoint.

## Verdict

One of:

- `go_issued` — scope confirmation accepted; worker may proceed to execution.
- `revision_required` — the artifact needs changes before it can advance; required next actions are listed below.
- `accepted` — the execution PR or publication PR is ready to merge.
- `held` — the artifact is paused for an external reason; worker stops and waits for a fresh review verdict.
- `superseded` — a different work package replaces this one; lifecycle terminates here.

## Worker name (or role)

The worker (or role) the verdict is directed at.

## Work-package id

The work package this verdict applies to.

## Message key

The handoff-queue message key the verdict is responding to.

## Summary

One short paragraph stating what the verdict is and why.

## Findings

Numbered findings the review role identified during review. Each finding is concise and actionable. For `accepted` verdicts, the findings list is typically empty or names follow-up items for future work packages. For `revision_required`, the findings list explains what needs to change.

## Required next actions

For `go_issued`: any locked defaults the worker should apply during execution.

For `revision_required`: the specific changes the worker needs to make before re-requesting review.

For `accepted`: any merge-time considerations (e.g., "merge after sibling PR #X lands").

For `held`: the reason for the hold and what unblocks it.

For `superseded`: which work package replaces this one and what state-management hygiene applies.

## Locked defaults

Used only when the verdict is `go_issued`. List the locked decisions the worker applies verbatim during execution. Each entry has a clear rule the worker can verify at execution time.

## Stop gate

State the next gate. For `go_issued`: the worker proceeds to execution; the next gate is review at execution-PR open. For `revision_required`: the worker revises and re-requests review. For `accepted`: the merge proceeds; the next gate is the return-recorded entry in the handoff queue. For `held` and `superseded`: the lifecycle pauses or terminates here.
