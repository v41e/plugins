# Documentation Agents

Use the [README](README.md) for documentation context,
[Layout](README.md#layout) for ownership, and
[Work Tracking](README.md#work-tracking) for coordination.

<!-- Without local Work Tracking, omit the coordination clause or link to
inherited tracking only if it resolves in the distributed docs.
Inherit shared policy and add local maintenance rules. Keep critical instructions
here. Adapt links to real targets. Without a README, state the scope directly.
Keep verified local guidance and useful sections. Remove unsupported headings,
redundant guidance, unused examples, placeholders, and authoring notes. -->

## Commands

<!-- Optional: verified local documentation build/serve/generation commands,
working directory, setup and effects. Inherit common commands and omit without
local additions. Executable tests may use Testing when relevant. Invent no targets. -->

<!-- Example shape, not prescribed tooling:
- Build: `<verified docs build command>` from <cwd> — writes <site/output>.
- Serve: `<verified local preview command>` — starts <preview address/service>.
- Generate: `<verified command>` — updates <reference> from <editable source>.
Keep only supported actions and meaningful local additions. -->

- **Build or preview** — `<local command>`
- **Generate** — `<generation command>`
- **Scope and effects** — `<working directory, editable source, and output>`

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

- **Check** — `<read-only check command>`
- **Fix** — `<supported fix command>`
- **Scope and effects** — `<working directory, setup, coverage, and writes>`

## Code Style

<!-- Optional: only verified documentation/example differences from inherited
style. Preserve formatter/linter and public-docstring ownership; link the scoped
owner rather than repeating shared guidance. -->

- **`<language or format>`** — `<style guide and local exceptions>`

## Code Review

<!-- Optional: substantive, verified local review priorities not already
covered by inherited guidance or automated checks. Point to owning claims and
contracts without copying them or inventing new requirements; omit without local additions. -->

<!-- Example only when a local compatibility contract requires it:
- For runnable examples, check that inputs and described output still match the
  supported API version; link the owning example/contract rather than copy it. -->

- **`<local change or risk>`** — `<what to verify and the owning contract>`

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
