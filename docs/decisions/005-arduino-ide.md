# 005: Arduino IDE 2 instead of PlatformIO

**Date:** 2026-12-27 · **Status:** Accepted · **Supersedes:** "PlatformIO over Arduino IDE" (Oct 2026 plan)

## Context
PlatformIO in VS Code failed twice on Windows before compiling anything:
1. The official espressif32 platform asked for `toolchain-riscv32-esp @ 15.2.0+20251204`, which wasn't in the PlatformIO package registry.
2. After switching to the pioarduino community platform, the build failed with `Failed to install Python dependencies into penv`. The maintainers say this message hides the real cause, and there is no reliable quick fix.

## Options
| Option | For | Against |
|---|---|---|
| Keep debugging PlatformIO | Per-project config file | Open-ended setup work; no reliable fix |
| ESP-IDF in VS Code | Full control | Heavier and slower to learn; no gain for this project |
| **Arduino IDE 2 + Espressif arduino-esp32 core** | Espressif's official route; one installer; no Python environment or package registry | Board settings are chosen in a menu, not a file |

## Decision
Use Arduino IDE 2 with arduino-esp32 **3.3.13**, which is mature and matches most references. 4.0.0 changes the LEDC full-duty value. Board: **"Nologo ESP32C3 Super Mini"**, which turns on USB CDC On Boot by default.

The sketch lives at `firmware/fc/fc.ino`. The project uses no third-party libraries: I²C, ESP-NOW and LEDC PWM are all in the core.

## How we'd know it was wrong
The project grows past one sketch plus a few files, or needs pinned library versions. Then we'd revisit PlatformIO, by which time its Windows toolchain may be fixed.

## Process change
From now on, each new decision gets an independent research check before we commit to it. This decision was checked that way.
