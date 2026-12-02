# ALE-Bench exports missing evaluation cost as zero

- **Finding ID** `ALE-COST-001`
- **Upstream repository and revision** [SakanaAI/ALE-Bench at `8ba16e6baf743aa8736516c45d1c52afdbd4de99`](https://github.com/SakanaAI/ALE-Bench/tree/8ba16e6baf743aa8736516c45d1c52afdbd4de99)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Result

When a successful problem has final results but no `total_cost.json`, the aggregation logs a warning and writes numeric zeros for its cost and token count. The aggregated JSON and per-method CSV are byte-for-byte equivalent to those for an explicit zero-cost, zero-token record. The documented output uses this file for estimated API cost. [Output layout](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/docs/evaluation.md#L170-L203)

## Mechanism

The aggregate loads each problem's cost artifact separately. A missing file leaves that problem absent from the cost map. During aggregation, lookup defaults supply integer zero for tokens and floating-point zero for cost. Both are included as observations in the statistics. The final output block writes those statistics and uses the same data for per-method CSV export. [Missing-file branch](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/analyze_results.py#L38-L68) · [Fallback and statistics](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/analyze_results.py#L95-L145) · [Final export](https://github.com/SakanaAI/ALE-Bench/blob/8ba16e6baf743aa8736516c45d1c52afdbd4de99/src/ale_bench_eval/__main__.py#L505-L515)

## Reproduction

A local probe used two synthetic successful problems, the pinned analyzer, the pinned CLI's final export statements, Python 3.12.10 and pandas 3.0.6. Rank and performance were present in both cases. Problem 1 had a cost of 2.5 and 100 tokens. Problem 2 supplied explicit cost and tokens of zero in the control. Removing only problem 2's cost artifact left both output files unchanged. The exported cost values were still [2.5, 0.0], with count 2 and mean 1.25. The missing-file warning was the sole distinction observed.

## Impact

Downstream consumers of the documented JSON or CSV cannot distinguish incomplete cost data from a genuinely zero-cost run. Comparisons based on the recorded mean can therefore include invented zero observations. This was verified at the export boundary with fixture files. API billing and full evaluation runs were not tested. Preserving missing values by problem ID and reporting cost coverage separately would keep the distinction visible.
