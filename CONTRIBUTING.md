# Contributing to ESP32-Pocket-Net

Contributions, bug reports, and hardware/firmware suggestions are welcome once the repository opens for collaboration.

## Guidelines

1. **No Secrets or Personal Info**: Never commit Wi-Fi credentials, API keys, private keys, tokens, or local user paths.
2. **Keep Assets Organized**:
   - Place firmware and software under `code/`.
   - Place KiCad schematics, PCB files, and hardware exports under `schematics/`.
3. **Avoid Build Artifacts**: Do not commit compiled binaries (`.bin`, `.elf`), `.pio/`, `build/`, or KiCad backup/lock files.

## Pull Request Process

1. Create a branch from `main`.
2. Keep changes focused and verify builds or schematic integrity locally before pushing.
3. Ensure all CI checks pass on your pull request.
