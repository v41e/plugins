# Agents

Use the [README](README.md) for project context, [Layout](README.md#layout) for
ownership, and [Work Tracking](README.md#work-tracking) for coordination.

<!-- Omit the coordination clause if Work Tracking is absent. Keep shared rules
here and system relationships in Architecture. Keep critical instructions here.
Adapt links to real targets. Without a README, state the scope directly. Keep
verified local guidance and useful sections. Remove unsupported headings,
redundant guidance, unused examples, placeholders, and authoring notes. -->

## Tech Stack

<!-- Optional: shared, verified runtime/dependency roles and consequential
version/mode/target constraints; include build/generation ownership when useful.
Link project-selected official sources with when to consult them. Prefer
official Markdown or agent docs, with applicable official HTML as a fallback.
Omit manifest inventories; child packages inherit these common constraints. -->

<!-- Example shape, not a required stack:
- **Runtime:** TypeScript on Node.js; consult the verified runtime docs when
  changing module resolution or the supported execution target.
- **Generation:** <source path> produces <output path>; edit the source.
Retain actual version/mode constraints only when they affect edits. -->

- **Runtime or framework** — `<role and constraints that affect edits>`
- **Generation** — `<editable source, generated output, and tooling owner>`

## Setup & Build

<!-- Optional: verified install/build/run commands, their purpose, working
directory and prerequisites. Note material generated files or other effects.
Use Commands for a non-code owner without a build. Do not invent entrypoints. -->

<!-- Example shape only; replace with commands verified in this owner:
Run from <working directory>, after <prerequisite>.
- Install: `pnpm install --frozen-lockfile` — installs the locked dependencies.
- Build: `pnpm build` — writes <generated output>.
- Run: `<supported startup command>` — starts <service/CLI> with <needed setup>.
Omit unsupported actions; do not adopt pnpm or infer these targets from examples. -->

<!-- Fill only supported actions; for packages, omit fully inherited commands. -->

Run from `<working directory>` after `<required setup>`.

- **Install** — `<install command>`
- **Build** — `<build command>`
- **Run** — `<local run command>`
- **Effects** — `<generated files, running services, or other writes>`

## Testing

<!-- Optional: actual executable test commands and working directory; add
necessary setup, coverage and limits. Disclose snapshot updates or bundled fixes.
Document supported expectations, not historical pass claims. -->

<!-- Example shape only:
- Focused: `uv run pytest tests/test_parser.py` from <package directory>.
- Full suite: `<verified suite command>` — covers <scope>; needs <fixture/setup>.
- Snapshot update: `<supported update command>` — rewrites <snapshot files>.
Replace with supported local commands; omit mutations or coverage claims absent
from the actual test setup. Do not introduce a test runner from this example. -->

- **Test** — `<test command>`
- **Scope and setup** — `<working directory, coverage, and required fixtures>`
<!-- Optional: add a distinct supported update command and its write effects. -->

## Checks

<!-- Optional: actual lint, formatting, type, schema, compatibility or other
static validator commands and their working directory. Separate read-only checks
from explicit supported fix variants; disclose material effects and required
setup. Reuse checks covered by build/test tasks. Link configuration/generator
owners only when helpful. Manual review criteria do not replace commands.
Child packages inherit these shared commands.
Never invent a validator or fix mode. -->

<!-- Example shape for an owner that actually uses rumdl:
- Check: `rumdl check .` from <working directory> — read-only Markdown validation.
- Fix: `rumdl check --fix <paths>` — rewrites selected files; inspect the diff
  and rerun the check.
Replace with this owner's verified validators and supported fix variants, or
omit this section. These examples do not install or require a validator. -->

<!-- Fill only supported validators; omit this section when fully inherited. -->

- **Check** — `<read-only check command>`
- **Fix** — `<supported fix command>`
- **Scope and effects** — `<working directory, setup, coverage, and writes>`

## Code Style

<!-- Optional: shared project-selected standards and useful local overrides;
link their existing owners. Executable lint/format/type-check commands belong
in Checks. Preserve formatter/linter and public-docstring conventions. Do not impose a new guide,
editor, comment taxonomy or tool configuration. Keep detailed contracts in docs. -->

<!-- Possible local entries, only when already adopted:
- Follow [<selected guide>](<verified URL>) for <specific language/framework>.
- Public docstrings describe inputs, returns, errors and material side effects.
- Keep immediate error handling with the operation; separate distinct logical
  blocks within formatter constraints. -->

- **`<language or format>`** — `<style guide and local exceptions>`

## Code Review

<!-- Optional: substantive, verified local review priorities not already
covered by inherited guidance or automated checks. Point to owning contracts
without copying them or inventing new requirements; omit without local additions. -->

<!-- Example of a substantive local priority, only if this contract exists:
- For public API changes, check existing consumer behavior against
  [compatibility](<local contract path>); call out any migration requirement.
Do not add this requirement merely because it appears in the template. -->

- **`<local change or risk>`** — `<what to verify and the owning contract>`

## Guardrails

<!-- Verified constraints that materially change editing: protected paths,
source/generator ownership, sensitive effects and permission boundaries. Distinguish
actions allowed within current scope from those requiring separate authority. -->

<!-- Example shapes; retain only established local boundaries:
- **Generated:** edit <source>; <generated path> is regenerated by <command>.
- **External effects:** <command> writes to <system>; use <verified dry-run>
  during local verification when supported.
- **Authority:** <protected action> requires <existing approval boundary>. -->

- **`<protected action>`** — `<applicable constraint or approval boundary>`
