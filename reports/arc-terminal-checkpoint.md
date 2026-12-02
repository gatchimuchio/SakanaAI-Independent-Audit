# Custom ARC search budgets can leave no checkpoint to evaluate

- **Finding ID** `A-ARC-001`
- **Upstream repository and revision** [SakanaAI/ab-mcts-arc2 at `d1f512ca5107dbb84cecdf75ed2bd2054b320917`](https://github.com/SakanaAI/ab-mcts-arc2/tree/d1f512ca5107dbb84cecdf75ed2bd2054b320917)
- **Report date** 2026-12-02
- **Evidence status** Reproduced in an isolated producer and consumer test
- **Upstream reference** Not submitted

## Summary and scope

When an experiment reaches a custom answer count outside the periodic checkpoint schedule, it can finish without writing the state requested by the evaluation script. With an exact checkpoint path, the evaluator skips the task before loading scores.

## Expected and observed behavior

- **Expected.** The README presents the search budget as configurable and describes evaluating the generated answers after running an experiment. A matching evaluation invocation should be able to consume the terminal state. The last sentence is an inference from the documented workflow. [Experiment and evaluation instructions](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/README.md#L43-L68)
- **Observed.** The producer saves only at multiples of ten or powers of two. The consumer formats the requested filename and excludes the task if it is missing. [Checkpoint production](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/experiments/arc2/run.py#L196-L214) · [Consumer](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/eval/proc_results.py#L63-L82)

## Evidence

On Windows 11 with Python 3.12.10, run the pinned checkpoint loop with a stand-in for the search that adds one answer per step. Use real files. Pass the matching budget-specific checkpoint path into the evaluator's pinned load and aggregation loop, with a stand-in task and a synthetic cached evaluation record. A cached record alone cannot satisfy the evaluator's prior checkpoint check.

| Budget | Terminal answers | Original latest checkpoint | Task reaches evaluation aggregation | After saving the last iteration |
| --- | ---: | ---: | --- | --- |
| 250 | 250 | 250 | Yes | Yes |
| 251 | 251 | 250 | No | Yes, checkpoint 251 |
| 256 | 256 | 256 | Yes | Yes |

## Impact and limitations

The shipped evaluation shell script selects 250, which passed the checkpoint control. With a matching custom evaluation path, the missing checkpoint can exclude a task. With the unchanged 250 path, the evaluator can consume the earlier state instead. The test used a stand-in search, one synthetic task and cached scores. It did not run TreeQuest, external model calls, or ARC scoring. [Shipped evaluation settings](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/scripts/run_eval.sh#L3-L16)

## Suggested fix and verification

Save the terminal checkpoint in addition to the scheduled checkpoints. Adding the final-iteration condition restored the 251 state and preserved the 250 and 256 controls in the same test.

## Updates

- 2026-12-02 — An earlier code-supported observation was reproduced through the checkpoint producer and consumer with synthetic inputs.
