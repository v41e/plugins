# Work Artifact Preservation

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
    [*] --> Capture
    Capture --> Reconcile
    Reconcile --> Reconcile: compatible changes to reconcile
    Reconcile --> [*]: unresolved conflict, content retained
    Reconcile --> Preserve: authorized
    Preserve --> Reconcile: state changed
    Preserve --> [*]: pending, failed or still active, copies retained
    Preserve --> Retire: preservation verified and active use ended
    Retire --> [*]
```

1. **Capture**. Check the supplied body and reviewed target. Resolve any
   existing identity and predecessor before creating another record. Make a
   temporary copy only when useful, outside tracked source or in
   provider-required scratch. Keep provider-native bodies, fields and existing
   source/revision evidence.
2. **Reconcile**. Compare the latest owning record, captured predecessor and
   local content. Prefer append-only snapshots/conditional updates when
   supported. Keep both sides of unresolved conflicts; never assume precedence.
3. **Preserve**. Confirm the operation is safe and authorized. Keep an
   independent local copy for local retention. For remote operations, use
   authorized native connector/CLI operations and live schemas;
   [GitHub](../platforms/github.md) is one platform mapping. After
   timeout/failure or partial response, inspect destination/receipts for the
   same identity/revision before retrying. Read back meaningful content,
   identity and relationships.
4. **Retire**. Remove only completed working copies whose useful content is
   verifiably preserved and active use has ended. Keep unsynced, partial,
   failed, conflicted and still-active copies; report their locations/reasons.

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
