# Smart IoT Platform — OTA Firmware Releases

Public distribution repository for compiled, signed ESP32 OTA firmware releases for the Smart IoT Platform.

> This repository contains **release artifacts and metadata only**. It does not contain source code, credentials, private keys, or build history.

## Contents

- `manifest.json` — Latest OTA version manifest (`product`, `version`, `chip`, `board`, `sizeBytes`, `sha256`, `firmware`, `signature`, `signatureAlgorithm`)
- `SHA256SUMS.txt` — SHA-256 checksums for the latest release assets
- `RELEASE_NOTES.md` — Summary of published firmware releases
- **GitHub Releases** — Compiled `firmware.bin`, detached RSA-3072 signature (`firmware.sig`), `manifest.json`, and `SHA256SUMS.txt`

## Latest Release

- **Version:** `0.19.2`
- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Size:** `1400048` bytes
- **SHA-256 (`firmware.bin`):** `cd615eb7e5ecbffb0f1cf2f51081ebd052199064cdfc6e1fd3f6fa658193a96f`

## Download URLs

- Latest manifest (branch): `https://raw.githubusercontent.com/nemho/smart-iot-releases/main/manifest.json`
- Latest checksums (branch): `https://raw.githubusercontent.com/nemho/smart-iot-releases/main/SHA256SUMS.txt`
- Release `v0.19.2` firmware: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.2/firmware.bin`
- Release `v0.19.2` signature: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.2/firmware.sig`
- Release `v0.19.2` manifest: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.2/manifest.json`
- Release `v0.19.2` checksums: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.2/SHA256SUMS.txt`

## Verification

Verify asset integrity locally after downloading the release assets:

```bash
sha256sum -c SHA256SUMS.txt
```
