# Glossary

This glossary defines every architecture term used across the long-form architecture documents in this repository. Terms are organized by category. Vocabulary throughout is the canonical pattern vocabulary; adopters using different internal coordination words in their own private workflow translate to and from this canonical set in their own coordination repository.

---

## Lifecycle and operating-model terms

| Term | Definition |
| --- | --- |
| **Work package** | A bounded unit of work with explicit scope, owned read surface, owned write surface, forbidden surface, expected evidence tier, validation commands, stop gate, and expected return path. The contract that bounds an agent's behavior for a single lane. |
| **Handoff queue** | The append-only transport surface where work-package dispatch and worker returns are posted. Every entry has a status, an owner, and a return contract. |
| **Queue entry** | A single record in the handoff queue. Carries the project file, work-package spec, first-boot file, and accumulates reply and verdict artifacts over the lane's lifecycle. |
| **Scope confirmation** | The agent's explicit acknowledgement that it has read the work package, understood owned and forbidden surfaces, and intends to deliver against the stated stop gate. A pre-execution gate. |
| **Review-gate go** | The review authority's verdict authorizing the agent to begin execution after a scope confirmation is accepted. Carries the locked defaults that bound the implementation. |
| **Review-gate verdict** | The review authority's structured decision on a scope confirmation, an implementation PR, or a coordination summary PR. Outcomes: accepted, revision required, blocked, or status hold. |
| **Stop gate** | The point in the lifecycle where the agent must stop and yield control. Different states have different stops (scope-confirmation stop, review-request stop, status-hold stop, etc.). |
| **Status hold** | A state used when no formal queue entry exists or the entry is in a held state. The agent files a status-hold artifact and stops. |
| **Pass-N revision** | A subsequent revision pass after a revision-required verdict. The agent's Pass-N reply addresses only the named findings from the prior verdict; scope expansion in Pass-N requires a new scope-confirmation cycle. |
| **Final-gate refresh** | The worker's pre-push step that re-fetches the control-plane branch and confirms the worker tree is not behind. Prevents review against stale state. |
| **Locked default (LD)** | A bounded constraint named in the review-gate go verdict that the agent must honor through execution. Used to prevent scope creep and to ensure agreed boundaries persist into PR review. |

---

## Role and authority terms

| Term | Definition |
| --- | --- |
| **Review authority** | The role that issues review-gate verdicts and approves canon commissioning. Bound to a human reviewer (or a team) in operation. |
| **Human owner** | The human responsible for authoring work packages, approving canon, and owning accountability for the system's outputs. May be the same person as the review authority in a small-team operation. |
| **Worker agent** | A scoped agent activated by the runner to execute a work package. Bound to a single queue entry, with a capability bundle that constrains read/write surfaces. Bound to one of the four canonical roles (planning / build / publication / review) per [`docs/operating-model.md`](../operating-model.md). |
| **Principal** | An authenticated identity acting on the substrate. Human, agent, or system. |
| **Capability bundle** | A typed permission set scoped to a tenant, a resource class, and an operation type. Issued by the runner at agent activation; enforced at every substrate API boundary. |
| **Role binding** | The mapping from a worker class to a capability bundle template. Different worker classes have different default surfaces. |

---

## Substrate terms

| Term | Definition |
| --- | --- |
| **Substrate** | The durable memory and data plane composed of a transactional store + vector retrieval + first-party graph engine + local-model evaluator layer + Canon Gate + review queue. The operating memory of the system. |
| **Transactional store** | The transactional truth layer (e.g., Postgres + pgvector). Owns candidate envelopes, commissioning envelopes, run metadata, review state, policy versions, audit pointers, and operator decisions. |
| **Vector store** | The vector retrieval layer (e.g., Qdrant). Owns semantic retrieval over approved or candidate-indexed material, with tenant and policy filters. |
| **First-party graph engine** | The typed-graph layer. Owns typed nodes and edges, audit-aware traversal, policy-aware graph algorithms, and graph provenance. Designed for agentic workloads. |
| **Local-model layer** | The evaluator layer. Produces candidate scoring, classification, comparison, summarization, disagreement detection, and commissioning recommendations. Does not commission canon. |
| **Candidate** | A record produced by an agent that has full provenance (principal, source, work package, policy version, evidence) but is not yet trusted state. |
| **Canon** | The commissioned, accepted state that downstream agents and humans rely on. Mutable only through audit-emitting events (commissioning, rollback, supersession). |
| **Candidate envelope** | The structured wrapper around a candidate write. Carries principal, source, work package, policy version, evidence, redaction state, graph projection, vector projection, review state, and provenance hash. |
| **Commissioning envelope** | The structured wrapper around a canon promotion. Carries the candidate envelope reference, reviewer principal, verdict, verdict timestamp, policy version, local-model evidence, and commissioning hash. |
| **Canon Gate** | The fail-closed policy boundary between candidate and canon. Evaluates identity, scope, evidence, redaction, anti-replay, tenant, policy version, local-model confidence, and human-review requirements. |
| **Review queue** | The human-visible queue of candidates awaiting review. Surfaces candidates plus local-model recommendation plus comparison context. |
| **Audit chain** | The append-only event chain that records every substantive substrate operation. Replayable; supports debugging, recovery, and verification. |
| **Provenance hash** | A stable hash of a candidate envelope used for replay detection and audit linkage. |
| **Policy version** | A versioned configuration of substrate behavior. Operations carry the policy version under which they ran; stale-version operations fail closed. |

---

## Runner and state-machine terms

| Term | Definition |
| --- | --- |
| **Runner** | The executor of the state machine. Reads queue entries, provisions worker agents, sets up execution workspaces, enters the state machine, emits audit events. Has CLI and API entry points. |
| **State machine** | The code-driven lifecycle enforcement layer. Validates state transitions, enforces stop conditions, routes review requests, captures audit events. |
| **Runner mode** | The execution stance of the runner: DryRun, Shadow, Canary, or Live. Each mode has explicit entry and exit gates and acts on different surfaces. |
| **DryRun mode** | The runner simulates the state-machine transition and exits without side effects. Used for development and verification. |
| **Shadow mode** | The runner observes a real queue entry and emits a parallel trace alongside human-driven execution. Used to validate runner behavior against human behavior. |
| **Canary mode** | The runner acts on a bounded subset of queue entries within explicit policy. Used to validate runner correctness with a limited blast radius. |
| **Live mode** | The runner acts on every queue entry within its operating policy. The steady-state target after Canary acceptance. |
| **Queue watcher** | The component that polls the handoff queue and triggers the runner on new entries or trigger artifacts. |
| **Execution workspace** | An isolated working copy of the target repository, branched per work package. The unit of in-flight execution; destroyed or set aside after the lane is done. Sometimes called an isolated worktree. |

---

## Plane terms

| Term | Definition |
| --- | --- |
| **Control plane** | The coordination summary repository — owns work-package registry, tracker, backlog, project board, handoff queue, and review verdicts. Does not own implementation code. |
| **Implementation plane** | The adopter's target implementation repository. Owns code, proof trees, research roots, runtime evidence, and detailed return artifacts. |
| **Coordination summary repository** | The control-plane repo. Carries summary artifacts only. |
| **Coordination summary PR** | A pull request opened against the control plane's coordination branch. Carries the summary artifact, the review verdict link, the implementation PR URL, the merge SHA, and tracker / backlog / registry updates. |
| **Implementation PR** | A pull request opened against the implementation repo's main branch. Carries code, proofs, research, runtime evidence, and the detailed return artifact. |
| **Public reflection PR** | A pull request opened against a public-facing repository. Carries sanitized pattern-reference material only, after explicit review-authority approval. |

---

## Evidence and proof terms

| Term | Definition |
| --- | --- |
| **Evidence tier** | The classification of how strongly a claim is supported. Tiers: source trace, static proof, local command proof, runtime proof, stress / abuse proof, merge proof, not proven. |
| **Source trace** | Inspection-only evidence: repo files, work-package specs, prior accepted artifacts, PR state. Lets the artifact say "the current repo says X." |
| **Static proof** | A diff, inventory, collision map, or structural check. Supports bounded claims like "this migration plan is additions-only." |
| **Local command proof** | A local command ran and logs were captured. Supports "this harness passed locally under these inputs." |
| **Runtime proof** | Services started and a substrate path executed. Supports "transactional store / vector store / graph path ran for this scenario." |
| **Stress / abuse proof** | Negative paths, replay, duplicate write, tenant boundary, rollback, and redaction cases ran. Supports "this path fails closed under the tested abuse cases." |
| **Merge proof** | The implementation PR merged and the merge SHA is recorded. Supports "this implementation is integrated into the target repo." |
| **Not proven** | The lane names a gap and does not overclaim. The honest answer when evidence is missing. |

---

## Hygiene and boundary terms

| Term | Definition |
| --- | --- |
| **Hygiene scan** | A scan over authored artifacts for blocked vocabulary classes that must not appear on the relevant surface. Uses category descriptors only; pattern strings live in adopter-maintained non-repo lists. |
| **Hygiene class** | A category of blocked content: external-model literals, private source-brand literals, private-identifier literals, public-surface internal-control-plane vocabulary, etc. |
| **Public-safe vocabulary** | Vocabulary that may appear on public surfaces. Outside-reader architecture and workflow terms; no internal coordination lexicon. |
| **Public / private boundary** | The set of rules that govern what can move from adopter-private artifacts to public surfaces. Sanitized pattern reference only on public; never raw run state, customer or employer terms, or internal vocabulary. See [`docs/private-vs-public.md`](../private-vs-public.md) for the v1 framing. |

---

## Audit and review terms

| Term | Definition |
| --- | --- |
| **Audit event** | A structured record of a substantive substrate operation. Append-only; hash-linked where appropriate; inspectable after failure or rollback. |
| **Replay** | The deterministic reproduction of substrate state from the audit chain. Supports debugging, recovery, and verification. |
| **Anti-replay** | The set of checks that prevent the same envelope from being processed twice (provenance-hash check, once-only commissioning, policy-version check). |
| **Rollback** | The explicit reversal of a prior commissioning. Append-only; the rollback envelope supersedes the prior commissioning. |
| **Supersession** | The forward replacement of an older canon record by a newer one. Both records remain in the audit chain. |
| **Override** | A first-class, structured, audited operation that allows the review authority to take an action the standard flow would have refused. Carries principal, target, reason, scope, prior state, post state. |
