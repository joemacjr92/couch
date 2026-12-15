# Chat History Organization

Status: initial organization index; historical conversation-by-conversation audit is still in progress.

This document records how ChatGPT conversations about Couch development are to be grouped and where their durable technical context belongs. It is about organizing conversation history, not consolidating GitHub repositories.

## Rules

- Keep the five Couch workstreams below distinct.
- Preserve useful technical decisions, implementation history, unresolved issues, and handoff context when consolidating conversations.
- Fold historical or predecessor conversations into the current workstream rather than treating them as separate active projects.
- Do not delete, merge, rename, or otherwise consolidate GitHub repositories as part of this effort.
- Store Couch organization and reference documentation on the `tests-and-docs` branch only. Do not commit these materials to `main` or runtime-development branches.
- The Couch integrations share one SDK checkout; document shared SDK/tooling decisions centrally and link to them from integration-specific notes where appropriate.

## Canonical Couch conversation groups

### 1. Couch SDK Reference

Canonical subject: shared SDK, development tooling, API/reference material, and integration-admission guidance used by the Couch integrations.

#### Conversation audit findings

The SDK/reference work is a shared dependency for the Fire TV, HTP-1, and WebOS integrations, not three separately maintained copies of common code.

Known conversation context:
- Shared WSL workspace was described as `~/couch-dev/{couch-firetv-couch-plugin,couch-integration-htp1,couch-sdk-reference}`.
- The current shared SDK checkout path was later stated as `~/couch-dev/couch-sdk-reference`.
- The stated cross-compilation target is `armv7-unknown-linux-musleabihf`.
- Zig version in the December 15, 2026 discussion: `0.15.2`.
- A prior SDK/reference discussion referenced commit `e7fc36cd90faa6d6b2e3e8a733c28a3fed833d81`; its current relevance and branch relationship still need verification.
- Shared build tooling discussed in the earlier WSL work included `tools/arm-cc-env.sh`, `fetch-zig.sh`, and `integrations/build-apk.sh`.
- The November 19, 2026 WSL validation report described Podman ARMv7, Zig 0.15.2, Rust ARMv7 cross-compilation, a static executable, and APK packaging/signing. That thread reported `couch-integration-firetv-0.1.5-r0.apk` with SHA-256 beginning `e129ec` and ending `b4ba9`; deployment was skipped. Treat these as historical Fire TV build results, not proof of the current SDK environment.
- Shared admission testing included the scenario `every_pairing_scenario_passes_the_shared_admission_harness`, which was disabled by default.
- Reported local admission failures involved additional `audio/getStatus` and `audio/getVolume` calls. The precise expected/actual behavior and whether the issue was resolved must be recovered from the source conversation before documenting a fix.

#### Explicit constraints and unresolved points

- On December 15, 2026, the user reported that running `arm-cc-env.sh` or SDK commands could close the WSL terminal. The user explicitly said not to run builds or change the SDK environment while this remained unresolved.
- Do not run SDK builds, alter the WSL environment, or make toolchain changes as part of this documentation audit.
- The SDK checkout is shared by Fire TV, HTP-1, and WebOS; avoid duplicating common SDK code or treating the integrations as independent SDK forks.
- The name/path `couch-sdk-reference` is known, but a matching GitHub repository was not confirmed in the December 15 discussion. Do not assume a public repository URL or create a new repository.
- The user directed that SDK reference/organization documentation be placed in the main `joemacjr92/couch` repository on `tests-and-docs`. Do not commit these documents to `main` or runtime feature branches.

#### Source conversations identified so far

- November 19, 2026: shared WSL workspace and cross-compilation/build workflow, discussed alongside the Fire TV integration.
- December 15, 2026: “Couch SDK Reference” project review, covering the shared checkout, Zig/target constraints, admission harness/pairing tests, local admission failures, and WSL terminal-closing restriction.

The conversation inventory is not yet exhaustive. Exact SDK branch/head, current dependency versions, complete admission test inventory, and final resolution of the pairing/audio-call discrepancies remain unverified.

### 2. Couch Fire TV Integration

Canonical repository: `couch-integration-firetv`.

The predecessor repository `couch-firetv-couch-plugin` is historical material for this same workstream, not a separate active project. Its repository was renamed/moved into the current integration repository; do not delete or merge repositories as part of chat organization.

The detailed partial history, including the November 17–20, 2026 path transitions, admission/build/package results, signing conventions, deployment constraints, and unresolved questions, is in [Fire TV Integration — Conversation History](history/firetv-integration.md).

Known audit boundary: exact pairing/authentication behavior, command mapping, multi-device behavior, later PR/release outcomes, and physical-device validation still need source-level verification. Build and signing results must not be described as successful deployment.

### 3. Couch HTP-1 Integration

Canonical subject: Couch integration for the Monoprice HTP-1 processor.

Keep this separate from the user's Home Theater project “02 HTP-1 Integration,” which concerns the user's Unfolded Circle integration and associated home-theater configuration. Do not mix Couch integration adapter work with the unrelated remote integration repository.

The partial November 19–20, 2026 implementation, manifest, README, package-install, and connection-test history is in [HTP-1 Integration — Conversation History](history/htp1-integration.md). The document explicitly separates the user's confirmed working controls after repository-managed 0.1.1 installation from the later unresolved connection setup test.

### 4. Couch WebOS Integration

Canonical subject: Couch integration for LG webOS devices.

The partial November 23–25, 2026 implementation, CEC child-input investigation, accepted mute-subscription approach, admission/ARM build results, and preview-feed history are in [WebOS Integration — Conversation History](history/webos-integration.md). PR, signing, live-feed, and physical-device validation outcomes remain explicitly qualified where not verified.

### 5. CouchOS / FireOS

Canonical subject: CouchOS platform and FireOS-related work that is not specific to the standalone Fire TV integration adapter.

The limited November 17–18 workspace, early FireOS device, and cross-integration `couch-system serve` observations are recorded in [CouchOS / FireOS — Conversation History](history/couchos-fireos.md). This group still needs a deeper source-conversation and repository audit; do not infer platform internals from adapter-specific or Tesseract discussions.

## Cross-project context

Some conversations cover more than one workstream. For example, a November 18, 2026 discussion reported a live Couch host running `couch-system serve` with both Fire TV and WebOS plugins running, and identified the active runtime slot. Split durable decisions into the relevant canonical project notes and cross-reference the shared host/runtime context rather than duplicating it inconsistently.

A November 20, 2026 historical thread included a Fire TV repository path change and HTP-1 release-workflow discussion. Its contents must be separated by topic during the detailed audit; the fact that topics share a conversation does not make them one project.

## Audit checklist

- [x] Establish the five canonical Couch groups.
- [x] Confirm that the `couch` repository's `tests-and-docs` branch is the documentation destination.
- [x] Confirm that `docs/chat-history-organization.md` does not already exist on that branch.
- [x] Record the initial SDK Reference findings and the user's WSL/toolchain constraints.
- [x] Record the partial Fire TV conversation history and link it from this index.
- [x] Record the partial Couch HTP-1 adapter history and link it from this index.
- [x] Record the partial WebOS integration history and link it from this index.
- [x] Record the initial CouchOS / FireOS context and link it from this index.
- [ ] Inventory every historical Couch-related ChatGPT conversation and assign it to a canonical group.
- [ ] Identify duplicate, obsolete, and predecessor conversations; retain useful history under the current group.
- [ ] Extract technical decisions, constraints, unresolved issues, and handoff notes from each conversation.
- [ ] Add or update the relevant project documentation on `tests-and-docs` only.
- [ ] Review the final index for missing conversations and cross-project references.

## Scope boundary

This document covers Couch-related ChatGPT conversation organization. The separate Home Theater workstreams remain associated with their own repositories and are not part of the Couch documentation set. General discussion and personal/miscellaneous material remain in Musings.
