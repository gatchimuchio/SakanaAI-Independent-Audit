# Complete JSONL results can be skipped on resume when a response contains Unicode line separators

- **Finding ID** `JFIN-003`
- **Upstream repository and revision** [SakanaAI/JFinBench at `63f02fa079442ee7b1657ad2307d934fe5fad475`](https://github.com/SakanaAI/JFinBench/tree/63f02fa079442ee7b1657ad2307d934fe5fad475)
- **Evidence status** Reproduced with a synthetic dataset and local model stub
- **Upstream reference** Not submitted

## Expected and observed behavior

The no-tools evaluator writes one JSONL record per result and documents that a run is resumable. The writer uses `ensure_ascii=False`, which preserves Unicode separators such as U+0085, U+2028 and U+2029 inside JSON strings. The reader calls `str.splitlines()`, which treats these code points as line boundaries, then ignores the invalid fragments it created. The completed item disappears from `done` and is evaluated again. [README](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/README.md#L65-L68) · [Loader, writer and aggregate](https://github.com/SakanaAI/JFinBench/blob/63f02fa079442ee7b1657ad2307d934fe5fad475/eval/no_tools.py#L65-L85)

## Controlled reproduction

On Windows 11 with Python 3.12.10 in UTF-8 mode, run the pinned no-tools entry point with two synthetic CPA items, a local model stub, the pinned grader, and the pinned aggregate. Give the first response literal U+0085, U+2028 and U+2029 characters and a correct final `Answer: 2`. Give the other item an ordinary correct answer. Both records are written by the evaluator, end in physical newlines, and pass independent JSON parsing. Resume the same run with a different stub answer for the first item.

| Case | Model calls on resume | Synthetic CPA before and after |
| --- | --- | --- |
| Pinned, ordinary response | 0 | 100 → 100 |
| Pinned, response with Unicode separators | 1 | 100 → 50 |
| File iteration, same Unicode response | 0 | 100 → 100 |

With file iteration, the replay left the run file byte-identical. The test covered a single process and synthetic model responses. It shows that a completed item can be called again and that the resulting score can change. The frequency of this response pattern in published runs is unmeasured.

## Suggested fix and verification

Iterate over the text file directly with universal-newline handling. This uses physical CR, LF and CRLF record boundaries while retaining separators inside decoded strings. This change by itself does not recover a physically torn tail or preserve a valid unterminated record on subsequent append. [Related tail recovery finding](jfinbench-resume-jsonl.md)
