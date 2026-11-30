---
name: using
description: Use when choosing how to apply Forma to code design, maintainability assessment, or refactoring.
---

# Using Forma

## Purpose

Guide code structure with concise problem/solution references.

## Skills

| Skill | Use for |
| ----- | ------- |
| `forma:shape` | Design new code, assess maintainability, or refactor existing code. |

Shape infers Design, Assess, or Refactor mode from the request. Its references
connect smells, techniques, and patterns; Assess stays read-only. Use it as an
optional reference inside an existing design, review, or implementation task. It
does not require a separate process or artifact.

For unresolved system ownership, contracts, or lifecycle, use the project's
design workflow, such as EGM. For accepted-plan execution and debugging, use the
project's execution workflow, such as Superpowers. Forma can inform their
code-structure decisions without repeating their planning or review.

## Requirements

Code or a requirement and the project's conventions. No setup or dependencies.
