# PRD Desktop Releases

Public distribution repository for signed Windows x64 update packages. Application source code is maintained separately.

## Current release

[PRD Desktop v0.1.4](https://github.com/d2cprd/prd-desktop-releases/releases/tag/v0.1.4) is available. The release contains the signed complete update ZIP, signed latest.json feed, and their SHA-256 checksum files.

## Online updates

Online-update-enabled builds use Settings > Updates to check, download, and confirm installation. The default stable feed is:

https://github.com/d2cprd/prd-desktop-releases/releases/latest/download/latest.json

The app verifies the embedded release signing key, package hashes, Windows build, and data schema compatibility before applying an update. Download and installation require user confirmation.

If your build supports only local ZIP updates, download the complete update ZIP from the release page and select it in Settings > Updates.

Private signing keys, credentials, settings, and workspace data are excluded from this repository.
