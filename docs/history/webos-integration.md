# Couch WebOS Integration — Conversation History

Status: partial consolidation of the November 23–25, 2026 conversations. Release/feed details and some hardware-specific behavior remain unverified.

## Project and repository

- Canonical repository: `Couch-OS/couch-integration-webos`.
- The integration is a Rust implementation using LG webOS SSAP.
- The user's test television was a 2026 LG G6 with latest firmware at the time. An assistant described this as webOS 26, but exact firmware/API behavior was not independently confirmed in the retrieved conversation summaries.
- The integration uses the shared Couch SDK reference/toolchain; do not duplicate shared SDK code in this repository.

## Connection, pairing, and protocol context

The available conversation summaries identify Rust SSAP integration and pairing/certificate handling. They do not preserve enough detail to specify the full pairing handshake, certificate storage lifecycle, reconnect behavior, or exact SSAP connection implementation. These should be recovered from the source conversation or repository rather than inferred.

## Input selection and HDMI-CEC child inputs

A November 23 investigation identified a gap in the ordinary input-list approach:
- The integration used `ssap://tv/getExternalInputList` and `ssap://tv/switchInput`.
- CEC child devices were not represented by the ordinary external-input list.
- The investigation identified child entries in `com.webos.service.eim/getAllInputStatus`, under the HDMI input's `subList`.
- The proposed selection method was to launch the parent HDMI app/input using parameters like `{id: uniqueId, value: "8"}` to select the child.
- The proposal explicitly retained normal HDMI switching as a fallback.

This was recorded as an investigation/proposed behavior. The available summaries do not prove that the CEC child-input implementation was merged or validated on the user's G6.

## Mute state synchronization

On November 24, the user accepted changing mute-toggle behavior to follow Home Assistant's subscription/state pattern.

The proposed implementation:
- Subscribe to `ssap://audio/getStatus` at connection time.
- Track subscription notifications while commands are in flight.
- Route and drain queued updates so mute state remains synchronized.
- Preserve explicit Mute On and Mute Off actions.
- For Toggle, invert cached mute state and call `audio/setMute`.
- Add a fake-TV admission test covering a mute update initiated from the TV/remote.

The implementation was associated with PR #4 and commit `e2e2877` in the retrieved summary. That specific mute-subscription change was reported as not merged or released at the time of the conversation. A subsequent CI formatting failure (`cargo fmt -- --check`) was fixed in commit `29d4c5d`; the ARMv7 build was reported passing. Do not state that PR #4 shipped without checking later repository history.

## Mainline, tests, and admission workflow

A November 25 audit reported:
- `main` at `fbb83c1ecafc5a14da038e23d7f27b3aeb6deb95`.
- Admission workflow `45552001053` passed formatting, 17 unit tests, 7 admission tests, ARMv7 static build, signed feed-history validation, and public-key validation.
- Fixes included typed `Credential`, malformed CEC-name rejection, and a lazy-connect disconnect test.
- An upstream squash branch named `upstream/webos-functional-improvements` was reported at `d2e4d620`, based on upstream `5560f66`, preserving 88 commits across 12 files. It included tests and CEC/audio/connection/docs/ARM/feed infrastructure.
- The summary explicitly said there was no separate CI run and no PR opened for that upstream squash branch.

A separate November 24 summary reported a PR merge to `main` at merge commit `d8836a4eb65cdaa6be46d70af6d95829aa1ea45b`. The merge itself did not publish a release or GitHub Pages feed. Treat the PR #4 mute-subscription work separately from this earlier merged work unless repository history confirms their relationship.

## Preview feed and package history

A November 24 report described:
- Custom repository name: `webos-preview`.
- Feed URL ending in `/preview`.
- Package name `webos`, ARMv7 target, requiring Couch protocol 5.
- A Couch fingerprint correction: the PEM-content SHA-256 was `93f7739f5dc2428887b2810acf540f6cf3782951686a6f201a203d4fb5a4f815`; the DER hash was not the expected fingerprint.

A later November 25 report said a `gh-pages` publication existed with package version `0.1.0_pre5_git1`, ARMv7, protocol 5, and feed sequence 1. However, signature/hash verification, live URL validation, and the GitHub Release were still unverified in that report. Do not describe the preview package as a fully verified public release based only on this summary.

Another November 24 summary recorded SDK commit prefix `06377b...`, Zig 0.15.2, an ARMv7 build pass, and an unresolved signing-key mismatch between repository fingerprint `499b0a...` and local key `5ff584...`. This appears to be a separate packaging/CI checkpoint from the later PEM fingerprint correction; preserve the distinction until the source conversations establish the sequence and resolution.

## Status presentation and CouchOS core dependency

A November 25 conversation reported PR #3 adding a human-readable foreground-app name to the status title. Native TV presentation depended on CouchOS core PR #338, while Activity routing was separately discussed. The available summary does not establish the final merge/release state of PR #3 or the CouchOS core dependency.

## Validation boundaries

Keep these separate:
- Unit and admission test results.
- ARMv7 static compilation.
- APK/package creation and signing.
- Feed-history and public-key validation.
- GitHub Pages publication.
- Live feed/hash/signature verification.
- Installation and physical TV behavior.

A pass at one level does not prove the later levels. The available conversation summaries do not establish comprehensive physical-device validation of CEC child selection or the accepted mute-subscription implementation.

## Unresolved items

- Full pairing/certificate and reconnect behavior.
- Whether CEC child-input selection was implemented, merged, and tested on the 2026 LG G6.
- Whether PR #4 and commit `29d4c5d` were subsequently merged/released.
- Exact relationship between the PR #4 mute work and the separate merge commit `d8836a4...`.
- Whether the upstream squash branch was later submitted as a PR.
- Resolution of the signing-key fingerprint discrepancy.
- Live preview feed URL, signature/hash validation, and GitHub Release publication.
- Final state of PR #3 and CouchOS core PR #338 dependency.

## Audit status

- [x] Record canonical repository and test TV context.
- [x] Record SSAP input/CEC child-input investigation and fallback proposal.
- [x] Record the user's accepted HA-style mute-subscription approach and its unmerged status at the time.
- [x] Record known admission/ARM build results and separate feed/signing uncertainty.
- [ ] Verify current PR/branch/release state against repository history.
- [ ] Recover exact pairing and protocol details from source conversations.
- [ ] Verify CEC child selection and mute subscription on physical hardware.
- [ ] Inventory every WebOS-related ChatGPT conversation and confirm no decisions are missing.
