# Datasheet index

Status: **Selected** (on the board) · **Candidate** (being evaluated) · **Rejected** (kept for the record — note why)

| Function | Manufacturer | Part number | Key specs | Status | File | Decision / notes |
|---|---|---|---|---|---|---|
| _example_ — Gate driver | _TI_ | _DRV8353_ | _3-phase, 100 V, SPI_ | _Candidate_ | [`gate-driver/TI_DRV8353.pdf`](gate-driver/TI_DRV8353.pdf) | _—_ |
| Motor | Flipsky | 5065 200KV sensored | 7 pp, Halls, 6S–12S, 21 A rated / 38 A max, outrunner | Candidate (proposed) | — (product page only) | [0001](../docs/decisions/0001-motor-selection.md) |
| Motor | Flipsky | 5065 270KV sensored | 7 pp, 64 mΩ, Halls, 3S–8S | Rejected | — | [0001](../docs/decisions/0001-motor-selection.md) — 8S rating too low for a 10–12S skateboard pack |
| Motor | StepperOnline | 57BYB74-24-01 | 24 V, 2 pp, 0.66 Ω, 1.47 mH, Halls, 5.2 A rated | Candidate (optional) | — | [0001](../docs/decisions/0001-motor-selection.md) — cheap, forgiving bring-up motor only |
| Motor | ODrive | D5065 270KV | 7 pp, dual shaft for encoder, NTC, no Halls | Rejected | — | [0001](../docs/decisions/0001-motor-selection.md) |
| Motor | iFlight | iPower GM3506 w/ AS5048A | 12 V gimbal, 5.57 Ω, magnetic encoder | Rejected | — | [0001](../docs/decisions/0001-motor-selection.md) |
| Power stage (half-bridge) | TI | LMG2100R044 | 2× 4.4 mΩ GaN + driver, 93 V cont. / 100 V pulsed, 35 A, VQFN 5.5×4.5 mm, LCSC C22453052 | Selected (proposed) — ×3 | — | [0002](../docs/decisions/0002-power-stage-switches.md) |
| Power stage (half-bridge) | TI | LMG2100R026 | 2× 2.6 mΩ GaN + driver, 93 V cont. / 100 V pulsed, 53 A, VQFN 7×4.5 mm, LCSC C44231310 | Candidate (rev B) | — | [0002](../docs/decisions/0002-power-stage-switches.md) — lowest loss; out of stock at LCSC; not footprint-compatible |
| Power stage (MOSFET) | Infineon | ISC027N10NM6 | 100 V, 2.7 mΩ, Si OptiMOS 6, TDSON-8FL, LCSC C3278637 | Rejected | — | [0002](../docs/decisions/0002-power-stage-switches.md) — needs separate driver; GaN preferred for the project |
| Power stage (GaN FET) | EPC | EPC2302 / EPC2218 | 100 V discrete GaN, 1.8 mΩ max / 2.4 mΩ (LCSC listing) | Rejected | — | [0002](../docs/decisions/0002-power-stage-switches.md) — out of stock at LCSC; need separate GaN driver |
| MCU | ST | STM32G474RET6 | Cortex-M4F 170 MHz, 512 KB / 128 KB, 5 ADC, 7 COMP, 6 OPAMP, 3 FDCAN, HRTIM 184 ps, LQFP-64, LCSC C521608 | Selected (proposed) | [`mcu/ST_STM32G474.pdf`](mcu/ST_STM32G474.pdf) (DS12288 Rev 6) | [0003](../docs/decisions/0003-mcu-selection.md); pin budget: [mcu-pin-budget.md](../docs/mcu-pin-budget.md) |
| MCU | ST | STM32G431CBT6 | Cortex-M4F 170 MHz, 128 KB / 32 KB, 2 ADC, 4 COMP, 3 OPAMP, 1 FDCAN, LQFP-48, LCSC C529355 | Rejected | — | [0003](../docs/decisions/0003-mcu-selection.md) — fewer ADCs/comparators; ~$2 saving not worth it |
| CAN transceiver | TI | TCAN3413DR | 3.3 V, CAN FD up to 5 Mbps (8 Mbps simple networks), ±58 V bus fault, ±30 V common mode, VIO + STB, SOIC-8, LCSC C22433320 | Selected (proposed) | [`communication/TI_TCAN3413.pdf`](communication/TI_TCAN3413.pdf) (SLLSFS8A) | [0004](../docs/decisions/0004-can-transceiver.md) |
| CAN transceiver | TI | TCAN332DR | 3.3 V, 1 Mbps (G variant 5 Mbps), ±14 V bus fault, SOIC-8, LCSC C73651 | Rejected | — | [0004](../docs/decisions/0004-can-transceiver.md) — used by UBC Solar; ±14 V too low beside a 50 V pack |
| Current sense — shunt | Bourns | CSS2H-2512R-1L00F | 1 mΩ ±1 %, 5 W @ 70 °C terminal, ±75 ppm/°C incl. terminals (±50 alloy), < 2 nH, 2512, −55…+170 °C, LCSC C4175647 (JLCPCB Extended) | Selected (proposed) ×3 | [`current-sense/Bourns_CSS2H-2512.pdf`](current-sense/Bourns_CSS2H-2512.pdf) (REV. 05/23) | [0005](../docs/decisions/0005-current-sensing.md) |
| Current sense — shunt | RALEC | LR2512-23R001F4 | 1 mΩ ±1 %, 3 W, ±50 ppm/°C, 2512, LCSC C312481 (JLCPCB Extended) | Candidate (alternate) | — | [0005](../docs/decisions/0005-current-sensing.md) — cheaper (~$0.11) |
