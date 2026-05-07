# Return Artifact — WP-01 build role

## 1. Header

- Worker name (or role): Build role.
- Work-package id: `WP-01-examplelib-legacy-format-deprecation`.
- Worker tree path: `/tmp/example-work/examplelib-wp01` (illustrative).
- Branch name: `feature/legacy-format-deprecation`.
- Upstream base: `coordination/main` @ illustrative commit `abc123de` (the coordination repository's review-branch tip the worker tree last refreshed against).
- Evidence tier: code change with passing test suite + manual verification of the migration guide's before-and-after example.
- Lane: `examplelib-legacy-format-deprecation`.

## 2. Intent

`legacy_format()` now emits a `DeprecationWarning` at runtime and points callers at `structured_format`. The CHANGELOG records the deprecation under the current unreleased version's `### Deprecated` section. A new migration guide entry shows the before-and-after call and names the removal timeline (vN+2).

## 3. Public action executed

- Execution PR URL: `https://github.com/example-org/examplelib/pull/142` (illustrative).
- Head SHA: illustrative `5e6f7a8b`.
- File inventory: 3 files changed, +24 / −2.
- Verification: ran `pytest` after the change; all tests pass. Ran `python -W error::DeprecationWarning -c "from examplelib.format import legacy_format; legacy_format('x')"` to confirm the warning fires.

## 4. File inventory landed in scope

| File | Status | +/− |
|---|---|---|
| `examplelib/format.py` | modified | +9 / −1 |
| `CHANGELOG.md` | modified | +4 / −0 |
| `docs/migrations.md` | added | +11 / −0 |
| Total | 3 files | +24 / −1 |

## 5. Validation summary

| Validation rule | Result |
|---|---|
| `DeprecationWarning` emission uses `warnings.warn(..., category=DeprecationWarning)` | applied — verified by manual repro under `-W error::DeprecationWarning` |
| Warning message names the replacement | applied — message reads `legacy_format() is deprecated; use structured_format() instead.` |
| CHANGELOG section conventions honored | applied — entry under `## [Unreleased]` → `### Deprecated` |
| Migration guide before-and-after runnable | applied — both code blocks executed against the worker tree |
| Test suite still passes | applied — `pytest` reports all tests pass; existing tests against `legacy_format()` continue to pass under the `DeprecationWarning` filter convention already in `pytest.ini` |
| No other functions in `format.py` modified | applied — `git diff --stat` confirms only `legacy_format()` and its docstring changed |
| No other tests modified | applied — `tests/` directory untouched |
| No version bump | applied — `examplelib/__init__.py` `__version__` unchanged |

## 6. Forbidden-surface compliance

| Forbidden item | Compliance |
|---|---|
| No removal of `legacy_format()` from the public API | Confirmed — function still exported. |
| No modification of other functions in `examplelib/format.py` | Confirmed via `git diff --stat`. |
| No modification of existing tests | Confirmed — `tests/` untouched. |
| No version bump | Confirmed — `__version__` line unchanged. |
| No edits to unrelated documentation | Confirmed — only `CHANGELOG.md` and `docs/migrations.md` touched. |

## 7. Open questions for the review role

None. The handoff-message direction noted that the build role should surface a question if `pytest`'s warning markers needed updating; they did not.

## 8. Mapping back to the work-package's deliverable list

| Deliverable item | Where satisfied |
|---|---|
| Add `DeprecationWarning` emission to `legacy_format()` | §4 file inventory row 1; §5 validation rows 1 + 2. |
| Update `legacy_format()` docstring to name replacement | §4 file inventory row 1. |
| Add CHANGELOG entry under `### Deprecated` | §4 file inventory row 2; §5 validation row 3. |
| Add `docs/migrations.md` section | §4 file inventory row 3; §5 validation row 4. |
| Open the execution PR | §3 (PR URL). |
| Post the review-request comment | (posted on PR after this artifact lands.) |

## 9. Sources read

| Source | Why read |
|---|---|
| `WP-01-examplelib-legacy-format-deprecation.md` | scope, owned surface, forbidden surface, validation rules. |
| Handoff message `2026-05-07_examplelib-legacy-format-deprecation` | locked context. |
| `examplelib/format.py` | identify the exact function signature and existing docstring. |
| `CHANGELOG.md` | identify section conventions used in the project. |
| `pytest.ini` | confirm whether existing warning markers cover the new `DeprecationWarning`. |

## 10. Local config drift notes

- Worker tree git config: `user.email` and `user.name` set to the worker's own engineering identity; `commit.gpgsign = false` per the worker's local convention.
- No new dependencies installed.
- No environment variables changed beyond the worker tree's session.

## 11. Explicit non-actions

- No removal of `legacy_format()` from the public API.
- No modification of any other function in `examplelib/format.py`.
- No modification of any existing test.
- No version bump.
- No edits outside the locked write set of three files.
- No follow-up work packages authored.

## 12. Stop gate

Stops here. The execution PR is open. The review request is posted to the handoff queue. No merge by the build role; the review role's verdict is the merge gate. No follow-up work packages booked from this return artifact.
