# Structural Judgment

## Purpose

Propose code structure or assess its maintainability from concrete requirements
and consumers.

## Input

Design or Assess request, named scope, actual consumers/contracts, expected
change pressures, conventions and accepted context.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state Inspect {
        direction TB
        state "Requirement, code and real consumers" as Inspect_1
        state "Responsibilities, contracts and change evidence" as Inspect_2
        [*] --> Inspect_1
        Inspect_1 --> Inspect_2
        Inspect_2 --> [*]
    }

    state Compare {
        direction TB
        state "Concrete friction and relevant options" as Compare_1
        state "Benefit, cost and no-change alternative" as Compare_2
        [*] --> Compare_1
        Compare_1 --> Compare_2
        Compare_2 --> [*]
    }

    state Report {
        direction TB
        state "Design proposal or prioritized assessment" as Report_1
        state "Evidence, tradeoffs and unresolved decisions" as Report_2
        [*] --> Report_1
        Report_1 --> Report_2
        Report_2 --> [*]
    }

    [*] --> Inspect
    Inspect --> Compare
    Compare --> Inspect: material evidence gap can be resolved
    Compare --> Report: supported judgment or explicit limits
    Report --> [*]
```

## Output

| Operation | Required result |
| --------- | --------------- |
| Design | Proposed responsibilities, interfaces and dependencies; affected consumers, concrete benefit/cost and choices still owned by the caller |
| Assess | Prioritized findings with concrete cases, affected responsibilities/consumers and worthwhile treatments; inspected coverage and uncertainty |

## Rules

- Neither operation authorizes implementation. Assess leaves code unchanged;
  write a requested design or report only within the caller's artifact scope.
- Do not invent workload, symptoms or successful checks; distinguish checks run
  from source-only reasoning. Keeping adequate structure is a valid result.
- Use a class, sequence or relationship view when it clarifies the proposed
  structure.
