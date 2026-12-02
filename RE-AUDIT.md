# Sakana AI audit re-evaluation

## Scope

On 2026-12-02, the organization listing and GitHub REST inventory again agreed on 71 public repositories. Every default-branch commit matched the original published snapshot. The [entry check](re-audit-coverage.jsonl) records 64 repositories with a verified static link from a documented command or code entry, 2 README-only repositories, and 5 where that check left the entry link unconfirmed. A static entry link establishes the recorded link only. [Organization listing](https://github.com/orgs/SakanaAI/repositories?type=public)

The deeper checks followed selected claims through the component that consumes the result. They included controls that could change the conclusion and kept static evidence, synthetic execution, and full-system behavior separate.

## Re-evaluation of previous findings

- **JFinBench resume.** Fresh evaluation through the real scorer and aggregator confirmed that an interrupted log can change the score when an item is evaluated again. The prior proposed repair handled the previously reported cases. A new two-record CR-only control showed a compatibility gap in that proposal. [Updated report](reports/jfinbench-resume-jsonl.md)
- **TinySwallow-ChatUI initialization.** A fresh test used the script’s registered click handler with stubbed DOM and model initialization. It reproduced the failure and confirmed that the proposed scope change restores retry. [Updated report](reports/tinyswallow-init-retry.md)
- **CoffeeBench batch failure.** The ordinary batch CLI still records failed children as loaded results before the proposed fix. A separate control showed that reusing an existing trajectory with `--skip-completed` is documented behavior. [Updated report](reports/coffee-batch-failure.md)

## Additional findings

| Repository | Finding | Evidence |
| --- | --- | --- |
| JFinBench | [Correction lines can be scored using the first answer](reports/jfinbench-final-mcq-answer.md) | Reproduced |
| ALE-Bench | [A failed problem can receive another problem’s metrics in CSV](reports/ale-bench-missing-result-export.md) | Reproduced |
| AutoDiscoLS | [A reused study ID can send an old champion to a new test split](reports/autodiscols-held-out-lineage.md) | Reproduced |
| edinet2dataset | [Fiscal periods ending on February 29 and February 28 are not paired](reports/edinet2dataset-leap-year-pair.md) | Reproduced |
| mle-bench-shinka-agent | [The default rubric-off flow marks a successful evaluation as failed](reports/mle-rubric-off.md) | Reproduced |
| ab-mcts-arc2 | [A custom budget can leave no checkpoint for the evaluator](reports/arc-terminal-checkpoint.md) | Reproduced |
| SearchCast | [The reproduction guide selects series grouping using test scores](reports/searchcast-test-selection.md) | Code-supported |
| TinySwallow-ChatUI-Local | [Default startup schedules dependency analytics and a version check](reports/tinyswallow-local-startup-network.md) | Code-supported |

Evidence labels apply to the paths and conditions described in each report. The re-evaluation did not run hosted model services or reproduce published research scores. Each report records the upstream revision. None of these findings has been submitted upstream.
