# PRD Desktop Releases

Public distribution of signed Windows x64 update packages. Application source code is maintained separately.

## Latest release

[Open the latest stable release](https://github.com/d2cprd/prd-desktop-releases/releases/latest).

The stable feed is https://github.com/d2cprd/prd-desktop-releases/releases/latest/download/latest.json .

## Updates in PRD Desktop

Recent builds check at startup and every 6 hours while running, with an in-app update banner. Settings > Updates also provides manual checking. Download and installation require user confirmation.

A signed release can include a complete update ZIP and smaller changed-files packages for the exact baseline versions listed in the signed feed. Compatible clients select the smaller package. Older clients use the complete package. If local files do not match a partial package, the app asks before downloading the complete package.

Release v0.1.6 includes a 9.86 MB changed-files package for baseline 0.1.5, alongside the 147.45 MB complete package for other supported installations. It contains changed DLLs, required versioned executables, and release metadata; unchanged runtime, Java, and manual files are omitted.

The app verifies the embedded release signing key, ZIP and file hashes, Windows build, and data schema compatibility before applying updates. Each ZIP and latest.json has a SHA-256 sidecar.

Private signing keys, credentials, settings, and workspace data are excluded from this repository.
