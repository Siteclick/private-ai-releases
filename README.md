# Siteclick Private AI — official downloads

This repository distributes signed installers and update metadata only.
Application source code and development history are maintained separately and are not published here.

## Downloads

Current signed/notarized macOS Apple Silicon release: [0.2.12](https://github.com/Siteclick/private-ai-releases/releases/tag/v0.2.12). It adds an explicit **Install and relaunch** action for subsequent compatible updates. The first upgrade from 0.2.11 or earlier remains a manual PKG installation. The owner will verify the new installed helper upgrade/relaunch locally; this trial is not represented as completed. Automated validation passed 4,235 real-runtime cases on five available models and 837 cases in the signed application.

Historical installed verification: the 0.2.10 → 0.2.11 upgrade and same-version reinstall preserved the tested documents, conversations, indexes and settings without reindexing. Superseded evaluation candidates are labelled as prereleases.

See [Releases](https://github.com/Siteclick/private-ai-releases/releases) for available signed installers and their SHA-256 checksums.
Choose your operating system and processor architecture. macOS `arm64` is for Apple Silicon; do not install it on Intel Macs.
Only platforms with an attached installer are available. Windows x64 0.2.11 is available as a SITECLICK S.R.L. signed EXE with a verified timestamp and SHA-256; the owner confirmed upgrade data preservation without reindexing. Use `SHA256SUMS-windows.txt` for Windows. Linux downloads are not available yet.

## Updating

Close Siteclick Private AI before running the new installer. Install over the existing application; do not delete the application data directory. Your documents, indexes and settings are stored separately from the installed application.
Keep a local backup before upgrading. Existing versions without the update channel enabled require a manual download.

The stable update manifest is [releases.json](https://raw.githubusercontent.com/Siteclick/private-ai-releases/main/releases.json).
Each entry identifies the version, platform, immutable download URL, byte size and SHA-256 checksum. Downloading an installer does not install it automatically. Starting with Mac 0.2.12, a separate explicit Install and relaunch action can start the native installer; the manual installer remains available.
Checking or downloading an update contacts GitHub; company documents, prompts and conversation history are not uploaded.

## Publication rules

Only verified signed installers, public release notes and checksums belong here. Never upload source archives, models, documents, user profiles, credentials, signing keys or private build logs.
GitHub may automatically display source ZIP/TAR links for this repository; these contain only these public distribution files, not the application source.
A public download does not grant an open-source licence to the application. Bundled third-party licences continue to apply.
