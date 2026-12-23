# Maintenance

Repair verified engineering problems in one owner's checkout within an
authorized pass.

## Input

Identify the owner, checkout, eligible repairs, budget or stopping condition,
current evidence, and granted actions.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Triage
    Triage --> [*]: verified no-op, insufficient evidence, or limit
    Triage --> Repair: eligible fix
    Repair --> Repair: correction requested
    Repair --> Triage: held, other fix
    Repair --> Reassess: supported or held
    Reassess --> Triage: another eligible fix fits
    Reassess --> [*]: stop or limit reached
```

1. **Triage**. Inspect the authorized scope. Rank eligible repairs by impact,
   urgency, dependencies, and confidence. Establish defect and acceptance
   evidence before editing. Report missing or inaccessible coverage as Unknown
   or Partial. Only verified coverage supports a no-op. Start a fix only when it
   fits the remaining budget and the granted scope.
2. **Repair**. Use the selected diagnosis, execution, and review methods to
   correct the problem. Keep each fix independently reviewable. Verify it,
   obtain independent review, and refresh affected judgments after corrections.
   Hold dependent work. If a repair stalls, consider only independent work still
   in scope. Preserve checks and review evidence before cleanup, even for held
   items.
3. **Reassess**. Reconcile affected code, tests, documentation, and
   configuration together. Record results, coverage, outstanding work, and
   remaining budget before choosing another repair or reporting the stop.

## Output

Report verified corrections, checks, review evidence, coverage limits, held
items, and the stopping reason. Distinguish an examined scope with no eligible
work from an unexamined scope.

## Rules

- Preserve the selected checkout, unrelated work, and active assignments. Newly
  discovered opportunities cannot expand the pass.
- A later CI success supersedes a failure only for the same stable workflow,
  branch, and commit.
- Request authorized snapshots of material accepted decisions and outcomes. Use
  the placement capability for direct documentation reconciliation. A bounded
  documentation change can use [Task](task.md).
- Never merge, release, deploy, dispatch projects, schedule work, or change live
  automations during this pass. Further delivery requires its own request.
