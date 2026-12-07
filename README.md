# Siteclick Private AI — official downloads

This repository distributes signed installers and update metadata only.
Application source code and development history are maintained separately and are not published here.

## Downloads

Current signed/notarized macOS Apple Silicon release: [0.2.13](https://github.com/Siteclick/private-ai-releases/releases/tag/v0.2.13). This version-only successor lets installed 0.2.12 clients test **Download → Install and relaunch**. It changes no AI behavior, models, runtimes, extraction compatibility, data schema or update helper. The actual signed helper installed in 0.2.12 accepted this package in verify-only mode. The owner's full installed upgrade/relaunch test is pending.

The owner explicitly approved reuse of the unchanged 0.2.12 AI acceptance baseline (4,235 source cases and 837 frozen cases). The repeated 0.2.13 matrix was stopped incomplete and is not reported as a fresh full pass. Version 0.2.13 passed 1,528 Python tests, 188 JavaScript tests and native package verification. The first upgrade from 0.2.11 or earlier remains a manual PKG installation.

Historical installed verification: the 0.2.10 → 0.2.11 upgrade and same-version reinstall preserved the tested documents, conversations, indexes and settings without reindexing. Superseded evaluation candidates are labelled as prereleases.

See [Releases](https://github.com/Siteclick/private-ai-releases/releases) for available signed installers and their SHA-256 checksums.
Choose your operating system and processor architecture. macOS `arm64` is for Apple Silicon; do not install it on Intel Macs.
Only platforms with an attached installer are available.

| Platform | Current signed release | Package |
| --- | --- | --- |
| macOS Apple Silicon | [0.2.13](https://github.com/Siteclick/private-ai-releases/releases/tag/v0.2.13) | Developer ID signed and notarized PKG |
| Windows x64 | [0.2.13](https://github.com/Siteclick/private-ai-releases/releases/tag/v0.2.13) | Signed EXE |
| Linux x86_64 | [0.2.14](https://github.com/Siteclick/private-ai-releases/releases/tag/v0.2.14) | OpenPGP-signed tar.gz |

For Linux, download the matching `.asc` signature, `SHA256SUMS-linux-x64.txt` and
`siteclick-linux-release.asc` from the same release. The pinned fingerprint is
`4F9C4A33885ECDCC5AC01677A56B5F91DB8CE847`. Verify before extraction and follow
`LINUX-INSTALLATION.md`. The 467.4 MiB archive is 2.85% smaller than 0.2.13 while
retaining OCR, document extraction and audio. CI verified frozen dependencies,
Qt JavaScript/browser-storage restart, installation/upgrade/reinstall/rollback
with unchanged synthetic profile bytes and mtimes, signed updater preflight,
invalid-signature rejection and cancellation. Physical Linux laptop, real model
and complete signed update/relaunch acceptance remain pending. The owner explicitly
requested publication and Linux channel activation before those manual checks.
Linux 0.2.13 must be upgraded manually once to 0.2.14; the new client can offer
**Install and relaunch** for subsequent signed Linux updates.

## Updating

Close Siteclick Private AI before running the new installer. Install over the existing application; do not delete the application data directory. Your documents, indexes and settings are stored separately from the installed application.
Keep a local backup before upgrading. Existing versions without the update channel enabled require a manual download.

The stable update manifest is [releases.json](https://raw.githubusercontent.com/Siteclick/private-ai-releases/main/releases.json).
Each entry identifies the version, platform, immutable download URL, byte size and SHA-256 checksum. Downloading an installer does not install it automatically. Starting with Mac 0.2.12 and Linux 0.2.14, a separate explicit Install and relaunch action can start the native installer; the manual installer remains available.
Checking or downloading an update contacts GitHub; company documents, prompts and conversation history are not uploaded.

## Publication rules

Only verified signed installers, public release notes and checksums belong here. Never upload source archives, models, documents, user profiles, credentials, private signing keys or private build logs.
GitHub may automatically display source ZIP/TAR links for this repository; these contain only these public distribution files, not the application source.
A public download does not grant an open-source licence to the application. Bundled third-party licences continue to apply.
