# Unresolved ranking responses count as winning translators

- **Finding ID** `TRANS-WINNER-001`
- **Upstream repository and revision** [SakanaAI/TransEvalnia at `8b9fd84da142f7bf1cf047124b501ec0b0405f7c`](https://github.com/SakanaAI/TransEvalnia/tree/8b9fd84da142f7bf1cf047124b501ec0b0405f7c)
- **Report date** 2026-12-03
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Expected and observed behavior

The paper defines ordering inconsistency using the number of distinct winning translations. When the ranking parser cannot extract a winner, it writes `??`. The ordering-bias report adds that placeholder to both the winner set and the best-system tally. With an unresolved observation, the report can look identical to a complete test in which the winner changed. [Paper §6.2](https://arxiv.org/html/2507.12724v1#S6.SS2) · [Ranking parser](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/rank_translations.py#L89-L111) · [Aggregation](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/scripts/ordering_bias.py#L19-L59)

## Evidence

On Windows with Python 3.12.10, run the pinned ranking parser and report function with two distinct translations in opposite orders and four controlled pairs of model replies. Pass the parser outputs directly to the report with a local JSONL reader adapter. A valid slot number resolves to the corresponding translator. A response without a ranking marker is returned as `??`.

| Replies as resolved by the parser | Reported inconsistency | Valid winners observed |
| --- | --- | --- |
| A, A | 1.00 /2 | 2 of 2 |
| A, B | 2.00 /2 | 2 of 2 |
| A, unresolved | 2.00 /2 | 1 of 2 |
| unresolved, unresolved | 1.00 /2 | 0 of 2 |

The distinct-translation control keeps the order-count behavior from TRANS-PERM-001 out of this test. The reference calculation reports valid coverage separately and leaves the complete two-order comparison undefined when a winner is missing.

## Impact and limits

The reported number can treat an unparsed response as a change of winner or present two unparsed responses as minimum inconsistency. The fixture establishes the aggregation behavior at the pinned revision. It does not estimate real parse-failure frequency or the effect on published tables.

## Suggested follow-up

Report unresolved rankings and analyzed permutations separately. Keep unresolved values out of the winning-translator set and state how incomplete groups enter any cross-group average. The reference calculation was tested locally. A production change was not applied.
