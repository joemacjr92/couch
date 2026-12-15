# Couch HTP-1 Integration — Conversation History

Status: partial consolidation of the November 19–20, 2026 conversations. This document covers the CouchOS adapter only; it is not the user's separate Unfolded Circle HTP-1 integration.

## Project and repository

- Canonical repository name: `couch-integration-htp1`.
- On November 19, 2026, branch `feature/htp1-state-sync` was pushed at commit `35523a4`; `main` was still at `00b60da`.
- The shared SDK checkout is `~/couch-dev/couch-sdk-reference`, also used by Fire TV and WebOS. Common SDK code is not duplicated in the HTP-1 repository.
- The user explicitly distinguished package/build validation from actual CouchOS/HTP-1 integration testing.

## Implementation milestone — November 19, 2026

A prior implementation summary reported:
- Rust WebSocket client and initial-state handshake.
- Incremental HTP-1 state updates.
- CouchOS `DeviceClient` integration.
- Power, volume, mute, and input controls.
- Status reporting.
- Manifest/SDK contract test.
- 13 tests passing.

The exact WebSocket URL/protocol details, reconnection behavior, state schema, and individual test names are not available in the retrieved conversation summaries and should not be inferred.

## Manifest and advertised capabilities

A November 20 source/manifest review reported protocol version 3 and these settings:
- `host`
- integer `port`, default 80
- `use_tls`, default false

Reported capabilities/presentation:
- Power
- Volume, with ±1 dB controls
- Mute
- Input selection
- Five upmixer choices: Auro, Dolby, DTS, Native, Stereo
- `supports_inputs: true`

The user-facing README direction was to describe capabilities, not development internals. The README capabilities were recorded as power, volume, mute, visible inputs, status, and the five Protocol 3 upmixers. Dirac, night mode, PEQ, and seat-shaker controls were explicitly identified as unsupported and should not be implied as available.

Development details such as Cargo configuration, SDK pins, CI, and build commands belong in development documentation rather than the owner-facing README.

## Repository README milestone

On November 20, 2026, the user confirmed the README was committed and pushed to `origin/main`:
- Commit: `7419535f960be85d097d9b3f33954573fb5a75a6`
- Remote `main` was verified and the working tree was clean at that point.

This historical README commit is part of the repository's prior work. This chat-history consolidation does not rewrite or move it.

## Build, package, and install history

- A local APK was identified as `build/integrations/couch-integration-monoprice-htp1-0.1.0-r0.apk`.
- The user accepted deleting that existing local APK before rerunning `tools/build-deploy.sh`.
- The conversation explicitly treated package/build validation as separate from CouchOS runtime and HTP-1 device testing.
- On November 20, the user requested removing the locally deployed HTP-1 package before installing the repository-managed package, to avoid a package-ID conflict; the saved connection should be preserved if possible.
- The user then confirmed repository-managed HTP-1 version 0.1.1 was installed and all controls were tested working on the remote.
- A later inspection found the repository-managed package under `/opt/couch/integrations/slots/monoprice-htp1/0.1.1`, with a manifest and plugin executable. The conversation summaries contain two spellings for the executable (`couch-plugin-monoprice-htp-1` and `couch-plugin-monoprice-htp1`); verify against the manifest/package before treating either as canonical.
- A separate cross-integration dry run on November 20 rebuilt 0.1.1 and passed ARMv7 admission, APK build/signature, and index/feed signing verification. Publishing was skipped and no release was published. This was reported in a conversation that also discussed Fire TV's release process.

## Connection setup diagnosis — November 20, 2026

A later connection test was a distinct issue from the earlier successful remote-control validation:
- Saved connection ID: `monoprice-htp-1`.
- Settings used `host=htp1-remote`, `port=18081`, `use_tls=false`.
- CouchOS reached `10.0.0.56:18081`, but DNS lookup of `htp1-remote` failed.
- A direct request to the address returned HTTP 404.
- The user confirmed the settings were accepted without a visible error, but Refresh retrieved no state. The user clarified that the problem was the connection setup test, not room/area/activity configuration.
- A prior assistant source-tracing report said Refresh calls `/api/connections/monoprice-htp-1/plugin/status`, starts the plugin on demand, and the SDK `connect()` opens a WebSocket and waits up to five seconds for initial state. “Integration could not be reached” was mapped to a transport error.

These observations do not establish the final root cause or a fix. In particular, successful controls in the earlier repository-managed install test and the later connection setup failure are separate historical observations; do not collapse them into a single pass/fail claim.

## Shared signing and Fire TV reference process

A November 19 discussion recorded the external developer-key directory:

```text
/opt/couch/integration-keys/custom/developer/
```

Integrations pass it with `--keys-dir`; Fire TV and HTP-1 were reported to share signing key/trust. The user preferred reusing the proven Fire TV deployment process before proposing new procedures. Do not include private key material in documentation.

## Important distinctions

- This is the CouchOS Monoprice HTP-1 integration adapter, repository `couch-integration-htp1`.
- It is not the user's Unfolded Circle HTP-1 integration or the home-theater audio configuration work.
- The shared SDK is a sibling checkout, not vendored/duplicated code in this repository.
- Passing unit/contract tests, producing/signing an APK, installing a package, and successfully controlling the physical processor are distinct validation levels.
- The user directly confirmed that repository-managed 0.1.1 controls worked on the remote; preserve that fact alongside the later connection-test issue.

## Unresolved items from available conversation summaries

- Exact HTP-1 WebSocket endpoint, handshake payloads, authentication, state schema, and reconnection semantics.
- Complete mapping of inputs and upmixer control values.
- Whether the later DNS/HTTP 404/Refresh issue was fixed, and the final connection configuration.
- The canonical spelling of the installed executable name.
- Whether the dry-run release artifacts were ever published.
- Later release versions, CI status, and current branch state.

Do not invent answers to these items; retrieve the source conversations or inspect repository history when continuing the technical audit.

## Audit status

- [x] Separate Couch adapter from the user's UC/Home Theater HTP-1 work.
- [x] Record repository/branch milestone and implementation summary.
- [x] Record manifest settings and advertised/unsupported capabilities.
- [x] Record README commit and scope decisions.
- [x] Record package install and direct user confirmation of working controls.
- [x] Preserve the later connection setup failure as a separate unresolved observation.
- [ ] Retrieve full implementation/protocol and control-mapping conversations.
- [ ] Verify later connection-test resolution and package/release history.
- [ ] Inventory all HTP-1-related ChatGPT conversations and confirm none are missing.
