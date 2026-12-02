# Disabling text feedback makes a valid evaluation fail

- **Finding ID** `A-MLE-001`
- **Upstream repository and revision** [SakanaAI/mle-bench-shinka-agent at `c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c`](https://github.com/SakanaAI/mle-bench-shinka-agent/tree/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

The Shinka adapter reads the validation and test scores successfully but marks the candidate incorrect when text feedback is disabled. The aggregate refers to rubric values that are only assigned when text feedback is enabled. The wrapper writes `correct=false` and `combined_score=-10` to the files consumed by the evolution runner.

## Expected and observed behavior

- **Expected.** The standard profile omits `USE_TEXT_FEEDBACK`, while the separately named feedback profiles enable it. The evaluator treats an absent value as false. The expected behavior inferred from these profiles is that the adapter still reports a valid validation score, with no rubric penalty, when the optional feedback step is disabled. The evolution runner uses `combined_score` as its optimization target. [Profiles](https://github.com/SakanaAI/mle-bench-shinka-agent/blob/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c/agents/shinka/config.yaml#L4-L35) · [Evaluator entry](https://github.com/SakanaAI/mle-bench-shinka-agent/blob/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c/agents/shinka/evaluate.py#L274-L297) · [Optimization target](https://github.com/SakanaAI/mle-bench-shinka-agent/blob/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c/agents/shinka/run_evo.py#L37-L45)
- **Observed.** The disabled branch skips assigning `n_passes`, `rubrics`, and `feedbacks`. The first unconditional read, `n_passes / len(rubrics)`, raises `UnboundLocalError`. The wrapper handles the exception and writes a failed result using the error score. [Aggregation](https://github.com/SakanaAI/mle-bench-shinka-agent/blob/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c/agents/shinka/evaluate.py#L220-L259) · [Wrapper and result writing](https://github.com/SakanaAI/mle-bench-shinka-agent/blob/c62bc4699cb3c5d52705e5f4fd6aaa70666fb49c/agents/shinka/shinka_wrap_eval.py#L147-L208)

## Evidence

On Windows with Python 3.12.10, invoke the pinned evaluator’s `main(program_path, results_dir)` with its original aggregation function, wrapper, and JSON writers. Substitute a synthetic candidate passing validation, validation/test scores of `0.73`/`0.69`, and a one-item rubric judge. Read `correct.json` and `metrics.json` from the actual output directory. Keep the candidate and scores fixed across controls.

| Fixture | Original | Proposed fix |
| --- | --- | --- |
| `USE_TEXT_FEEDBACK` absent | `correct=false`, score `-10`, unbound `n_passes` | `correct=true`, score `0.73` |
| Feedback on, one rubric pass | `correct=true`, score `0.73` | Same |
| Feedback on, zero rubric passes | `correct=true`, score `-9.27` | Same |

## Impact and limitations

The result files can make the consumer treat a valid candidate as an evaluation failure. This check evaluated those files and did not infer failure from the evaluator process exit status. Candidate training, the rubric model, Docker, Kaggle service calls, and a complete evolution run were outside the test.

## Suggested fix and verification

Initialize rubric-dependent fields before the optional branch and use zero penalty when feedback is disabled. Keep the existing penalty calculation for a nonempty enabled rubric list. The synthetic run confirmed disabled, enabled passing, and enabled failing cases after this change.

## Updates

- 2026-12-02 — Reproduced the failure at the evaluator’s normal entry and checked the written result files.
