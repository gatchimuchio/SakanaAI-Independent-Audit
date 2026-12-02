# SearchCast compares trials evaluated on different validation folds

- **Finding ID** `SEARCHCAST-FOLDS-001`
- **Upstream repository and revision** [SakanaAI/SearchCast at `9a12b22525d787c0e0f919b2bd5b26fec5d64d03`](https://github.com/SakanaAI/SearchCast/tree/9a12b22525d787c0e0f919b2bd5b26fec5d64d03)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Result

On the documented three-fold Exchange sweep, an otherwise eligible lookback can receive a score computed from two folds, while an adjacent lookback receives a score from all three. Both scores are returned to the hyperparameter optimizer. The evaluation protocol describes holding validation targets fixed across lookback candidates. [Paper §4.1](https://arxiv.org/html/2606.27282v2#S4.SS1) · [Canonical sweep](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/scripts/reproduce.sh#L15-L39)

## Mechanism

The eligibility gate uses the dataset length and maximum horizon. The earliest expanding-window fold has fewer training rows than that gate allows. If a fold cannot construct even one training window, the evaluator returns no value for that fold. The objective skips it, averages the remaining values, and returns a score whenever at least one fold contributes. [Lookback gate](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L1094-L1112) · [Fold boundaries and window check](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L745-L787) · [Objective](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L887-L927)

## Reproduction

The shipped Exchange CSV has 7,588 data rows. With the script's 24-horizon groups, the final group covers horizons 697–720. Its first fold has 1,517 training rows. A context of 797 can form a training window because 797 + 720 = 1,517. Increasing context to 798 removes that fold. Both are eligible under the configured bound of 32–1,290. [Dataset](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/data/exchange_rate.csv) · [Window size](https://github.com/SakanaAI/SearchCast/blob/9a12b22525d787c0e0f919b2bd5b26fec5d64d03/optuna_ridge.py#L568-L585)

An independent local harness ran the pinned context builder, fold evaluator and objective with a row-index fixture sized to the shipped CSV, NumPy adapters and a deterministic stand-in solver. At lookbacks 797 and 798, the controlled squared error was 4 on every contributing fold. The first used training boundaries 1,517, 3,034 and 4,551. The second used 3,034 and 4,551. Both returned 4.0, and the second was not pruned. These values isolate the fold-selection behavior. They are not measured forecasts or published scores.

## Impact

Across conditions where eligible lookbacks cannot fit every fold, the optimizer compares means over different validation intervals. Actual selected hyperparameters, forecast errors and published numbers remain unverified. One way to preserve comparability is to define the shared fold population first and reject trials that cannot score every required fold.
