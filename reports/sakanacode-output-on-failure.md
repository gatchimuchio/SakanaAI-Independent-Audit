# A failed headless run can save intermediate text as its final answer

- **Finding ID:** `SAK-CODE-003`
- **Original audit ID:** `A03`
- **Upstream repository and revision:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode), [`c43d8eedd82b9f3644869eb8658899b59e82ba4f`](https://github.com/SakanaAI/SakanaCode/commit/c43d8eedd82b9f3644869eb8658899b59e82ba4f) (0.2.1)
- **Report date:** 2026-12-17
- **Evidence status:** Code-supported (not reproduced)
- **Upstream reference:** Not submitted

## Summary and scope

The output-last-message file is written from the latest nonempty model response even if a later step failed.

## Expected and observed behavior

- **Expected:** The guide describes the file as the final answer ([docs/USER_GUIDE_JA.md:235-239](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L235-L239)); the implementation comment describes file presence as a meaningful success signal ([cli/src/headless.rs:188-190](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless.rs#L188-L190)).
- **Observed (static code trace):** Settled nonempty step text is assigned to last_message ([cli/src/headless/drain.rs:200-219](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L200-L219)) and is not cleared when a later Error or TurnAborted ends the run ([cli/src/headless/drain.rs:268-318](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L268-L318)). The -o writer is reached after draining regardless of exit_code ([cli/src/headless.rs:185-209](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless.rs#L185-L209)).

## Evidence and verification limits

The permanent links above pin the source and documentation inspected. This was a static review using GitHub's file API, with source and existing issue comparison; a local clone failed TLS certificate validation and the execution environment lacked Rust and Cargo. No test of the released binary, live API, deployed service, or private server was performed.

## Impact and limitations

A nonzero exit status and an output file containing an intermediate answer can coexist. Exit-code-aware callers can distinguish failure; the output-file contract and indicated success signal are nevertheless unreliable in this condition.

## Suggested fix and verification

Commit final-answer files only for successful terminal outcomes, or define a separately labeled partial-output contract. Mock an intermediate response followed by an API error, assert nonzero exit and no successful final artifact. Proposed test only; neither the fix nor the test has been run.

## Updates

- 2026-12-17: Initial static assessment at the pinned upstream revision.
