# GitHub Mapping

Map native work and delivery operations to the existing contract and repository
policy. Use available tools and their live schemas.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Contract/ownership needs verification | Exact repository/account, Issue/PR and relevant comments | Current assignment, accepted revision, decisions and restrictions |
| Project or CI evidence affects the next need | Repository-scoped Project/items, workflow/run/attempt evidence | Verified association, state meaning and coverage; match stable workflow, branch and commit for superseding CI results |
| Progress or a supplied field value needs authorized recording | Existing mapped record/field | Observed start, blocker or next need; a plan-save event is not execution |
| Accepted work needs publication/integration | Native PR update or integration under repository policy | Authorized action for the verified source/target, preserving signing, protections, checks and reviews |
| Requested finish is supported | Existing completion state/link/closure | Actual contract-scoped outcome; local readiness cannot close integration-scoped work |

## Composition

- Reuse records and existing grants; newer restrictions win. Titles/open status
  alone do not establish assignment or authority. Verify actual head/base and
  selected method before mutation; inspect uncertain results before retrying.
- Resolve field identities, meanings and allowed values from evidence. A sole
  plausible/ambiguous field is insufficient; leave it pending. Create no fields,
  labels or automation merely for tracking. Read back authorized record changes
  and actual linking/closure, especially for non-default targets.
- Capped, missing or inaccessible discovery is Partial/Unknown, not absence or
  full coverage. Exclude PRs from REST Issue discovery; Project drafts need a
  repository link/mapping. Equal trees or green CI do not prove integration.
- Artifact snapshots use the selected
  [placement integration](../integrations/locus.md). Engineering
  observations/decisions determine progress. Supplied field-only edits need no
  engineering loop. Integration, release and deployment are distinct; repository
  CI/CD owns release automation.

### Selected Git Flow

Repository `CONTRIBUTING.md` owns the branching model. Apply these additional
rules only when explicitly selected by caller/repository; branch names alone are
insufficient:

- Feature/task/bug branches start from `develop` and integrate there with Rebase
  and merge. Update/conflict resolution merges `develop` into the branch.
- Before promotion, reconcile independent `main` changes/conflicts into
  `develop`, preserving ancestry and required synchronization PRs.
- Promote directly from accepted `develop` to `main` with a merge commit.
- Hotfixes start from `main`; backmerge stable `main` into `develop` afterward.

Verify actual ancestry/base/head/method. Hold an unavailable selected merge
method rather than substituting one. Do not bypass a denial through another
checkout/API or disabled signing; action grants remain separate.
