# Iter

## Overview

Iter guides engineering work from idea to delivery, with supporting briefs and
authorized project dispatch.

## Layout

```text
└── skills/
    ├── ideate/SKILL.md       # iter:ideate — capture, explore and park
    ├── deliver/SKILL.md      # iter:deliver — advance engineering work
    ├── brief/SKILL.md        # iter:brief — status, focus and retrospective
    ├── orchestrate/SKILL.md  # iter:orchestrate — authorized project dispatch
    └── using/SKILL.md        # iter:using — choose a capability
```

## Quickstart

Install `iter@v41e` and reload. Start with [Using](skills/using/SKILL.md), or
invoke [Ideate](skills/ideate/SKILL.md), [Deliver](skills/deliver/SKILL.md),
[Brief](skills/brief/SKILL.md) or [Orchestrate](skills/orchestrate/SKILL.md).

## Invocation Examples

| Intent | Example prompt |
| ------ | -------------- |
| Capture only | Use `iter:ideate` to park this idea. No exploration or implementation. |
| Explore an idea | Use `iter:ideate` with `egm:egm-brainstorm` to explore this idea, then park it. |
| Start a feature | Use `iter:deliver`'s Feature workflow for Issue #123, EGM for needed design/planning and Superpowers for execution. Stop at required human checkpoints. |
| Diagnose a bug | Use `iter:deliver`'s Bug workflow for this failure. Diagnose only; do not fix or publish. |
| Resume accepted work | Resume `iter:deliver` for Issue #123 from the accepted plan. Implement locally; no commit or publication. |
| One provider step | Use `egm:egm-draft` to turn this accepted concept into a specification. Stop there. |
