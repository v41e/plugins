# Maintenance

## Purpose

Repair evidenced engineering problems in one owner within an authorized pass.

## Input

Owner/checkout, eligible repair scope, budget or stop, current evidence and
applicable authority. Other active assignments remain preserved.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state Triage {
        direction TB
        state "Inspect authorized scope" as Triage_1
        state "Verify eligible problems" as Triage_2
        state "Choose a correction within bounds" as Triage_3
        [*] --> Triage_1
        Triage_1 --> Triage_2
        Triage_2 --> Triage_3
        Triage_3 --> [*]
    }

    state Repair {
        direction TB
        state "Diagnose and correct" as Repair_1
        state "Verify and independently review" as Repair_2
        state "Preserve correction evidence" as Repair_3
        [*] --> Repair_1
        Repair_1 --> Repair_2
        Repair_2 --> Repair_3
        Repair_3 --> [*]
    }

    state Reassess {
        direction TB
        state "Reconcile affected sources" as Reassess_1
        state "Check coverage and remaining work" as Reassess_2
        state "Report outcome and limits" as Reassess_3
        [*] --> Reassess_1
        Reassess_1 --> Reassess_2
        Reassess_2 --> Reassess_3
        Reassess_3 --> [*]
    }

    [*] --> Triage
    Triage --> [*]: verified no-op, insufficient evidence or limit
    Triage --> Repair: eligible correction within authority
    Repair --> Repair: correction requested
    Repair --> Triage: held item with independent work remaining
    Repair --> Reassess: correction supported or held
    Reassess --> Triage: another eligible correction fits
    Reassess --> [*]: requested stop or bounds reached
```

- **Triage:** compare eligible corrections by impact, urgency, dependency and
  confidence. Establish defect/acceptance evidence before changes; missing or
  inaccessible coverage is Unknown/Partial, not a verified no-op.
- **Repair:** follow selected diagnosis/execution/review methods. Keep each
  correction independently reviewable and refresh affected judgment; hold
  dependent work while other eligible independent work can continue.
- **Reassess:** reconcile affected code, tests, docs and configuration together;
  record coverage, results and remaining budget before choosing another item.
- **Records:** retain checks/review evidence before cleanup and request
  authorized snapshots of material accepted decisions/outcomes. Direct
  documentation reconciliation belongs to the placement capability; a bounded
  documentation change can use [Task](task.md).

## Output

Verified corrections and review evidence, coverage, held items and the stopping
reason. Distinguish no eligible work from an unexamined scope.

## Rules

- No new opportunity expands scope. Keep the selected checkout and other work.
- A newer CI success supersedes a failure only for the same stable workflow,
  branch and commit.
- This pass never merges, releases, deploys, dispatches projects, schedules or
  changes live automations. Further delivery requires its own requested scope.
