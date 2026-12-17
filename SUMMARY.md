# Audit summary

## 2026-12-02 snapshot

The GitHub REST inventory and the organization’s public repository listing agreed on 71 repositories, including six forks and zero archived repositories. The inventory was observed at 08:51 UTC. The audited commit for each repository matched its upstream default branch when checked again at the end of the review. [Source inventory](https://github.com/orgs/SakanaAI/repositories)

## Coverage

| Review scope | Repositories |
| --- | ---: |
| Static review and selected local tests | 5 |
| Static review | 64 |
| Documentation-only repository | 2 |
| Total | 71 |

The local tests covered selected behavior in AutoDiscoLS, CoffeeBench, JFinBench, mle-bench-shinka-agent, and TinySwallow-ChatUI. Sudoku-Bench and neuroevolution-for-ai contained a README only at the reviewed commits. Full integration tests with real models or services, cross-platform validation, and replication of published research results were outside this snapshot’s test coverage.

The [repository inventory](repositories.jsonl) records the upstream revisions, coverage, and report paths. The [coverage notes](coverage.jsonl) give the requirement, subject, purpose, and means in Japanese for each repository, with pinned source links.

## Findings

Each of the three findings below was reproduced at the pinned upstream revision. The proposed changes passed the corresponding local regression checks.

| Repository | Finding | Upstream reference |
| --- | --- | --- |
| JFinBench | [An interrupted JSONL write can break evaluation resume](reports/jfinbench-resume-jsonl.md) | Not submitted |
| TinySwallow-ChatUI | [Failed model initialization leaves the start button disabled](reports/tinyswallow-init-retry.md) | Not submitted |
| CoffeeBench | [Failed runs are aggregated as successful results](reports/coffee-batch-failure.md) | Not submitted |

## Re-audit

The second pass rechecked the same 71 revisions and revisited the three existing reports. It added 8 findings with separate evidence limits. The [re-audit summary](RE-AUDIT.md) records the revised conclusions, a correction to the earlier JFinBench fix scope, and the extent of the repository-wide check.

## Independent follow-up

The [follow-up audit](FOLLOW-UP.md) rechecked all 71 revisions, traced the five previously unconfirmed entry links, and records 6 additional findings and corrections to earlier evidence.

## December 3 re-audit

The [December 3 re-audit](REVIEW-2026-12-03.md) adds 7 reproduced findings on unchanged upstream revisions and extends the AutoDiscoLS lineage evidence.

## December 17 Sakana Code review

The [Sakana Code engineering review](REVIEW-2026-12-17-SAKANACODE.md) adds a separate partial static review at pinned upstream revision `c43d8eedd82b9f3644869eb8658899b59e82ba4f`. Five documentation or state-contract inconsistencies are classified as Code-supported (not reproduced), including one pre-existing upstream issue. Additional engineering observations and audit limitations are distinguished from findings. The December 2 inventory remains the original 71-repository snapshot.
