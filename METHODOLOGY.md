# Audit methodology

## Scope

The inventory covers public repositories owned by the SakanaAI GitHub organization at a recorded snapshot date. Inclusion in the inventory does not mean a repository, a commit, or every path has been reviewed. Each report states the exact upstream revision and scope examined.

The engineering review covers functional correctness, documented contracts, failure and recovery behavior, and the reproducibility of published experiments. The scope does not include testing deployed services or security exploitation.

## Evidence

1. Identify the expected behavior from documentation, a paper, an interface contract, or an upstream test. Label inferences separately.
2. Trace the relevant code path at a fixed upstream commit. Use permanent links to source lines where possible. Check existing issues, fixes, and documented limitations before treating a result as new.
3. Reproduce functional findings with the smallest practical test and harmless local fixtures. Record the environment, exact command, expected behavior, and observed behavior. For research results, record relevant configurations, seeds, and data or model versions.
4. When a fix is proposed, record the verification performed before and after the change. Mark missing test coverage or unavailable prerequisites explicitly.

| Evidence label | Meaning |
| --- | --- |
| Reproduced | Observed in a documented test at the stated revision and in the stated environment |
| Code-supported | Supported by a traceable implementation path, but not run |
| Unverified | Requires evidence or execution that has not been obtained |

Only findings with substantive evidence belong in the published index. An unverified lead is not a finding. A proposed improvement is not a defect unless it violates an identified contract. Review coverage, evidence strength, impact, and upstream response are tracked separately.

## Publication and corrections

Use one report per finding and link the corresponding upstream issue or pull request when one exists. Follow the upstream project's contribution guidance. Do not put unverified leads, private materials, credentials, or security-sensitive details in this public repository.

If new evidence changes a finding, update the report with the date, reason, and revised conclusion. Preserve the original revision and the conditions under which it was assessed.

## Inventory format

[`repositories.jsonl`](repositories.jsonl) is UTF-8 JSONL, with one object per repository in a published snapshot. Use these fields:

| Field | Value |
| --- | --- |
| `repository` | Canonical GitHub owner/name |
| `url` | Canonical upstream repository URL |
| `snapshot_at` | UTC timestamp of the upstream inventory snapshot |
| `default_branch` | Branch name, or `null` if unavailable |
| `commit_sha` | Upstream commit under review, or `null` if not pinned |
| `archived` / `fork` | Boolean, or `null` if unknown |
| `coverage` | `not_reviewed`, `in_progress`, `partially_reviewed`, `reviewed_at_revision`, or `unavailable` |
| `reports` | Array of links relative to the repository root |

An empty file means no inventory snapshot has been published.
