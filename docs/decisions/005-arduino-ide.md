# 005: Arduino IDE 2 instead of PlatformIO

**Date:** 2026-12-27 · **Status:** Accepted

## Context
PlatformIO (VS Code) was chosen for its per-project config file. On Windows, setup failed twice before any code compiled:
1. The official `espressif32` platform asked for `toolchain-riscv32-esp @ 15.2.0+20251204`, which isn't in the PlatformIO registry (UnknownPackageError).
2. After switching to the pioarduino platform, the build failed with "Failed to install Python dependencies into penv".

## Options
1. Keep debugging PlatformIO's Python environment: delete `.platformio`, reinstall Python, check permissions. Open-ended.
2. Arduino IDE 2 with the Espressif ESP32 board package: one install, officially supported.

## Decision
Option 2. Sketches live at `firmware/<name>/<name>.ino`, for example `firmware/fc/fc.ino`.

## Rationale
- The project uses no external libraries. The IMU is driven by direct register access, and ESP-NOW is built in. PlatformIO's per-project dependency management adds nothing here.
- Toolchain setup is not project work.

## How we'd know it was wrong
The project outgrows a single sketch, or needs pinned library versions. Then revisit PlatformIO from a fresh install.
