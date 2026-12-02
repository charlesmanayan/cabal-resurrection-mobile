# Resurrection Mobile testing

## Current ARM64 phone test — 180052

[Download APK](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/download/v0.18.52-arm64-test/Resurrection-Mobile-ARM64-v180052.apk) · [Release and checksums](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/tag/v0.18.52-arm64-test) · [Data audit report](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/download/v0.18.52-arm64-test/DATA_SYNC_REPORT.md)

Install over the current application, preserving app data. The launcher checks the live Resurrection feed, downloads newer APK updates and verifies resource patches. Android requires approval for APK installation. Existing base data is reused.

This release merges compatible PC display messages, fixes malformed XML and preserves mobile IDs, format arguments and controls. Quest dialogue is matched by stable UID. The small cumulative config patch contains26 files; originals are backed up before replacement. All26 hashes and authentication/character selection/Forgotten Ruin world entry were verified on Samsung A07.

The existing Metro and Master's Dragonium armor fixes remain. Meister option values and collection-message updates remain included. Native engine/server connections are unchanged.

**All PC/mobile data is not yet equivalent.** The audit covers63,308 PC and47,429 mobile files. Binary gameplay tables, model formats and some bindings need dedicated adapters. Dragon Orb portal interaction and a dungeon-exit effect-cleanup crash are under investigation; this release does not claim to fix those.

ARM64-only testing release. Native x86_64/emulator support remains separate work; full gameplay compatibility is not claimed. The unchanged native engine and shared appearance archive remain in [release180049](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/tag/v0.18.49-arm64-test).

[Versioned registry](update-arm64-180052.json). Report build, device, action and time. Never post passwords, PINs or signing credentials.
