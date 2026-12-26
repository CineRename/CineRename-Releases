# CineRename 0.5.19

CineRename 0.5.19 is the current stable release for movie, TV and anime library cleanup, bulk renaming and NAS/server use.

## Download

Recommended installers:

- [Windows x64 installer (.exe)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_x64-setup.exe) (9.3 MB)
- [Windows x64 installer (.msi)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_x64_en-US.msi) (12.7 MB)
- [macOS Apple Silicon (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_aarch64.dmg) (13.9 MB)
- [macOS Intel (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_x64.dmg) (15.2 MB)
- [Linux x64 AppImage](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_amd64.AppImage) (84.8 MB)
- [Linux x64 .deb](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_amd64.deb) (13.4 MB)
- [Linux x64 .rpm](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename-0.5.19-1.x86_64.rpm) (13.4 MB)

Server and NAS builds:

- [NAS / server Linux x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_nas_linux_x86_64.tar.xz) (7.1 MB)
- [NAS / server Linux arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_nas_linux_aarch64.tar.xz) (6.4 MB)
- [Docker archive x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_docker_linux_amd64.tar.gz) (69.0 MB)
- [Docker archive arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/CineRename_0.5.19_docker_linux_arm64.tar.gz) (66.5 MB)

You can also open the [release page](https://github.com/CineRename/CineRename-Releases/releases/tag/v0.5.19) for the complete asset list.
Full installation and usage docs are available at [cinerename.app/docs](https://cinerename.app/docs/).

## Highlights

- Improved first-import matching for plain titled video files without explicit years or release tags (such as `Downloads/Inception.mkv` or `Movies/Arrival.mp4`), preventing valid movies from being immediately blocked while keeping raw disc rips and camera clips safely gated.
- Expanded international movie (`Movies`, `Films`, `Filme`, `Películas`, etc.) and season (`S01`, `Staffel`, `Temporada`, `Stagione`, etc.) folder detection, with parent-folder show fallback for bare episode filenames (`Show/Episode 01.mkv`) and MakeMKV disc-rip recognition (`title_t00.mkv`, `B1_t01.mkv`).
- Fixed metadata title matching for non-Latin scripts (Japanese, Korean, Chinese, Cyrillic, Greek, Arabic, and more) so international titles match accurately.
- Fixed a macOS rename retry loop (`rename_preview_source_changed`) by automatically refreshing stale source file fingerprints after a source-changed error.
- Updated frontend dependencies (`posthog-js` and `dompurify`) and enriched privacy-safe error diagnostics.

## Notes Before Installing

- Windows installers are unsigned. macOS apps use a free ad-hoc signature without Apple notarization. SmartScreen or Gatekeeper may still require approval on first launch.
- Built-in updates are available for supported direct-download desktop builds. Store/package-manager editions use their own update channels.
- macOS 0.5.0 installations will not receive this version automatically. Install this release manually from the DMG or PKG; future versions can then use the corrected update path.
- Microsoft Store, Snap and other package-manager editions use separate publication channels; their availability and update timing may differ from this release.
- Docker builds are provided as downloadable image archives for now.

## Verify Downloads

- [SHA256SUMS](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/SHA256SUMS)
- [Release manifest](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/release-manifest.json)
- [Build report](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.19/RELEASE_REPORT.md)

Support, bug reports and feature requests: cinerename@gmail.com
