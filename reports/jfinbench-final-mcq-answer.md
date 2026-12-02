# Multiple-choice grading can use an earlier answer instead of the final one

- **Finding ID** `JFIN-002`
- **Upstream repository and revision** [SakanaAI/JFinBench at `63f02fa079442ee7b1657ad2307d934fe5fad475`](https://github.com/SakanaAI/JFinBench/tree/63f02fa079442ee7b1657ad2307d934fe5fad475)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

JFinBench documents grading a multiple-choice response using its final answer line. The grader can choose an earlier answer when the response gives a correction. It stops at the first match for the first recognized prefix, so prefix priority can also outweigh answer position.

## Expected and observed behavior

- **Expected.** Use the final explicit answer to grade the question. [Scoring contract](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/README.md#L88-L95)
- **Observed.** Given an earlier `Answer: 1` and a final `Answer: 2`, the pinned grader returned `(0.0, "extracted 1")` with gold answer `2`. [Choice extraction](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/src/jfinbench/judges.py#L99-L113) · [MCQ grading branch](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/src/jfinbench/judges.py#L124-L140)

## Evidence

On Windows 11 with Python 3.12.10, the test called the original `grade("mcq", question, "2", response, judge, 2)` from the pinned standard-library module. Every parseable response below bypassed the judge. The malformed-response control used a judge stub that returned `correct: yes`.

| Response | Original grade | Candidate grade |
| --- | ---: | ---: |
| `Answer: 2` alone | 1 | 1 |
| `Answer: 1` followed by a correction ending in `Answer: 2` | 0 | 1 |
| `Answer: 1` followed by a correction ending in `回答: ２` | 0 | 1 |
| No explicit answer marker | 1 via fallback | 1 via fallback |

The pinned aggregate also consumed the original grade. On a single synthetic CPA item its output was 0 for the correction case and 100 for the final-only control. These values describe the synthetic item. [No-tools call and persistence](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L51-L61) · [Aggregate consumer](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L76-L96)

## Impact and limitations

When a parseable earlier answer differs from the final choice, the grade can reflect the earlier answer. The test covered two answer markers on separate lines and the documented fallback path. It did not estimate how often published runs include such responses or how those runs would have scored under a change.

## Suggested fix and verification

A candidate selected the last matching answer marker by response position across the recognized prefixes, then validated the option number. It corrected both cases and preserved the single-marker and malformed-response controls. Broader response formatting and line-boundary rules were not tested.

## Updates

- 2026-12-02 — Initial report on the pinned revision.

## Independent positive and negative controls

The pinned grader also accepted the wrong final answer when an earlier answer was correct. `Answer: 2` followed by `Answer: 1` scored 1 for gold answer 2. The reversed ordering scored 0 for the same gold, including when the final line used a Japanese answer prefix and a full-width digit. This establishes both false positives and false negatives for the tested format.

The position-only candidate corrected those examples. It also selected `Answer: 1` inside trailing prose after an explicit `Answer: 2` line. A separate line-bounded candidate selected the last whole answer line across supported prefixes and preserved the mocked malformed-answer fallback. It passed six explicit-answer cases, including quoted leading and trailing prose, and one malformed case. These are local grader controls. They do not establish how often the response forms occur in evaluation data. [Documented answer-line contract](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/README.md#L88-L95) · [Pinned extractor and grader](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/src/jfinbench/judges.py#L99-L140)
