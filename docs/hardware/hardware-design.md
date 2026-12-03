# PocketNet — Hardware Design Notes

> **Status:** Pending Phase 1 board and display selection.

## Target Hardware Decisions (To Confirm)
- **Primary MCU / Board:** ESP32-S3 development board (exact board TBD)
- **Display:** Small SPI/I2C OLED or TFT (model TBD)
- **Controls:** Physical navigation buttons (pinout TBD)
- **Power:** USB-powered (5 V USB → regulated 3.3 V on dev board; battery deferred until v1 is stable)

## Checklist
- [ ] Confirm exact ESP32-S3 dev board and save datasheet in `hardware/datasheets/`
- [ ] Document pin assignments (Display, Buttons, UART, I2C, GPIO)
- [ ] Create breadboard wiring diagram in `hardware/wiring/`
- [ ] Prepare BOM in `hardware/bom/`
