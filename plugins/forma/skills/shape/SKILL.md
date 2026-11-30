---
name: shape
description: Use when choosing code responsibilities/interfaces, assessing maintainability, or refactoring structure while preserving behavior.
---

# Shape Code

## Purpose

Choose useful code structure within the caller's engineering workflow.

## Input

Requested structural outcome/scope, consumers and contracts, project conventions
and any accepted design, plan or verification evidence.

## Workflow

| Operation | Use for |
| --------- | ------- |
| [Judgment](references/workflows/judgment.md) | Propose structure or assess maintainability without changing code |
| [Refactor](references/workflows/refactor.md) | Implement an authorized structural change without changing behavior |

Infer the requested outcome and finish. Reuse an accepted treatment instead of
selecting it again.

### Catalogue

Read only entries relevant to the actual structural problem. A smell is a lead,
not a diagnosis or a request to apply every treatment. Prefer existing code and
language features when a new abstraction adds no concrete value.

| Problem | Direction |
| ------- | --------- |
| Operation hard to follow? | Check [bloaters](references/smells/bloaters.md); [extract, inline, or name steps](references/techniques/composing-methods.md). |
| One change scattered across owners? | Check [change preventers](references/smells/change-preventers.md); [move responsibilities](references/techniques/moving-features.md). |
| Data relationships unclear? | [Group, encapsulate, or simplify data](references/techniques/organizing-data.md). |
| Inheritance violates expectations? | Check [object-orientation smells](references/smells/object-orientation.md); [reshape inheritance or delegate](references/techniques/generalization.md). |
| Branching hides intent? | [Simplify conditionals](references/techniques/conditionals.md). |
| Calls obscure inputs or effects? | [Clarify method contracts](references/techniques/method-calls.md). |
| Internal details leak? | Check [couplers](references/smells/couplers.md). |
| Code or indirection adds no value? | Check [dispensables](references/smells/dispensables.md). |
| Current variation needs structure? | Compare [creation](references/patterns/creational.md), [composition](references/patterns/structural.md), or [behavior](references/patterns/behavioral.md) options. |

- Trace actual callers/consumers before recommending a shared abstraction.
- Explain the concrete change each option makes easier, plus its cost.
- Keep project/platform conventions and authoritative implementation contracts;
  the catalogue supplies structural options, not replacement style guides.

## Output

Requested decision, assessment or verified change, with evidence and limits.

## Rules

- Keep scope and selected provider checkpoints. Reuse accepted inputs; add no
  mandatory planning cycle, agent or artifact.
- Unsettled system ownership/lifecycle belongs to the design owner; diagnosis
  and execution belong to their selected methods. Forma supplies the structural
  lens without restarting them.
- Preserve validation, failures, useful documentation and applicable platform
  guarantees.
