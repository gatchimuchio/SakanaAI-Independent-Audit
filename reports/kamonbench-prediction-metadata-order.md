# Reordered prediction records can change KamonBench composite scores

- **Finding ID** `KAMON-PRED-JOIN-001`
- **Upstream repository and revision** [SakanaAI/KamonBench at `9652205f7a8a2428d7cce0fca8955e6c1d9cf576`](https://github.com/SakanaAI/KamonBench/tree/9652205f7a8a2428d7cce0fca8955e6c1d9cf576)
- **Report date** 2026-12-03
- **Evidence status** Reproduced with pinned CLI and synthetic files
- **Upstream reference** Not submitted

## Expected and observed behavior

The inference output carries each prediction's `record_id` and image path. The prediction summary CLI takes a JSONL and can take metadata for a named split. For ID-bearing predictions, reordering rows without changing their contents should preserve which examples enter each metric. Alternatively, the CLI could refuse mismatched order. This expectation follows from the producer identities and the benchmark’s image-level evaluation. [Inference record](https://github.com/SakanaAI/KamonBench/blob/9652205f7a8a2428d7cce0fca8955e6c1d9cf576/src/kamonbench/inference.py#L125-L164) · [Summary CLI](https://github.com/SakanaAI/KamonBench/blob/9652205f7a8a2428d7cce0fca8955e6c1d9cf576/src/kamonbench/evaluation/predictions.py#L180-L211)

With metadata supplied, the summarizer checks counts and pairs rows by position. It overwrites both image-path fields and does not compare prediction identities with metadata identities. The composite filter and bootstrap then use the assigned path. [Positional join and composite filter](https://github.com/SakanaAI/KamonBench/blob/9652205f7a8a2428d7cce0fca8955e6c1d9cf576/src/kamonbench/evaluation/predictions.py#L72-L86) · [Bootstrap filter](https://github.com/SakanaAI/KamonBench/blob/9652205f7a8a2428d7cce0fca8955e6c1d9cf576/src/kamonbench/evaluation/predictions.py#L123-L128)

## Controlled reproduction

On Windows with Python 3.12.10, run the pinned `summarize-predictions` entry with `--metadata-path`, `--split test`, `--include-slices`, `--bootstrap-samples 5`, and `--output`. Supply one incorrect component prediction and one correct composite prediction. Both carry the IDs and paths of their respective metadata records. The ASCII fixture uses app-owned JSONL readers, metrics, and report assembly. Japanese conversion was substituted with the identity function for these ASCII labels. The unused HTML reporter's JSONL dependency was stubbed.

| Input | Original CLI | ID-aligned control |
| --- | --- | --- |
| Same order as metadata | Composite accuracy 1.0 | 1.0 |
| Same records in reverse order | Composite accuracy 0.0, exit 0 | 1.0 |
| An unknown ID at equal row count | Accepted | Refused |

The length-mismatch control was refused by the original CLI. The reorder changed the bootstrap accuracy interval from [1.0, 1.0] to [0.0, 0.0]. The ID-aligned control also refused duplicate prediction IDs. The comparison changed only the input order or the indicated identity.

## Impact and limitations

For independently ordered ID-bearing prediction files, the optional metadata path can put a component prediction in composite metrics and exclude the composite prediction. The in-repository inference loader uses `shuffle=False`. Its aligned input order is represented by the passing control. Training, the published prediction files, and the paper scores were outside this test. [Default inference order](https://github.com/SakanaAI/KamonBench/blob/9652205f7a8a2428d7cce0fca8955e6c1d9cf576/src/kamonbench/inference.py#L213-L225)

An identity-aware consumer can align the selected split by validated unique IDs. If supporting ID-free inputs, it can document the required order and validate it wherever an image path is available. The control exercised ID-bearing records.

## Updates

- 2026-12-03 — Reproduced order sensitivity and checked a local identity-aligned control.
