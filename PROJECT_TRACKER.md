# PocketNet — Project Tracker

Detailed phase-by-phase checklist for firmware, hardware, desktop companion, and verification. See [docs/roadmap.md](./docs/roadmap.md) and [docs/guide.md](./docs/guide.md) for architecture and implementation notes.

## Phase 1 — Project Foundation
- [ ] Confirm ESP32-S3 dev board & pin mapping
- [ ] Finalize `platformio.ini` build environments
- [ ] Minimal firmware boot + structured serial log output
- [ ] Verify USB CDC / UART serial communication

## Phase 2 — Basic UI
- [ ] Confirm OLED/TFT display wiring & driver
- [ ] Startup splash screen & status bar
- [ ] Navigation button debounce & menu state machine
- [ ] System status screen (Wi-Fi state, heap, uptime, battery if present)

## Phase 3 — Wi-Fi Scanner
- [ ] Station-mode passive AP scan
- [ ] Parse & display SSID, BSSID, channel, RSSI, encryption type
- [ ] Sort/scroll results and handle empty/hidden SSIDs

## Phase 4 — BLE Scanner
- [ ] Passive BLE advertisement scan
- [ ] Display device name/address, RSSI, and deduplicated list
- [ ] Clean scan timeout, stop, and memory cleanup

## Phase 5 — Network Diagnostics
- [ ] Wi-Fi station connect flow (saved or entered credentials)
- [ ] IP / gateway / subnet / DNS status screen
- [ ] DNS lookup & ICMP ping test (non-blocking UI)

## Phase 6 — Hardware Diagnostics
- [ ] UART bridge / serial monitor mode
- [ ] I2C bus address scanner
- [ ] Safe GPIO input/output state tester

## Phase 7 — Desktop Companion (`desktop/`)
- [ ] Set up Python `.venv` and dependencies
- [ ] Serial JSON protocol client (aligned with `docs/communication-protocol.md`)
- [ ] Session logging & CSV/JSON export
- [ ] Unit tests for protocol parser (`tests/`)

## Phase 8 — Hardware Refinement (`hardware/`)
- [ ] Finalize pinout & power budget
- [ ] Complete KiCad schematic & PCB layout
- [ ] Generate BOM, Gerber files, and assembly notes
- [ ] Enclosure design & optional battery/charging verification
