# MCU pin budget — STM32G474RET6 (LQFP-64)

- **Date:** 2026-12-02 (updated 2026-12-14: onboard throttle pot and switch)
- **Status:** Pin count, pin-to-function assignments and internal analog routing checked against the datasheet
  ([`ST_STM32G474.pdf`](../datasheets/mcu/ST_STM32G474.pdf), DS12288 Rev 6: Tables 12–13) and the reference manual
  (RM0440 Rev 9: Table 204 OPAMP connections, Tables 199–200 COMP inputs, TIM1 break inputs). RM0440 (39 MB) is not
  stored in the repo — download it from ST's STM32G474 page.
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
| Onboard throttle pot | wiper, 0–3.3 V via 1 kΩ + 100 nF | PA4 (18) | ADC2_IN17 | TT_a |
| Onboard throttle switch | SPDT to GND, internal or 10 kΩ pull-up | PC4 (22) | GPIO in | FT_fa |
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
| Precharge bypass enable | PRECHG_EN → optocoupler LED | PC9 (41) | GPIO out (default high-Z = bypass off) — [decision 0007](decisions/0007-input-protection-precharge-bus-caps.md) | FT_f |
| Reset / boot | | PG10-NRST (7) / PB8-BOOT0 (61) | Dedicated | |

**Used: 36 I/O** (33 required + 3 optional) **+ NRST + BOOT0 = 38 of 52.**
**Spare: 14** — PA2, PA3, PA5, PA6, PB1, PB2, PB4\*, PB5, PB6\*, PB7, PB9, PC5, PC14, PC15
(\*PB4/PB6: see dead-battery note above). Spares worth routing to test points or a header: PA2/PA3 (USART2, also
OPAMP1 VOUT/VINM for debugging the current amp), PB9 (FDCAN1_TX alternative), PB6/PB7 (TIM4 — second capture input).

## Onboard throttle (2026-12-14)

| Item | Part | LCSC | Notes |
|---|---|---|---|
| Throttle pot | Alps **RK09K1110A0J**, 10 kΩ linear, 9 mm, horizontal (right-angle) snap-in, 20 mm shaft | C209767 | RK09K111x = horizontal, RK09K113x = vertical. Fed from the 3.3 V rail (not VDDA) to keep wiper noise off the ADC reference. Firmware calibrates the end points |
| Throttle switch | HanElectricity **SK12D07VG3**, SPDT right-angle slide | C22435620 (alt. ROCPU SK-12D07-5, C2857676; right-angle toggle YUEN FUNG SA1-0-102-C03-0003-RS, C22449123) | Function assumed: enable onboard throttle vs. external command (CAN/UART/servo). Logic-level only, not a power switch |

- PA4 is TT (3.6 V max): fine, since the pot is powered from 3.3 V.
- Wiper filter: 1 kΩ series + 100 nF at PA4 (τ ≈ 0.1 ms; pot source impedance ≤ 2.5 kΩ).
- PC4 is FT, so a switch wired to an off-board 5 V signal later would still be safe.

## Changes from the provisional map

- **UART moved from USART2 (PA2/PA3) to USART3 (PC10/PC11):** PA3 is **TT (3.6 V only)** and PA2 doubles as
  OPAMP1_VOUT. PC10/PC11 are 5 V tolerant, so a 5 V receiver can connect directly.
- **Dead-battery pull-downs** come from PA9/PA10 driving PB4/PB6, not on PA9/PA10 themselves — handled by keeping
  PB4/PB6 spare and setting `UCPD1_DBDIS` in early init.
- **All other provisional assignments confirmed:** TIM1 on PA8–PA10 / PB13–PB15, OPAMP inputs PA1/PA7/PB0,
  FDCAN1 on PA11/PA12, TIM3 Halls on PC6–PC8, SWD on PA13/PA14/PB3, HSE on PF0/PF1.

## Internal analog routing (RM0440 Rev 9)

The STM32G474 is a **category 3** device, so all six op-amps and the internal channels below exist.

| Phase | Shunt signal pin | Op-amp (PGA) | Op-amp → ADC internally (`OPAINTOEN = 1`) | Comparator on the same pin | Comparator threshold (internal) |
|---|---|---|---|---|---|
| U | PA1 | OPAMP1_VINP (VINP0) | ADC1_IN13 | COMP1_INP (INPSEL = 0) | DAC3_CH1 or DAC1_CH1 |
| V | PA7 | OPAMP2_VINP (VINP0) | ADC2_IN16 | COMP2_INP (INPSEL = 0) | DAC3_CH2 or DAC1_CH2 |
| W | PB0 | OPAMP3_VINP (VINP0) | ADC3_IN13 (also ADC2_IN18) | COMP4_INP (INPSEL = 0) | DAC1_CH1 or DAC3_CH2 |
| Bus V | PB12 | — | ADC4_IN3 | — | — |

- **Simultaneous sampling confirmed:** the three phase currents land on ADC1, ADC2 and ADC3, and the bus voltage on
  ADC4, so all four can be triggered from the same TIM1 event.
- **With `OPAINTOEN = 1` the op-amp output pins (PA2, PA6, PB1) stay free** — they remain on the spare list.
- **Rev A decision (2026-12-02): comparators not used.** All three shunt signals go only to the op-amps; over-current
  is detected in firmware from the ADC readings. The comparator option below needs no extra pins or parts, so it can be
  enabled later in firmware without changing the board. Keep the shunt bias so the signal stays inside the comparator
  input range (0 V to VDDA), so the option remains usable.
- **Correction — comparators cannot take an op-amp output internally.** COMP non-inverting inputs are GPIO pins only
  (Table 199). The chosen shunt pins PA1 / PA7 / PB0 happen to be COMP1 / COMP2 / COMP4 inputs, so each comparator
  watches the **raw (biased) shunt voltage** on the same pin as its op-amp — no extra pins. Thresholds come from
  internal DACs; set the DACs to "connected to on-chip peripherals only" (`DAC_MCR MODEx = 011`) so DAC1_OUT1 does not
  drive PA4 (the throttle input). Suggested: COMP1 → DAC3_CH1, COMP2 → DAC3_CH2, COMP4 → DAC1_CH1.
- **Comparator → PWM shutdown is internal:** TIM1's break input accepts COMP1–COMP7 outputs (`TIM1_AF1.BKCMPxE`,
  with polarity select on COMP1–4), so no pins are needed for the trip. Use the COMP blanking input to ignore the
  switching edge.
- **Comparator trip resolution:** because the comparator sees the un-amplified shunt voltage, size the shunt so the
  trip level is tens of mV (e.g. 1 mΩ × 45 A ≈ 45 mV) — well above comparator offset and DAC step (~0.8 mV). A
  comparator only trips in one direction; negative-current faults are caught by the ADC/firmware or a window pair
  using spare comparators (COMP3/5/6/7 need their own pins).
- **Bias for bidirectional current (decided — [decision 0005](decisions/0005-current-sensing.md)):** external
  resistor network into VINP, so PA3 / PA5 / PB2 stay spare. Options that were considered:
  1. External resistor bias network into VINP (no extra pins — ST's usual motor-control approach), or
  2. PGA "gain with VINM0 pin for bias" modes, which need **PA3 / PA5 / PB2** (OPAMP1/2/3 VINM0) — all currently
     spare. Decide when the current-sense circuit is designed.

## Design notes from this check

- **Pull-downs on all six PWM lines (e.g. 10 kΩ):** TIM1 pins are floating inputs during reset and boot, so the
  LMG2100 HI/LI inputs must be held low externally until the timer takes over.
- **PB12 is also OPAMP4_VOUT** — fine as the bus-voltage input as long as OPAMP4 stays disabled.
- **NRST:** route to the SWD header; add the usual 100 nF to GND (confirm against ST's AN5093 hardware
  getting-started guide for STM32G4).

## Next steps

1. Build this map in STM32CubeMX (OPAMP PGA mode with internal output, ADC1–4 injected group on TIM1; COMP1/2/4 left
   unconfigured for rev A) and commit the `.ioc` next to the schematic.
2. ~~Choose the shunt value and bias scheme~~ — done in decision 0005 (1 mΩ, PGA ×32, external bias; PA3/PA5/PB2 unused).
