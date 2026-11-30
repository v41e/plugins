# Knowledge Map Adapter

Use destination inventories as leads to verify against the selected owner.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| An owner outside the current repository is needed | Resolved map directory or its AGENTS.md | Destination inventory |
| An inventory matches the request | Smallest matching entry | Candidate owner to verify |
| An owner is selected | Nearest instructions and owned sources | Current evidence |

## Composition

Resolve the entrypoint in order: explicit user path, `KNOWLEDGE_MAP_PATH`,
repository `.knowledge-map/AGENTS.md`, then `~/.config/knowledge-map/AGENTS.md`.
A path can name the directory or AGENTS.md. Read only the smallest matching
inventory and the destination's relevant instructions/sources. The map owns
inventory; the selected owner owns facts.

Without a map, continue locally when possible. Report it missing only when the
question requires broader discovery; never invent a destination or set up a map
merely to proceed.
