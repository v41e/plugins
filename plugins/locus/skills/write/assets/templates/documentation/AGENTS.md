# Documentation Agents

<!-- Adapt verified local content; preserve useful established sections. Remove
unsupported or redundant headings, unused examples and authoring notes. -->

## Overview

<!-- Explain the documentation subjects, audience and local maintenance scope.
Inherit root policy; do not replace this scope with a topic inventory. -->

## Layout

<!-- Illustrative boundaries only: use actual relevant paths; omit missing or
routine entries. Preserve established names.
If a child README/AGENTS or equivalent entrypoint describes its own layout,
show that directory and its purpose only; leave descendants to the child layout. -->

```text
└── <topic>.md ## Owned explanation and source context
```

## Commands

<!-- Optional: verified local documentation build/serve/generation commands,
working directory, setup and effects. Inherit common commands and omit without
local additions. Executable tests may use Testing when relevant. Invent no targets. -->

<!-- Example shape, not prescribed tooling:
- Build: `<verified docs build command>` from <cwd> — writes <site/output>.
- Serve: `<verified local preview command>` — starts <preview address/service>.
- Generate: `<verified command>` — updates <reference> from <editable source>.
Keep only supported actions and meaningful local additions. -->

- Build/preview: `<!-- supported local command -->`
- Generate: `<!-- supported generation command; omit if absent -->`
- **Scope/effects:**
  <!-- Working directory, editable source and written output. -->

## Checks

<!-- Optional: supported lint/link/schema/type or other static validator
commands and working directory, plus required setup. Separate read-only checks
from explicit supported fix variants and disclose effects. Inherit root commands;
omit without local additions. Manual maintenance duties are not check commands. -->

<!-- Example for documentation using rumdl locally:
- Check: `rumdl check docs/` from <repository root> — read-only validation.
- Fix: `rumdl check --fix docs/<changed-file>.md` — rewrites the selected file.
Use the actual local validator/paths; omit if these commands are unsupported or
already inherited without a useful difference. Link-check commands belong here
only when a real executable checker exists. -->

- Check: `<!-- supported local validator command -->`
- Fix: `<!-- supported fix command; omit if absent -->`
- **Scope/effects:** <!-- Working directory and material effects. -->

## Code Style

<!-- Optional: only verified documentation/example differences from inherited
style. Preserve formatter/linter and public-docstring ownership; link the scoped
owner rather than repeating shared guidance. -->

## Code Review

<!-- Optional: substantive, verified local review priorities not already
covered by inherited guidance or automated checks. Point to owning claims and
contracts without copying them or inventing new requirements; omit without local additions. -->

<!-- Example only when a local compatibility contract requires it:
- For runnable examples, check that inputs and described output still match the
  supported API version; link the owning example/contract rather than copy it. -->

## Guardrails

- Update the existing topic owner; README owns navigation.
- Keep durable explanations here and behavior/expectations in code/tests.
- Distinguish implemented behavior, accepted intent and proposals.
- Verify affected claims against code, tests, configuration and approved
  decisions; check affected links, examples, commands and output.
- Edit generated documentation through its source and inspect output.
- Reconcile overlapping or superseded guidance while preserving valid
  constraints, useful context and source references.
<!-- Add local boundaries; temporary work follows its declared tracking owner. -->
