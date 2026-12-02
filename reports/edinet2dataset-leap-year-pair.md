# The earnings dataset builder skips consecutive reports across a leap-year end

- **Finding ID** `EDINET2D-001`
- **Upstream repository and revision** [SakanaAI/edinet2dataset at `e0062431f3f0d490cca9085f95ba035dc1276a93`](https://github.com/SakanaAI/edinet2dataset/tree/e0062431f3f0d490cca9085f95ba035dc1276a93)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

The earnings forecasting dataset builder excludes a valid pair of annual reports when one reporting period ends on February 29 and the succeeding period ends on February 28. The omission occurs during candidate selection, before any financial features or labels are extracted.

## Expected and observed behavior

- **Expected.** The test in the builder expects February 29, 2020 to February 28, 2021 to count as a one-year shift. [Existing test](https://github.com/SakanaAI/edinet2dataset/blob/e0062431f3f0d490cca9085f95ba035dc1276a93/scripts/earnings_forecast/prepare_dataset.py#L26-L32)
- **Observed.** The helper requires equal calendar days. The pair selector requires a valid shift at both the start and the end of each period, so a valid start shift does not save the pair. [Shift helper](https://github.com/SakanaAI/edinet2dataset/blob/e0062431f3f0d490cca9085f95ba035dc1276a93/scripts/earnings_forecast/prepare_dataset.py#L17-L23) · [Pair selection](https://github.com/SakanaAI/edinet2dataset/blob/e0062431f3f0d490cca9085f95ba035dc1276a93/scripts/earnings_forecast/prepare_dataset.py#L35-L70)

## Evidence

On Windows 11 with Python 3.12.10, the test ran the pinned `test_check_one_year_shift()` and invoked `get_consecutive_2_years(data_dir)` on directories containing two synthetic metadata JSON files with `docID`, `periodStart`, and `periodEnd`. The test used the original file reader and date logic and did not invoke the financial parser or the EDINET API.

| Two reporting periods | Original eligible pairs | Candidate eligible pairs |
| --- | ---: | ---: |
| 2020-04-01 to 2021-03-31, then 2021-04-01 to 2022-03-31 | 1 | 1 |
| 2019-03-01 to 2020-02-29, then 2020-03-01 to 2021-02-28 | 0 | 1 |
| 2019-03-01 to 2020-02-29, then 2021-03-01 to 2022-02-28 | 0 | 0 |

The pinned builder samples from the eligible pairs before loading the previous and current reports. The rejected pair cannot enter that sample. [Builder consumer](https://github.com/SakanaAI/edinet2dataset/blob/e0062431f3f0d490cca9085f95ba035dc1276a93/scripts/earnings_forecast/prepare_dataset.py#L164-L187)

## Impact and limitations

The condition can remove eligible fiscal-year pairs. If a company has only this pair, it is skipped. The frequency in the retained EDINET corpus and any effect on published data or scores remain unmeasured.

## Suggested fix and verification

Keep the year and month constraints and allow the precise February 29 to February 28 transition within the next year. The candidate passed the existing shift test, retained the ordinary pair, admitted the previously excluded pair, and continued to exclude a gap exceeding one year.

## Updates

- 2026-12-02 — Initial report on the pinned revision.

## Independent builder control

A fresh local test ran the pinned builder over six synthetic company pairs. The original dropped the leap-day pair before parsing. The tested leap-day normalization placed it in the training output, retained the ordinary one-year pair and kept excluding the two-year gap. The parser and dataset writer were stubbed. Released dataset contents were outside this control.
