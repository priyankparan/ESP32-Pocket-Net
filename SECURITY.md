# Security Policy

## Supported Versions

Security fixes apply to the latest commit on the `main` branch.

| Branch / Version | Supported |
| :--- | :--- |
| `main` (latest) | Yes |
| Older commits | No |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities (such as credential leaks, insecure Wi-Fi/BLE defaults, OTA/flash issues, or hardware safety hazards).

Report vulnerabilities privately through GitHub Security Advisories:

- **Private Advisory**: [Report a vulnerability on GitHub](https://github.com/priyankparan/ESP32-Pocket-Net/security/advisories/new)

### What to Include
- Affected component (`code/` or `schematics/`)
- Steps to reproduce or hardware/firmware conditions involved
- Expected vs. actual behavior

### Response Timeline
- **Acknowledgment**: Within 72 hours
- **Triage & Fix**: Target within 7 days for confirmed high-severity issues

## Security Practices
- Never commit Wi-Fi SSIDs/passwords, API keys, certificates, or private device tokens into `code/`.
- Review all hardware power/pin connections before flashing or powering custom boards.
