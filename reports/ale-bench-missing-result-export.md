# ALE-Bench CSV export can assign a successful score to a failed problem

- **Finding ID** `ALE-CSV-001`
- **Upstream repository and revision** [SakanaAI/ALE-Bench at `8ba16e6baf743aa8736516c45d1c52afdbd4de99`](https://github.com/SakanaAI/ALE-Bench/tree/8ba16e6baf743aa8736516c45d1c52afdbd4de99)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

When a method has a missing rank or performance on one problem, the CSV exporter can duplicate another problem's values into the missing row or fail to write the table. This affects the cross-problem output consumed by researchers comparing evaluation methods.

## Expected and observed behavior

- **Expected.** An exported problem row preserves that problem's rank and performance or leaves unavailable fields blank. This follows from the documented cross-problem statistics and the CSV's problem ID index. [Evaluation outputs](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/docs/evaluation.md#L169-L205)
- **Observed.** A per-method private evaluation exception can produce null scores that are saved in the problem's results. Aggregation drops the null scores from its lists but retains the problem ID, then the exporter passes the shorter lists with the full problem index to pandas. [Null producer](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/evaluate.py#L138-L151) · [Aggregation](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/analyze_results.py#L87-L145) · [Export](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/analyze_results.py#L259-L284)

## Evidence

On Windows 11 with Python 3.12.10 and pandas 3.0.6 from the pinned lockfile, write one `final_results.json` and one `total_cost.json` per synthetic problem. Mark the problem's file as successfully produced. For the failure case, use the evaluator's per-method failure record with JSON null rank and performance. Run the pinned `aggregate_results`, `make_result_table`, and pandas `to_csv` in the same sequence used by the CLI. [CLI consumer](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/__main__.py#L505-L515)

| Input for one evaluation method | CSV outcome |
| --- | --- |
| Two problems with ranks 20 and 30 | Both rows retain their original ranks |
| Two problems with rank 20 and one null rank | Both rows report rank 20. Performance is also copied into the failed row. |
| Three problems with ranks 20, null, and 40 | Export raises `ValueError: Length of values (2) does not match length of index (3)`. |

The public issue list was checked across all states on 2026-12-02. Issue #41 concerns the earlier private-evaluation path aborting when an identical solution tries to reuse a missing file. The test here starts with successfully written result records and exercises their CSV consumer. [Upstream issue #41](https://github.com/SakanaAI/ALE-Bench/issues/41)

## Impact and limitations

The CSV can misstate a failed problem's score or stop downstream export even when the aggregate JSON has been saved. The test used synthetic results shaped like the private evaluator's records. It did not execute the full benchmark, run a real judge or model, or establish any change to published results.

## Suggested fix and verification

Keep the problem ID with every value used for table export and preserve missing values in their own rows. Compute numeric statistics on available scores independently and report their actual counts. A fix should preserve the complete-data control, leave the two-problem failed row blank, and export all three rows in the length-mismatch case. No patch was tested.

## Updates

- 2026-12-02 — Recorded the CSV export issue against the pinned revision.

## Independent CSV control

A new Windows 11 run with Python 3.12.10 and pandas 3.0.6 passed synthetic per-problem results through the pinned aggregator and the CLI CSV-writing statements. With two problems and one missing rank/performance, the CSV put the observed 7 and 0.7 on both rows. With three problems and two observed values, export raised a length mismatch. The complete control retained each problem’s own values. The fixture covered export behavior, without running the judge.
