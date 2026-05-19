# Runner modes

The runner is the executor of the state machine. It reads handoff-queue entries, provisions worker agents, sets up worktrees, enters the state machine, and emits audit events. The runner has two entry points (CLI and API) and four execution modes (dry-run, shadow, canary, live). This document describes both.

---

## Two entry points, one operating model

The runner has two callers:

| Entry point | Audience | Status |
| --- | --- | --- |
| **CLI** | Local operator (Ariel today) | Active |
| **API** | Programmatic triggers, future automation, queue-watcher activation | In progress |

The CLI and API must call the same underlying state-machine logic. They are not two systems; they are two entry points to the same operating substrate.

A common failure mode in dual-entry-point systems is divergence: the CLI grows convenience behavior that the API does not have, or the API grows error-handling that the CLI lacks. `agentic-ops` resists this by routing both entry points to the same state-machine library. The CLI is a thin shell over the state machine; the API is a thin HTTP layer over the same state machine.

---

## Four execution modes

```mermaid
stateDiagram-v2
    [*] --> DryRun
    DryRun --> Shadow: promotion gate cleared
    DryRun --> DryRun: re-run / iterate

    Shadow --> Canary: shadow validation accepted
    Shadow --> DryRun: shadow defects found

    Canary --> Live: canary acceptance from review authority
    Canary --> Shadow: canary defects found
    Canary --> Canary: bounded iteration on canary scope

    Live --> Canary: live runner halted for diagnosis
    Live --> Live: continuous operation under live policy
```

The four modes form a promotion ladder. Each mode has explicit entry and exit gates, and each gate is reviewed before the runner is promoted to the next mode.

### DryRun

The runner reads the queue entry, simulates the state-machine transition, prints what it would do, and exits without side effects. No worktrees are provisioned; no PRs are opened; no candidate writes are issued; no audit events are emitted (except a `DryRunObserved` event that records the simulation).

DryRun is the development mode. It is used to verify state-machine logic, to validate work-package specs before booking them for real, and to diagnose runner behavior.

### Shadow

The runner observes a real queue entry and emits a parallel "what I would have done" trace alongside the human-driven execution. The agent does not act; the runner records what it would have done if it had been authoritative.

Shadow mode produces evidence that the runner's behavior matches expected human behavior. The trace is reviewed; defects send the runner back to DryRun for fixes.

### Canary

The runner acts on a small, bounded subset of queue entries. The scope is named in the runner's policy: which lanes, which agents, which work-package classes, which target repos. Outside the bounded scope, the runner does not act.

Canary mode produces real audit and substrate side effects, but only within the review-authority-approved bounded scope. Canary defects can be diagnosed against a small blast radius before live promotion.

### Live

The runner acts on every queue entry within its operating policy. Live mode is the steady-state target — the runner takes the load that humans currently take (queue checking, agent dispatch, state transition enforcement) without losing the audit and review properties.

Live mode is the destination. The other three modes are explicitly designed to get there without catastrophic surprises.

---

## Why mode boundaries matter

Promoting a runner from one mode to the next without a boundary causes three classes of failure:

1. **Hidden side effects.** Without explicit DryRun, runner code that "looks correct" may issue substrate writes or open PRs that nobody noticed during development.
2. **Unbounded blast radius.** Without explicit Canary, a runner bug in Live mode affects every queue entry simultaneously. Canary limits the blast radius to a known scope.
3. **No reviewable evidence trail.** Without explicit Shadow, the runner's first real-action mode is Canary, but no prior trace exists to validate its expected behavior against human behavior. Shadow provides that trace.

Each promotion is a review-gate transition. The runner does not promote itself; the review authority promotes it after evaluating the evidence from the prior mode.

---

## Mode promotion gates

| Promotion | Trigger | Evidence required |
| --- | --- | --- |
| DryRun → Shadow | State-machine logic stable; simulation matches expected behavior on a documented test set | `DryRunObserved` events from a representative test queue + manual review of simulation output |
| Shadow → Canary | Shadow trace matches human behavior across documented queue-entry classes; defect rate below threshold | Shadow trace artifacts + defect register from the shadow period |
| Canary → Live | Canary acts correctly within bounded scope; no fail-closed audit events outside policy; review authority approves expansion | Canary audit trail + side-effect inventory + review-authority acceptance |
| Live → Canary (halt) | Live runner exhibits unexpected behavior; review authority halts to diagnose | Halt-triggering audit event + diagnosis plan |

Mode promotion is recorded in the substrate audit chain. A reviewer can always answer "which mode was the runner in for this queue entry?" from the audit record.

---

## Runner policy

The runner reads its policy from a versioned configuration. Policy controls:

- Which mode the runner is in
- Which agents the runner may activate
- Which target repos the runner may write to
- Which work-package classes the runner accepts
- The audit-event sink (substrate path + retention)
- The fail-closed defaults (when to refuse to act)

Policy changes are reviewed and committed before they take effect. The runner does not accept a policy edit without a versioned-policy commit. A runner with a stale policy version refuses to start.

---

## What the runner does not do

The runner is not the review authority. It cannot decide that work is accepted. It cannot promote a candidate to canon. It cannot author a work package. It cannot override a queue entry's state.

The runner is the executor. It moves the system through the state machine based on trigger artifacts; it does not invent state transitions, and it does not decide acceptance.

---

## Where the runner code lives

The runner implementation lives in `the implementation repository`. Components include:

| Component | Responsibility |
| --- | --- |
| Queue watcher | Polls the handoff queue for new entries and trigger artifacts |
| Identity resolver | Looks up the agent identity for a queue entry; provisions the scoped role + tool list + allowed surfaces |
| Worktree provisioner | Creates the isolated worktree, sets the branch, sets the target repo context |
| State-machine driver | Validates transitions; emits audit events |
| PR opener | Issues implementation PRs and coordination summary PRs through the appropriate VCS provider's API |
| Substrate writer | Writes candidate envelopes; routes through the Canon Gate |
| Policy loader | Loads the versioned runner policy and refuses to start on unrecognized versions |

Implementation depth — runner schema, retry behavior, telemetry, error taxonomy — lives in the per-implementation-PR documentation.
