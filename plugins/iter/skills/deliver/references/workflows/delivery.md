# Delivery

## Purpose

Advance accepted work to its requested native publication/integration target;
observe CI-owned release/deployment results only when requested.

## Input

Accepted source/artifact revision, exact target and finish, repository
procedure, current verification/review evidence and action-specific grants.

## Workflow

Resume at the first unmet phase. An open PR, reviewed PR and integrated target
are distinct finish lines; stop when the requested one is supported.

```mermaid
stateDiagram-v2
    direction TB
    state Readiness {
        direction TB
        state "Read repository procedure" as Readiness_1
        state "Verify accepted source and target" as Readiness_2
        state "Resolve missing review or authority" as Readiness_3
        [*] --> Readiness_1
        Readiness_1 --> Readiness_2
        Readiness_2 --> Readiness_3
        Readiness_3 --> [*]
    }

    state NativeDelivery {
        direction TB
        state "Perform authorized native action" as NativeDelivery_1
        state "Required checks and PR review" as NativeDelivery_2
        state "Preserve useful evidence" as NativeDelivery_3
        [*] --> NativeDelivery_1
        NativeDelivery_1 --> NativeDelivery_2
        NativeDelivery_2 --> NativeDelivery_3
        NativeDelivery_3 --> [*]
    }

    state Observation {
        direction TB
        state "Verify requested target" as Observation_1
        state "Reconcile linked work state" as Observation_2
        state "Record the observed result" as Observation_3
        [*] --> Observation_1
        Observation_1 --> Observation_2
        Observation_2 --> Observation_3
        Observation_3 --> [*]
    }

    [*] --> Readiness
    Readiness --> Readiness: evidence or decision changes
    Readiness --> NativeDelivery: ready and action authorized
    NativeDelivery --> Observation: result can be inspected
    Observation --> Observation: target pending within requested wait
    Observation --> [*]: requested result observed or blocker reported
```

- **Readiness:** verify source/target and missing decisions against repository
  policy. Use selected provider branch-finishing without replacing its
  checkpoints. Existing accepted readiness evidence needs no repeated method.
- **Native delivery:** perform only authorized operations through available
  host/platform tools. Preserve signing, protections, required checks/reviews
  and active evidence before cleanup. A denial holds that action.
- **Observation:** verify actual head/base/method, linked closure and target
  result. Inspect an uncertain write before retrying; pending CI is not failure
  or permission to create another PR. Return new defects to the affected
  engineering phase within its scope.

## Output

Observed result, exact source/target, verification limits and remaining
blockers/authority. Record only the work state supported by the requested
finish.

## Rules

- Local acceptance, commit, push, PR publication, merge, release and deployment
  retain their separate applicable grants. No alternate checkout/API or disabled
  signing may bypass a denial.
- When PR review is required by the requested finish or repository policy,
  obtain independent judgment of the published result: security, actual
  delivered scope, changes since prior review and current checks/reviews for the
  exact remote head. Reuse evidence covering that scope and revision; refresh
  affected judgment and approval after material head/base changes.
- Repository policy owns branching and CI/CD owns release automation. Do not
  launch release/deployment merely because integration passed; observe the
  relevant run/release/environment only when that is the requested result.
- A preservation receipt proves no target. Keep useful active/unsynced evidence;
  completed working-copy retirement belongs to the placement capability.
