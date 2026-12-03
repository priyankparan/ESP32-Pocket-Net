# PocketNet — Testing Strategy

Test each module independently before integrating into the main UI.

| Module | Verification Target |
|---|---|
| Startup | Board boots and prints serial status |
| USB Serial | Host receives and sends valid JSON messages |
| Display & Buttons | Text renders cleanly; every button triggers expected event |
| Wi-Fi / BLE | Known nearby AP / BLE beacon appears accurately |
| DNS / Ping | Known hostname resolves and reachable host responds |
| UART / I2C / GPIO | Verified against known compatible hardware with safe 3.3 V wiring |
| Desktop | Valid and malformed JSON messages handled without crashing |
