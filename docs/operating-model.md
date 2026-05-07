# Operating model

The pattern uses four roles. Each role has a defined scope, a set of inputs it accepts, and a set of outputs it produces. The roles are not job titles; one person may take multiple roles, and multiple workers may share a role across different work packages.

## The four roles

| Role | Scope | Handoffs into | Handoffs out |
|---|---|---|---|
| **Planning role** | Authors plans, scopes work packages, defines validation criteria, authors the work-package files that the build and publication roles execute against. | Work-package draft is reviewed by the review role at scope confirmation. | Build role (handoff message dispatching the work package). |
| **Build role** | Executes work packages; produces runnable artifacts (code, tests, fixtures); opens execution PRs against the coordination repository. | Scope confirmation reviewed by the review role; execution PR reviewed by the review role at PR-open. | Publication role (handoff for any public-surface state-change copy). Or directly to the merged trunk if the work has no public-surface component. |
| **Publication role** | Authors public-surface state-change copy (READMEs, docs, descriptions, topics); runs publication-hygiene checks; opens public PRs against branch-protected `main`. | Publication PR reviewed by the review role at PR-open. | Merged trunk (after acceptance). |
| **Review role** | Reviews scope confirmations, execution PRs, and publication PRs; issues `go_issued`, `revision_required`, or `accepted` verdicts; records merged state. | (terminal in the lifecycle) | Merged trunk; handoff queue (return recorded). |

## Discipline rules

The pattern carries a small set of rules that hold across every work package:

1. **Scope confirmation before go.** No work package starts execution before the worker has acknowledged scope and the review role has issued `go_issued`. This prevents wasted execution against a misunderstood scope.
2. **Final-gate refresh before each review request.** Before posting a review request, the worker re-fetches the coordination repository's review branch and confirms the worker tree is not behind. If it is, the worker rebases (or applies the equivalent merge strategy) before requesting review. This prevents review against stale state.
3. **One work package per worker tree.** A worker tree handles one work package at a time. New work gets a new tree. This prevents cross-contamination of in-flight work.
4. **Banned-vocabulary scan before each public-surface push.** When the publication role writes content for a public-surface artifact, the content is scanned for forbidden vocabulary before push. The forbidden-vocabulary list lives in [`vocabulary.md`](./vocabulary.md). Zero hits are required.
5. **Review verdict before merge.** No execution PR or publication PR merges without a recorded review-role verdict of `accepted`. The verdict is the merge gate.
6. **Return recorded after merge.** After merge, the work package's lifecycle completes with a return-recorded entry in the handoff queue. This makes the work auditable and lets downstream work depend on the merged state.

## Role-to-tool mapping (descriptive only)

The pattern does not commit to specific tools. Common implementations of each role:

- **Planning role**: a human engineer authoring markdown work-package files, or a planning-aware language-model worker.
- **Build role**: a human engineer or a build-aware language-model worker producing code and tests.
- **Publication role**: a human engineer or a publication-aware language-model worker producing public-surface copy.
- **Review role**: a human reviewer or a review-aware language-model worker checking against the validation criteria documented in the work package.

Adopters choose their own tooling. The pattern's commitment is to the four-role separation, not to any specific tool.

## What this document does NOT specify

- Concrete role-to-person assignments. Adopters bind people to roles in their own coordination repository.
- Concrete review SLAs. The pattern says review happens at two checkpoints; how fast review happens is an adopter-policy concern.
- Concrete worker-tree implementation (Git worktrees vs separate clones vs containerized branches). The pattern requires isolation; adopters pick the isolation mechanism.
