# Requirements

The top-level spec every design decision traces back to. Fill in the TBDs before committing to major parts
(MOSFETs, gate driver, MCU); update the "Last changed" note whenever a number moves.

_Last changed: 2026-12-02 — power stage proposed (decision 0002: TI LMG2100R044 GaN half-bridges); peak current lowered to 35 A; 5 V gate-drive rail and PWM range added._

**Target application:** single-motor belt-drive e-skateboard on a 10S–12S Li-ion pack. Development and bring-up on a 30 V bench supply.

## Motor

| Parameter | Value | Notes |
|---|---|---|
| Motor (make / model) | Flipsky 5065 200KV, sensored outrunner (**proposed**) | ~US$57 (US$62 with pulley). Product-page specs only — save spec sheet / drawing to `datasheets/motor/`. See [decision 0001](decisions/0001-motor-selection.md) |
| Rated voltage | 6S–12S | Vendor rating; 12S full charge = 50.4 V |
| Rated / max current | 21 A / 38 A | Vendor rating; sets the phase-current targets below |
| Rated / max torque | 0.95 N·m / 1.7 N·m | Vendor rating |
| Pole pairs | 7 | 12N14P (12 slots, 14 magnet poles) |
| Kv / Kt | 200 rpm/V / ≈ 0.048 N·m/A | Kt = 60 / (2π·Kv), calculated — verify on the bench. No-load ≈ 4,800 rpm at 24 V, ≈ 8,900 rpm at 44.4 V |
| Phase resistance / inductance | TBD / TBD | Not published — measure with an LCR meter on arrival (note line-to-line vs per-phase) |
| Position feedback | 3× Hall sensors | Connector type not published — check on arrival. Needed for smooth start from standstill under load; sensorless at speed possible later |

## Electrical

| Parameter | Value | Notes |
|---|---|---|
| Power source | 12S Li-ion pack (target); 30 V / 10 A bench supply (development) | Bench supply is source-only — it cannot absorb regen current |
| Nominal bus voltage | 44.4 V (12S nominal) | Bench testing at ≤ 30 V; the motor just spins slower |
| Absolute max bus voltage | 60 V (proposed) | 50.4 V full charge + regen overshoot. Implies 80 V min, 100 V preferred MOSFETs / gate driver |
| Continuous phase current | 25 A (proposed) | Just above the motor's 21 A rating |
| Peak phase current (duration) | 35 A, ~5 s (proposed) | Limited by the LMG2100R044's 35 A continuous rating (decision 0002); motor max is 38 A. Revisit (→ 40 A) if moving to LMG2100R026 |
| Regenerative braking | Yes on battery; limited / off on bench supply | Needs bidirectional current sensing. Keep a bus OV clamp regardless — protects the bench supply and covers a BMS opening the pack during regen |
| Logic / aux supply | 5 V gate-drive rail (4.75–5.25 V) + MCU rail, source TBD | LMG2100 VCC needs a clean 5 V with local bypass. Generated on-board from bus or external? If from the bus, the regulator must tolerate up to 60 V and still run at bench-supply voltages |

## Control

| Parameter | Value | Notes |
|---|---|---|
| Commutation / control method | TBD | Trapezoidal (6-step) / sinusoidal / FOC |
| PWM frequency | 40 kHz initial, up to 80 kHz (proposed) | GaN switching loss stays small at higher frequency; higher f reduces ripple in the low-inductance motor. Final value after measuring phase L and checking control-loop timing |
| Current sensing | TBD | Low-side shunts / inline shunts / Hall-effect sensors |
| Command interface | TBD | Throttle analog / PWM / CAN / UART |

## Protection

- [ ] Over-current (hardware trip, not just firmware) — must be fast: GaN short-circuit withstand time is much shorter than silicon
- [ ] Over-voltage / under-voltage lockout
- [ ] Over-temperature (MOSFET / board NTC)
- [ ] Reverse polarity
- [ ] Shoot-through prevention (dead time) — LMG2100 has **no** internal interlock; MCU timer must generate complementary PWM with ~10–20 ns dead time (keep it short: GaN reverse conduction drops ~2–3 V)

## Mechanical / thermal

| Parameter | Value | Notes |
|---|---|---|
| Max board size | TBD | |
| Cooling | TBD | Natural convection / heatsink / forced air |
| Ambient temperature range | TBD | |
| Connectors (power / phase / signal) | TBD | |
