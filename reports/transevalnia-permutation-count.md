# Identical translation text can make the permutation count smaller than the winner count

- **Finding ID** `TRANS-PERM-001`
- **Upstream repository and revision** [SakanaAI/TransEvalnia at `8b9fd84da142f7bf1cf047124b501ec0b0405f7c`](https://github.com/SakanaAI/TransEvalnia/tree/8b9fd84da142f7bf1cf047124b501ec0b0405f7c)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Expected and observed behavior

The paper defines inconsistency as the mean count of distinct winners per source, with the number of tested permutations as its upper bound. The released script counts winner identities but counts orders using only the translation texts. When two translators produce identical text, swapping their positions can preserve the text tuple while changing the order of translator identities. [Paper §6.2](https://arxiv.org/html/2507.12724v1#S6.SS2) · [README](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/README.md#L38-L40) · [Aggregation](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/scripts/ordering_bias.py#L31-L50)

## Evidence

On Windows with Python 3.12.10, run the pinned permutation function, ranking parser and `ordering_bias.main` with a synthetic source and two translators. Use two orders, A/B and B/A, and stub the model reply to choose the first slot. The permutation function moves translator IDs with the text and evaluations. The ranking function resolves the selected slot to its translator ID. The final consumer reports **2.00 /1** when both texts are identical. [Permutation producer](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/utils.py#L26-L50) · [Winner mapping](https://github.com/SakanaAI/TransEvalnia/blob/8b9fd84da142f7bf1cf047124b501ec0b0405f7c/rank_translations.py#L89-L111)

| Input and fixed model response | Original result | Identity-aware order count |
| --- | --- | --- |
| Identical texts, first slot wins both times | 2.00 /1 | 2.00 /2 |
| Distinct texts, first slot wins both times | 2.00 /2 | 2.00 /2 |
| Identical texts, A wins both times | 1.00 /1 | 1.00 /2 |

## Impact and limitations

The printed permutation count can understate the number of tested translator orders, making the output inconsistent with its stated range. The test used synthetic inputs and stubbed model and JSONL boundaries. The ten shipped sample records contained no repeated translation text within a record. The full corpora and the paper's reported results were outside the test scope.

## Suggested fix and verification

Count each tested order by a stable ordered candidate identity, such as the translator/text pairs when those pairs identify the candidates. If the intended unit is instead unique wording order, define the winner unit and range consistently with it. Changing the order key alone to the ordered pairs preserved the distinct-text control and resolved the denominator in both identical-text controls. Unequal permutation coverage and formats outside the TransEvalnia records were not checked.

## Updates

- 2026-12-02 — Published a code and synthetic execution result at the pinned revision.
