# ESP32-Pocket-Net

Baseline repository for the ESP32 Pocket Net project.

> **Status:** Work in progress — documentation and implementation details will be added after project completion.

---

## Repository Structure

```text
ESP32-Pocket-Net/
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── firmware/
│   ├── esp32/          # ESP32 firmware (src/, include/, lib/, test/, platformio.ini)
│   └── README.md
├── desktop/            # Companion Python desktop app, UI, communication & visualization
├── hardware/
│   ├── kicad/          # KiCad project, schematics, PCB, symbols & footprints
│   ├── wiring/         # Wiring diagrams
│   ├── bom/            # Bill of materials
│   └── datasheets/     # Component datasheets
├── simulation/         # Network, firmware, and communication simulations & test data
├── tests/              # Firmware, desktop, and integration tests + reports
├── docs/               # Architecture, setup, development, experiments, hardware & images
├── scripts/            # setup.sh, build.sh, and flash.sh automation scripts
└── releases/           # Release binaries and artifacts
```

---

## Overview

*To be updated upon project completion.*

---

## Hardware & Schematics

Hardware design files are located in [`hardware/kicad/`](hardware/kicad/) (schematics, PCB layout, symbols, footprints), along with [`hardware/wiring/`](hardware/wiring/), [`hardware/bom/`](hardware/bom/), and [`hardware/datasheets/`](hardware/datasheets/).

*Pinout, BOM, and assembly notes to be added later.*

---

## Firmware & Setup

ESP32 firmware lives in [`firmware/esp32/`](firmware/esp32/), companion desktop tooling in [`desktop/`](desktop/), and helper scripts in [`scripts/`](scripts/).

*Build, flashing, and configuration instructions to be added later.*

---

## Usage

*Usage instructions to be added later.*

---

## License & Disclaimer

Licensed under the [MIT License](LICENSE) — **Copyright (c) 2026 Eliather**.

All firmware, schematics, and documentation in this repository are provided **"as is"**, without warranty of any kind. The author (**Eliather**) bears **no responsibility or liability** for any hardware damage, electrical faults, data loss, or unintended behavior resulting from building, flashing, or using anything in this repository — review all schematics and code carefully and use at your own risk.
