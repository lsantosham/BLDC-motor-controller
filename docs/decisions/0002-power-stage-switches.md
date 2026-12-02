# 0002 — Power stage switches

- **Status:** Proposed
- **Date:** 2026-12-02
- **Area:** Power stage / Gate drive

## Context

From [`../requirements.md`](../requirements.md): 12S pack (44.4 V nominal, 60 V absolute max bus), 25 A continuous
phase current, regen on battery. Preferences: source from LCSC, use GaN if practical, otherwise aim for the highest
efficiency. Rev A is a first iteration, so in-stock parts and a forgiving layout matter.

GaN at this voltage needs a driver placed almost on top of the FETs (gate and power-loop inductance must be tiny),
so integrated half-bridge power stages (FETs + driver in one package) were preferred over discrete GaN.

## Options considered

Loss estimate: all three legs, 44.4 V bus, sinusoidal current. On-resistance taken at 1.5× the datasheet value for
hot GaN and 1.6× for hot Si; edges ~6 ns (GaN) / ~25 ns (Si); dead time 10 ns (GaN) / 100 ns (Si). First-order
estimates only — verify on the bench.

| Option | Pros | Cons | Est. loss @ 25 A RMS, 20 / 40 / 80 kHz | Est. loss @ 10 A RMS, 40 kHz | LCSC (2026-12-02) |
|---|---|---|---|---|---|
| **A. TI LMG2100R044** ×3 | GaN + driver + bootstrap diode integrated; 93 V continuous; matched ~2 ns delays; top-side cooling; TI 48 V / 16 A three-phase motor reference design (TIDA-010936) | 4.4 mΩ → highest conduction loss; **35 A** continuous rating | 12.7 / 13.0 / 13.7 W | 2.3 W | C22453052, 7,278 in stock, $6.37 (1+) |
| B. TI LMG2100R026 ×3 | Lowest loss at every frequency; 53 A rating | Out of stock; ~$21 each; different (larger) footprint | 7.7 / 8.1 / 8.8 W | 1.6 W | C44231310, 0 in stock |
| C. Infineon ISC027N10NM6 ×6 + 3-phase driver | Cheap ($2.44); in stock; body diode; robust short-circuit behaviour | Switching + reverse-recovery loss grows quickly with frequency; separate gate driver needed; not GaN | 9.4 / 10.6 / 13.2 W | 2.7 W | C3278637, 3,451 in stock |
| D. EPC2302 / EPC2218 ×6 + GaN driver | Very low R<sub>DS(on)</sub> | Out of stock; discrete GaN layout is hard for a first board | — | — | Out of stock |

At ~1 kW peak motor power every option is ~99 % efficient; the real GaN benefit is being able to raise PWM frequency
(less current ripple in the low-inductance 5065) with almost no switching-loss penalty.

## Decision

**Proposed: Option A, TI LMG2100R044 (×3).** In stock at LCSC, cheap enough to risk on a first board, and the
integrated driver removes the hardest part of a GaN layout. Option B is the planned upgrade for a later revision.

## Consequences

- **Peak phase current lowered from 40 A to 35 A** to stay within the R044's 35 A continuous rating.
- **No body diode:** reverse (dead-time) conduction is through the GaN channel at ~2–3 V with zero reverse recovery.
  No external freewheeling / Schottky diodes. Dead time must be short (~10–20 ns).
- **No shoot-through interlock in the device:** the MCU timer must generate complementary PWM with dead time. MCU
  timer resolution must support ~10 ns dead-time steps.
- **5 V VCC rail** (4.75–5.25 V) with local bypass at each device; 0.1 µF bootstrap capacitors. The high-side cannot
  be held at 100 % duty — the low-side must turn on periodically to refresh the bootstrap.
- **Fast hardware over-current trip:** GaN short-circuit withstand time is much shorter than silicon.
  _Update 2026-12-02: deferred for rev A — over-current is checked in firmware (ADC every PWM cycle). The
  comparator trip can be enabled later on the same pins without hardware changes; see
  [mcu-pin-budget.md](../mcu-pin-budget.md)._
- **Layout:** bus capacitors directly at each VIN–PGND pair; minimal power-loop area; heatsink on the exposed top
  (R<sub>θJC(top)</sub> ≈ 0.7 °C/W). Expect ~4 W per device at 25 A RMS.
- **Upgrade path:** R026 is not footprint-compatible; moving to it is a layout change (rev B).
