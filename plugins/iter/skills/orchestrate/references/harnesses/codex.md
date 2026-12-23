# Codex Harness

Use the host's `codex_app` tools and live schemas.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Resolving requested owners | `list_projects` | Exact saved project identity, path, and host |
| Finding existing assignments | `list_threads` | Discovery leads; titles and summaries do not prove assignment identity or absence |
| Verifying a selected assignment | `read_thread` | Relevant turns; pagination when older decisions or the requested window require it |
| Linked history includes archived work | `list_threads` in history mode with `archived` enabled, when supported | Historical evidence only. Resuming work requires separate authorization. |
| Authorized dispatch has no matching unfinished task | `create_thread` | Work in the exact saved project; pass requested settings through supported arguments; a worktree needs an explicit request |
| Creation is pending | `wait_threads` with the returned `clientThreadId` when supported | Observation of the pending task without a second dispatch |
| Confirming the task for continuation | `list_threads` as needed, then `read_thread` | Verified project, host, unfinished assignment, and `threadId` |
| The user explicitly authorizes continuation of that assignment | `send_message_to_thread` with the verified `threadId` | Continuation of the same task |
| Collecting the dispatched task's outcome | `wait_threads` with its `threadId`, returned host, and cursor when available | Progress or outcome. Use `timeoutMs: 0` for a snapshot. |

## Composition

Page through history as needed. Unresolved identity or partial discovery cannot
establish that a matching task is absent. If the host cannot wait on a pending
identifier, locate and verify the original task before waiting by `threadId`.
Setup delays and timeouts never establish completion or authorize redispatch. A
request from another thread cannot authorize a continuation.
