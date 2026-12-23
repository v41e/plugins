# Structural Judgment

Propose code structure or assess its maintainability from concrete requirements
and consumers.

## Input

Design or Assess request, named scope, actual consumers/contracts, expected
change pressures, conventions and accepted context.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Inspect
    Inspect --> Compare
    Compare --> Inspect: material evidence gap can be resolved
    Compare --> Report: supported judgment or explicit limits
    Report --> [*]
```

1. **Inspect**. Trace the requirement or code through real consumers. Identify
   responsibilities, contracts, and evidence of change pressure.
2. **Compare**. Identify concrete friction and relevant options. Weigh their
   benefits and costs against keeping the current structure.
3. **Report**. Propose a design or prioritize assessment findings. Cite the
   evidence, tradeoffs, limits, and decisions left to the caller.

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
