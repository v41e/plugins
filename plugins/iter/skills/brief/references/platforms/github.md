# GitHub Evidence

Use native read-only tools and live schemas to collect scoped work evidence.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Repository identity is unclear | Repository view from project links or remotes | Verified repository/host for subsequent reads |
| Current backlog matters | Issue list/view; paginated REST fallback | Current open work, separate from historical bounds; exclude PR objects from REST Issues |
| Current delivery or CI matters | PR list/view with compact check states/counts and linked Issue identities | Quiet pending reviews and actual current checks; empty checks are not success and check changes may not update `updatedAt` |
| A conclusion needs contract, approval or verification detail | Selected Issue/PR comments, reviews and workflow-run details | Evidence for ownership, decisions, actual revision and limits; missing comment coverage leaves approval unknown |
| Issue closures or integrations matter historically | Closed-Issue and merged-PR discovery; selected timeline/detail reads | Exact closure/merge events inside the window; reopened Issues need timeline coverage when event fidelity matters |
| Historical CI or reruns matter | Run discovery and attempts for stable workflow ID, branch and commit | Comparable outcomes; created-time searches alone miss reruns |
| Published releases matter | Release-list read | Non-drafts with `published_at` in the window; prereleases labelled, deployment not inferred |
| Planning uses a Project | Live Project/item discovery | Current identity and exact repository items; drafts need explicit repository mapping, status is not commitment |

## Composition

Representative capabilities include `gh issue list/view`, `gh pr list/view`,
`gh run list/view`, `gh project list/item-list` and paginated `gh api` reads.
Use supported fields and live schemas rather than fixed argument inventories.

- Apply exact UTC `[start, end)` bounds to events after broad date discovery.
  Query historical evidence only for an established window; Plan without a
  lookback has no historical query.
- Current state is observed at collection, not reconstructed at a past `as_of`.
  Backlog and current PR evidence remain relevant outside historical bounds.
- Supersede CI failures only with newer success for the same stable workflow,
  branch and commit. Missing attempt coverage is **Partial**.
- Missing access, capped/truncated lists, absent required check/link signals or
  incomplete event discovery are **Unknown** or **Partial**, never success.
- Resolve live Project identities; do not use remembered numbers or infer
  repository ownership from an unmapped draft.
