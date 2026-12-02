# An earlier stream can overwrite a replacement chat after a title reset

- **Finding ID** `TS-CHAT-OWNER-001`
- **Upstream repository and revision** [SakanaAI/TinySwallow-ChatUI at `3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7`](https://github.com/SakanaAI/TinySwallow-ChatUI/tree/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7)
- **Report date** 2026-12-03
- **Evidence status** Reproduced with deterministic local stream and DOM fixtures
- **Upstream reference** Not submitted

## Expected and observed behavior

The page title remains clickable during a reply. Its handler aborts and clears the active controller, clears the message history and display, and exposes the start button. The code uses this route to return to the initial chat state. A callback from the previous conversation should have no effect on a replacement conversation started through that button. [Title link](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.html#L18-L20) · [Reset and start route](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L267-L305)

The streaming loop checks whether a shared controller is non-null. Once the replacement starts, the old loop can pass that check using the replacement's controller. It then renders into the last message element. On completion it reads the shared engine and its `finally` block clears the shared controller, even while the replacement stream still owns it. [Controller and streaming loop](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L108-L160) · [Send and UI callbacks](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L163-L188) · [Last-message renderer](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L212-L225)

## Controlled reproduction

Load the pinned JavaScript on Windows with Node 22.23.3, substituting the WebLLM import and minimal DOM and renderer boundaries. Drive the registered Start, Send and title-link click handlers. Pause the first stream after its first chunk, click the title to clear it, start and send in the replacement conversation, and pause that stream after its first chunk. Release and finish the first stream before allowing the replacement stream to continue. The model fixture reports accumulated text while a stream is still running.

| Observation | Original overlapping streams | Generation ownership control |
| --- | --- | --- |
| Replacement response after a late first-stream chunk | `old-1old-2` | `new-1` |
| Send and reset buttons after first stream ends but replacement is still paused | Enabled | Disabled |
| Stored replacement response after both streams settle | `new-1` | `new-final` |

The original code delivered `new-final` when the first stream settled before the replacement started. The ownership control keeps each stream's controller and engine in its own closure, checks controller identity before callbacks and after awaiting the final result, and clears the shared controller only if the finishing stream still owns it.

## Limitations

The test controlled stream timing and used an in-memory DOM. It establishes how the application handles the demonstrated callback ordering. The published site, browser scheduling, WebGPU, model output and backend cancellation were outside the test. In particular, clearing the application's controller does not show when the former model stops computing.

## Updates

- 2026-12-03 — Reproduced the overlap and checked the narrower generation ownership control.
