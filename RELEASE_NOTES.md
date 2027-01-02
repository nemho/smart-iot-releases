# Release Notes

## v0.19.2

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1400048` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `cd615eb7e5ecbffb0f1cf2f51081ebd052199064cdfc6e1fd3f6fa658193a96f`
- **SHA-256 (`firmware.sig`):** `1dac85c778e9b9862b16505e55b87d02243a438941d1c90b26e8a6c2cadd67a6`

### Highlights

- Hardened GitHub OTA downloads in `ota_manager` against unreachable/blackholed CDN IPs (resolves all IPv4 addresses, fast 2.5 s TCP probe, manual HTTPS redirect handling with full TLS SNI/CN check via `common_name`, `dns_clear_cache()` retry, and detailed `ip=` / `firmware.bin` errors).
- Added a **Settings** menu on the device web UI (`http://<ESP32_IP>/`) with **Local Token**, **Restart Device** (`POST /api/v1/system/restart`), and **Factory Reset** (`POST /api/v1/system/reset`).

## v0.19.1

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1392880` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `0449238ae0b7d75c468d5ed3a4f0e7afb13554fbd1f15c4e588b38fc0c7e486c`
- **SHA-256 (`firmware.sig`):** `45e6c58412c2a591473a971bf82b5c07bd974c5f2074e693f64d6c4469265690`

### Highlights

- Added browser-based **IR Transceiver** configuration and testing card in the ESP32 web UI (`http://<ESP32_IP>/`) with no serial cable required.
- Added `GET /api/v1/ir` returning live TX/RX pin assignment, readiness, carrier frequency, RX polarity, last frame, and saved IR codes.
- Enabled authenticated local HTTP/BLE API access for `ir config`, `ir carrier`, `ir rxpol`, `ir disable`, and `ir clear` (cloud remains restricted).
- Dynamic TX/RX GPIO dropdowns populated from `GET /api/v1/gpio` and `GET /api/v1/ir`, including support for swapping currently assigned `IR_TX`/`IR_RX` pins.
- One-tap **Test Receive (5s)**, **Show Last**, **Test TX**, **Learn (10s)**, and saved-code **Send** / **Delete** controls directly in the UI.

## v0.19.0

- **Target:** `esp32` (`ESP32_PROTOTYPE_V1`)
- **Image size:** `1385200` bytes
- **Signing algorithm:** `RSA-PKCS1-v1_5-SHA256`
- **SHA-256 (`firmware.bin`):** `b7806073559bf79a0cd7910458fbefd9b262c29aa2316a832d8e17a2eba3eaff`
- **SHA-256 (`firmware.sig`):** `ba6f97eb7afdc6fa75f063c5586bc50475c59690f9e504e575a1a92fe59c074c`

### Highlights

- Added `ir_transceiver` component using ESP-IDF v5.5.7 RMT TX/RX (`driver/rmt_tx.h`, `driver/rmt_rx.h`, `driver/rmt_encoder.h`) with configurable carrier frequency (30-56 kHz, default 38 kHz, 33% duty) and RX polarity (`low` for demodulators, `high` for phototransistors).
- Supports NEC encode/decode (standard 8-bit & extended 16-bit address), raw microsecond pulse TX/RX, and up to 16 named IR codes stored in NVS (`ircfg`).
- Starts safely unconfigured with no GPIOs claimed until configured; claims/releases pins via `GpioManager`.
- Preserves legacy `ir status` (`ir_01` digital input) while routing all other `ir ...` commands over USB, Local HTTP/BLE API, and Cloud.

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
