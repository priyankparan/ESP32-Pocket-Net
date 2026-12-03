# PocketNet

> **Status:** Early setup — project structure, documentation, and roadmap established. Exact ESP32-S3 board and display are not yet finalized; no hardware features are claimed as working yet.

**PocketNet** is a compact, USB-powered, **ESP32-S3**-based portable tool for basic network discovery and embedded-electronics diagnostics. It is designed as a practical open-source engineering instrument—not a Flipper Zero clone or radio exploitation device.

---

## Goals & Non-Goals

### Goals (v1)
- Passive **Wi-Fi** and **BLE** discovery (SSID, BSSID, channel, RSSI, advertisements)
- Basic **Ping** and **DNS lookup** checks on authorized networks
- **UART serial terminal**, **I²C bus scanner**, and safe **GPIO** input/output testing
- Small display with physical navigation buttons and optional Python desktop companion

### Non-Goals (Deferred from v1)
- NFC / 125 kHz RFID, Sub-GHz radio, or iButton
- Wi-Fi monitor-mode packet capture or exploitation features
- Battery power or custom PCB before the USB-powered breadboard prototype is stable

---

## Documentation

- **[Complete Project Guide](./docs/guide.md)** — Full specification, protocol, and checklists
- **[Architecture](./docs/architecture/architecture.md)** — Firmware & desktop module boundaries
- **[Feature Status](./docs/features.md)** — Honest planned vs. tested status
- **[Communication Protocol](./docs/communication-protocol.md)** — Newline-delimited JSON over USB serial
- **[Hardware Design](./docs/hardware/hardware-design.md)** — Board, display, and pinout notes
- **[Safety Guidelines](./docs/setup/safety.md)** — 3.3 V GPIO limits & authorized testing rules
- **[Roadmap](./docs/roadmap.md)** — Phases 1–8 (also tracked on [GitHub Project #1](https://github.com/users/priyankparan/projects/1))
- **[Testing Strategy](./docs/development/testing.md)** — Per-module hardware & software tests

---

## Repository Structure

```text
PocketNet/
├── firmware/esp32/     # ESP32-S3 firmware (PlatformIO / ESP-IDF)
├── desktop/            # Optional Python desktop companion
├── hardware/           # KiCad schematics/PCB, wiring, BOM, datasheets
├── simulation/         # Protocol & network simulations
├── tests/              # Firmware, desktop, and integration tests
├── docs/               # Architecture, guide, hardware, safety, roadmap
├── scripts/            # setup.sh, build.sh, flash.sh helpers
├── releases/           # Release binaries and artifacts
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

---

## Tracker

See [PROJECT_TRACKER.md](./PROJECT_TRACKER.md) for the phase-by-phase build checklist.

---

## License & Disclaimer

Licensed under the [MIT License](LICENSE) — **Copyright (c) 2026 Eliather**.

All firmware, schematics, and documentation in this repository are provided **"as is"**, without warranty of any kind. The author (**Eliather**) bears **no responsibility or liability** for any hardware damage, electrical faults, data loss, or unintended behavior resulting from building, flashing, or using anything in this repository — review all schematics and code carefully and use at your own risk.
