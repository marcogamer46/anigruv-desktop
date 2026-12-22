# AniGruv Desktop

Installable **Windows 11** and **Linux** desktop companion to AniGruv Android, with bundled zero-setup **`mpv`** playback, parallel offline HLS/MP4 downloads, cross-platform LAN + `.anigruv` video sharing, and SHA-256-verified auto-updates.

## Downloads

Open the **[Releases](https://github.com/marcogamer46/anigruv-desktop/releases)** tab to download installers and `SHA256SUMS.txt`:

- **Windows 11 (x64):** `AniGruv-Setup-<version>-x64.exe` (installer) or `AniGruv-Portable-<version>-x64.exe` (portable)
- **Linux (x64):** `AniGruv-<version>-x86_64.AppImage` or `anigruv_<version>_amd64.deb`

## Release Channels

- **Stable:** Verified general releases (`releases/latest`). *(Not yet promoted — testing in progress.)*
- **Beta:** Opt-in pre-releases (`vX.Y.Z-beta.N`) for fixes and performance upgrades.
- **Experimental:** Automated pre-release builds (`experimental-<short-sha>`) published from active development for testing.

## Verify Downloads

Every release includes `SHA256SUMS.txt` generated during packaging. AniGruv Desktop also verifies installer SHA-256 checksums automatically before launching updates.

> **Note:** Early Experimental builds are unsigned — Windows SmartScreen may show a "Windows protected your PC" prompt until a code-signing certificate is configured. On Linux, `.deb` installs `mpv` runtime dependencies automatically; for `.AppImage`, install system `mpv` if your distro is missing a shared library.
