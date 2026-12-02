# Resurrection Mobile testing

## Current ARM64 phone test — 180049

[Download the APK](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/download/v0.18.49-arm64-test/Resurrection-Mobile-ARM64-v180049.apk) · [Release files and checksums](https://github.com/charlesmanayan/cabal-resurrection-mobile/releases/tag/v0.18.49-arm64-test)

This ARM64 test release corrects Metro costumes and Master's Dragonium armor appearances. Both were confirmed against the PC client by the tester on a Samsung A07. It preserves the existing Resurrection server connection, authentication and controls.

1. Install the APK over the existing application, keeping app data.
2. Open the launcher. It checks the live Resurrection feed and downloads newer APK updates automatically; Android requires installation approval.
3. The launcher downloads and verifies the cumulative appearance library when its hash changes. Existing base game data is reused.
4. Log in with your own account. Do not post passwords or PINs.

The release includes the matching native engine, appearance-library archive and SHA256SUMS.txt. The launcher installs these automatically; do not manually rename native libraries or copy PC ENC files over mobile ones.

## Verification and limits

The appearance update adapts190 costume-frame references and ports the matching PC geometry while preserving mobile skeletons and animations. Eight final resource hashes, world entry and the two reported appearance corrections were verified on A07 using the same engine and resource versions in builds47/48. Build49 restores the normal online updater around those verified resources.

This is **ARM64-only**. Native x86_64/emulator support remains a separate work in progress. Broader gameplay and every cosmetic have not been revalidated. Meister option synchronization is being investigated separately.

[Versioned registry](update-arm64-180049.json). The installed launcher uses the live Resurrection feed. Please report build number, device, action and time with issues.

No signing keys or account credentials are published.
