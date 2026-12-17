# An interrupted manual compaction can report normal completion

- **Finding ID:** `SAK-CODE-002`
- **Original audit ID:** `A02`
- **Upstream repository and revision:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode), [`c43d8eedd82b9f3644869eb8658899b59e82ba4f`](https://github.com/SakanaAI/SakanaCode/commit/c43d8eedd82b9f3644869eb8658899b59e82ba4f) (0.2.1)
- **Report date:** 2026-12-17
- **Evidence status:** Code-supported (not reproduced)
- **Upstream reference:** Not submitted

## Summary and scope

The manual compaction task can translate cancellation into TurnComplete even when no compaction occurred.

## Expected and observed behavior

- **Expected:** The core distinguishes completed, aborted, and failed terminal states ([core/src/protocol.rs:272-274](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/protocol.rs#L272-L274)); the user guide describes interruption ([docs/USER_GUIDE_JA.md:187-190](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L187-L190)).
- **Observed (static code trace):** The cancellation check returns Ok(false) ([core/src/engine/common_tasks.rs:206-215](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L206-L215)). The task wrapper maps all Ok results to TurnComplete ([core/src/engine/common_tasks.rs:262-269](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L262-L269)). The HTTP/retry client can return a normal empty response on cancellation ([core/src/client/http.rs:202-210](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/client/http.rs#L202-L210), [core/src/client/retryable.rs:88-101](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/client/retryable.rs#L88-L101)).

## Evidence and verification limits

The permanent links above pin the source and documentation inspected. This was a static review using GitHub's file API, with source and existing issue comparison; a local clone failed TLS certificate validation and the execution environment lacked Rust and Cargo. No test of the released binary, live API, deployed service, or private server was performed.

## Impact and limitations

An interrupted compaction can appear complete to a caller. The conclusion concerns the manual-compaction path after cancellation reaches the check, not every possible interruption or ordinary model turn.

## Suggested fix and verification

Use distinct work/no-work/aborted/failed outcomes. Cancel a manual compaction in a mocked stream and assert exactly one TurnAborted event and unchanged history. Proposed test only; neither the fix nor the test has been run.

## Updates

- 2026-12-17: Initial static assessment at the pinned upstream revision.
