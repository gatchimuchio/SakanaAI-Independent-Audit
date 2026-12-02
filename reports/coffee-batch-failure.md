# CoffeeBench includes failed runs in the batch summary

- **Finding ID** `A-COFFEE-001`
- **Upstream repository and revision** [SakanaAI/CoffeeBench at `f862b2d83978d15af82709f7b08715e8949a6eba`](https://github.com/SakanaAI/CoffeeBench/tree/f862b2d83978d15af82709f7b08715e8949a6eba)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

When a seed process fails and its output directory contains a readable `run.json`, the batch runner includes that file in the aggregate and exits with status `0`. The file may be a trajectory from an earlier run or a partial trajectory written before the current failure. The affected path is a batch in which the seed is launched.

## Expected and observed behavior

- **Expected** The batch should identify a launched seed that exits nonzero as failed and preserve its trajectory for diagnosis. This expectation follows from the launcher's explicit `FAIL` status and the summarizer's description of its input as a finished run. [Launcher](https://github.com/SakanaAI/CoffeeBench/blob/f862b2d83978d15af82709f7b08715e8949a6eba/coffeebench/experiment.py#L95-L121) · [Summarizer](https://github.com/SakanaAI/CoffeeBench/blob/f862b2d83978d15af82709f7b08715e8949a6eba/coffeebench/experiment.py#L45-L57)
- **Observed** The launcher printed failure for two seeds. The aggregate nevertheless recorded both as `loaded: true` and included their net income alongside the successful seed. The batch exited with status `0`.

## Evidence

The launcher returns the child's exit code. The batch loop discards it and immediately passes `run.json` to the summarizer. The simulation entry point can write a partial trajectory before re-raising an exception. [Batch loop](https://github.com/SakanaAI/CoffeeBench/blob/f862b2d83978d15af82709f7b08715e8949a6eba/coffeebench/experiment.py#L177-L204) · [Partial-save path](https://github.com/SakanaAI/CoffeeBench/blob/f862b2d83978d15af82709f7b08715e8949a6eba/coffeebench/main.py#L835-L857)

On Windows 11 with Python 3.12.10, the pinned batch CLI and configuration parser ran against a local fixture standing in for the simulation entry point. The fixture used real child processes and files. Its TOML configured seeds `1, 2, 3` for 90 days. The initial directory for seed `1` held a valid earlier trajectory. The test ran with `--skip-completed` omitted.

```text
python -s -B -m coffeebench.experiment --config synthetic.toml --max_days 90
```

| Seed | Child behavior | Original aggregate | Aggregate with proposed fix |
| --- | --- | --- | --- |
| 1 | Exit `2` before writing, leaving an older trajectory | Loaded, net income `77` | Failed, child status `2` |
| 2 | Write a partial trajectory through day 5 and exit `1` | Loaded, net income `12` | Failed, child status `1` |
| 3 | Write a complete trajectory and exit `0` | Loaded, net income `55` | Loaded, net income `55` |

## Impact and limitations

A caller relying on the process exit status or aggregate can treat failed seeds as completed runs and use their results in a comparison. The check covered one pinned revision, the batch CLI, and synthetic trajectories. It did not exercise the original simulation, hosted model APIs, other platforms, or published scores.

## Suggested fix and verification

Use the return value from `_run_one` to record a failed seed before reading its trajectory. Continue processing the remaining seeds and write the aggregate, then return a nonzero batch status if any launched seed failed. Under the same fixture, the patched batch exited with status `1`, preserved both failed trajectories, and retained the successful seed's result.

## Re-audit

A separate local fixture reproduced the results through the batch CLI. The original aggregate marked trajectory files from both failed children as loaded. The proposed change preserved each failed status, and the all-success control exited zero.

With `--skip-completed` explicitly enabled, a run could reuse a trajectory recorded with a different day limit. The help defines completed runs by whether the trajectory file exists. This is a separate, documented branch and the batch failure finding concerns seeds that actually ran. [Flag definition](https://github.com/SakanaAI/CoffeeBench/blob/f862b2d83978d15af82709f7b08715e8949a6eba/coffeebench/experiment.py#L31-L36)

## Updates

2026-12-02 — Published the finding against the pinned revision with the original and patched fixture results.

2026-12-02 — Reproduced the failing-child path and confirmed the documented skip control separately.
