# The documented industry-prediction entry point selects the training split

- **Finding ID** `EDINET-INDUSTRY-SPLIT-001`
- **Upstream repository and revision** [SakanaAI/EDINET-Bench at `797fbb50051c14b97ee2fd88595b0a3c12432058`](https://github.com/SakanaAI/EDINET-Bench/tree/797fbb50051c14b97ee2fd88595b0a3c12432058)
- **Report date** 2026-12-03
- **Evidence status** Reproduced with a local dataset and model adapter
- **Upstream reference** Not submitted

## Expected and observed behavior

The linked EDINET-Bench paper separates the industry-prediction test population from the training split used for baselines. The repository's evaluation instructions give one industry predictor command. That entry point hard-codes `split="train"` without a split argument. The written rows include document IDs, labels and predictions. The output path and rows carry no split identifier, and the leaderboard uses the label and prediction fields without checking which split produced them. [Paper v2, Sections 3.3 and 4](https://arxiv.org/html/2506.08762v2#S3.SS3) · [Documented workflow](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/README.md#L43-L52) · [Predictor entry point and output](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/predict.py#L119-L166) · [Output schema](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/predict.py#L15-L34) · [Leaderboard reader and scoring](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/make_leaderboard.py#L41-L81)

## Controlled reproduction

On Windows with Python 3.12.10 and UTF-8 mode, run the pinned predictor entry point with its documented arguments and the actual JSONL writer. Substitute a local dataset adapter returning one synthetic report per split. The training report is labeled Food, the test report Banks. A model stub returns Banks throughout. Hold the prediction arguments, supplied data and response constant, then change only `split="train"` to `split="test"` in a temporary copy. Use a fresh fixture directory for each run. The pinned leaderboard collector reads the generated file with `--result_dirs result` so its directory defaults do not confound the split control.

| Predictor variant | Dataset request and written ID | Accuracy calculated from the generated file |
| --- | --- | --- |
| Pinned entry point | `train` / `train-1` | `0.00` |
| One-line test control | `test` / `test-1` | `1.00` |

Both variants wrote `result/industry_prediction/claude-3-5-sonnet-20241022/bs_cf_pl_summary.jsonl` within their fixture directory. The test executed the pinned argument parsing, predictor processing, JSONL writing and leaderboard collection. The dataset, external model and rendering/metric-library boundaries were isolated. Accuracy was checked independently as exact-match count divided by sample count.

## Scope and suggested fix

If the documented command is intended for held-out results, select the test split by default and preserve the split in the run provenance and output path. A training-split workflow can remain available when explicitly selected and labeled. The control establishes the released entry point's split selection and an observable score change on synthetic inputs. The dataset contents, actual model behavior, and how the paper's reported scores were produced were outside this test.
