# CineRename 0.5.16

CineRename 0.5.16 is the current stable release for movie, TV and anime library cleanup, bulk renaming and NAS/server use.

## Download

Recommended installers:

- [Windows x64 installer (.exe)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_x64-setup.exe) (9.2 MB)
- [Windows x64 installer (.msi)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_x64_en-US.msi) (12.6 MB)
- [macOS Apple Silicon (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_aarch64.dmg) (13.7 MB)
- [macOS Intel (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_x64.dmg) (15.0 MB)
- [Linux x64 AppImage](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_amd64.AppImage) (84.7 MB)
- [Linux x64 .deb](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_amd64.deb) (13.3 MB)
- [Linux x64 .rpm](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename-0.5.16-1.x86_64.rpm) (13.3 MB)

Server and NAS builds:

- [NAS / server Linux x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_nas_linux_x86_64.tar.xz) (7.1 MB)
- [NAS / server Linux arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_nas_linux_aarch64.tar.xz) (6.4 MB)
- [Docker archive x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_docker_linux_amd64.tar.gz) (69.0 MB)
- [Docker archive arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/CineRename_0.5.16_docker_linux_arm64.tar.gz) (66.4 MB)

You can also open the [release page](https://github.com/CineRename/CineRename-Releases/releases/tag/v0.5.16) for the complete asset list.
Full installation and usage docs are available at [cinerename.app/docs](https://cinerename.app/docs/).

## Highlights

- Redesigned light and dark themes with stronger contrast, compact window layouts, full keyboard navigation, `Shift+Click` range selection, and reliable drag-and-drop in Studio.
- Fixed key workflow issues across Subtitles (negative timing offsets preserved, direct import without Studio flash), Duplicates, History (filename search inside collapsed batches and accurate filter counts), and Library Audit (ignored status preserved in exported CSV/JSON reports).
- Overhauled the headless WebUI with a built-in server folder browser, structured tables for preview, history, and audit, upfront token verification, and an adaptive light/dark theme toggle.
- Sped up large batches with virtualized Studio rendering, shared observers, indexed subtitle and episode lookups, and batched SQLite journal updates.
- Improved SMB network share handling during late batch cancellation, kept saved secret sentinels masked across UI and logs, and hardened archive extraction, SSRF checks, and WebUI rate limits.

## Notes Before Installing

- Windows installers are unsigned. macOS apps use a free ad-hoc signature without Apple notarization. SmartScreen or Gatekeeper may still require approval on first launch.
- Built-in updates are available for supported direct-download desktop builds. Store/package-manager editions use their own update channels.
- macOS 0.5.0 installations will not receive this version automatically. Install this release manually from the DMG or PKG; future versions can then use the corrected update path.
- Microsoft Store, Snap and other package-manager editions use separate publication channels; their availability and update timing may differ from this release.
- Docker builds are provided as downloadable image archives for now.

## Verify Downloads

- [SHA256SUMS](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/SHA256SUMS)
- [Release manifest](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/release-manifest.json)
- [Build report](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.16/RELEASE_REPORT.md)

Support, bug reports and feature requests: cinerename@gmail.com
