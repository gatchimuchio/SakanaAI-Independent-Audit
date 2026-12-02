# The earnings dataset builder assigns the documented split date to test

- **Finding ID** `EDINET2D-002`
- **Upstream repository and revision** [SakanaAI/edinet2dataset at `e0062431f3f0d490cca9085f95ba035dc1276a93`](https://github.com/SakanaAI/edinet2dataset/tree/e0062431f3f0d490cca9085f95ba035dc1276a93)
- **Report date** 2026-12-02
- **Evidence status** Reproduced through the builder with synthetic numbered examples
- **Upstream reference** Not submitted

## Expected and observed behavior

The linked EDINET-Bench paper defines the earnings split using the prior report's fiscal-year start date, with January 1, 2020 included in train. The builder checks only whether the year is less than 2020 and writes everything else to test. This excludes the boundary date from train while agreeing on the preceding and following dates. [Paper v2, Section 3.3](https://arxiv.org/html/2506.08762v2#S3.SS3) · [Builder filtering and output](https://github.com/SakanaAI/edinet2dataset/blob/e0062431f3f0d490cca9085f95ba035dc1276a93/scripts/earnings_forecast/prepare_dataset.py#L195-L215)

## Controlled reproduction

The pinned builder main, metadata reader and pair selector ran with synthetic report files on Windows 11 and Python 3.12.10. A local financial-parser stub carried each previous report's date forward. A small Dataset adapter exercised the builder's own filtering and captured the rows sent to train and test. Each boundary fixture had a valid pair and reached both variants' split logic.

| Previous report start | Paper rule | Pinned builder | Full-date candidate |
| --- | --- | --- | --- |
| 2019-12-31 | Train | Train | Train |
| 2020-01-01 | Train | Test | Train |
| 2020-01-02 | Test | Test | Test |

The candidate compares the parsed date to the inclusive cutoff and changes only the equality case in this test. The same company pairs reached the parser in both runs.

## Scope and suggested fix

If the intent is to reproduce the linked rule, use the full fiscal start date and include equality. If the year-only rule is intentional, document the difference in the builder. The split of the published dataset, the presence of any affected released row, and the scores in the paper were outside this test.
