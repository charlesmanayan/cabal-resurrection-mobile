# Resurrection Mobile testing

## Current ARM64 phone test — 180042

[Download the APK](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/download/v0.18.42-arm64-test/Resurrection-Mobile-ARM64-v180042.apk) · [All release files and checksums](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/tag/v0.18.42-arm64-test)

This is an **ARM64 test APK**, not a Universal APK. It uses the existing Resurrection server connection and game resources. Build 180036 was withdrawn; use 180042.

1. Install the APK normally, keeping your existing app data.
2. Open the launcher. It checks for updates and automatically downloads a newer APK when published. Android requires you to approve installation.
3. Game resources resume and verify through the launcher. Existing data is reused when unchanged.
4. Log in with your own Resurrection account. Do not post passwords, PINs, or account secrets in issues.

The release also includes the matching [native ARM64 engine](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/download/v0.18.42-arm64-test/Resurrection-arm64-engine-180042.so) and SHA256SUMS.txt. The APK installs its engine automatically; testers do not need to replace .so files manually.

## What changed

Corrected production 263 character-selection offsets for equipment, map and honor. Supports the native selector's 73 equipment slots with bounded counts and duplicate-slot checks. Older character-record format support remains.

A07 installation, matched engine loading, all eight live character equipment collections, and world entry as [ADM]Charles were verified. Selection-screen visual confirmation and broader gameplay regression remain pending. Please report the build number, phone model, exact action and time when reporting a problem.

The versioned tester registry is [update-arm64-180042.json](update-arm64-180042.json). The installed launcher uses the live Resurrection update feed. Registry publication does not remove Android's installation approval.

## Emulator work

Native x86_64 compatibility remains a separate work in progress; it is not included in this phone release. The old v0.17.0 EP36 emulator release is historical and is not the current phone download.

No signing keys, credentials or private authentication material are published in this repository.
