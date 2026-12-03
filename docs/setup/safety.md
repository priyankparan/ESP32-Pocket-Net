# PocketNet — Electrical & Operational Safety

## Electrical Safety (ESP32-S3)
- **3.3 V Logic Only:** Never connect 5 V signals directly to ESP32-S3 GPIO pins—use level shifters or voltage dividers.
- **Current Limits:** Do not draw high current directly from GPIO pins; use series current-limiting resistors and protection where interfacing external circuits.
- **Power First:** Verify wiring and polarity before connecting USB power.

## Authorized Network & RF Use
- Wi-Fi and BLE scanners are **passive discovery tools** only.
- Ping, DNS, and any active network checks must be run **only on networks and devices you own or are explicitly authorized to test**.
