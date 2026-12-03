# PocketNet — Architecture

> **Status:** Early setup — hardware board and display module selection in progress.

## System Overview

PocketNet is a USB-powered, ESP32-S3-based portable network and embedded-electronics diagnostics tool.

```text
User Input (Buttons) ──▶ UI / Menu Controller ──▶ Feature Modules
                                                    ├── Wi-Fi Scanner
                                                    ├── BLE Scanner
                                                    ├── Network Checks (Ping / DNS)
                                                    ├── UART Terminal
                                                    ├── I2C Bus Scanner
                                                    └── GPIO Tester
                                                        │
                                                        ▼
                                            ESP32-S3 Drivers / ESP-IDF
                                                        │
                                                        ▼
                                     Display + USB Serial (JSON) ──▶ Optional Desktop App
```

## Layers
- **`firmware/esp32/`:** Core ESP32-S3 firmware (PlatformIO / ESP-IDF).
- **`desktop/`:** Optional Python desktop companion communicating via newline-delimited JSON over USB serial.
- **`hardware/`:** KiCad schematics, PCB, wiring diagrams, BOM, and component datasheets.
- **`tests/`:** Module-level and integration tests.
