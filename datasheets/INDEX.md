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
