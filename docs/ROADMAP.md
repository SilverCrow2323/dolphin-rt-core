# Roadmap — Dolphin Rt:Core

## M0 — Preserve platform separation
- [x] Keep muOS, KNULLI and ROCKNIX packages in separate directories and build paths.
- [x] Verify KNULLI/ROCKNIX archives include a matching AArch64 binary and required GameCube Sys resources.
- [x] Keep Rt:Stream handheld UI and PC portal under the shared product boundary.
- [x] Extend packaging regression tests to reject cross-platform package-root leakage.

## M1 — muOS Andromeda quality
- [ ] Keep controller mappings, UI screens, profiles and launcher hand-off synchronized.
- [ ] Continue bounded asynchronous library scans and cover/cache verification.
- [ ] Verify package manifests, rollback and user-owned settings migration.
- [ ] Test at 640×480 on physical RG35XX H hardware.

## M2 — KNULLI and ROCKNIX
- [ ] Validate each OS's actual launcher, emulator category registration and storage paths.
- [ ] Keep ROCKNIX experimental until its own H700 hardware matrix passes.
- [ ] Verify separate package roots, Sys payload, checksums and install/rollback behavior.

## M3 — Rt:Stream
- [ ] Keep the handheld streaming library, profiles and PC portal protocol compatible.
- [ ] Test LAN discovery, pairing, credentials and reconnect behavior.
- [ ] Validate desktop browser layouts and offline/PWA behavior separately from handheld UI.

## M4 — Release readiness
- [ ] Rebuild native binaries with recorded upstream commit, patch set and toolchain.
- [ ] Run all host CI, screenshot packs and package verifiers.
- [ ] Record physical-device evidence per OS and hardware revision before changing support status.

## Acceptance
No cross-platform files leak between KNULLI/ROCKNIX packages; AArch64 and Sys resource gates pass; muOS UI tests pass; Rt:Stream protocol tests pass; hardware-only claims have device evidence. ROMs, BIOS and copyrighted assets are never included.

## Release target
Continue the current muOS release line while KNULLI/ROCKNIX and Rt:Stream advance independently under the same Core repository. Do not promote experimental platform support without its own qualification.

## Evening integration evidence — 2026-11-28

- Verified [CI run #46128228394](https://github.com/SilverCrow2323/dolphin-rt-core/actions/runs/46128228394) on commit `266f357`; all seven jobs passed.
- Coverage included KNULLI/ROCKNIX LÖVE screen smoke tests and screenshot-pack generation, Rt:Stream PC portal lint/tests on Python 3.10 and 3.12, KNULLI/ROCKNIX package dry-runs with matching Sys trees, repository tooling, AArch64 ELF validation, muOS generation/registration/runtime contracts, reduced-motion navigation, and DEB packaging.
- This validates host-side UI/package contracts only. It does not certify physical RG35XX H boot, KNULLI/ROCKNIX device behavior, Wi-Fi/LAN pairing or end-to-end Rt:Stream streaming.

## Release readiness verification — 2026-11-28

- Workflow evidence: https://github.com/SilverCrow2323/dolphin-rt-core/actions/runs/46180068201.
- The Andromeda, portal Python 3.10/3.12, repository-tooling, ports dry-run, LÖVE UI smoke and portal-package jobs passed. Rt:Stream remains part of the Core integration boundary; no physical handheld test is inferred from this workflow.


## Rt:Stream destructive SFTP confirmation gate — 2026-11-29

- [x] Add a regression proving that remote ROM deletion without an explicit confirmation is rejected before any SFTP command is sent.
- [x] Add a confirmed-path regression proving that deletion uses the confined canonical ROM path and the quoted SFTP command.
- This is host-side mocked integration coverage; no real SFTP server, handheld, remote ROM library or Rt:Stream UI session was exercised.

## Rt:Stream SFTP regression harness correction — 2026-11-29

- [x] Align the isolated spdw_stream_core test double with the production load_config() interface so the action-level SFTP tests reach the actual delete-confirmation logic instead of failing during mock setup.
- [x] Keep both safety contracts executable: deletion without explicit confirmation sends no SFTP command; confirmed deletion uses the confined canonical path.
- Evidence: [CI run #46280181384](https://github.com/SilverCrow2323/dolphin-rt-core/actions/runs/46280181384) passed all seven jobs, including Rt:Stream tests on Python 3.10 and 3.12, KNULLI/ROCKNIX UI/package checks and DEB packaging.
- The SFTP tests use mocks. No physical handheld, live SFTP server, remote library or streaming session was exercised.

## 2026-12-01 — screenshot pack cleanup integrity

- [x] Refuse screenshot output paths containing symlink components before resolving the capture destination.
- [x] Ignore symlinked manifests, symlinked image entries and non-canonical relative paths during prior-generated-image cleanup.
- [x] Add host regressions for a symlinked image target inside the output root, a symlinked manifest/root and ambiguous relative paths.
- [ ] Re-run the full Rt:UI capture pipeline and inspect images for private ROM names, local paths and network details before publishing; no new capture or physical-device evidence is claimed here.


## 2026-12-02 — bounded Rt:Stream remote path contract

- [x] Reject leading/trailing whitespace and non-NFC remote path spellings instead of silently rewriting caller input.
- [x] Bound absolute SFTP paths to 1,024 UTF-8 bytes, 64 components and 255 bytes per component before remote operations.
- [x] Add host regressions for Unicode normalization, whitespace aliases and all three path budgets.
- [ ] Exercise the policy against a live OpenSSH SFTP server and a physical muOS client; mocked SFTP tests do not prove network or device behavior.
