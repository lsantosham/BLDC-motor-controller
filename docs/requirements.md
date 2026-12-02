# Requirements

The top-level spec every design decision traces back to. Fill in the TBDs before committing to major parts
(MOSFETs, gate driver, MCU); update the "Last changed" note whenever a number moves.

_Last changed: —_

## Motor

| Parameter | Value | Notes |
|---|---|---|
| Motor (make / model) | TBD | Datasheet in `datasheets/motor/` |
| Pole pairs | TBD | |
| Kv / Kt | TBD | |
| Phase resistance / inductance | TBD | Needed for current-loop tuning and PWM frequency choice |
| Position feedback | TBD | Hall sensors / encoder / sensorless |

## Electrical

| Parameter | Value | Notes |
|---|---|---|
| Nominal bus voltage | TBD | |
| Absolute max bus voltage | TBD | Sets MOSFET and gate driver V<sub>DS</sub> rating (leave ≥ 25–50 % margin) |
| Continuous phase current | TBD | |
| Peak phase current (duration) | TBD | |
| Regenerative braking | TBD | Yes / no — affects bus capacitance and over-voltage protection |
| Logic / aux supply | TBD | Generated on-board from bus, or external? |

## Control

| Parameter | Value | Notes |
|---|---|---|
| Commutation / control method | TBD | Trapezoidal (6-step) / sinusoidal / FOC |
| PWM frequency | TBD | |
| Current sensing | TBD | Low-side shunts / inline shunts / Hall-effect sensors |
| Command interface | TBD | Throttle analog / PWM / CAN / UART |

## Protection

- [ ] Over-current (hardware trip, not just firmware)
- [ ] Over-voltage / under-voltage lockout
- [ ] Over-temperature (MOSFET / board NTC)
- [ ] Reverse polarity
- [ ] Shoot-through prevention (dead time)

## Mechanical / thermal

| Parameter | Value | Notes |
|---|---|---|
| Max board size | TBD | |
| Cooling | TBD | Natural convection / heatsink / forced air |
| Ambient temperature range | TBD | |
| Connectors (power / phase / signal) | TBD | |
