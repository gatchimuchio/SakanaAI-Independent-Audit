# The industry leaderboard defaults skip the documented predictor's output

- **Finding ID** `EDINET-INDUSTRY-PATH-001`
- **Upstream repository and revision** [SakanaAI/EDINET-Bench at `797fbb50051c14b97ee2fd88595b0a3c12432058`](https://github.com/SakanaAI/EDINET-Bench/tree/797fbb50051c14b97ee2fd88595b0a3c12432058)
- **Report date** 2026-12-03
- **Evidence status** Reproduced through the local artifact handoff
- **Upstream reference** Not submitted

## Expected and observed behavior

The README shows an industry prediction command followed by a leaderboard command without a directory argument. In a fresh workspace, the first writes under `result/industry_prediction/`, while the second looks under `result_0`, `result_1` and `result_2`. The leaderboard warns about the missing files and passes no score for the newly generated run to the table renderer. [Documented command pair](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/README.md#L43-L52) · [Predictor defaults](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/predict.py#L72-L81) · [Output path](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/predict.py#L155-L166) · [Leaderboard defaults](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/make_leaderboard.py#L257-L273) · [Collector path construction](https://github.com/SakanaAI/EDINET-Bench/blob/797fbb50051c14b97ee2fd88595b0a3c12432058/src/edinet_bench/industry_prediction/make_leaderboard.py#L39-L55)

## Controlled reproduction

Run the pinned predictor with the README arguments using a local adapter that supplies one synthetic document and a stub that emits its prediction. The pinned writer produces `result/industry_prediction/claude-3-5-sonnet-20241022/bs_cf_pl_summary.jsonl`. Run the pinned leaderboard entry point twice against these same bytes in the same fixture directory, once without arguments and once with `--result_dirs result`.

| Leaderboard arguments | Directories searched for the selected model | Model scores sent to the renderer |
| --- | --- | ---: |
| No arguments, as documented | `result_0`, `result_1`, `result_2` | 0 |
| `--result_dirs result` | `result` | 1 |

The local test ran on Windows with Python 3.12.10. Argument parsing, file operations, collector path selection and table value construction came from the pinned source. The remote dataset, model, plotting and metric/rendering libraries were isolated by adapters. The directory control changed only the leaderboard argument.

## Scope and suggested fix

Document `--result_dirs result` for the single run shown, or show the producer commands that create the expected `result_0`, `result_1` and `result_2` directories. The missing handoff applies to the documented defaults in a fresh workspace. The multi-run workflow with preexisting numbered run directories was outside this fixture.
