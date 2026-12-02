# <!-- Package Or Plugin Name --> Agents

<!-- Adapt verified local content; preserve useful established sections. Remove
unsupported or redundant headings, unused examples and authoring notes. -->

## Overview

<!-- Explain the package purpose, owned responsibility and working scope in 1-3
sentences. A Using link or skill inventory does not explain that purpose.
Inherit root policy; the sections below add only meaningful local differences. -->

## Layout

<!-- Show named capabilities beneath actual containers, then stop. For plugins,
list skills/<name>/SKILL.md entries without their references/assets. Adapt these
illustrative paths. Keep useful links beside relevant usage or instructions;
exact paths in Layout suffice without linking every capability.
If a child README/AGENTS or equivalent entrypoint describes its own layout,
show that directory and its purpose only; leave descendants to the child layout. -->

```text
├── <source>/
│   ├── <capability-a>/ ## Named functional owner
│   └── <capability-b>/ ## Distinct functional owner
└── <docs>/ ## Local domain explanations when relevant
```

## Tech Stack

<!-- Optional: only dependency roles or version/mode/target constraints that
differ locally or materially affect package edits. Inherit the common root stack;
do not repeat it. Include local build/generation ownership when consequential.
Link verified official sources with when to consult them; prefer official
Markdown or agent docs, with applicable official HTML as a fallback. -->

<!-- Example shape, not a required stack:
- **Runtime:** TypeScript on Node.js; consult the verified runtime docs when
  changing module resolution or the supported execution target.
- **Generation:** <source path> produces <output path>; edit the source.
Retain actual version/mode constraints only when they affect edits. -->

- **Runtime/framework:** <!-- Verified role and consequential constraints. -->
- **Generation:** <!-- Editable source, generated output and tooling owner. -->

## Setup & Build

<!-- Optional: verified install/build/run commands, their purpose, working
directory and prerequisites. Note material generated files or other effects.
Use Commands for a non-code owner without a build. Do not invent entrypoints.
Inherit shared root commands; include only local additions or necessary usage
differences, and omit this section when none exist. -->

<!-- Example shape only; replace with commands verified in this owner:
Run from <working directory>, after <prerequisite>.
- Install: `pnpm install --frozen-lockfile` — installs the locked dependencies.
- Build: `pnpm build` — writes <generated output>.
- Run: `<supported startup command>` — starts <service/CLI> with <needed setup>.
Omit unsupported actions; do not adopt pnpm or infer these targets from examples. -->

<!-- Fill only supported actions; for packages, omit fully inherited commands. -->

Run from <!-- working directory; prerequisites when needed -->.

- Install: `<!-- verified install command -->`
- Build: `<!-- primary command -->`
- Run: `<!-- local run command -->`
- **Effects:**
  <!-- Material generated files, running services or other writes. -->

## Testing

<!-- Optional: actual executable test commands and working directory; add
necessary setup, coverage and limits. Disclose snapshot updates or bundled fixes.
Document supported expectations, not historical pass claims.
Inherit shared tests; add only useful package-specific commands or coverage. -->

<!-- Example shape only:
- Focused: `uv run pytest tests/test_parser.py` from <package directory>.
- Full suite: `<verified suite command>` — covers <scope>; needs <fixture/setup>.
- Snapshot update: `<supported update command>` — rewrites <snapshot files>.
Replace with supported local commands; omit mutations or coverage claims absent
from the actual test setup. Do not introduce a test runner from this example. -->

- Test: `<!-- verified test command -->`
- **Scope/setup:** <!-- Working directory, coverage and necessary fixtures. -->
<!-- Optional: add a distinct supported update command and its write effects. -->

## Checks

<!-- Optional: actual lint, formatting, type, schema, compatibility or other
static validator commands and their working directory. Separate read-only checks
from explicit supported fix variants; disclose material effects and required
setup. Reuse checks covered by build/test tasks. Link configuration/generator
owners only when helpful. Manual review criteria do not replace commands.
Packages inherit shared commands; omit this section without local additions.
Never invent a validator or fix mode. -->

<!-- Example shape for an owner that actually uses rumdl:
- Check: `rumdl check .` from <working directory> — read-only Markdown validation.
- Fix: `rumdl check --fix <paths>` — rewrites selected files; inspect the diff
  and rerun the check.
Replace with this owner's verified validators and supported fix variants, or
omit this section. These examples do not install or require a validator. -->

<!-- Fill only supported validators; omit this section when fully inherited. -->

- Check: `<!-- verified read-only check command -->`
- Fix: `<!-- supported fix command; omit if absent -->`
- **Scope/effects:** <!-- Working directory, coverage, setup and fix writes. -->

## Code Style

<!-- Optional: only verified language/framework references and local differences
from inherited style. Preserve formatter/linter and public-docstring ownership;
do not repeat root guidance or create a generic design chapter. -->

<!-- Possible local entries, only when already adopted:
- Follow [<selected guide>](<verified URL>) for <specific language/framework>.
- Public docstrings describe inputs, returns, errors and material side effects.
- Keep immediate error handling with the operation; separate distinct logical
  blocks within formatter constraints. -->

## Code Review

<!-- Optional: substantive, verified package review priorities not already
covered by inherited guidance or automated checks. Point to owning contracts
without copying them or inventing new requirements; omit without local additions. -->

<!-- Example of a substantive local priority, only if this contract exists:
- For public API changes, check existing consumer behavior against
  [compatibility](<local contract path>); call out any migration requirement.
Do not add this requirement merely because it appears in the template. -->

- **<!-- Local change or risk -->:**
  <!-- What the reviewer must assess and its verified owning contract. -->

## Guardrails

<!-- Only verified package-local contracts, source/generator ownership, effects
and permission boundaries beyond inherited instructions. Distinguish allowed
actions from those needing separate authority; omit generic shared policy. -->

<!-- Example shapes; retain only established local boundaries:
- **Generated:** edit <source>; <generated path> is regenerated by <command>.
- **External effects:** <command> writes to <system>; use <verified dry-run>
  during local verification when supported.
- **Authority:** <protected action> requires <existing approval boundary>. -->
