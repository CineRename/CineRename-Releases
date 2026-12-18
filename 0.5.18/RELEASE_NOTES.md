# CineRename 0.5.18

CineRename 0.5.18 is the current stable release for movie, TV and anime library cleanup, bulk renaming and NAS/server use.

## Download

Recommended installers:

- [Windows x64 installer (.exe)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_x64-setup.exe) (9.3 MB)
- [Windows x64 installer (.msi)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_x64_en-US.msi) (12.7 MB)
- [macOS Apple Silicon (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_aarch64.dmg) (13.9 MB)
- [macOS Intel (.dmg)](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_x64.dmg) (15.2 MB)
- [Linux x64 AppImage](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_amd64.AppImage) (84.7 MB)
- [Linux x64 .deb](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_amd64.deb) (13.4 MB)
- [Linux x64 .rpm](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename-0.5.18-1.x86_64.rpm) (13.4 MB)

Server and NAS builds:

- [NAS / server Linux x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_nas_linux_x86_64.tar.xz) (7.1 MB)
- [NAS / server Linux arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_nas_linux_aarch64.tar.xz) (6.4 MB)
- [Docker archive x64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_docker_linux_amd64.tar.gz) (69.0 MB)
- [Docker archive arm64](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/CineRename_0.5.18_docker_linux_arm64.tar.gz) (66.5 MB)

You can also open the [release page](https://github.com/CineRename/CineRename-Releases/releases/tag/v0.5.18) for the complete asset list.
Full installation and usage docs are available at [cinerename.app/docs](https://cinerename.app/docs/).

## Highlights

- Fixed automatic metadata matching on fresh imports when neither the active preset nor global settings specify a metadata provider (automatically falls back to a compatible configured source such as TheTVDB or TVmaze while respecting explicit choices).
- Improved movie year parsing for titles containing years (e.g. `Blade Runner 2049`, `1917`, `2001`), apostrophe handling in TheTVDB searches, and corrected embedded seed release years (`The Dark Knight`, `The Dark Knight Rises`).
- Serialized background poster hydration with bounded async command queues to prevent transient failures on large batches.
- Fixed Settings toggle alignment and delete button contrast in template presets.

## Notes Before Installing

- Windows installers are unsigned. macOS apps use a free ad-hoc signature without Apple notarization. SmartScreen or Gatekeeper may still require approval on first launch.
- Built-in updates are available for supported direct-download desktop builds. Store/package-manager editions use their own update channels.
- macOS 0.5.0 installations will not receive this version automatically. Install this release manually from the DMG or PKG; future versions can then use the corrected update path.
- Microsoft Store, Snap and other package-manager editions use separate publication channels; their availability and update timing may differ from this release.
- Docker builds are provided as downloadable image archives for now.

## Verify Downloads

- [SHA256SUMS](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/SHA256SUMS)
- [Release manifest](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/release-manifest.json)
- [Build report](https://github.com/CineRename/CineRename-Releases/releases/download/v0.5.18/RELEASE_REPORT.md)

Support, bug reports and feature requests: cinerename@gmail.com
