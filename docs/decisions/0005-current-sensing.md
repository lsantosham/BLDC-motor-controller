# 0005 — Phase current sensing

- **Status:** Proposed
- **Date:** 2026-12-02
- **Area:** Current sense

## Context

- Three low-side shunts (one per LMG2100R044 half-bridge), amplified by the STM32G474's internal op-amps in PGA mode
  and read by ADC1/ADC2/ADC3 through internal routing ([decision 0003](0003-mcu-selection.md),
  [mcu-pin-budget.md](../mcu-pin-budget.md)). Shunt inputs: PA1 / PA7 / PB0.
- Phase current: 25 A continuous, 35 A peak; firmware over-current detection (rev A) needs headroom above 35 A.
- Low-side shunt current is bidirectional, so the signal needs an offset (bias) to stay above 0 V.
- G474 op-amp (DS12288 Table 80): offset ±1.5 mV max at 25 °C / ±3 mV over temperature, drift ±10 µV/°C,
  GBW 13 MHz typ / 7 MHz min; PGA gain accuracy specified for outputs 0.2 V to VDDA − 0.2 V (gain ×32/×64).
  PGA non-inverting gains: 2, 4, 8, 16, 32, 64.

## Options considered

### Shunt value (both at ~±45 A full scale on a 3.3 V ADC)

| Option | Pros | Cons |
|---|---|---|
| **1 mΩ, PGA ×32** | Op-amp offset = ±3 A before calibration; bandwidth ~400 kHz typ / ~220 kHz min | ≤ 0.63 W per shunt at 25 A RMS (upper bound) |
| 0.5 mΩ, PGA ×64 | Half the shunt loss (≤ 0.31 W each, ≤ ~0.9 W saved in total) | Offset ±6 A; bandwidth ~200 kHz typ / ~110 kHz min — may not settle in short low-side windows at 40–80 kHz PWM; layout parasitics (ESL, solder/copper resistance) twice as significant |

The ~0.9 W saving is small next to ~13 W of estimated GaN loss at full load ([decision 0002](0002-power-stage-switches.md)).

### Bias scheme

| Option | Pros | Cons |
|---|---|---|
| **External resistor network into VINP** | No extra MCU pins; ratiometric with VDDA (ADC reference); ST's usual motor-control approach | ~1.6 % signal attenuation (calibrated out); VDDA noise couples in at ~½× at the output |
| PGA "bias on VINM0" mode | No bias resistors | Needs PA3 / PA5 / PB2; the non-inverting/inverting PGA equations make the required bias awkward (needs a small or negative reference) |

### Output midpoint

1.5 V (as first proposed) gives about −41 A / +50 A within the 0.2–3.1 V linear range; **1.65 V** (VDDA/2) gives
≈ ±45 A. Low-side shunt current is bipolar every electrical cycle, so symmetric headroom is preferred.

## Decision

**Proposed:**

- **Shunt:** 1 mΩ ±1 %, 2512, EB-welded Cu-Mn metal strip — **Bourns CSS2H-2512R-1L00F**
  ([datasheet](../../datasheets/current-sense/Bourns_CSS2H-2512.pdf); LCSC C4175647, 2,296 in stock, from ~$0.29 on
  2026-12-02). Datasheet: 5 W at 70 °C terminal temperature (derated above that), TCR ±75 ppm/°C including the
  copper terminals (±50 ppm/°C alloy only), inductance < 2 nH, AEC-Q200, 6.35 × 3.05 mm, ≤ 0.78 mm tall.
  Alternate: RALEC LR2512-23R001F4 (LCSC C312481: 3 W, ±50 ppm/°C, ±1 %, ~$0.11). Both are JLCPCB **Extended**
  parts; no 1 mΩ 2512 shunt exists in the JLCPCB Basic library (checked with the Basic filter, 2026-12-02).
- **Gain:** OPAMP1/2/3 in PGA mode, ×32, internal output to ADC (`OPAINTOEN = 1`).
- **Bias:** external network per phase — 1 kΩ from the shunt (Kelvin sense trace) and 62 kΩ from VDDA into the
  op-amp input. Adds 3.3 V × 1/63 ≈ 52 mV and passes 62/63 ≈ 98.4 % of the shunt signal.
- **Resulting scaling:** ≈ 31.5 mV/A at the ADC; zero current ≈ 1.68 V; linear range ≈ −47 A to +45 A;
  ~26 mA per ADC LSB (12-bit, 3.3 V).

## Consequences

- Offset calibration at start-up: with PWM off and the motor stopped, average each phase's zero-current reading and
  subtract it. Gain calibration optional (bias attenuation and resistor tolerance ≈ 2 %).
- VDDA must be clean (ferrite + local decoupling); bias resistors return to the same VDDA as the ADC reference so slow
  drift cancels ratiometrically.
- Shunt layout: use Bourns' recommended land pattern (datasheet p. 2), which has separate **sense terminals** beside
  the solder pads — route the Kelvin sense pair from those, keep it short and away from the switch node, and return
  the sense signal's ground at the shunt's low side.
- Shunt inductance (< 2 nH) × the GaN commutation di/dt (tens of A in a few ns) gives sense-signal spikes of several
  volts at each switching edge — far larger than the 35 mV signal. Sample only at the PWM centre, away from edges;
  the 1 kΩ series bias resistor limits current into the pin during spikes (op-amp input range is 0 V…VDDA).
- Optional RC filter at the op-amp input: footprint for a small capacitor (≤ ~220 pF, giving τ ≈ 0.2 µs with ~1 kΩ);
  keep the time constant well below the low-side sampling window. Default DNP until measured.
- Sampling: trigger ADC1/2/3 at the PWM centre (all low-sides on). At high duty, the phase with the shortest low-side
  on-time is reconstructed from the other two (Ia + Ib + Ic = 0).
- Shunt dissipation ≤ ~0.63 W each at 25 A RMS and ~1.2 W at the 35 A peak — comfortable for a 5 W (or 3 W) part,
  but the 5 W rating is at 70 °C terminal temperature and derates above it: keep the shunt pads on copper pours and
  check terminal temperature during bring-up.
- PA3 / PA5 / PB2 stay spare (PGA bias mode not used). The signal stays within 0 V…VDDA, so the deferred COMP1/2/4
  over-current option remains usable.
