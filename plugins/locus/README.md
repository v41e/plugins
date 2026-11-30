# Locus

## Overview

Locus finds, places and preserves information in its proper owner.

## Layout

```text
├── skills/
│   ├── find/SKILL.md   # locus:find — locate authoritative sources
│   ├── write/SKILL.md  # locus:write — place and preserve information
│   └── using/SKILL.md  # locus:using — choose a capability
└── examples/
    └── knowledge-map/  # Generic discovery-map starting point
```

## Quickstart

Install `locus@v41e` and reload. Start with [Using](skills/using/SKILL.md), or
invoke [Find](skills/find/SKILL.md) or [Write](skills/write/SKILL.md).

## Configuration

Cross-destination discovery uses an optional private knowledge map. Copy the
[example](examples/knowledge-map/AGENTS.md) outside this public package and
provide its directory or `AGENTS.md` path explicitly or through
`KNOWLEDGE_MAP_PATH`. Local discovery works without a map. The
[map adapter](skills/find/references/platforms/knowledge-map.md) defines default
locations and lookup behavior.
