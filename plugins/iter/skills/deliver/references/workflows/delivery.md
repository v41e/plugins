# Delivery

Advance accepted work to its requested native publication/integration target;
observe CI-owned release/deployment results only when requested.

## Input

Accepted source/artifact revision, exact target and finish, repository
procedure, current verification/review evidence and action-specific grants.

Resume at the first unmet phase. An open PR, reviewed PR and integrated target
are distinct finish lines; stop when the requested one is supported.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state "Native Delivery" as NativeDelivery
    [*] --> Readiness
    Readiness --> Readiness: evidence or decision changes
    Readiness --> NativeDelivery: ready and action authorized
    NativeDelivery --> Observation: result can be inspected
    Observation --> Observation: target pending within requested wait
    Observation --> [*]: requested result observed or blocker reported
```

1. **Readiness**. Verify the accepted source and target, and resolve missing
   reviews or grants against repository policy. Use selected provider
   branch-finishing without replacing its checkpoints. Existing accepted
   readiness evidence needs no repeated method.
2. **Native Delivery**. Perform only authorized operations through available
   host/platform tools. Preserve signing, protections, required checks/reviews
   and active evidence before cleanup. A denial holds that action.
3. **Observation**. Verify actual head/base/method, linked closure, and target
   result. Reconcile linked work state and record the observed outcome. Inspect
   an uncertain write before retrying; pending CI is not failure or permission
   to create another PR. Return new defects to the affected engineering phase
   within its scope.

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
