# Smart IoT Platform — OTA Firmware Releases

Public distribution repository for compiled, signed ESP32 OTA firmware releases for the Smart IoT Platform.

> This repository contains **release artifacts and metadata only**. It does not contain source code, credentials, private keys, or build history.

## Contents

- `manifest.json` — Latest OTA version manifest (`product`, `version`, `chip`, `board`, `sizeBytes`, `sha256`, `firmware`, `signature`, `signatureAlgorithm`)
- `SHA256SUMS.txt` — SHA-256 checksums for the latest release assets
- `RELEASE_NOTES.md` — Summary of published firmware releases
- **GitHub Releases** — Compiled `firmware.bin`, detached RSA-3072 signature (`firmware.sig`), `manifest.json`, and `SHA256SUMS.txt`

## Latest Release

- **Version:** `0.19.1`
- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Size:** `1392880` bytes
- **SHA-256 (`firmware.bin`):** `0449238ae0b7d75c468d5ed3a4f0e7afb13554fbd1f15c4e588b38fc0c7e486c`

## Download URLs

- Latest manifest (branch): `https://raw.githubusercontent.com/nemho/smart-iot-releases/main/manifest.json`
- Latest checksums (branch): `https://raw.githubusercontent.com/nemho/smart-iot-releases/main/SHA256SUMS.txt`
- Release `v0.19.1` firmware: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.1/firmware.bin`
- Release `v0.19.1` signature: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.1/firmware.sig`
- Release `v0.19.1` manifest: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.1/manifest.json`
- Release `v0.19.1` checksums: `https://github.com/nemho/smart-iot-releases/releases/download/v0.19.1/SHA256SUMS.txt`

## Verification

Verify asset integrity locally after downloading the release assets:

```bash
sha256sum -c SHA256SUMS.txt
```
