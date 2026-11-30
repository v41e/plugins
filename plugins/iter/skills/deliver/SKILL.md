---
name: deliver
description: Use when feature, task, bug, bounded maintenance or accepted-work delivery needs to advance from its current state.
---

# Deliver

## Purpose

Resume the engineering loop at its next unmet need; stop at the requested
outcome.

## Input

Requested outcome/finish, owning checkout/record, accepted contract and artifact
revisions, evidence, decisions and action grants.

## Workflow

Read the matching workflow:

| Workflow | Use for |
| -------- | ------- |
| [Feature](references/workflows/feature.md) | A capability with specification or technical-plan decisions to settle or resume |
| [Bug](references/workflows/bug.md) | An expected/observed contradiction needing causal evidence or its correction |
| [Task](references/workflows/task.md) | A bounded outcome with no missing feature contract or causal diagnosis |
| [Maintenance](references/workflows/maintenance.md) | Reassess and repair eligible problems within one owner's bounded pass |
| [Delivery](references/workflows/delivery.md) | Accepted work needing native publication/integration or target observation |

Load only relevant integrations: [EGM](references/integrations/egm.md),
[Superpowers](references/integrations/superpowers.md) and
[Locus](references/integrations/locus.md), or available equivalents.
[GitHub](references/platforms/github.md) maps native work/delivery;
[Codex](references/harnesses/codex.md) maps supplied host context.

## Output

Supported outcome, exact evidence/revision, remaining decisions and observed
record/delivery state.

## Rules

- Phase diagrams show the full path. Resume sufficient accepted inputs; stop at
  the requested result, without implying later phases or authority.
- Material artifacts/changes need independent judgment for their full scope and
  revision before dependent work. Implementation review covers the whole
  proposed change: code, tests, docs, configuration and generated output. At
  implementation acceptance, connect agreed behavior to checks/results. Reuse
  equivalent provider evidence; refresh affected review and human decisions
  after material corrections.
- Material human acceptance triggers authorized snapshot preservation with its
  exact revision/decision. Keep pending/local-only copies; a receipt does not
  establish engineering approval or completion.
- Preserve provider checkpoints, useful evidence before cleanup, the selected
  checkout and unrelated work. Denied actions and dependent work stay held;
  independent authorized work can continue.
- Commit, publication, merge, release and deployment retain their own grants.
  Skill selection creates no extra Issue, chat, reviewer or execution authority.
