# Resuming can label an earlier reasoning setting as the current one

- **Finding ID** `JFIN-004`
- **Upstream repository and revision** [SakanaAI/JFinBench at `63f02fa079442ee7b1657ad2307d934fe5fad475`](https://github.com/SakanaAI/JFinBench/tree/63f02fa079442ee7b1657ad2307d934fe5fad475)
- **Report date** 2026-12-03
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Expected and observed behavior

The no-tools evaluation accepts a reasoning-effort setting and writes a summary that records that setting. Its documentation makes reasoning effort part of the paper's evaluation conditions. If a run resumes from a reused directory, the summary should describe the generation setting of the records actually counted, or the tool should refuse to resume under changed conditions. [Evaluation settings](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/README.md#L60-L77) · [Summary writer](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L85-L98)

The output directory is keyed by the model and run number. The reader treats a matching item ID as complete without checking the earlier request settings. It then writes the current command's `reasoning_effort` into the summary. The same path can therefore present old results under a new label. [Output path](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L43-L49) · [Resume and record handling](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L64-L85)

## Controlled reproduction

On Windows with Python 3.12.10, execute the pinned no-tools CLI body, grader, aggregate, and file writes with one synthetic CPA multiple-choice item. Replace the dataset loader and model client with local stubs. The model stub returns a wrong answer at `low` and a correct answer at `max`.

| Call | Model calls | Summary label | Synthetic CPA score |
| --- | --- | --- | --- |
| First run, `low` | One at `low` | `low` | 0 |
| Same directory and same setting | None | `low` | 0 |
| Same directory, only effort changed to `max` | None | `max` | 0 |
| Fresh directory at `max` | One at `max` | `max` | 100 |

A trial guard saved generation settings with the run directory. It allowed same-setting reuse, rejected changed settings without overwriting the summary, and allowed the independent `max` run. It also refused to assume an identity for existing result files without a manifest. The tests establish the effect of changing reasoning effort. They do not establish all fields that should belong in a production run identity, simultaneous-writer behavior, or the impact on published scores.

## Suggested fix and workaround

Persist and verify the effective evaluation identity before reusing records, or isolate artifacts by that identity. Historical outputs need an explicit, evidence-based adoption policy. Separate `--out` directories keep the tested settings apart at the audited revision.
