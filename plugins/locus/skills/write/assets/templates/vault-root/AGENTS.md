# Vault Agents

<!-- Adapt verified local content; preserve useful established sections. Remove
unsupported or redundant headings, unused examples and authoring notes. -->

## Overview

<!-- Explain the vault purpose, knowledge scope and working boundary. Shared
rules apply below; child instructions add local constraints, while READMEs own
the fuller purpose and placement explanation. -->

## Layout

<!-- Illustrative boundaries only: use actual relevant paths; omit missing or
routine entries. Preserve established names.
If a child README/AGENTS or equivalent entrypoint describes its own layout,
show that directory and its purpose only; leave descendants to the child layout. -->

```text
├── inbox/ ## Capture and reconciliation
├── projects/ ## Bounded outcomes
├── areas/ ## Continuing responsibilities
├── resources/ ## Reusable knowledge
├── archives/ ## Retained inactive material
├── system/ ## Templates and views
└── docs/ ## Vault explanations
```

## Guardrails

- Preserve established organization, useful meaning, sources and note formats.
- Use the existing owner; child instructions add only local constraints.
- Retain captures/recovery evidence until reconciliation and required
  acceptance. Chat closure grants no deletion; reorganizations need their own
  scope.
- Keep repository behavior and work tracking with their declared owners.
- Edit managed content at its source; tool/configuration changes need own scope.

## Writing Notes

<!-- Shared, verified naming, links, evidence and minimal property conventions.
Canonical entrypoint links resolve to files using standard Markdown; preserve
established note links/formats. Keep sources beside claims and distinguish
evidence, decisions and proposals. Child instructions add only local differences. -->

<!-- Example note shape, not a required schema:
<Concise statement of the verified fact or accepted decision.>
Source: [<source title>](<verified source>) — <date/version when consequential>.
Open question: <uncertainty that remains>, when relevant.
Do not invent metadata, dates or evidence; preserve established note structure. -->

- **Naming/properties:**
  <!-- Existing convention; minimum meaningful fields. -->
- **Sources/state:**
  <!-- How verified facts, decisions and proposals are marked. -->

## Retrieval

<!-- Available indexed/native retrieval and scoped fallback; verify exact owner. -->

<!-- Example decision path:
Use <available indexed/native search> for <subject>; open the resulting owner
and its nearest instructions before editing. If indexing is unavailable, search
<bounded lane/path> with <supported fallback>. State index/live-check limits. -->

- **Primary:** <!-- Available search, scope and when to use it. -->
- **Fallback:**
  <!-- Supported bounded search when the primary is unavailable. -->
- **Limits:**
  <!-- Index freshness, unavailable checks or access constraints. -->

## Checks

<!-- Optional: supported lint/link/template/schema or other static validator
commands, working directory and necessary setup. Separate read-only checks from
explicit supported fix variants; disclose effects and unavailable live checks.
No command is required when tooling is absent. Manual source verification and
retrieval instructions belong with their maintenance or retrieval rule. -->

<!-- Example for a vault that actually uses rumdl:
- Check: `rumdl check .` from <vault root> — read-only Markdown validation.
- Fix: `rumdl check --fix <changed-note>.md` — rewrites that note.
Replace with supported vault tooling, or omit; do not impose a linter, link
checker, property schema or managed-view validator merely from this example. -->

- Check: `<!-- verified vault validator command -->`
- Fix: `<!-- supported fix command; omit if absent -->`
- **Scope/effects:** <!-- Working directory, setup and material effects. -->
