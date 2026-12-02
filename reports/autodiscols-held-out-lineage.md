# AutoDiscoLS can report on an instance its selected champion already saw

- **Finding ID** `ADLS-HELDOUT-001`
- **Upstream repository and revision** [SakanaAI/AutoDiscoLS at `801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3`](https://github.com/SakanaAI/AutoDiscoLS/tree/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3)
- **Report date** 2026-12-02
- **Evidence status** Reproduced
- **Upstream reference** Not submitted

## Summary and scope

When two study configurations use the same experiment directory and pipeline ID, the default report can select a program from the earlier discovery and evaluate it on a test bundle that contributed to that discovery. The report accepts the old program despite a different evaluation fingerprint and writes the current fingerprint in its verdict.

## Expected and observed behavior

- **Expected.** The report evaluates the selected champion on instances the search never saw. This requires checking the test bundle against the discovery that actually produced the champion. [README](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/README.md#L31-L39)
- **Observed.** Current train/test disjointness is checked during study loading. The report then auto-harvests the latest program from a directory keyed by pipeline ID, without checking that program's discovery bundle or fingerprint against the report config. Only the current evaluation fingerprint appears in the verdict. [Study paths](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/config.py#L103-L117) · [Disjointness check](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/config.py#L271-L280) · [Discovery selection](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/discover.py#L111-L153) · [Report input and result](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/report.py#L54-L95)

## Evidence

The local check used Windows and Python 3.12.10. It ran the pinned source's study paths, disjointness check, reporting command, and default harvest on real fixture files. The timing boundary recorded the program and bundle it received.

1. Create distinct bundles A and B. Place a synthetic discovery result for a study with train A and test B under `results/<id>/discover_*/best/main.py`. Record fingerprint `old` beside the discovery.
2. Run the default report for the same directory and ID with train B, test A, and fingerprint `new`. Both configured pairs pass the disjointness check. A direct train A/test A control is rejected.
3. Observe the old program passed to the timing boundary with bundle A. The report returned status 0 and wrote fingerprint `new`. The discovery record retained fingerprint `old`.

The pinned fingerprint function was also run on otherwise identical configs with the bundles swapped. It returned the same hash for both configs. [Fingerprint inputs](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/config.py#L148-L167)

The public GitHub issues endpoint returned no open or closed issues or pull requests on 2026-12-02, with no pagination link.

## Impact and limitations

Reusing a pipeline ID across changes can invalidate the provenance of a purported held-out result. The check used a synthetic discovery artifact and a timing stub. It did not run LLM search, measure execution speed, verify numerical solution quality, or establish that any published results are affected. The test exercised default champion selection. An explicit `--champion` path has a separate provenance boundary.

## Suggested fix and verification

Record the discovery's training bundle identity and candidate provenance in its artifact. When reporting, match the selected champion to that record and reject shared training/test instances. A matching configuration fingerprint alone provides no evidence of matching bundle contents. Keep distinct discovery and report fingerprints where they differ. The validation should include a same-study control that succeeds and the swapped-bundle case above that stops before timing. This change has not been implemented or tested.

## Updates

- 2026-12-02 — Recorded the held-out provenance issue against the pinned revision.

## Independent cache control

A new fixture used the pinned study and champion selection routines. The first report passed an A-trained marker to the timing boundary with test bundle B. Swapping the bundles kept the same configuration fingerprint and passed that marker with test bundle A. After the sole discovery directory was moved outside the discovery glob, harvest returned no candidate and the report still selected the existing marker with A. The report timing boundary was stubbed, so speed and numerical quality were outside this control.

## Independent partial-overlap and candidate-identity controls

A follow-up control passed a synthetic champion selected from a discovery trained on matrices A and B through the same pinned report code. With test C, the report reached the timing boundary. With current train D and test B plus C, the current disjointness check still passed, and the report reached timing with the earlier A/B champion. The full training and test bundle digests differed. An equality check on the whole-bundle digest would therefore miss this one-instance overlap.

A fixture-only guard verified the selected program's bytes against its own provenance and compared the historical training instance IDs with the report test instance IDs. It retained the disjoint timing call, rejected the partial overlap before timing, and rejected a changed program. It also refused a cached champion when no current discovery could supply provenance. The proof used synthetic instance IDs and a timing stub. A production fix still needs to record the real discovery inputs, preserve per-instance identities, and define provenance for explicit `--champion` paths. [Pinned fingerprint and current-bundle validation](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/config.py#L148-L166) · [Default champion selection](https://github.com/SakanaAI/AutoDiscoLS/blob/801035ee9c2b9e7d7bc7f5fc491dddcc6caf6be3/autodiscols/report.py#L87-L98)
