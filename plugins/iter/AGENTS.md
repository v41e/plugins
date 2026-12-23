# Iter Agents

Use the [README](README.md) for plugin context and [Layout](README.md#layout)
for ownership.

## Guardrails

- **[Brief](skills/brief/):** read evidence without changing work state or
  dispatching; requested report artifacts remain allowed.
- **Progress:** engineering evidence and caller/repository decisions establish
  transitions. A saved artifact or receipt establishes neither approval nor
  completion.
- **Maintenance:** remain in the authorized owner/checkout; no merge, release,
  deployment, project dispatch, scheduling or live-automation changes. Native
  delivery has its own action grants; repository CI/CD owns releases.
- **Dispatch:** [Orchestrate](skills/orchestrate/) alone creates/continues
  explicitly authorized project assignments. No umbrella edits to child
  repositories.
- **Placement:** keep publication/preservation in its selected integration.
  Retain active/unsynced evidence independently before provider cleanup, even
  when that integration is unavailable.
- **Scope:** generic loop improvements belong here; domain and compatibility
  rules belong in their owning repository.
