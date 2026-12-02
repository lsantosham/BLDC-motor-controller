# MCU pin budget — STM32G474RET6 (LQFP-64)

- **Date:** 2026-12-02
- **Status:** Counts checked; pin assignments **provisional** — verify against the datasheet pin/AF tables
  (`datasheets/mcu/ST_STM32G474.pdf`) and lock them in an STM32CubeMX `.ioc` before schematic capture.
- **Related:** [requirements](requirements.md), [decision 0003](decisions/0003-mcu-selection.md),
  [decision 0004](decisions/0004-can-transceiver.md)

## Available

LQFP-64 has **52 I/O pins**; the other 12 are supplies, VBAT, VREF+ and NRST. Not all 52 are free:

- **PF0 / PF1** → HSE crystal (needed: CAN-FD bit timing needs better accuracy than the ±1 % internal RC).
- **PA13 / PA14** → SWD (SWDIO / SWCLK).
- **PB8** is shared with **BOOT0** — usable after boot, but its level at reset selects the boot mode, so keep it
  for a slow, safely-pulled signal (or leave it as the boot strap only).

## Needed

| Function | Pins | Type | Notes |
|---|---|---|---|
| Phase PWM (LMG2100 HI/LI ×3) | 6 | TIM1 CH1–3 + CH1N–3N | Hardware dead time. TIM8 or HRTIM as alternatives if mapping conflicts |
| Phase current sense | 3 | Analog → OPAMP VINP | Internal op-amps in PGA mode → ADC (internal routing) and comparators (OC trip) |
| Bus voltage sense | 1 | Analog | Divider from 60 V max bus |
| Phase voltage sense | 3 | Analog | For sensorless observer / BEMF / catching a spinning motor |
| Temperature | 2 | Analog | Power-stage NTC + motor NTC (if the Hall cable carries one) |
| Hall sensors | 3 | Timer inputs (TIM3/TIM4 Hall interface) | Must be 5 V-tolerant (FT) pins, or level-shifted |
| CAN | 3 | FDCAN1 TX/RX + GPIO | GPIO drives TCAN3413 STB |
| UART | 2 | USART TX/RX | Standalone throttle / config / telemetry |
| Servo-PWM input | 1 | Timer input capture | Must be 5 V-tolerant |
| SWD | 2 | PA13 / PA14 | NRST is a dedicated pin |
| HSE crystal | 2 | PF0 / PF1 | |
| Status LEDs | 2 | GPIO | |
| **Required total** | **30** | | |
| SWO trace | 1 | PB3 | Optional, useful for debug prints |
| External fault / break input | 1 | TIM1_BKIN | Optional (internal comparators already feed break) |
| Analog throttle input | 1 | Analog | Optional (hall-effect thumb throttle) |
| 5 V gate-drive rail enable / power-good | 1 | GPIO | Optional |
| **With optional** | **34** | | |

**Result: 34 of 52 I/O used with every optional signal, leaving ~17 spare after reserving PB8/BOOT0.**
The LQFP-64 is large enough; the constraint to check is **alternate-function conflicts**, not pin count.

Analog pins: 10 (3 current, 1 bus, 3 phase voltage, 2 temperature, 1 throttle) — spread across the five ADCs so
the three phase currents and the bus voltage can be sampled at the same instant.

## Provisional pin map — verify before schematic

From memory of ST's STM32G4 motor-control reference designs; **not yet checked against the datasheet tables**.

| Signal | Candidate pin | Conflict to check |
|---|---|---|
| TIM1_CH1 / CH2 / CH3 | PA8 / PA9 / PA10 | PA9/PA10 are also USART1 → use USART2 for the UART |
| TIM1_CH1N / CH2N / CH3N | PB13 / PB14 / PB15 | PB13/PB14 are also OPAMP inputs — don't use them for current sense |
| Current sense → OPAMP1/2/3 VINP | PA1 / PA7 / PB0 | Route OPAMP outputs internally so their VOUT pins (e.g. PA2) stay free |
| FDCAN1 RX / TX | PA11 / PA12 | Avoid PB8/PB9 (BOOT0) |
| USART2 TX / RX | PA2 / PA3 | PA2 is OPAMP1 VOUT — requires internal OPAMP output routing |
| Halls (TIM3 CH1–3) | PC6 / PC7 / PC8 | Check FT (5 V-tolerant) |
| SWDIO / SWCLK / SWO | PA13 / PA14 / PB3 | |
| HSE | PF0 / PF1 | |

## Next steps

1. Add the datasheet and verify every row of the provisional map against the LQFP-64 pin table and AF table.
2. Build the map in STM32CubeMX (with the analog/opamp configuration) and commit the `.ioc` next to the schematic.
3. Re-check this budget if a signal is added (e.g. a second CAN port or USB).
