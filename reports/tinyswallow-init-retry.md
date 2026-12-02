# A model initialization failure leaves the start button disabled

- **Finding ID** `TS-INIT-RETRY`
- **Upstream repository and revision** [SakanaAI/TinySwallow-ChatUI at `3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7`](https://github.com/SakanaAI/TinySwallow-ChatUI/tree/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

When the model engine rejects an initialization request, the error handler throws before restoring the start button. The button stays disabled and the progress elements stay visible, preventing a retry from the same page.

## Expected and observed behavior

- **Expected.** After a recoverable initialization failure, re-enable the start button and hide the progress UI. This behavior is inferred from the existing recovery assignments. [Initialization and recovery code](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L38-L71)
- **Observed.** The three DOM references are declared inside `try` and read from `catch`. After `CreateMLCEngine` rejects, `catch` throws `ReferenceError: button is not defined`. The page wires the start button to this function. [Start button handler](https://github.com/SakanaAI/TinySwallow-ChatUI/blob/3c695b4da607a2cbf99b8b77ee9ff0cb64bd0fe7/index.js#L267)

## Evidence

On Windows with Node.js v22.23.3, evaluate the extracted `initializeWebLLMEngine` function from the pinned source with an in-memory DOM and a stubbed `CreateMLCEngine`. Provide the three expected DOM elements and run an immediate-success control. Then make engine creation reject once and resolve on the next request. Check whether the failure escapes, whether the button is enabled again, and whether a second attempt enters chat.

The original passed the success control, then failed when the engine stub rejected. The button was still disabled and both status and progress were visible. With the proposed change, the rejection was handled, the progress elements were hidden, and a second attempt opened the chat. An independent rerun reproduced both outcomes.

## Impact and limitations

The finding applies to an engine rejection during startup with the page's usual DOM present. The tests covered the recovery function with stubs. A real browser, WebGPU, and model asset retrieval were outside the tested scope.

Upstream issue #2 concerned a particular WebLLM version combination and was addressed by pinning the dependency. The recovery handler applies to any engine rejection during initialization. [Upstream issue #2](https://github.com/SakanaAI/TinySwallow-ChatUI/issues/2)

## Suggested fix and verification

Move the three DOM declarations into the enclosing function scope so the startup and recovery blocks can share the references. The proposed change passed the success, rejection, and retry checks.

## Re-audit

A fresh test loaded the pinned script with the model import replaced by a stub. It dispatched the actual registered click handler using the DOM IDs from the pinned page. The first rejection reproduced the escaped error and left the start button disabled. Moving only the three declarations restored the button and allowed a second click to enter chat. The test exercised application event wiring with a synthetic DOM and model engine.

## Updates

- 2026-12-02 — Published initial results for the pinned revision.
- 2026-12-02 — Reproduced the failure and candidate repair through the registered click handler.
