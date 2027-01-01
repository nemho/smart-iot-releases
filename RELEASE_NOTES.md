# Release Notes

## v0.18.2

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1358176` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `cc649a7e39e5b2b19c68212a11d58549547d2b947773c68bc3058dfaa4257a73`
- **SHA-256 (`firmware.sig`):** `a039834e376354d58b8022363a2a22ffe23f2bf671dc01893e91b4ce2b71369b`

### Highlights

- Increased OTA HTTP client RX/TX buffers (`6144` / `2048`) to handle GitHub Release `302` redirects (`release-assets.githubusercontent.com` signed URLs and CSP headers) reliably.
- Improved OTA download error reporting in status responses.

## v0.18.1

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1357776` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `2e4ded96b8d7df112d58cd64901da1959464cd11f4503507764ae202a4e9f43e`
- **SHA-256 (`firmware.sig`):** `fe3d3e64bc41af4f0dfe580b8cf13ab751c5bd91c6d6264ec589fe2b5e752643`

### Highlights

- Browser-based GitHub Releases OTA upgrade support (checks current vs. latest release and prompts before downloading and upgrading).
- Manual custom device token setup in the captive portal and BLE flows, replacing auto-generated 64-hex tokens.
- Verified HTTPS downloads with embedded CA bundle, SHA-256 checksum validation, and detached RSA-3072 signature verification.
- Standalone rollback confirmation once connected to Wi-Fi and serving local HTTP.

## v0.18.0

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1279744` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `7fc4e26c0fcdea63c91cd5b1056ee3fb455ed87341db04183c1c48defc3e186c`
- **SHA-256 (`firmware.sig`):** `40ea1e27c3166869139ca03e9f5ca87c2af5cd3c4066eeb2c1930805b61c74ea`

### Highlights

- SoftAP captive portal setup mode (`SmartIoT-Setup-XXXX`) with nearby 2.4 GHz Wi-Fi scanning and automatic shutdown after connecting to home Wi-Fi.
- Browser-based local relay and sensor control page at `http://<esp32-ip>/`.
- BLE local control, Wi-Fi provisioning, and zero-USB first-boot claiming with `BOOT` (GPIO0) 5-second factory reset support.
- Includes signed OTA image (`firmware.bin`), detached public RSA-3072 signature (`firmware.sig`), version manifest (`manifest.json`), and checksums (`SHA256SUMS.txt`).

### Verification Notes

- This release corresponds to the signed `0.18.0` firmware build produced prior to subsequent local working-tree modifications.
- Always verify `SHA256SUMS.txt` and the detached RSA signature before installing on hardware.
