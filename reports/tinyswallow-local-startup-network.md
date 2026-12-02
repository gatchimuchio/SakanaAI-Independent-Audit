# The local demo enables startup requests by default

- **Finding ID** `TS-LOCAL-EGRESS`
- **Upstream repository and revision** [SakanaAI/TinySwallow-ChatUI-Local at `7e1f0712bdb86bd110af266e840a951c3017d7a7`](https://github.com/SakanaAI/TinySwallow-ChatUI-Local/tree/7e1f0712bdb86bd110af266e840a951c3017d7a7)
- **Report date** 2026-12-02
- **Evidence status** Code-supported
- **Upstream reference** Not submitted

## Summary and scope

The README describes local inference and states that data is never sent externally. The app loads its model from a local path and disables Gradio sharing. Its pinned Gradio dependency still enables startup version checking and basic telemetry by default.

## Expected and observed behavior

- **Expected.** A default launch should avoid outbound data requests if it is to satisfy the README’s blanket statement. Whether inference can run with the network disconnected is a separate condition. [README](https://github.com/SakanaAI/TinySwallow-ChatUI-Local/blob/7e1f0712bdb86bd110af266e840a951c3017d7a7/README.md#L9-L15)
- **Observed.** The app calls `gr.Blocks()` without overriding analytics and starts it with `share=False`. The lock selects Gradio 5.13.2, where analytics is enabled when the environment variable is unset. The launch analytics branch is controlled by the analytics flag and can run with sharing disabled. [Application construction](https://github.com/SakanaAI/TinySwallow-ChatUI-Local/blob/7e1f0712bdb86bd110af266e840a951c3017d7a7/app.py#L110-L125) · [Launch configuration](https://github.com/SakanaAI/TinySwallow-ChatUI-Local/blob/7e1f0712bdb86bd110af266e840a951c3017d7a7/app.py#L148-L157) · [Locked dependency](https://github.com/SakanaAI/TinySwallow-ChatUI-Local/blob/7e1f0712bdb86bd110af266e840a951c3017d7a7/uv.lock#L372-L383)

## Evidence

The locked Gradio version schedules a package-version check during initialization and invokes analytics during initialization and launch. The locked Hub dependency supplies the desktop telemetry request implementation. [Gradio startup branches](https://github.com/gradio-app/gradio/blob/c3b8631d536a50745fde05c3c5e62dfa1eadfa2c/gradio/blocks.py#L1089-L1151) · [Gradio launch branch](https://github.com/gradio-app/gradio/blob/c3b8631d536a50745fde05c3c5e62dfa1eadfa2c/gradio/blocks.py#L2749-L2757) · [Dependency request implementation](https://github.com/huggingface/huggingface_hub/blob/865fa26fab9fc04a5047f767c61581d84e6cfd8a/src/huggingface_hub/utils/_telemetry.py#L112-L123)

On Windows with Python 3.12.10, a dependency-level test executed those pinned startup branches and request functions with synthetic app state, intercepted HTTP clients, and synchronous thread stubs. With `share=False` and analytics unset, it recorded three attempted operations at the intercepted boundary: version check, initialization telemetry, and launch telemetry. With `GRADIO_ANALYTICS_ENABLED=False` and all other inputs held fixed, it recorded zero of those operations. [Analytics settings](https://github.com/gradio-app/gradio/blob/c3b8631d536a50745fde05c3c5e62dfa1eadfa2c/gradio/analytics.py#L43-L76)

## Impact and limitations

The default configuration permits library startup traffic when a network is available. The check did not send requests, run an installed Gradio server, or establish network receipt. It did not establish that chat prompts or responses are transmitted. The application’s offline inference path remains a separate claim requiring a test with the pinned model and runtime.

## Suggested fix and verification

Disable analytics for local startup by default and clarify any optional network behavior in the README. The environment-off control suppressed all three traced operations. A complete runtime check should separately observe startup traffic and confirm that a prepared installation can chat with the network disconnected.

## Updates

- 2026-12-02 — Traced the default setting through pinned dependencies and checked the request boundary with HTTP interception.
