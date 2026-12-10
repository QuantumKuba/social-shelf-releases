# Social Shelf releases

Downloads for Social Shelf. The installed apps check this repository for updates and update themselves; you only need it for a first install.

- **Releases** are the stable builds.
- **nightly** is a rolling pre-release built from the latest changes, for people who opt in to Nightly builds in Settings.

## Which file do I need?

### Desktop (built-in server starts automatically)
The desktop apps include [yt-dlp](https://github.com/yt-dlp/yt-dlp) (unmodified official builds, under its own licenses) for video downloads; installing `ffmpeg` adds higher-quality YouTube. YouTube downloads are off until you enable them in Settings.

Opening the desktop app automatically starts the local Social Shelf server on your machine and LAN (`:4174`), storing your library in your OS application data folder (accessible via **Open Data Folder** in the app menu).

- **macOS**: `.dmg` (installer) or `.zip` — `arm64` (Apple Silicon) and `x64` (Intel)
- **Windows**: `*-setup.exe` (NSIS installer) or `*-portable.exe` (no install needed)
- **Linux**: `.AppImage` (universal), `.deb` (Debian/Ubuntu), `.rpm` (Fedora/RHEL/openSUSE), `.pacman` (Arch), `.tar.gz` (generic archive) — `x64` and `arm64`

### Mobile
- **Android**: `Social-Shelf-android.apk` — install directly on Android 8+
- **iOS**: `Social-Shelf-ios-unsigned.ipa` — unsigned IPA for sideloading (AltStore, SideStore, Sideloadly, or re-signing with Xcode)

> **Note on unsigned builds:** Desktop builds are unsigned unless code-signing secrets are configured. On macOS, if the first launch is blocked, choose **Open Anyway** in System Settings → Privacy & Security. On Windows, click **More info → Run anyway** on SmartScreen.

