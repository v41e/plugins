# Iter Agents

## Overview

Iter supports engineering work, briefs and authorized project dispatch.

## Layout

```text
└── skills/
    ├── ideate/SKILL.md       # iter:ideate — capture, explore and park
    ├── deliver/SKILL.md      # iter:deliver — advance engineering work
    ├── brief/SKILL.md        # iter:brief — status, focus and retrospective
    ├── orchestrate/SKILL.md  # iter:orchestrate — authorized project dispatch
    └── using/SKILL.md        # iter:using — choose a capability
```

## Guardrails

- **[Brief](skills/brief/SKILL.md):** read evidence without changing work state
  or dispatching; requested report artifacts remain allowed.
- **Progress:** engineering evidence and caller/repository decisions establish
  transitions. A saved artifact or receipt establishes neither approval nor
  completion.
- **Maintenance:** remain in the authorized owner/checkout; no merge, release,
  deployment, project dispatch, scheduling or live-automation changes. Native
  delivery has its own action grants; repository CI/CD owns releases.
- **Dispatch:** [Orchestrate](skills/orchestrate/SKILL.md) alone
  creates/continues explicitly authorized project assignments. No umbrella edits
  to child repositories.
- **Placement:** keep publication/preservation in its selected integration.
  Retain active/unsynced evidence independently before provider cleanup, even
  when that integration is unavailable.
- **Scope:** generic loop improvements belong here; domain and compatibility
  rules belong in their owning repository.
