# firmware

Code that runs on the controller's microcontroller.

The internal layout will follow the toolchain chosen for the MCU (STM32CubeIDE, ESP-IDF, PlatformIO, Zephyr, …),
so it's left open until that decision is recorded in `docs/decisions/`. A typical shape:

```
firmware/
├── <project-name>/     The toolchain's project (src/, include/, build config)
├── lib/                Portable code: FOC / commutation math, PID, filters — no MCU-specific calls
└── test/               Unit tests for lib/, runnable on a PC
```

Keeping control math in `lib/` without hardware dependencies means it can be unit-tested and simulated on a PC
before it ever drives a gate.

## Conventions

- Pin assignments live in one header (e.g. `board.h`) that matches the schematic net names.
- Releases are tagged `fw-vMAJOR.MINOR.PATCH`; note which hardware revision(s) each release supports.
- Build outputs (`build/`, `.pio/`, `Debug/`, `Release/`) are not committed.
