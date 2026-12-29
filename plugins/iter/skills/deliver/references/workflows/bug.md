# Bug

Explain unexpected behavior and, when authorized, verify its correction.

## Input

Expected/observed behavior, environment, impact and acceptance; owning record,
reproduction or accepted diagnosis, requested finish and action grants.

Resume the first unmet phase. Diagnosis-only, reviewed local correction and
requested PR outcomes stop before unrequested implementation or integration.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Contract
    Contract --> Diagnosis: scope agreed
    Diagnosis --> Diagnosis: cause rejected or scope changed
    Diagnosis --> [*]: diagnosis only or blocked
    Diagnosis --> Implementation: fix agreed and authorized
    Implementation --> Implementation: revise fix
    Implementation --> Diagnosis: wrong cause
    Implementation --> [*]: reviewed local fix
    Implementation --> Delivery: publication authorized
    Delivery --> Implementation: revise code
    Delivery --> [*]: result observed
```

1. **Contract**. Agree on the problem, scope, acceptance criteria, and requested
   finish. Reuse settled inputs.
2. **Diagnosis**. Reuse accepted decisions. Reproduce the problem and gather
   causal evidence as needed. If evidence cannot progress, report uncertainty
   and the missing input. Independently review material diagnosis and correction
   choices. Resolve findings before any required human acceptance, then preserve
   the accepted revision within the recording grant. Diagnosis-only work
   requires no implementation plan or correction proposal.
3. **Implementation**. Apply only the agreed and authorized fix with regression
   tests and independent review. A disproved cause returns to Diagnosis;
   material design/planning needs use the selected provider before dependent
   code changes.
4. **Delivery**. Use the shared [delivery workflow](delivery.md); hotfixes
   follow the repository's production-target policy.

## Output

Supported diagnosis or verified correction, evidence/review outcomes, preserved
scope decisions and remaining uncertainty. An uncertainty report is not a proven
cause or verified fix.

## Rules

- When authorized, preserve the accepted diagnosis, correction scope, source
  revision, and human decision in the owning record. Retain reproduction steps,
  checks, and review dispositions before cleanup. Record observed PR and target
  evidence through native tools.
- Diagnosis grants no fix authority. New product behavior returns to the owning
  design decision.
- Rework whole affected phases; reuse valid evidence and refresh affected review
  and acceptance. Human acceptance of local changes gates publication.
- Keep active/unsynced evidence. A snapshot is not acceptance or completion.
