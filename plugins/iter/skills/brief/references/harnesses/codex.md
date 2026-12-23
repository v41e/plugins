# Codex Evidence

Use available host tools and live schemas for read-only evidence.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Requested saved projects need resolution | `list_projects` when available | Exact returned identities, paths and hosts |
| Active work discovery matters | `list_threads` when available | Discovery leads; summaries do not establish repository truth or absence |
| Selected work needs decisions/history | `read_thread`, paginated as needed | Relevant turns for the window or unresolved decision |
| Linked history includes archived work | `list_threads` in history mode with `archived` enabled, when supported | Historical evidence only. Brief cannot resume archived work. |
| Selected work needs current progress | `wait_threads` with `timeoutMs: 0` when available | Compact observation; setup/timeouts are not completion |

## Composition

Titles and summaries are leads. Page through relevant history when needed for
the judgment. Report unresolved identities and incomplete discovery. Supplied
local evidence remains usable without these tools. Brief never creates,
continues, changes, or archives chats, or modifies Goals and schedules.
