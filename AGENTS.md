# Agents

Use the [README](README.md) for project context, [Layout](README.md#layout) for
ownership, and [Work Tracking](README.md#work-tracking) for coordination.

## Tech Stack

- **Packaging**:
  [Agent Plugins v1.0.0](https://raw.githubusercontent.com/agentplugins/agent-plugins-spec/refs/heads/main/spec/1.0.0.md)
  in `plugin.json`; consult before changing portable metadata or package layout.
- **Skills**: [Agent Skills](https://agentskills.io/llms.txt); consult before
  changing skill format or resource loading.
- **Codex**:
  [plugin format](https://developers.openai.com/plugins/build/plugins) in
  `.codex-plugin/plugin.json`; consult before changing discovery or interface
  metadata.

## Checks

Run from the repository root.

- **Check**: `rumdl check .`
- **Fix**: `rumdl check --fix <paths>` rewrites the selected files. Inspect the
  diff and rerun the check.

## Code Style

- **Standards**: Follow the [style guide](CONTRIBUTING.md#style-guide),
  [code standards](CONTRIBUTING.md#code-standards) and
  [review guidance](CONTRIBUTING.md#review).
- **Introductions**: Put introductory text directly under the title. Omit
  generic Overview, Purpose, and Summary headings. Preserve domain headings and
  check links to affected anchors.
- **Skills**: Use Input, Workflow, Output, and Rules in order for operational
  skills and detailed workflows. Keep a single procedure in `SKILL.md`. Link
  substantial alternatives or conditional details from their selector. Keep
  shared contracts with the routing table. Give each `using` index a short
  introduction, one choice table, and a concise Requirements section.
  Distinguish prerequisites from optional integrations. Catalogs and adapters
  retain their own structures.
- **Workflows**: Open Workflow with a flat, top-down Mermaid `stateDiagram-v2`
  showing phases, decisions, retries, and exits. Follow it with numbered steps
  using the same phase names. Explain actions, evidence, and results without
  narrating the arrows.
- **Adapters**: Map capabilities and semantics rather than copy provider
  methods. Use `Capabilities` and `Composition`; conditional tables use `When`,
  `Capability`, `Result`. Live tool schemas own host arguments.
- **README**: Use it for context, usage, navigation, and the sole local Layout.
  Start with the title and a short introduction, then Layout and Getting
  Started. Keep relevant domain sections after that common opening.
- **Layout**: Replace Structure with Layout. Use a descriptive `text` tree with
  one space on each side of `##` in `path/ ## description`. Expand grouping
  folders to named owners. Show and link skill folders as `skills/<name>/`. Stop
  at a child with its own layout. Omit routine plumbing unless relevant. Link
  owners in context and avoid a second inventory.
- **Getting Started**: Use a short numbered list in every README. Walk readers
  through one useful task, link to the resources they need, and show how to
  recognize the result. Keep commands and examples inside their steps.
- **Work Tracking**: Use a table with `Type`, `Resource`, and `Use for` columns
  in README, even for one resource. Link verified destinations by name. Omit the
  section without a stable coordination owner. Keep status in work records.
- **AGENTS**: Keep critical instructions, local constraints, commands, checks,
  and guardrails usable on their own. Point to relevant README sections only
  when available in the distributed package. Read selectively. Keep standalone
  instructions self-contained. End AGENTS templates with Guardrails.

## Code Review

Root owns shared packaging and contribution guidance. Each package owns its
skills. For metadata changes, verify catalog paths, matching manifest
identities, skill discovery and the shared release version. Read changed skills
with their selected references; check links and affected decisions.

## Guardrails

- Keep private information, credentials, personal knowledge maps and private
  evaluation fixtures out of this public repository.
- Treat distribution changes as supply-chain changes. Portable skills own
  behavior; client metadata adapts discovery/interface, and optional providers
  retain their methods and checkpoints.
- Keep plugin guidance and resources inside their owning package. Preserve
  unrelated worktree changes.
- External mutations, destructive actions and publication need the user's
  applicable authority.
