# Follow-up audit results

## Snapshot and coverage

On 2026-12-02, the GitHub REST inventory and the organization listing again agreed on 71 public repositories. The 71 default-branch revisions matched the prior published snapshot. The [follow-up coverage record](follow-up-coverage.jsonl) includes 64 previously identified entry links with a fresh source readback, five newly traced static paths and two README-only repositories. These are source-level checks of the specific observed entry links. [Organization listing](https://github.com/orgs/SakanaAI/repositories?type=public)

## New findings

| Repository | Finding |
| --- | --- |
| AI-Scientist-v3 | [Accepted final metric names can block paper preparation](reports/ai-scientist-v3-final-metric-grounding.md) |
| JFinBench | [Valid JSONL responses can be re-evaluated after resume](reports/jfinbench-unicode-jsonl-resume.md) |
| TransEvalnia | [Identical text can make the tested permutation count too small](reports/transevalnia-permutation-count.md) |
| ALE-Bench | [Missing cost artifacts are reported as measured zero](reports/ale-bench-missing-cost-export.md) |
| SearchCast | [Lookback candidates contribute different validation folds](reports/searchcast-validation-fold-population.md) |
| edinet2dataset | [The documented inclusive split date goes to test](reports/edinet2dataset-cutoff-equality.md) |

## Re-evaluated findings

- **JFinBench resume.** A new CR/LF-aware candidate preserved complete CR-only and mixed-line-ending logs along with the ordinary LF and CRLF controls. It also handled the tested interrupted records and valid unterminated records. The broad text-splitting behavior in the original reader is tracked separately. [Corrected repair scope](reports/jfinbench-resume-jsonl.md)
- **JFinBench MCQ.** New controls exposed both false positives and false negatives. They also showed that choosing the last unanchored match still misreads an inline quotation. [Updated controls](reports/jfinbench-final-mcq-answer.md)
- **ALE-Bench CSV.** A fresh run through the pinned aggregation and CSV-writing statements confirmed the earlier cardinality-dependent export failure. The missing-cost behavior is a separate finding that also occurs when the ranks are complete. [Updated report](reports/ale-bench-missing-result-export.md)
- **AutoDiscoLS.** Swapping the study bundles again exposed training data to report timing. The cached candidate was still selected after the discovery directories were removed and harvest returned no new candidate. [Updated report](reports/autodiscols-held-out-lineage.md)
- **SearchCast.** Source and index controls confirmed that the documented outer selector uses the comparison CSV from the held-out test segment. This is distinct from comparing lookback candidates on different validation folds. [Updated report](reports/searchcast-test-selection.md)

The selected execution tests used local fixtures and isolated boundaries. They do not measure hosted-service behavior, GPU throughput or publication-score changes. Upstream submissions remain at zero.
