# WORK_PACKAGE-01 - examplelib-legacy-format-deprecation

## Owner role

Planning role.

## Intent

`examplelib` exposes a public API function `legacy_format()` that has been documented as legacy for two release cycles. The maintainers have decided to formalize the deprecation in this release: emit a `DeprecationWarning` at runtime when the function is called, document the replacement function in the docstring, add a changelog entry naming the deprecation, and ship a short migration guide. After this work package merges, downstream users of `examplelib` get an inline notice plus a documented migration path.

## Owned surface

### Read

- `examplelib/__init__.py`
- `examplelib/format.py`
- `CHANGELOG.md`
- `docs/migrations.md` (if present; create if absent)

### Write

- `examplelib/format.py` — add the `DeprecationWarning` emission inside `legacy_format()`; update the function's docstring to name the replacement.
- `CHANGELOG.md` — add a new entry under the current unreleased section: `### Deprecated` with one bullet naming `legacy_format()` and the replacement.
- `docs/migrations.md` — add a new section `## legacy_format -> structured_format (vN.N)` with: one paragraph naming the deprecation, one code block showing the before-and-after call, and one paragraph naming the timeline (warning emitted now; removal in vN+2).

## Forbidden surface

- Do not remove `legacy_format()` from the public API. Removal is a separate work package in a future release.
- Do not modify any other function in `examplelib/format.py`.
- Do not modify the test suite's existing tests against `legacy_format()`.
- Do not change the package version. Version bumps live in the release work package.
- Do not edit unrelated documentation files.

## Deliverable

The build role returns:

- An execution PR against `examplelib`'s `main` branch from a worker-tree branch named `feature/legacy-format-deprecation`.
- The three file changes named under "Owned surface — Write."
- A return artifact at `work-packages/returns/WP-01-build-return.md` (path conventions per the adopter's coordination repository).

## Validation

The review role checks:

- The `DeprecationWarning` emission uses Python's `warnings` module with `category=DeprecationWarning` and a message that names the replacement function.
- The CHANGELOG entry uses the project's documented section conventions.
- The migration guide's before-and-after code block is runnable as documented.
- The test suite still passes (existing tests should treat `DeprecationWarning` as expected, not as a test failure).
- No other functions, tests, or documentation are modified.

## Stop gate

The build role stops after:

- The three file changes are committed.
- The return artifact is committed on the worker tree's branch.
- The execution PR is opened.
- The review-request comment is posted.

The build role does not merge, does not bump the version, does not author follow-up work packages, and does not edit any path outside the locked write set.
