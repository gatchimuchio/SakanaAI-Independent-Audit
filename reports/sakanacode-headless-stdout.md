# Headless stdout can contain intermediate and interrupted responses

- **Finding ID:** `SAK-CODE-001`
- **Original audit ID:** `A01`
- **Upstream repository and revision:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode), [`c43d8eedd82b9f3644869eb8658899b59e82ba4f`](https://github.com/SakanaAI/SakanaCode/commit/c43d8eedd82b9f3644869eb8658899b59e82ba4f) (0.2.1)
- **Report date:** 2026-12-17
- **Evidence status:** Code-supported (not reproduced)
- **Upstream reference:** Not submitted

## Summary and scope

The documented headless text-mode output is the final answer only. The event drain emits each nonempty settled model step and can also print partial content on interruption.

## Expected and observed behavior

- **Expected:** Only the AI's final answer is written to stdout ([docs/USER_GUIDE_JA.md:228](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L228)).
- **Observed (static code trace):** The model emits AgentMessage for individual calls ([core/src/session.rs:1309-1319](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L1309-L1319)); the headless drain writes nonempty settled text for each such event ([cli/src/headless/drain.rs:196-219](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L196-L219)) and prints partial text on abort ([cli/src/headless/drain.rs:275-288](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L275-L288)). A turn can have multiple model calls around a tool operation.

## Evidence and verification limits

The permanent links above pin the source and documentation inspected. This was a static review using GitHub's file API, with source and existing issue comparison; a local clone failed TLS certificate validation and the execution environment lacked Rust and Cargo. No test of the released binary, live API, deployed service, or private server was performed.

## Impact and limitations

A pipeline may receive intermediate or partial text as part of the documented final-answer stream. This is a static conclusion, not a captured CLI trace.

## Suggested fix and verification

Separate a streaming text mode from a final-only mode. Test a two-step mocked model response with a tool call and an interruption; assert stdout contains only the documented final output in final-only mode. Proposed test only; neither the fix nor the test has been run.

## Updates

- 2026-12-17: Initial static assessment at the pinned upstream revision.
