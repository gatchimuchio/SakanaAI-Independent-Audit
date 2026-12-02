# Individual reports

Each report documents one finding against a pinned upstream revision. Use the [report template](_template.md) and link the resulting report from the [audit summary](../SUMMARY.md).

| Finding ID | Report | Evidence |
| --- | --- | --- |
| `JFIN-001` | [JFinBench evaluation resume](jfinbench-resume-jsonl.md) | Reproduced |
| `TS-INIT-RETRY` | [TinySwallow-ChatUI startup retry](tinyswallow-init-retry.md) | Reproduced |
| `A-COFFEE-001` | [CoffeeBench batch failure handling](coffee-batch-failure.md) | Reproduced |

## Re-audit reports

| Finding ID | Report | Evidence |
| --- | --- | --- |
| `JFIN-002` | [Correction lines can be scored using the first answer](jfinbench-final-mcq-answer.md) | Reproduced |
| `ALE-CSV-001` | [A failed problem can receive another problem’s metrics in CSV](ale-bench-missing-result-export.md) | Reproduced |
| `ADLS-HELDOUT-001` | [A reused study ID can send an old champion to a new test split](autodiscols-held-out-lineage.md) | Reproduced |
| `EDINET2D-001` | [Fiscal periods ending on February 29 and February 28 are not paired](edinet2dataset-leap-year-pair.md) | Reproduced |
| `A-MLE-001` | [The default rubric-off flow marks a successful evaluation as failed](mle-rubric-off.md) | Reproduced |
| `A-ARC-001` | [A custom budget can leave no checkpoint for the evaluator](arc-terminal-checkpoint.md) | Reproduced |
| `SEARCHCAST-001` | [The reproduction guide selects series grouping using test scores](searchcast-test-selection.md) | Code-supported |
| `TS-LOCAL-EGRESS` | [Default startup schedules dependency analytics and a version check](tinyswallow-local-startup-network.md) | Code-supported |

## Follow-up reports

| Finding ID | Report |
| --- | --- |
| `ASV3-FINAL-METRIC-ID-001` | [Accepted final metric names can block paper preparation](ai-scientist-v3-final-metric-grounding.md) |
| `JFIN-003` | [Valid JSONL responses can be re-evaluated after resume](jfinbench-unicode-jsonl-resume.md) |
| `TRANS-PERM-001` | [Identical text can make the tested permutation count too small](transevalnia-permutation-count.md) |
| `ALE-COST-001` | [Missing cost artifacts are reported as measured zero](ale-bench-missing-cost-export.md) |
| `SEARCHCAST-FOLDS-001` | [Lookback candidates contribute different validation folds](searchcast-validation-fold-population.md) |
| `EDINET2D-002` | [The documented inclusive split date goes to test](edinet2dataset-cutoff-equality.md) |
