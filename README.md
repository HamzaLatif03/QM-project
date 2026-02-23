**Lab3 — KL28Z Reaction Timer & RGB Demo**

This repository contains the Lab 3 project for the NXP KL28Z (Freedom) board used in the ECS642/ECS714 lab. The project demonstrates SysTick-based timing, a button interrupt, and control of the on-board tri-colour (RGB) LED.

**Contents**
- **Project:** `Lab3.uvprojx` (Keil uVision project)
- **Source:** [src](src) — `main.c`, `button.c`, `rgb.c`, `SysTick.c`
- **Headers:** [inc](inc) — `button.h`, `rgb.h`, `SysTick.h`, `mask.h`
- **RTE / Device:** `RTE/` and `Device/` (device headers and runtime environment files)

**Behavior / Summary**
- The main task flashes RED and GREEN LEDs alternately (1 second each).
- Pressing the shield button B5 triggers the BLUE LED for a random duration.
  - Flash timing: `FLASHTIME = 100` cycles; the main loop waits 10 ms per cycle → 100 cycles = 1 s.
  - BLUE on-time: `(nextRand() >> 24) + 50` cycles → approximately 50–305 cycles (≈ 0.5 s to 3.05 s).

**Key Files**
- [src/main.c](src/main.c): program entry, task scheduler loop, random timing logic.
- [src/button.c](src/button.c): config and read helpers for the shield buttons (B1–B5); B5 can be configured with an interrupt.
- [src/rgb.c](src/rgb.c): RGB LED GPIO configuration and helpers (`setRGB`).
- [inc/SysTick.h](inc/SysTick.h) & [src/SysTick.c](src/SysTick.c): millisecond SysTick timer and wait API used for timing.

**Prerequisites**
- Keil MDK / uVision (recommended) to open and build `Lab3.uvprojx`.
- NXP MKL28Z-supported debugger (e.g., ULINK, CMSIS-DAP) or compatible programmer.

**Build & Flash (quick)**
1. Open `Lab3.uvprojx` in Keil uVision.
2. Build the project (Project → Build target).
3. Connect the KL28Z board and use the debugger to program and run the firmware.

Alternative: If you prefer a GCC toolchain, you can adapt the sources and linker settings for `arm-none-eabi-gcc`/`arm-none-eabi-ld` (project files and linker script are not included by default).

**Run / Usage**
- After programming the board, run the application. The RED and GREEN LEDs will alternate every second.
- Press the shield button B5 to cause the BLUE LED to turn on for a random period (about 0.5–3.0 seconds).

**Notes**
- Additional GPIO outputs PTE23 (OUT1) and PTE30 (OUT2) are toggled in the main loop for measurement/debugging.
- This repository is arranged for use with Keil / the provided RTE device files. If you want a Makefile or CMake setup, I can add one.

**License**
- No license specified. Let me know if you want an open-source license added (MIT, BSD, etc.).

