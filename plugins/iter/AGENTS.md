# Iter Agents

Use the [README](README.md) for plugin context and [Layout](README.md#layout)
for ownership.

## Guardrails

- Use [Brief](skills/brief/) to read evidence without changing work state or
  dispatching. Requested report artifacts remain allowed.
- Base transitions on engineering evidence and caller or repository decisions. A
  saved artifact or receipt establishes neither approval nor completion.
- Keep maintenance in the authorized project and checkout. Exclude merges,
  releases, deployments, project dispatch, scheduling, and live automation
  changes.
- Require the relevant action grants for native delivery. Repository CI/CD owns
  releases.
- Use only [Orchestrate](skills/orchestrate/) to create or resume explicitly
  authorized project assignments. Never edit child repositories from the
  umbrella.
- Use the selected integration for publication and preservation. Retain active
  or unsynced evidence independently before provider cleanup, even if the
  integration is unavailable.
- Keep generic loop improvements here. Leave domain and compatibility rules in
  their owning repository.
