# Dolphin Rt:Core and Rt:Stream — Release Qualification

## Product boundary

Dolphin Rt:Core is the emulator/frontend distribution and muOS integration. Rt:Stream is a separate companion channel for local PC portal, pairing, diagnostics and ROM transfer. File transfer and game streaming are distinct features; a successful SFTP transfer does not prove Sunshine/Moonlight streaming.

## Automated acceptance

- Core build and platform package workflows complete for every declared target.
- muOS Andromeda launcher, controller profiles and runtime resource contracts pass.
- AArch64 ELF and muxupd package validation pass.
- Rt:Stream host tests enforce loopback binding, session token, strict known-host checking, configured ROM-root confinement, symlink rejection, explicit delete confirmation and bounded transfer jobs.
- Remote path and SFTP quoting reject ASCII controls, C1 controls, Unicode format/surrogate characters and traversal.
- Screenshot/asset packages are integrity-checked before portal delivery.

## Platform acceptance

For muOS, KNULLI and ROCKNIX record exact OS build, device model, architecture, controller GUID and package hash. Test installation, launch, controller maps, GameCube/Wii categories, emulator configuration, ROM discovery and return-to-menu.

For Rt:Stream record PC OS, OpenSSH version, configured known_hosts fingerprint, remote ROM root and peer address. Verify pairing, SFTP browse/upload/download/resume/delete, cancellation, progress, rollback and error handling against a real SSH server. Test delete confirmation and ensure remote operations remain confined to the configured root.

## Release blockers

- Any target platform build cancelled or failed.
- Missing controller/device validation for a claimed platform.
- SSH host-key verification disabled or ROM-root confinement bypassed.
- SFTP destructive action without explicit confirmation.
- Rt:Stream transfer evidence presented as streaming/playback evidence.
- Missing runtime resource or screenshot package integrity.

## Target

Target artifacts: per-platform Dolphin Rt:Core packages and a separate Rt:Stream companion package. The existing v12.5.00 release remains unchanged; no new version is assigned until the platform matrix and device tests are complete.
