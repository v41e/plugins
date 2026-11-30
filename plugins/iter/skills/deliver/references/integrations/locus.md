# Locus Integration

Map information discovery and preservation needs to optional Locus capabilities.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| An owner, contract or source is unclear | `locus:find` | Verified sources and placement advice |
| A provider needs a working artifact | `locus:write` | Materialized copy with source identity/revision and native body preserved |
| Material acceptance or evidence needs authorized recording | `locus:write` | Native publication/sync and meaningful read-back, or pending content retained |
| Provider cleanup would remove useful active/unsynced content | `locus:write` | Verified independent retention outside cleanup scope before deletion |

## Composition

Iter supplies the recording checkpoint, content, destination, source revision,
human decisions and write authority. Locus owns reconciliation, publication and
safe retirement; it does not decide engineering approval, progress or
completion. A preservation receipt cannot satisfy a missing engineering
requirement.

Use an available equivalent when Locus is absent. Preserve provider-native
bodies and review fields; no permanent mirror or extra Issue is required. Direct
supplied field-only edits can use native tools without a placement workflow.

Hold cleanup if independent retention cannot be verified. Explicit local-only
work stays local. Blocked writes retain useful content while independent
authorized work continues; hold dependent work when remote preservation is a
required prerequisite.
