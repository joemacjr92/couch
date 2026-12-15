# Couch Fire TV Integration — Conversation History

Status: partial historical consolidation, based on retrieved conversation summaries. This is not a current repository audit or a statement that the latest release is deployed.

## Project grouping

The current workstream is the standalone Couch Fire TV integration in `joemacjr92/couch-integration-firetv`.

The earlier `couch-firetv-couch-plugin` repository is predecessor/history for this integration. It is not a separate active project and should not be deleted or merged as part of ChatGPT conversation organization.

## Conversation timeline and verified context

### November 17, 2026 — predecessor integration setup

- The predecessor repository was located at `/mnt/c/Users/josep/Projects/CouchOS/couch-firetv-couch-plugin`.
- Its ARMv7 binary was named `couch-plugin-firetv`.
- The SDK reference checkout was adjacent at `couch-sdk-reference`.
- This is the early repository/layout context; later WSL paths changed.

### November 18, 2026 — admission workflow and package validation

- A `ci/client-admission` branch was used for admission-workflow work.
- User-reported local tests passed 3/3.
- The recorded workflow scope included SDK pinning, metadata validation, formatting, host tests, and an ARMv7 static build. It did not execute the binary on physical hardware.
- A draft PR from `ci/client-admission` to `main` was created with three commits ahead. At the time of the report it was not merged or deployed, and the admission workflow checks were not yet visible.
- A signed package `couch-integration-firetv-0.1.1-r0.apk` was reported at 1.9 MB, SHA-256 `615a49d9…731b3b8`. Deployment was skipped. A version discrepancy was explicitly unresolved in that conversation.

### November 19, 2026 — shared build environment and repository relocation

- The integration build used the sibling shared checkout `~/couch-dev/couch-sdk-reference`; common SDK/build code was not duplicated in the integration repository.
- Shared build tooling discussed: `tools/arm-cc-env.sh`, `fetch-zig.sh`, and `integrations/build-apk.sh`.
- A successful historical build was reported using Podman ARMv7, Zig 0.15.2, Rust cross-compilation for `armv7-unknown-linux-musleabihf`, a static executable, and APK packaging/signing.
- That build produced `couch-integration-firetv-0.1.5-r0.apk`, SHA-256 `e129ec7459234e5a6ef7c1030b5fe8d5cd4a272610e3a4e4aad39c9b4b2b4ba9`. Deployment was skipped; this is a build artifact result, not a physical-device validation.
- The repository was moved under `/home/joe/couch-dev/couch-firetv-couch-plugin` while its remote was `https://github.com/joemacjr92/couch-integration-firetv.git`. A later rename established the canonical checkout as `~/couch-dev/couch-integration-firetv`.
- A script/permissions issue was investigated: `tools/smoke-package.sh` was recorded by Git with mode `100644`; `tools/build-deploy.sh` did not appear in `git ls-files`. The available summary does not establish the final resolution of the latter tracking/ignore question.
- The build script was adjusted to read and validate the version already in `plugin.json`, name the APK from that version, and avoid incrementing or rewriting `plugin.json`. The expected manifest version at that point was `0.1.5`.
- Script executable bits needed restoration after repository relocation.

### November 20, 2026 — canonical repository name and cross-integration validation

- The canonical repository was confirmed as `joemacjr92/couch-integration-firetv`, checked out at `~/couch-dev/couch-integration-firetv`.
- The user confirmed the repository path and remote after the rename.
- A historical HTP-1 dry run reused the Fire TV release/build process: rebuild of 0.1.1, ARMv7 admission, APK build/signature, and index/feed signing verification passed. Publishing was skipped and no release was published. This belongs primarily to the HTP-1 integration history, with a cross-reference here because Fire TV was the reference process.

## Shared signing and deployment conventions

A November 19 discussion established the shared external developer-key directory:

```text
/opt/couch/integration-keys/custom/developer/
```

Integrations pass this directory using `--keys-dir`. Fire TV and HTP-1 were reported to share signing key/trust. The user explicitly preferred reusing the proven Fire TV deployment procedure before proposing a new procedure; Fire TV was the reference implementation at that time.

Do not copy private signing keys into documentation or commit them to a repository. This document records only the path/convention.

## Scope and decisions to preserve

- Keep Fire TV as a standalone integration repository, separate from the shared SDK checkout.
- Treat `couch-firetv-couch-plugin` as predecessor history for `couch-integration-firetv`, not a separate active project.
- Keep shared SDK/build tooling in the sibling SDK checkout rather than duplicating it in each integration.
- Preserve the manifest version as the source of truth for package naming; the build process should not silently increment or rewrite `plugin.json`.
- Keep the release/admission distinction clear: a successful static build, APK signature check, feed/index signature verification, PR, or local test does not by itself establish installation or physical-device validation.
- Reuse the established Fire TV deployment procedure when a deployment workflow is needed, rather than inventing a parallel one.

## Items not established by the retrieved conversation history

The summaries available for this audit do not contain enough source detail to state:
- The exact Fire TV pairing/authentication protocol and credential lifecycle.
- The complete command/API mapping and payload semantics.
- The precise multi-device discovery/selection behavior.
- The full test inventory and whether every admission check was later merged or enabled.
- Whether the November 18 draft PR was subsequently merged.
- Which package versions were ultimately released and installed on physical hardware.
- The final resolution of the `tools/build-deploy.sh` tracking/ignore issue.

These should be filled only after the relevant source conversations or repository history are reviewed. Do not infer them from the build reports above.

## Relationship to Couch SDK Reference

The shared SDK checkout and its WSL/toolchain constraints are documented in `docs/chat-history-organization.md` under “Couch SDK Reference”. Fire TV-specific implementation belongs here; shared SDK behavior belongs in the SDK reference notes.

## Audit status

- [x] Group predecessor repository history with the current Fire TV integration.
- [x] Record known repository path/remote transitions.
- [x] Record historical admission/build/package/signing results with their dates and limitations.
- [x] Record the user's preference to reuse the proven Fire TV deployment process.
- [ ] Retrieve and verify the detailed pairing/authentication, command mapping, and multi-device conversations.
- [ ] Verify PR/release outcomes against the actual repository history.
- [ ] Identify all Fire TV-related ChatGPT conversations and ensure each is represented.
