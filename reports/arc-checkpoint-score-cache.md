# Replacing an ARC checkpoint can leave its exported scores stale

- **Finding ID** `A-ARC-002`
- **Upstream repository and revision** [SakanaAI/ab-mcts-arc2 at `d1f512ca5107dbb84cecdf75ed2bd2054b320917`](https://github.com/SakanaAI/ab-mcts-arc2/tree/d1f512ca5107dbb84cecdf75ed2bd2054b320917)
- **Report date** 2026-12-03
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Expected and observed behavior

The documented evaluation command processes saved experiment results. With a newly written checkpoint at the supplied path, the exported results should correspond to that input. This is an inference from the consumer's input contract. The producer can write the same budget-specific checkpoint path again. The evaluator loads current checkpoint bytes but selects existing processed results solely by whether the adjacent JSON file exists. [Workflow](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/README.md#L48-L68) · [Checkpoint write](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/experiments/arc2/run.py#L196-L214) · [Cache and export](https://github.com/SakanaAI/ab-mcts-arc2/blob/d1f512ca5107dbb84cecdf75ed2bd2054b320917/eval/proc_results.py#L63-L133)

## Evidence

On Windows with Python 3.12.10, run the pinned evaluator's main function with synthetic local checkpoint files, a deterministic node-scoring adapter and a CSV adapter. Score a first checkpoint with value 0. Replace just the checkpoint bytes at the same path with a state that scores 1. Compare that run with the same new checkpoint bytes at a fresh path.

| Step | Pinned output | Candidate with checkpoint digest |
| --- | ---: | ---: |
| First input | 0 | 0 |
| Same input again | 0, cache reused | 0, cache reused |
| Changed checkpoint bytes at same path | 0, old cache reused | 1, recomputed |
| Changed checkpoint bytes at fresh path | 1 | 1 |

The replaced file has a different digest from the first checkpoint. The replaced and fresh-path checkpoints have identical digests. The stale run does not invoke node scoring.

## Impact and limits

Reusing a checkpoint path can produce a successful CSV export for an earlier state. Using a distinct experiment path avoids this particular cache collision. This test used self-created checkpoint files and synthetic node scores. It did not run TreeQuest, the benchmark judge, external models or a multi-process writer.

## Suggested fix and verification

Bind the processed output to the checkpoint bytes and recompute when the identity is absent or differs. The tested digest guard preserved reuse for unchanged inputs and recomputed the replacement. A production cache may also need task and scoring-configuration identity. Those dimensions and concurrent writes were outside this test.
