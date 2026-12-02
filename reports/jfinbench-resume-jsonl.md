# A missing final newline can break JFinBench evaluation resume

- **Finding ID** `JFIN-001`
- **Upstream repository and revision** [SakanaAI/JFinBench at `63f02fa079442ee7b1657ad2307d934fe5fad475`](https://github.com/SakanaAI/JFinBench/tree/63f02fa079442ee7b1657ad2307d934fe5fad475)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

The no-tools evaluator can lose a completed result during recovery if its JSONL file ends without a newline. A later invocation evaluates that item again. A file truncated inside a UTF-8 character can also prevent the evaluator from resuming.

## Expected and observed behavior

- **Expected.** Resuming preserves completed items and writes newly completed items as separate JSONL records. The README documents resuming an interrupted run. [Resume instructions](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/README.md#L67-L68)
- **Observed.** The loader skips a malformed JSON record, then the evaluator opens the same file in append mode. The first new result can join the old trailing bytes. The next resume skips the combined line. Invalid UTF-8 can fail during the initial read. [Run loading and append path](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L65-L82)

## Evidence

On Windows 11 with Python 3.12.10 in UTF-8 mode, two local tests exercised the pinned CLI body. One ran the entry point as `__main__` via `runpy.run_path`. Both used real JSONL files, two synthetic question IDs (`q0` and `q1`), and deterministic stubs for the model, judge, and dataset. For each starting file, invoke the same run twice and record which IDs reach the model stub.

| Starting file | Original result | Proposed fix |
| --- | --- | --- |
| Complete `q0` record ending with CRLF | Only `q1` evaluated on the first resume | PASS |
| Complete `q0` record ending with CR | Only `q1` evaluated on the first resume | PASS |
| Complete `q0` record followed by a partial ASCII JSON record | `q1` evaluated on both resumes | PASS |
| Complete `q0` record with no final newline | Both `q0` and `q1` evaluated on the second resume | PASS |
| Complete `q0` record followed by a partial record truncated inside a Japanese UTF-8 character | `UnicodeDecodeError` on resume | PASS |

In the patched tests, the first resume evaluated only `q1`. The second resume made zero calls and left the file unchanged.

## Impact and limitations

An interrupted no-tools evaluation can repeat earlier model and judge calls or fail to resume. The tests covered a single process. Tool-enabled runs, concurrent writers, production model APIs, and published scores were outside the tested scope.

## Suggested fix and verification

Before reading completed IDs and appending, inspect an unterminated trailing record in binary mode. Preserve a valid record by writing its line terminator. Remove an incomplete trailing record so the associated item can be reevaluated normally. The proposed change passed all five cases above.

## Updates

- 2026-12-02 — Published initial results for the pinned revision.
