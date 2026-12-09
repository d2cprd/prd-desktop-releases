# PRD Desktop Releases

Public distribution repository for signed PRD Desktop Windows x64 updates. Application source code is maintained separately.

## Current state

The test releases v0.1.4 and v0.1.6 were removed at the repository owner request. No release assets are currently published. Repository history and tags are retained.

The stable feed becomes available after a new release is published:

https://github.com/d2cprd/prd-desktop-releases/releases/latest/download/latest.json

## Update distribution

Online-update-enabled builds check from the app and require confirmation before downloading or installing. Releases can provide a complete signed update ZIP and smaller signed changed-files packages for supported baseline versions. Private signing keys, credentials, user settings, and workspace data must never be uploaded.
