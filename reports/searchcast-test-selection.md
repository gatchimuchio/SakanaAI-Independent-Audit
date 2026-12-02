# The SearchCast reproduction guide selects series grouping using test scores

- **Finding ID** `SEARCHCAST-001`
- **Upstream repository and revision** [SakanaAI/SearchCast at `9a12b22525d787c0e0f919b2bd5b26fec5d64d03`](https://github.com/SakanaAI/SearchCast/tree/9a12b22525d787c0e0f919b2bd5b26fec5d64d03)
- **Report date** 2026-12-02
- **Evidence status** Code-supported
- **Upstream reference** Not submitted

## Summary and scope

The public reproduction instructions recommend choosing the series group size with the lowest mean Local MSE in `benchmark_comparison.csv`. That file reports metrics computed on test targets. Following that procedure uses the same test scores to select the group size and to describe its performance.

## Expected and observed behavior

- **Expected.** The paper describes chronological validation for tuning and a held-out test set for evaluation. A test score for a series group size treated as selected before testing requires a separate selection criterion or evaluation sample. The paper explicitly describes the inner Optuna search. The independence requirement for outer group-size selection is an evaluation inference. [Paper v2, grouped search](https://arxiv.org/html/2606.27282v2#S3.SS3) · [Evaluation protocol](https://arxiv.org/html/2606.27282v2#S4.SS1)
- **Observed.** Each per-group Optuna search receives its validation-fold objective, but the public outer sweep tells the reader to choose by mean Local MSE in the final comparison CSV. The CSV takes its target windows from the test start onward. [Local objective and folds](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L887-L924) · [Group-size selection instructions](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/scripts/reproduce.sh#L2-L12) · [Test CSV producer](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L1406-L1419)

## Evidence

Trace the target index used in the comparison CSV. The series starts at `test_start - global_lookback`, and the target slice of its first window begins at offset `global_lookback`, so its first target is at `test_start`. The outer script runs one comparison for each supported group size and tells the reader to pick the smallest average of those test metrics. The script itself emits the results and selection instruction. The reader supplies the final choice. [Run loop and selection message](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/scripts/reproduce.sh#L26-L56)

## Impact and limitations

This procedure yields a test-set-selected score when used to pick and report a single configuration on one test split. A descriptive sweep can report this transparently. The code trace does not show that the inner Optuna objective uses test targets. It also does not establish which group-size selection protocol produced the paper’s reported table or whether the numerical conclusions would change.

## Suggested fix and verification

State the data split used for each selection decision. For an independent final comparison, select the group size on validation data, freeze it, and evaluate it on a test sample not used for selection. No forecasting run or proposed protocol was executed for this report.

## Updates

- 2026-12-02 — Published the code-supported observation about the public reproduction procedure.

## Independent test-window control

A new index-tagged fixture exercised the pinned final comparison writer using the shipped Exchange row count and canonical split. All four output rows used targets beginning at zero-based index 6071 and ending at 7587. The scoring calculation was replaced by an index recorder. This confirms the CSV’s test-window provenance and leaves the protocol used for the paper’s table unverified.
