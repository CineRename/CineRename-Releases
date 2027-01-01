# CineRename 0.5.25 Release Report

Generated at: 2027-01-01T15:28:01.196Z
Commit: 037e9b265e11ddfda88ac1eef05b96afe89f5e7a
GitHub Actions run: https://github.com/CineRename/CineRename/actions/runs/53156185138

## Generated Artifacts

- `CineRename_0.5.25_aarch64.dmg`
- `CineRename_0.5.25_amd64.AppImage`
- `CineRename_0.5.25_amd64.AppImage.sig`
- `CineRename_0.5.25_amd64.deb`
- `CineRename_0.5.25_amd64.deb.sig`
- `cinerename_0.5.25_amd64.snap`
- `CineRename_0.5.25_docker_linux_amd64.tar.gz`
- `CineRename_0.5.25_docker_linux_arm64.tar.gz`
- `CineRename_0.5.25_macos_arm64.app.tar.gz`
- `CineRename_0.5.25_macos_arm64.app.tar.gz.sig`
- `CineRename_0.5.25_macos_arm64.pkg`
- `CineRename_0.5.25_macos_x64.app.tar.gz`
- `CineRename_0.5.25_macos_x64.app.tar.gz.sig`
- `CineRename_0.5.25_macos_x64.pkg`
- `CineRename_0.5.25_nas_linux_aarch64.tar.xz`
- `CineRename_0.5.25_nas_linux_x86_64.tar.xz`
- `CineRename_0.5.25_portable_posix_x64.tar.xz`
- `CineRename_0.5.25_portable_windows_x64.zip`
- `CineRename_0.5.25_x64_en-US.msi`
- `CineRename_0.5.25_x64_en-US.msi.sig`
- `CineRename_0.5.25_x64-setup.exe`
- `CineRename_0.5.25_x64-setup.exe.sig`
- `CineRename_0.5.25_x64.dmg`
- `CineRename_0.5.25_x64.msix`
- `CineRename-0.5.25-1.x86_64.rpm`
- `CineRename-0.5.25-1.x86_64.rpm.sig`

## Not Generated In This Run


## Notes

- Windows and macOS artifacts are intentionally OS-unsigned, so SmartScreen or Gatekeeper warnings are expected. Tauri updater archives are signed separately.
- Microsoft Store and Snap Store submissions run in separate jobs of this workflow when requested; this report does not confirm Store approval or availability.
- macOS 0.5.0 clients are intentionally not offered 0.5.25 through latest.json; corrected-client versioned paths advance to this release, while OS-unsigned .dmg/.pkg installers remain available for the required manual transition.
- Official Lemon Squeezy production variant IDs are embedded; release-time environment variables can override them if the store changes.
- qBittorrent, Transmission and JDownloader production tests require reachable services.
