# MCU pin budget — STM32G474RET6 (LQFP-64)

- **Date:** 2026-12-02
- **Status:** Pin count and pin-to-function assignments checked against the datasheet
  ([`ST_STM32G474.pdf`](../datasheets/mcu/ST_STM32G474.pdf), DS12288 Rev 6: Table 12 pin definitions, Table 13
  alternate functions). Internal analog routing (op-amp → ADC / comparator) still to confirm in RM0440 / STM32CubeMX.
- **Related:** [requirements](requirements.md), [decision 0003](decisions/0003-mcu-selection.md),
  [decision 0004](decisions/0004-can-transceiver.md)

## Available

LQFP-64 = **52 I/O + 12 supply pins** (VBAT; VDD ×4; VSS ×4; VSSA; VDDA; VREF+).
The 52 I/O include **PG10-NRST** (pin 7), kept as reset, and **PB8-BOOT0** (pin 61), kept as the boot strap —
leaving **50 freely usable I/O**.

Pin capabilities that matter here:

- **FT** pins are 5 V tolerant; **TT** pins are only 3.6 V tolerant. Anything from off-board that might be 5 V
  logic (Halls, servo PWM, UART) goes on FT pins.
- **PC13–PC15** sit behind the backup power switch: output ≤ 2 MHz, ≤ 3 mA, never source current. Fine as inputs.
- **PA9 / PA10** are UCPD dead-battery pins: a high level on them switches a 5.1 kΩ pull-down onto **PB6 / PB4**
  until firmware sets `PWR_CR3.UCPD1_DBDIS = 1`. PA9/PA10 carry PWM here, so leave PB4/PB6 unused (or set
  `UCPD1_DBDIS` first thing in firmware).
- After reset PA13/PA15/PB4 have pull-ups and PA14 a pull-down (debug port defaults).

## Pin map (verified against DS12288 Tables 12–13)

| Function | Signal | Pin (LQFP-64 #) | Peripheral function | I/O type |
|---|---|---|---|---|
| Phase PWM U | HI / LI | PA8 (42) / PB13 (35) | TIM1_CH1 / TIM1_CH1N | FT_a / TT_a |
| Phase PWM V | HI / LI | PA9 (43) / PB14 (36) | TIM1_CH2 / TIM1_CH2N | FT_fda / TT_a |
| Phase PWM W | HI / LI | PA10 (44) / PB15 (37) | TIM1_CH3 / TIM1_CH3N | FT_fda / TT_a |
| Current sense U / V / W | shunt amp in | PA1 (13) / PA7 (21) / PB0 (24) | OPAMP1_VINP / OPAMP2_VINP / OPAMP3_VINP | TT_a |
| Bus voltage | divider | PB12 (34) | ADC4_IN3 (also ADC1_IN11) — separate ADC from the currents | TT_a |
| Phase voltage U / V / W | dividers | PC0 (8) / PC1 (9) / PC2 (10) | ADC12_IN6 / IN7 / IN8 | FT_a / TT_a / FT_a |
| Power-stage NTC | divider | PC3 (11) | ADC12_IN9 | TT_a |
| Motor NTC | divider | PA0 (12) | ADC12_IN1 | TT_a |
| Analog throttle (optional) | 0–3.3 V | PA4 (18) | ADC2_IN17 | TT_a |
| Hall A / B / C | 5 V open-collector | PC6 (38) / PC7 (39) / PC8 (40) | TIM3_CH1 / CH2 / CH3 (Hall interface) | **FT_f** |
| CAN | RX / TX | PA11 (45) / PA12 (46) | FDCAN1_RX / FDCAN1_TX | FT_u |
| CAN | STB | PD2 (55) | GPIO out | FT |
| UART | TX / RX | PC10 (52) / PC11 (53) | USART3_TX / USART3_RX | **FT** / **FT_f** |
| Servo-PWM input | 1–2 ms pulse | PA15 (51) | TIM2_CH1 (32-bit input capture) | **FT_f** |
| Debug | SWDIO / SWCLK / SWO | PA13 (49) / PA14 (50) / PB3 (56) | SWD + TRACESWO | FT_f / FT_f / FT |
| Clock | crystal | PF0 (5) / PF1 (6) | OSC_IN / OSC_OUT | FT_fa / FT_a |
| Status LEDs | 2× | PB10 (30) / PB11 (33) | GPIO out | TT_a |
| External fault (optional) | break in | PC13 (2) | TIM1_BKIN (input only) | FT |
| 5 V gate rail enable / PG (optional) | | PC12 (54) | GPIO | FT |
| Reset / boot | | PG10-NRST (7) / PB8-BOOT0 (61) | Dedicated | |

**Used: 34 I/O** (30 required + 4 optional) **+ NRST + BOOT0 = 36 of 52.**
**Spare: 16** — PA2, PA3, PA5, PA6, PB1, PB2, PB4\*, PB5, PB6\*, PB7, PB9, PC4, PC5, PC9, PC14, PC15
(\*PB4/PB6: see dead-battery note above). Spares worth routing to test points or a header: PA2/PA3 (USART2, also
OPAMP1 VOUT/VINM for debugging the current amp), PB9 (FDCAN1_TX alternative), PB6/PB7 (TIM4 — second capture input).

## Changes from the provisional map

- **UART moved from USART2 (PA2/PA3) to USART3 (PC10/PC11):** PA3 is **TT (3.6 V only)** and PA2 doubles as
  OPAMP1_VOUT. PC10/PC11 are 5 V tolerant, so a 5 V receiver can connect directly.
- **Dead-battery pull-downs** come from PA9/PA10 driving PB4/PB6, not on PA9/PA10 themselves — handled by keeping
  PB4/PB6 spare and setting `UCPD1_DBDIS` in early init.
- **All other provisional assignments confirmed:** TIM1 on PA8–PA10 / PB13–PB15, OPAMP inputs PA1/PA7/PB0,
  FDCAN1 on PA11/PA12, TIM3 Halls on PC6–PC8, SWD on PA13/PA14/PB3, HSE on PF0/PF1.

## Design notes from this check

- **Pull-downs on all six PWM lines (e.g. 10 kΩ):** TIM1 pins are floating inputs during reset and boot, so the
  LMG2100 HI/LI inputs must be held low externally until the timer takes over.
- **Simultaneous sampling:** phase currents via OPAMP1/2/3 internal outputs, bus voltage on ADC4 (PB12), phase
  voltages and NTCs on ADC1/ADC2 — confirm the OPAMP-to-ADC internal channels in RM0440 when configuring CubeMX.
- **Over-current trip:** each OPAMP output also feeds a comparator internally; the comparator outputs go to the TIM1
  break input internally, so no extra pins are needed. Confirm the COMP input mux in RM0440.
- **NRST:** route to the SWD header; add the usual 100 nF to GND (confirm against ST's AN5093 hardware
  getting-started guide for STM32G4).

## Next steps

1. Build this map in STM32CubeMX (including OPAMP PGA mode, internal ADC routing and COMP → TIM1_BKIN) and commit the
   `.ioc` next to the schematic.
2. Add the reference manual (RM0440) to `datasheets/mcu/` as `ST_STM32G474_RM.pdf` for the analog routing details.
