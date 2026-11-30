# Feature

## Purpose

Move an agreed capability through design, planning and implementation to the
requested outcome.

## Input

Problem/proposed approach, consumers and acceptance criteria; owning record,
accepted artifact revisions, evidence, requested finish and action grants.

## Workflow

The full path is shown. Resume the first unmet phase and stop at the requested
result, including specification, plan, reviewed local change or open PR.

```mermaid
stateDiagram-v2
    direction TB
    state Design {
        direction TB
        state "Functional specification" as Design_1
        state "Independent artifact review" as Design_2
        state "Human acceptance" as Design_3
        state "Approved snapshot" as Design_4
        [*] --> Design_1
        Design_1 --> Design_2
        Design_2 --> Design_3
        Design_3 --> Design_4
        Design_4 --> [*]
    }

    state Planning {
        direction TB
        state "Technical plan" as Planning_1
        state "Independent artifact review" as Planning_2
        state "Human acceptance" as Planning_3
        state "Approved snapshot" as Planning_4
        [*] --> Planning_1
        Planning_1 --> Planning_2
        Planning_2 --> Planning_3
        Planning_3 --> Planning_4
        Planning_4 --> [*]
    }

    state Implementation {
        direction TB
        state "Code and tests" as Implementation_1
        state "Independent code review" as Implementation_2
        state "Preserve verification evidence" as Implementation_3
        [*] --> Implementation_1
        Implementation_1 --> Implementation_2
        Implementation_2 --> Implementation_3
        Implementation_3 --> [*]
    }

    state "Shared native delivery workflow" as Delivery

    [*] --> Contract
    Contract --> Design: scope agreed
    Design --> Design: changes requested
    Design --> Planning: planning requested after spec acceptance
    Planning --> Planning: changes requested
    Planning --> Implementation: requested execution with accepted plan and authority
    Implementation --> Implementation: corrections requested
    Implementation --> Delivery: requested publication with acceptance and authority
    Delivery --> Implementation: code correction requested
    Delivery --> [*]: requested result observed
```

- **Design:** establish functional behavior/contracts and review the material
  specification before dependent planning or execution.
- **Planning:** establish technical steps and checks. An accepted combined
  specification/plan and its review can satisfy both phases; do not repeat them.
- **Implementation:** use selected execution, verification and independent code
  review. Preserve evidence before provider cleanup; local acceptance gates
  publication, not merely reporting a reviewed local result.
- **Delivery:** follow the shared [delivery workflow](delivery.md) only to the
  requested target and within its grants.
- **Records:** a tracked feature's Issue holds the initial problem/proposal and
  acceptance. Material human acceptance triggers an authorized snapshot of the
  specification, plan or review outcome with its revision and decision. Preserve
  complete useful content, not only a local-file link; the placement integration
  handles native writes/read-back and pending copies.

## Output

Accepted specification/plan, reviewed local change, or observed PR/integration
result as requested; exact evidence, preserved decisions and remaining work.

## Rules

- Rework the affected phase, retaining settled inputs. Refresh affected
  independent judgment and human decisions after material corrections.
- Review scope matters: design/plan review does not establish code or PR
  quality.
- New scope returns to agreement. Snapshots establish preservation, not approval
  or completion. Blocked writes hold dependent work only when remote
  preservation is a required prerequisite.
