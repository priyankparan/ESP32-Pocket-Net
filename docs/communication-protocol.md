# PocketNet — Serial Communication Protocol (v1 Draft)

> **Transport:** USB Serial (newline-delimited JSON — one JSON object per line, terminated by `\n`).

## Message Rules
- Every message **must** include `"version"` and `"type"`.
- Validate incoming JSON before acting; return an error response for unknown commands.
- Keep payloads bounded to fit device serial buffers.

## Example Messages
- **Device status:** `{"version":1,"type":"status","device":"PocketNet","state":"ready"}`
- **Wi-Fi scan result:** `{"version":1,"type":"wifi_result","ssid":"ExampleNetwork","rssi":-54,"channel":6}`
- **Command:** `{"version":1,"type":"command","name":"wifi_scan"}`
