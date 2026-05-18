# Private vs public

The pattern is designed to live on two surfaces: an organization's internal coordination repository (private) and an organization's public-facing repositories (public). This document names the discipline that keeps the boundary clean.

## Section 1 — What stays private

An adopter's private coordination repository carries:

- **Real work-package content.** The actual scopes of in-flight work, including any references to specific employer or customer context.
- **Real handoff messages.** The actual dispatch and return entries in the handoff queue.
- **Real return artifacts.** The actual worker outputs, including any internal references the workers needed to deliver.
- **Real review responses.** The actual verdicts, findings, and required-next-actions records.
- **The role registry binding.** The actual mapping of people or worker identifiers to roles.
- **Internal vocabulary.** Whatever lexicon the organization uses internally — including names that match private products, internal codenames, or specific infrastructure references.
- **Cross-references to private engagements.** Customer names, contract identifiers, employer-specific projects, internal architecture identifiers.

These artifacts are the organization's run-state. They are operationally real. They contain content that is appropriate for the coordination repository's audience but not for a public audience.

## Section 2 — What goes public

An adopter's public repository (this one is an example) carries:

- **Re-derived templates.** The structural shape of the work-package, handoff-message, return-artifact, and review-response templates, with all employer-context references stripped.
- **Re-derived documentation.** Architecture, operating-model, lifecycle, and vocabulary documents that describe the pattern abstractly.
- **A synthetic worked walkthrough.** One end-to-end example using a public-safe synthetic scenario (in this repository: a fictional open-source library maintenance scenario). The walkthrough demonstrates the pattern; it is not a snapshot of any real cycle.
- **Public-engineering vocabulary.** Plain language that does not export the organization's internal lexicon.
- **A separation discipline document.** This file.

## Section 3 — Rule of thumb

The private repository is the organization's actual run-state — a working system with real assignments, real reviews, and real merged history.

The public repository is a **pattern reference** that demonstrates the workflow shape without claiming to BE the run-state. The synthetic walkthrough shows the pattern; it is not a snapshot of any real cycle.

If an artifact is a snapshot of any real cycle, it belongs in the private repository, not the public one.

## Section 4 — Translation pattern

For each artifact class that exists in the private coordination repository and has a public-side analog in a public pattern reference, the adopter's publication role applies this five-step pattern:

1. **Read the structural shape** of the private artifact (frontmatter sections, ordering, validation rules).
2. **Re-derive the shape** into the public template, applying the vocabulary translations from [`vocabulary.md`](./vocabulary.md).
3. **Strip every employer-context reference**, every internal codename, every specific role-name binding.
4. **Write the public template** in third-person, present-tense, generic language.
5. **Never carry forward the actual content** of any private artifact into the public template. Only the structural shape transfers.

For a synthetic walkthrough that illustrates the pattern:

1. **Re-derive the shape** into a fictional public-safe scenario whose domain does not match the operator's real engagement history.
2. **Author the walkthrough** with synthetic content only.
3. **Verify** that no real employer, customer, or engagement is referenced anywhere — explicitly or implicitly.
4. **Verify** that the walkthrough demonstrates each lifecycle state without exposing internal vocabulary.

## Section 5 — Review role responsibility for separation discipline

The review role applies the separation discipline at execution-PR review time and at publication-PR review time:

1. Verifies that the public-side commit contains no real work-package, message, return, or review-response content from any private repository.
2. Verifies that the public-side commit's vocabulary matches the canonical terms in [`vocabulary.md`](./vocabulary.md).
3. Verifies that any synthetic walkthrough's domain does not match the operator's real engagement history.
4. Verifies that the public-side commit makes no claim that the public artifact IS the operator's private run-state.

The separation discipline is not optional. It is a release gate.
