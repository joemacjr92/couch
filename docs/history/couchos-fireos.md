# CouchOS / FireOS — Conversation History

Status: limited historical consolidation. The retrieved conversations establish an early FireOS exploration/workspace and some cross-integration CouchOS runtime observations, but do not yet provide a complete platform implementation history.

## Scope boundary

This workstream is for platform-level CouchOS / FireOS topics. Keep it separate from:
- The standalone Fire TV Couch integration adapter, documented in [Fire TV Integration — Conversation History](firetv-integration.md).
- The Couch SDK shared reference, documented in the main [Chat History Organization](../chat-history-organization.md) index.
- The user's unrelated Home Theater video-processing and Unfolded Circle integration projects.

## Local workspace and early FireOS exploration — November 17, 2026

The user identified a Windows/WSL/VS Code workspace with:
- Local repository path: `C:\Users\josep\Projects\CouchOS\couchos-fireos`.
- Related workspace directories: `couch-firetv-couch-plugin`, `couchos-fireos`, `couch-sdk-reference`, and `firetv-apk-output`.

The initial motivation was broader control of FireOS devices, with the user identifying an owned Fire TV Cube and wanting control of FireOS devices generally.

A separate early exploration proposed a standalone Rust Fire TV harness named `couch-firetv-local-starter`, with fake-device testing. That was exploratory work and should not be treated as a CouchOS platform feature or a separate canonical integration repository.

The Fire TV Cube at `10.0.0.21` was tested during the early exploration:
- A wake request to port 8009 returned `201 Created`.
- An HTTPS request to port 8080 returned `405`.
- The user confirmed that pairing completed and a pairing key/token was obtained.

These are historical device-protocol observations. The adapter-specific implementation and later packaging history belong in the Fire TV integration document.

## Cross-integration CouchOS runtime observation — November 18, 2026

A prior conversation summary reported a live Couch host running:

```text
couch-system serve
```

Both Fire TV and WebOS plugins were reported running on that host, and the conversation identified the active runtime slot. The retrieved summary does not preserve the exact host address, slot identifier, package versions, service logs, or the full test sequence. Do not invent those details.

This is a useful platform-level cross-integration milestone: it indicates the runtime was exercised with more than one integration present. Adapter-specific behavior should remain in the respective Fire TV and WebOS history documents.

## Early repository hygiene and security boundary

The November 17 workspace review found that the early `couch-firetv-couch-plugin` directory had no Git metadata, commit history, or remote at that time. The source tree included Rust project files, `plugin.json`, and `tools/build-deploy.sh`; no APK or signing-key files were present in the inspected directory.

The user explicitly wanted the standalone plugin brought into GitHub while keeping private signing keys and secrets out of the repository. This is historical predecessor-repository context and is now covered in the Fire TV integration history. The general security rule remains relevant to platform documentation: never commit private signing keys or credentials.

## FireOS as a broader platform dependency — December 13, 2026

A separate Home Theater discussion noted that Tesseract's stability concern is specifically its reliance on FireOS. The retrieved summary characterized Tesseract as requiring an unlocked/rooted third-generation Fire TV Cube and depending on Fire OS/Android services, Amazon's video stack, DRM/protected apps, and the HDMI pipeline; it also noted a workaround for Fire OS dropping HDMI audio-format information.

This is not Couch integration implementation history. It is broader FireOS platform context and should remain associated with the Home Theater / video-processing discussions unless a later CouchOS platform conversation explicitly connects it.

## What is not yet established

The retrieved conversation summaries do not provide enough evidence to document:
- The implementation architecture or current state of the `couchos-fireos` repository.
- CouchOS host/runtime internals, service lifecycle, package-slot semantics, or rollback behavior.
- Exact feed/protocol compatibility rules and signing/trust architecture at the platform level.
- Device/connection/activity registration behavior beyond the limited cross-integration host observation.
- FireOS-specific platform services or constraints implemented by CouchOS.
- Platform UI/native remote presentation details, core PRs, CI results, or release history.
- Whether the `couchos-fireos` repository remains active or what its current branch/head is.

Do not fill these gaps with assumptions drawn from the standalone Fire TV adapter, Tesseract, or the unrelated Home Theater projects.

## Audit status

- [x] Establish CouchOS / FireOS as a separate conversation group.
- [x] Record the November 17 local workspace and early FireOS device exploration.
- [x] Record the limited November 18 cross-integration `couch-system serve` observation.
- [x] Keep Fire TV adapter implementation in its own history document.
- [x] Keep December 13 Tesseract/FireOS stability context outside Couch integration implementation claims.
- [ ] Retrieve and review the actual CouchOS / FireOS platform conversations and repository history.
- [ ] Verify the purpose, current status, and contents of the `couchos-fireos` repository.
- [ ] Add platform-level runtime, package/feed, signing, service, UI, CI, and release details only when supported by source evidence.
