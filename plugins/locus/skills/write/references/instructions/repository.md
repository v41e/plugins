# Repository Instructions

Use this guide for repository, package, and plugin entrypoints. Add them where
readers or contributors need guidance specific to that boundary.

## Templates

| Scope | README | AGENTS |
| ----- | ------ | ------ |
| Repository root | [README](../../assets/templates/repository-root/README.md) | [AGENTS](../../assets/templates/repository-root/AGENTS.md) |
| Package or plugin | [README](../../assets/templates/repository-package/README.md) | [AGENTS](../../assets/templates/repository-package/AGENTS.md) |

## Rules

Apply the shared
[README and AGENTS responsibilities](../ownership.md#entrypoints) and
[Layout convention](../diagrams.md#rules).

### README

- In the introduction, name the intended users, describe what the project or
  package does, and explain when to use it. Give readers this context before
  routing them to a skill or index.
- Show named components, meaningful docs, and non-obvious entrypoints in Layout.
  For example, the root lists `packages/package-a/` and the package describes
  its own source folders and relevant configuration. Omit routine CI, community
  files, manifests, tests, and generated output unless they matter to the task.
  A marketplace lists plugin directories. Each plugin shows and links to
  `skills/<name>/` in context. Stop at the skill folder. Reserve file links for
  guidance about a specific file.
- Use a short numbered list in Getting Started for a first library call, CLI
  invocation, service request, or plugin installation and first use. Include
  prerequisites, the working directory, and the expected result. Keep build,
  test, and check inventories in AGENTS.
- Keep first-use setup in its step. Link detailed configuration to its existing
  owner, including `CONFIGURATION.md` when present.
- Use the shared Work Tracking table for the root tracker when one exists. Add a
  table in a package README only for a distinct tracker.
- Link the verified owners of Contributing and License when present. Keep Git
  and contribution policy in the existing `CONTRIBUTING.md`.

### AGENTS

- Link to README and Layout when available. Link inherited Work Tracking only
  when useful and reachable in the distributed package. Packages inherit shared
  tools, commands, style, and review policy. Repeat a command only to clarify
  its local use.
- In Tech Stack, identify consequential version and runtime constraints,
  editable sources, generators, and outputs. Link official sources where they
  inform an editing decision.
- Document supported install, build, and run commands in Setup & Build. Include
  setup, working directory, and effects. Non-code owners can use Commands.
- In Testing, include executable tests, their scope, and any required fixtures.
  Identify commands that rewrite snapshots or other files.
- List supported static validators, setup, and working directory in Checks.
  Separate read-only commands from fix commands and describe what each fix
  changes. Reuse checks already covered by builds or tests.
- Link adopted standards and local overrides in Code Style. Preserve formatter,
  linter, and public docstring conventions. Do not impose a new guide, editor,
  comment taxonomy, or tool configuration.
- Link the relevant contracts in Code Review. Include only review priorities
  beyond inherited rules and automated checks.
- Keep critical editing constraints, protected paths, and permission boundaries
  in Guardrails. Distinguish shared rules from local exceptions.

## Architecture

Use the
[architecture template](../../assets/templates/repository-root/ARCHITECTURE.md)
at the root when requested or when system relationships need explanation. Keep
all eight numbered sections. Mark inapplicable ones briefly without inventing
infrastructure. Put package and topic details in
[documentation](documentation.md).
