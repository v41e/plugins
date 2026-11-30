# Bug

## Purpose

Explain unexpected behavior and, when authorized, verify its correction.

## Input

Expected/observed behavior, environment, impact and acceptance; owning record,
reproduction or accepted diagnosis, requested finish and action grants.

## Workflow

Resume the first unmet phase. Diagnosis-only, reviewed local correction and
requested PR outcomes stop before unrequested implementation or integration.

```mermaid
stateDiagram-v2
    direction TB
    state Diagnosis {
        direction TB
        state "Reproduce and gather evidence" as Diagnosis_1
        state "Cause and requested correction scope" as Diagnosis_2
        state "Review material diagnosis" as Diagnosis_3
        state "Human acceptance when required" as Diagnosis_4
        state "Accepted diagnosis snapshot" as Diagnosis_5
        [*] --> Diagnosis_1
        Diagnosis_1 --> Diagnosis_2
        Diagnosis_2 --> Diagnosis_3
        Diagnosis_3 --> Diagnosis_4
        Diagnosis_4 --> Diagnosis_5
        Diagnosis_5 --> [*]
    }

    state Implementation {
        direction TB
        state "Fix and regression tests" as Implementation_1
        state "Independent code review" as Implementation_2
        state "Preserve verification evidence" as Implementation_3
        [*] --> Implementation_1
        Implementation_1 --> Implementation_2
        Implementation_2 --> Implementation_3
        Implementation_3 --> [*]
    }

    state "Shared native delivery workflow" as Delivery

    [*] --> Contract
    Contract --> Diagnosis: scope agreed
    Diagnosis --> Diagnosis: hypothesis rejected or scope revised
    Diagnosis --> Implementation: requested correction accepted and authorized
    Implementation --> Implementation: correction requested
    Implementation --> Diagnosis: evidence disproves the cause
    Implementation --> Delivery: requested publication with acceptance and authority
    Delivery --> Implementation: code correction requested
    Delivery --> [*]: requested result observed
```

- **Diagnosis:** support the cause with evidence. Review material diagnosis and
  correction choices; reuse accepted decisions. If evidence cannot progress,
  report uncertainty and needed input rather than guessing or looping forever.
  Diagnosis-only work requires no implementation plan or correction proposal.
- **Implementation:** use selected correction, regression proof and independent
  review. A disproved cause returns to Diagnosis; material design/planning needs
  use the selected provider before dependent code changes.
- **Delivery:** use the shared [delivery workflow](delivery.md); hotfixes follow
  the repository's production-target policy.
- **Records:** preserve accepted diagnosis/correction scope, source revision and
  human decision in the owning record when authorized. Retain reproduction,
  checks and review dispositions before cleanup; record observed PR/target
  evidence through native tools.

## Output

Supported diagnosis or verified correction, evidence/review outcomes, preserved
scope decisions and remaining uncertainty. An uncertainty report is not a proven
cause or verified fix.

## Rules

- Diagnosis grants no fix authority. New product behavior returns to the owning
  design decision.
- Rework whole affected phases; reuse valid evidence and refresh affected review
  and acceptance. Human acceptance of local changes gates publication.
- Keep active/unsynced evidence. A snapshot is not acceptance or completion.
