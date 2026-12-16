# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- GUI: an About section at the end of Settings with name, version, what the
  app does, license, credits, links to the GitHub page and to report a
  problem, and the non-affiliation note. The tray menu has an About entry
  that opens it.

### Fixed
- GUI: Show and Quit from the tray (or starting a second copy) now act on
  the open window right away instead of waiting until it is closed.

## [0.2.0] - 2026-11-02

### Added
- Calls: click a photo to open a viewer with zoom (Ctrl + wheel, pinch,
  −/+, Fit, 100%) and drag to move; save the photo or open its folder.
- Visitor photos are saved automatically when someone rings (setting, on by
  default) into `Pictures/BTicino EASYKIT`, because the cloud links expire.
- Live: "Take photo" saves the current frame at full resolution (640×480).
  The cloud only keeps 148×83 snapshots for the EASYKIT.

### Changed
- New look: dark theme with cards, icons in the tab bar, larger buttons,
  status chips, toasts for messages, centred live controls.

## [0.1.1] - 2026-10-21

### Changed
- GUI: during a call the microphone is opened and closed with a click
  instead of being held down; it turns red while open and every call
  starts with it closed.

## [0.1.0] - 2026-10-21

### Added
- Library for the Netatmo cloud API used by the BTicino EASYKIT WiFi kit:
  sign-in, topology, status, call history, door release, staircase light.
- WebRTC live view (H264 + Opus) with two-way audio, working with the kit's
  legacy DTLS certificate and `AES_CM` SRTP profile.
- Ring notifications from the push WebSocket; FCM client registration.
- Desktop app (egui): Home, Live, Calls and Settings tabs, tray icon,
  start with the system, single instance, English and Italian.
- CLI: `login`, `list`, `status`, `events`, `open`, `light`, `live`,
  `listen`, `test-session`.
- Protocol notes in `docs/PROTOCOL.md`.
- FCM client vendored from fcm_receiver_rs without OpenSSL and audio playback
  (pure-Rust web push decryption), so Windows builds need no OpenSSL.
