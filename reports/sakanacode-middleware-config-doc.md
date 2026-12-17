# AGENTS.md loader example names an obsolete configuration section

- **Finding ID:** `SAK-CODE-005`
- **Original audit ID:** `A08`
- **Upstream repository and revision:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode), [`c43d8eedd82b9f3644869eb8658899b59e82ba4f`](https://github.com/SakanaAI/SakanaCode/commit/c43d8eedd82b9f3644869eb8658899b59e82ba4f) (0.2.1)
- **Report date:** 2026-12-17
- **Evidence status:** Code-supported (not reproduced)
- **Upstream reference:** Not submitted

## Summary and scope

The module README specifies runtime.middleware for project activation but the current configuration parser reads runtime.middleware_activation.

## Expected and observed behavior

- **Expected:** The documented project configuration example should control the module's activation ([std_modules/agents_md_loader/README.md:31-42](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/std_modules/agents_md_loader/README.md#L31-L42)).
- **Observed (static code trace):** MiddlewareActivation loads and persists runtime.middleware_activation ([core/src/project_config.rs:364-397](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/project_config.rs#L364-L397)). A missing target section yields defaults rather than loading the old name.

## Evidence and verification limits

The permanent links above pin the source and documentation inspected. This was a static review using GitHub's file API, with source and existing issue comparison; a local clone failed TLS certificate validation and the execution environment lacked Rust and Cargo. No test of the released binary, live API, deployed service, or private server was performed.

## Impact and limitations

Following the module's example does not explicitly set the effective activation flags. Default activation may hide the documentation error. No runtime test was performed.

## Suggested fix and verification

Align the README with runtime.middleware_activation and regression-test the published example against the configuration parser. Proposed test only; neither the fix nor the test has been run.

## Updates

- 2026-12-17: Initial static assessment at the pinned upstream revision.
