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

- **Introduction.** Name the intended users, describe what the project or
  package does, and explain when to use it. Give readers this context before
  routing them to a skill or index.
- **Layout.** Show named components, meaningful docs, and non-obvious
  entrypoints. For example, the root lists `packages/package-a/` and the package
  describes its own source folders and relevant configuration. Omit routine CI,
  community files, manifests, tests, and generated output unless they matter to
  the task. A marketplace lists plugin directories. Each plugin shows and links
  to `skills/<name>/` in context. Stop at the skill folder. Reserve file links
  for guidance about a specific file.
- **Getting Started.** Use a short numbered list for a first library call, CLI
  invocation, service request, or plugin installation and first use. Include
  prerequisites, the working directory, and the expected result. Keep build,
  test, and check inventories in AGENTS.
- **Configuration.** Keep first-use setup in its step. Link detailed settings to
  their existing owner, including `CONFIGURATION.md` when present.
- **Work Tracking.** Use the shared table format for the root tracker when one
  exists. Add a table in a package README only for a distinct tracker.
- **Contributing and License.** Link the verified owners when present. Keep Git
  and contribution policy in the existing `CONTRIBUTING.md`.

### AGENTS

- **Scope.** Link to README and Layout when available. Link inherited Work
  Tracking only when useful and reachable in the distributed package. Packages
  inherit shared tools, commands, style, and review policy. Repeat a command
  only to clarify its local use.
- **Tech Stack.** Identify consequential version and runtime constraints,
  editable sources, generators, and outputs. Link official sources where they
  inform an editing decision.
- **Setup & Build.** Document supported install, build, and run commands with
  setup, working directory, and effects. Non-code owners can use Commands.
- **Testing.** Include executable tests, their scope, and any required fixtures.
  Identify commands that rewrite snapshots or other files.
- **Checks.** List supported static validators, setup, and working directory.
  Separate read-only commands from fix commands and describe what each fix
  changes. Reuse checks already covered by builds or tests.
- **Code Style.** Link adopted standards and local overrides. Preserve
  formatter, linter, and public docstring conventions. Do not impose a new
  guide, editor, comment taxonomy, or tool configuration.
- **Code Review.** Link the relevant contracts. Include only review priorities
  beyond inherited rules and automated checks.
- **Guardrails.** Keep critical editing constraints, protected paths, and
  permission boundaries here. Distinguish shared rules from local exceptions.

## Architecture

Use the
[architecture template](../../assets/templates/repository-root/ARCHITECTURE.md)
at the root when requested or when system relationships need explanation. Keep
all eight numbered sections. Mark inapplicable ones briefly without inventing
infrastructure. Put package and topic details in
[documentation](documentation.md).
