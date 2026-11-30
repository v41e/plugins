# GitHub Mapping

Place supplied information in existing native records using available tools and
live schemas.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| An idea needs authorized publication | Owning Project draft | One verified idea record; no automatic Issue/implementation |
| Identified draft conversion is accepted/authorized | Native draft-to-Issue conversion | Existing item becomes the contract; verify links/fields |
| Supplied repository contract needs publication | Issue template/body | Outcome, acceptance and material constraints |
| Accepted spec/plan needs preservation | Issue section/comment under repository convention | Revision-identified snapshot; combined content stays combined |
| Field identities/values and authority are supplied | Existing mapped fields | Verified update; unknown mapping/value remains pending |
| Supplied evidence concerns an existing PR | Exact PR head/checks/reviews | Preserved review/delivery evidence |
| PR targets a non-default branch | Explicit Issue/Project link | Traceability without assuming automatic closure |

## Composition

Project drafts own backlog ideas; Issues own contracts/accepted snapshots and
material decisions; PRs own diff/verification/review; Releases own versioned
history, not deployment proof. Use existing records; small/local-only work or a
bounded step needs no extra Issue. Follow repository templates; otherwise retain
problem, outcome, acceptance and constraints. Bugs add relevant
expected/observed behavior, reproduction and environment; omit empty sections.

Resolve only necessary repository, Project, record and field identities.
Meanings come from policy, descriptions or explicit mappings; ambiguity stays
pending. Do not create/reconfigure Projects, fields, labels or automation for
tracking. Keep full PR history in its owner rather than copying it into the
Issue.

Supplied snapshot publication and temporary-copy handling follow the
[Artifact workflow](../workflows/artifact.md).

Mutations require applicable authority; access, status and green CI grant none.
Record only supplied decisions/field values. The caller/Iter owns progress and
completion; preservation proves no implementation start, acceptance or release.
PR publication, merge, release and deployment remain with the delivery owner;
automatic merge eligibility is a separate policy. Direct supplied field edits
need no writing workflow.

Read back written content/fields and actual linking/closure, especially for
non-default targets; inspect uncertain results before retrying. Use native
capabilities and
[GitHub linking rules](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).
