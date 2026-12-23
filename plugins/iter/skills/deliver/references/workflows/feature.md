# Feature

Move an agreed capability through design, planning and implementation to the
requested outcome.

## Input

Problem/proposed approach, consumers and acceptance criteria; owning record,
accepted artifact revisions, evidence, requested finish and action grants.

The full path is shown. Resume the first unmet phase and stop at the requested
result, including specification, plan, reviewed local change or open PR.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Contract
    Contract --> Design: scope agreed
    Design --> Design: revise
    Design --> [*]: specification only
    Design --> Planning: spec accepted, plan requested
    Planning --> Planning: revise
    Planning --> [*]: plan only
    Planning --> Implementation: plan accepted, execution authorized
    Implementation --> Implementation: revise
    Implementation --> [*]: reviewed local change
    Implementation --> Delivery: publication authorized
    Delivery --> Implementation: revise code
    Delivery --> [*]: result observed
```

1. **Contract**. Agree on the problem, scope, acceptance criteria, and requested
   finish. Reuse settled inputs.
2. **Design**. Specify behavior and contracts. Obtain independent specification
   review and human acceptance before dependent planning or execution. Preserve
   the approved revision.
3. **Planning**. Define technical steps and checks. Obtain independent plan
   review and human acceptance. Preserve the approved revision. An accepted
   combined specification/plan and its review can satisfy both phases; do not
   repeat them.
4. **Implementation**. Implement code and tests using the selected execution
   method, verification, and independent code review. Preserve evidence before
   provider cleanup; local acceptance gates publication, not merely reporting a
   reviewed local result.
5. **Delivery**. Follow the shared [delivery workflow](delivery.md) only to the
   requested target and within its grants.

## Output

Accepted specification/plan, reviewed local change, or observed PR/integration
result as requested; exact evidence, preserved decisions and remaining work.

## Rules

- **Records:** a tracked feature's Issue holds the initial problem/proposal and
  acceptance. Material human acceptance triggers an authorized snapshot of the
  specification, plan or review outcome with its revision and decision. Preserve
  complete useful content, not only a local-file link; the placement integration
  handles native writes/read-back and pending copies.
- Rework the affected phase, retaining settled inputs. Refresh affected
  independent judgment and human decisions after material corrections.
- Review scope matters: design/plan review does not establish code or PR
  quality.
- New scope returns to agreement. Snapshots establish preservation, not approval
  or completion. Blocked writes hold dependent work only when remote
  preservation is a required prerequisite.
