# Architecture

This document provides a high-level overview of the **v41e Plugins repository**
architecture.

## 1. High-Level System Overview

The repository distributes instruction-driven plugins that run in the user's
agent client. It hosts no application service or shared execution runtime. The
marketplace routes installation; each package owns its behavior and context.

```mermaid
flowchart TB
  catalog["Marketplace catalog"] --> plugins["Plugin packages"]
  plugins --> client["Compatible agent clients"]
```

## 2. Core Components

### 2.1. Public Marketplace

- **Technology**:
  [Codex marketplace JSON metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata).
- **Responsibility**: distribute public plugins from one Git repository.
- **Key interactions**: resolves catalog entries to packages under `plugins/`.

### 2.2. Plugin Packages

- **Technology**:
  [Agent Plugins 1.0.0](https://raw.githubusercontent.com/agentplugins/agent-plugins-spec/refs/heads/main/spec/1.0.0.md)
  packages with Codex compatibility metadata in `.codex-plugin/plugin.json`.
- **Responsibility**: own each plugin's manifests, skills, documentation, and
  behavior.
- **Key interactions**: compatible clients load the selected package; package
  details remain inside its owning directory.
- **Versioning**: every plugin manifest shares the repository version.

Topic documentation, when needed, stays inside its owning package. Skill
procedures and their references are self-contained.

### 2.3. Skill Contracts

Skills are callable instruction entrypoints with workflows and conditional
references. The [authoring conventions](AGENTS.md#code-style) own their format
and loading policy. Provider methods retain their internal steps and gates.

Platform adapters map concepts to native operations; integration adapters
compose available skills. Write owns destination instructions and templates.

Locus owns information discovery, ownership, placement and preservation across
local and connected surfaces. Write handles native publication/sync, artifact
identity/provenance, reconciliation and safe retirement through conditional
references. Iter owns engineering loops: current state, feedback, next unmet
need and requested stop. It records material work transitions and delegates
information preservation; a preservation receipt does not establish engineering
completion. Deliver links feature, task, bug, engineering maintenance and native
delivery workflows. Brief shares one evidence workflow across status,
focus-planning and retrospective questions. Repository CI owns automated
releases. Forma supplies optional structural guidance: Design and Assess share a
judgment workflow; Refactor preserves behavior through change/proof. Shape owns
the catalogue; Using introduces the plugin. Selected providers and the owning
repository retain their methods, checkpoints and delivery policy. All three
packages remain independently installable through available native or equivalent
capabilities when an optional integration is absent.

## 3. Data Stores

No runtime data store is bundled. Knowledge maps, work artifacts, and task state
remain in their selected destinations, GitHub, or the host client.

## 4. External Integrations / APIs

- **GitHub**: hosts distribution, CI, and releases. Skills also use GitHub tools
  or the CLI for Issues, Projects, and pull requests; the
  [Locus preservation adapter](plugins/locus/skills/write/references/platforms/github.md)
  and
  [Iter workflow mapping](plugins/iter/skills/deliver/references/platforms/github.md)
  separate information operations from engineering progress and action grants.
- **Codex desktop**: Iter's skill-local
  [Brief mapping](plugins/iter/skills/brief/references/harnesses/codex.md) and
  [Orchestrate adapter](plugins/iter/skills/orchestrate/references/harnesses/codex.md)
  map read-only evidence and authorized dispatch to host-provided task tools.
  Live schemas own invocation details; discovery does not authorize dispatch.

The packages bundle no MCP server or standalone API client. Integrations use
capabilities and authenticated access supplied by the execution environment.

## 5. Deployment & Infrastructure

- **Distribution**: public Git repository containing installable plugin
  packages.
- **Codex delivery**: marketplace catalog under `.agents/`.
- **Other clients**: direct installation from a compatible package under
  `plugins/`.
- **CI/CD**: GitHub Actions checks Markdown with the repository's rumdl policy
  and pull-request titles, and applies the shared stale-item policy. Release
  Please opens version pull requests against `main`; merging one creates a
  `vX.Y.Z` tag and GitHub Release without publishing to a package registry.

## 6. Security Considerations

- Repository contents are public; private maps, credentials, and personal facts
  must remain outside it.
- Marketplace, manifest, and plugin changes affect the distributed trust surface
  and require review.
- External actions remain subject to caller authorization, repository policy,
  and host permissions; authenticated access alone does not authorize a write.

## 7. Development & Testing Environment

Run the Markdown check documented in root [`AGENTS.md`](AGENTS.md). Follow the
owning plugin's `AGENTS.md` for package-specific review guidance and
[`CONTRIBUTING.md`](CONTRIBUTING.md) for the repository workflow.

Codex loads an installed copy of each plugin. Refresh that installation and
reload the client when evaluating changed skills; editing the source checkout
alone does not update the installed copy.

## 8. References

No separate architecture decision records are maintained. Format and integration
contracts are linked from their owning sections above.
