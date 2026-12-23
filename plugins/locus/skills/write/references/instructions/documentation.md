# Documentation Instructions

Use this guide for project documentation, including package guides and copies on
a shared drive. Edit an individual topic without creating new entrypoints.

## Templates

| Scope | README | AGENTS |
| ----- | ------ | ------ |
| Project or package docs | [README](../../assets/templates/documentation/README.md) | [AGENTS](../../assets/templates/documentation/AGENTS.md) |

## Rules

Apply the shared
[README and AGENTS responsibilities](../ownership.md#entrypoints) and
[Layout convention](../diagrams.md#rules).

### README

- **Introduction.** Name the audience, the questions these docs answer, and what
  readers should look up in package-specific guides.
- **Layout.** Show the actual topic owners under `docs/`. Expand grouping
  folders just enough to expose those topics. Omit routine maintenance files and
  topic internals.
- **Getting Started.** Use a short numbered list even for a single topic. Link
  the guide that answers a first question, show how to apply it, and explain how
  to check the result. Include the verified command for a runnable example.
- **Work Tracking.** Use the shared table format only for a distinct
  documentation tracker.

### AGENTS

- **Scope.** Link to README and Layout when available. Link inherited Work
  Tracking only when useful and reachable in the distributed docs. Inherit
  shared tools, commands, style, and review policy. Repeat a command only to
  clarify its local use.
- **Commands.** Give the working directory, setup, and effects for supported
  builds, previews, and generation. Identify the editable source and output.
- **Testing.** Give the command and expected result for any local documentation
  tests, such as runnable examples.
- **Checks.** List supported static validators, setup, and working directory.
  Separate read-only commands from fix commands and describe what each fix
  changes.
- **Code Style.** Link existing standards for docs and examples only where they
  differ from inherited guidance.
- **Code Review.** Link the relevant contracts. Include only review priorities
  beyond inherited rules and automated checks.
- **Guardrails.** Keep critical maintenance rules here. Link the source beside
  each instruction. Keep manual verification separate from executable checks.

## Topics and Maintenance

- **Placement.** Keep concepts, flows, contracts, guides, and rationale in the
  nearest topic. Link to it wherever needed. Keep docs flat until subjects need
  folders. Distributed packages may own local docs. Use the
  [repository guide](repository.md#architecture) for root architecture.
- **Evidence.** Distinguish implemented behavior, accepted decisions, proposals,
  and live observations. Verify claims against code, tests, configuration, and
  approved decisions. Check version-sensitive claims against current official
  sources.
- **Changes.** Edit generators at their source and inspect the output. Verify
  affected links, examples, and commands. Preserve useful headings and topic
  formats.
- **Temporary work.** Keep decisions and work state in their records. Use
  [Artifact](../workflows/artifact.md) for copies and synchronization. Reconcile
  durable conclusions into topics to avoid parallel specifications.
