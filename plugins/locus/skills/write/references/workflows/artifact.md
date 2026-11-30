# Work Artifact Preservation

## Purpose

Preserve supplied artifact content and provenance through publication/sync,
local retention and eligible working-copy retirement.

## Input

Artifact/record, requested operation, destination, captured
predecessor/revision, supplied decisions/evidence and authority. A local request
can identify the source before a remote record exists.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state Capture {
        direction TB
        state "Existing identity and predecessor" as Capture_1
        state "Supplied body and reviewed target" as Capture_2
        [*] --> Capture_1
        Capture_1 --> Capture_2
        Capture_2 --> [*]
    }

    state Reconcile {
        direction TB
        state "Current record, predecessor and local copy" as Reconcile_1
        state "Compatible record update or conflict" as Reconcile_2
        [*] --> Reconcile_1
        Reconcile_1 --> Reconcile_2
        Reconcile_2 --> [*]
    }

    state Preserve {
        direction TB
        state "Native snapshot or independent local copy" as Preserve_1
        state "Inspect uncertain write and verify read-back" as Preserve_2
        [*] --> Preserve_1
        Preserve_1 --> Preserve_2
        Preserve_2 --> [*]
    }

    state Retire {
        direction TB
        state "Verified preservation and end of active use" as Retire_1
        state "Remove eligible completed copies only" as Retire_2
        [*] --> Retire_1
        Retire_1 --> Retire_2
        Retire_2 --> [*]
    }

    [*] --> Capture
    Capture --> Reconcile
    Reconcile --> Reconcile: compatible changes to reconcile
    Reconcile --> [*]: unresolved conflict, content retained
    Reconcile --> Preserve: safe authorized operation
    Preserve --> Reconcile: current state changed
    Preserve --> [*]: pending, failed or still active, copies retained
    Preserve --> Retire: preservation verified and active use ended
    Retire --> [*]
```

- **Capture:** resolve existing identity before creating another record. Make a
  temporary copy only when useful, outside tracked source or in
  provider-required scratch. Keep provider-native bodies, fields and existing
  source/revision evidence.
- **Reconcile:** compare the latest owning record, captured predecessor and
  local content. Prefer append-only snapshots/conditional updates when
  supported. Keep both sides of unresolved conflicts; never assume precedence.
- **Preserve:** use authorized native connector/CLI operations and live schemas;
  [GitHub](../platforms/github.md) is one platform mapping. After
  timeout/failure or partial response, inspect destination/receipts for the same
  identity/revision before retrying. Read back meaningful content, identity and
  relationships.
- **Retire:** remove only completed working copies whose useful content is
  verifiably preserved and active use has ended. Keep unsynced, partial, failed,
  conflicted and still-active copies; report their locations/reasons.

Before provider cleanup, independently retain useful active/unsynced evidence
outside deletion scope and verify its actual content. A symlink or source commit
does not preserve ignored evidence. Hold cleanup if retention cannot be
verified; do this before the method returns.

## Output

Identity/revision, performed operation, verified preservation or
conflict/pending state, and retained/retired copy paths. Flag
missing/inconsistent tracking inputs to the workflow owner.

## Rules

- Caller/workflow decisions own engineering methods, approval and progress;
  recorded status is only a claim. This protocol does not implement, review
  code, publish PRs or dispatch work.
- Access, silence and status grant no write authority. Local-only requests skip
  remote operations; missing optional capabilities require no setup.
- Preserve provider bodies and review fields; combined accepted spec/plan stays
  combined. Accepted snapshots flow one way; no permanent mirror, automatic
  two-way service or copied body template is required.
- Read-back proves preservation at observation time, not a concurrency lock.
  Unknown precedence stays pending; retained content permits independent
  authorized work while a write is blocked.
