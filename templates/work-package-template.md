# WORK_PACKAGE-`<NN>` - `<slug>`

> Template for a bounded unit of work. Copy this file, replace placeholder values, and commit the filled-out version into your coordination repository's `work-packages/` (or equivalent) directory before dispatch.

## Owner role

One of: planning role, build role, publication role.

(The role authoring the work package; usually the planning role for downstream build/publication work, or a build role for internal sub-tasks.)

## Intent

One paragraph explaining why this work package exists and what changes once it lands.

## Owned surface

### Read

List the files, directories, or external references the worker is expected to consult.

### Write

List the exact paths the worker is allowed to add, modify, or delete. The list is binding: nothing outside this list is touched in the deliverable.

## Forbidden surface

List the explicit non-targets — files, directories, or behaviors that the worker must not touch even if they appear adjacent to the deliverable. Examples:

- specific paths that are out of scope
- specific commands the worker must not run
- specific claims the deliverable must not make

## Deliverable

Describe what the worker returns:

- the exact path of the return artifact
- the exact deliverable (which file changes, which committed content, which behavior)
- the form of the deliverable (PR against a specific branch, in-place edit, new repository, etc.)

## Validation

Describe what the review role checks before accepting the deliverable. Examples:

- specific tests pass
- specific files match a documented schema
- specific banned-vocabulary scans return zero hits
- specific structural rules from the operating model are honored

## Stop gate

Describe when the worker stops. Most work packages stop after:

- the deliverable lands
- the return artifact is committed
- the execution PR is opened
- the review-request comment is posted

The stop-gate is the rule that prevents the worker from continuing past the lifecycle's review-checkpoint into adjacent work.

## Sources

(Optional) List the references the planning role consulted to author this work package. This is not a requirement for the worker; it is a transparency record.
