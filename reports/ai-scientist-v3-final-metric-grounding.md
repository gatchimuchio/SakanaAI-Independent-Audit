# Accepted final metric names can block paper preparation

- **Finding ID** `ASV3-FINAL-METRIC-ID-001`
- **Upstream repository and revision** [SakanaAI/AI-Scientist-v3 at `f8ae47d324edcb6c0d430552f1c7729748c0d411`](https://github.com/SakanaAI/AI-Scientist-v3/tree/f8ae47d324edcb6c0d430552f1c7729748c0d411)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary

The task contract accepts distinct final metric names that the paper phase cannot convert into distinct grounding-source IDs. Final metrics can satisfy the task contract and produce a verifiable, qualified result while manuscript data preparation still stops on the names alone.

## Expected and observed behavior

- **Expected.** For a task intended to produce a paper, every final metric name accepted by its contract should have a unique grounding ID, or the incompatible declaration should be rejected before final evaluation. This is an integration expectation from the documented final-to-paper workflow and the intended use of scalar metric IDs. [Pipeline stages](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/README.md#L351-L362) · [Evidence roles](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/docs/evaluation_evidence.md#L59-L66)
- **Observed.** The task contract enforces uniqueness of the original names, and the final verifier checks the original name set against the measured output and contract. Paper assembly then folds case and replaces runs of characters outside lowercase ASCII letters and digits with `_`, strips leading and trailing `_`, and rejects an empty or repeated result. [Contract parser](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/src/investigation/task_contract.py#L316-L331) · [Final metric check](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/src/final_evaluation/runner.py#L285-L318) · [Paper consumer](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/src/orchestrator/paper_data.py#L134-L150)

## Evidence

On Windows 11 with Python 3.12.10, run the pinned task parser, the selected final metric and manifest verification functions, and the paper merge on synthetic artifact sets. Use the same verification routines for both task and program digests and omit optional episode evidence. The test does not start an evaluator, run a container, or write a manuscript. [Manifest verification](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/src/final_evaluation/runner.py#L336-L463) · [Merge call in paper data assembly](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/src/orchestrator/paper_data.py#L1007-L1017)

| Final metric declarations | Final-artifact verification | Paper merge |
| --- | --- | --- |
| `accuracy-top1`, `accuracy_top5` | Completed, qualified | Both grounding IDs present, with values 0.25 and 0.5 |
| `accuracy-top1`, `accuracy_top1` | Completed, qualified | Rejected because both names map to `final.metric.accuracy_top1` |
| `平均精度` | Completed, qualified | Rejected because normalization leaves an empty suffix |

The parser rejects exact duplicate declarations. The metric validator rejects an omitted declared value. The two cases above reach the paper consumer after those checks pass. A separate control confirmed that `allow_not_qualified` preserves the actual `not_qualified` outcome, so this observation is independent of the manuscript eligibility policy. [Outcome policy](https://github.com/SakanaAI/AI-Scientist-v3/blob/f8ae47d324edcb6c0d430552f1c7729748c0d411/docs/paper_final_outcomes.md#L3-L19)

## Impact and suggested follow-up

A custom contracted task using these names can encounter a paper-phase error after completing final evaluation. This test establishes the contract-to-consumer mismatch. It does not measure its incidence in shipped tasks or change the interpretation of any accepted score.

Use a shared naming contract from validation to grounding creation. One option is to reject incompatible declarations early for tasks that require a paper. Another is to use a deterministic, collision-free encoding while preserving existing IDs for compatible names. The positive control shows that choosing distinct ASCII grounding suffixes avoids the error at the audited revision. Neither implementation change was tested.
