# Release Notes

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
