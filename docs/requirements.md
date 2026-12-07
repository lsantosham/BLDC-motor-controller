# Requirements

The top-level spec every design decision traces back to. Fill in the TBDs before committing to major parts
(MOSFETs, gate driver, MCU); update the "Last changed" note whenever a number moves.

_Last changed: 2026-12-06 — logic power proposed (decision 0006: LM5164 bus → 5 V buck, TLV75533P 5 V → 3.3 V LDO)._

**Target application:** single-motor belt-drive e-skateboard on a 10S–12S Li-ion pack. Development and bring-up on a 30 V bench supply.

**Architecture:** this board is a self-contained motor controller with its own MCU (decision 0003). Vehicle functions (remote, BMS interface, lights, telemetry) live on a separate vehicle MCU added later, talking to one or two motor controllers over CAN. The controller must also run standalone (UART / servo PWM command) so it can drive a board before the vehicle MCU exists.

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
| Logic / aux supply | Generated on-board from the bus (proposed): **TI LM5164** sync. buck → 5 V (4.88–5.20 V worst case), then **TI TLV75533PDBVR** LDO → 3.3 V | See [decision 0006](decisions/0006-logic-power-supply.md). Runs from 9.9 V (UVLO) to 60 V. 5 V feeds the 3× LMG2100 VCC (4.75–5.25 V) and the LDO; budget 0.5 A. 3.3 V feeds MCU, CAN and (via ferrite filter) VDDA; budget 150 mA. LM5164 PGOOD → MCU GPIO gates PWM enable |

## Control

| Parameter | Value | Notes |
|---|---|---|
| Commutation / control method | TBD | Trapezoidal (6-step) / sinusoidal / FOC |
| PWM frequency | 40 kHz initial, up to 80 kHz (proposed) | GaN switching loss stays small at higher frequency; higher f reduces ripple in the low-inductance motor. Final value after measuring phase L and checking control-loop timing |
| Current sensing | 3× low-side 1 mΩ shunts (Bourns CSS2H-2512R-1L00F, proposed) → G474 OPAMP1/2/3, PGA ×32 → ADC1/2/3 | See [decision 0005](decisions/0005-current-sensing.md). External bias 62 kΩ / 1 kΩ from VDDA (+52 mV) → zero current ≈ 1.68 V, ≈ 31.5 mV/A, linear ≈ −47…+45 A. Offset calibrated at start-up |
| MCU | STM32G474RET6 (proposed) | See [decision 0003](decisions/0003-mcu-selection.md). Dedicated to motor control — no vehicle-level tasks. Pin budget (verified against DS12288): 34 of 52 I/O incl. optional signals, 16 spare — see [mcu-pin-budget.md](mcu-pin-budget.md) |
| Command interface — CAN | CAN-FD, 1 port: 1 Mbps arbitration / up to 5 Mbps data (proposed) | Primary interface to the vehicle MCU and a second controller. Commands: torque/current or speed setpoint, enable; telemetry: currents, bus voltage, temps, faults |
| CAN transceiver | TI TCAN3413DR (proposed) | See [decision 0004](decisions/0004-can-transceiver.md). 3.3 V only, ±58 V bus fault protection. VIO (pin 5) → 3.3 V; STB (pin 8) → MCU GPIO (internal pull-up holds it in standby until firmware enables it) |
| CAN termination | 120 Ω, selectable (jumper or solder bridge), split: 2 × 60 Ω + 4.7 nF to GND | Fit only on the controllers at the two physical ends of the bus. Split termination improves EMC next to the GaN stage |
| CAN connector | 4-pin locking: CANH, CANL, GND, + spare (e.g. 5 V for an accessory) — part TBD | Two connectors (in/out) or one connector with daisy-chain wiring; keep CAN GND with the pair. Optional footprint for a CAN ESD/TVS diode at the connector |
| Command interface — UART | 3.3 V UART, 1 port | Standalone throttle input (e.g. from a remote receiver), configuration, tuning and telemetry from a PC |
| Command interface — servo PWM | 1 input, 1–2 ms pulse at 50–400 Hz | Standalone use with an RC-style receiver. 5 V-tolerant input |
| Command timeout | Loss of valid command for > 100 ms (proposed) → ramp torque to zero and coast | Applies to whichever interface is active; only one interface commands the motor at a time |
| Debug | SWD header | Programming and debugging |

## Protection

- [ ] Over-current — **rev A: firmware only.** Phase currents via the op-amps → ADC, checked every PWM cycle; on a fault, force TIM1 break in software. Bring up with the bench supply current limit set low. Upgrade path (no hardware change): enable COMP1/2/4 on the same shunt pins with DAC thresholds → TIM1 break, for a fast hardware trip (GaN short-circuit withstand time is much shorter than silicon)
- [ ] Over-voltage / under-voltage lockout
- [ ] Over-temperature (MOSFET / board NTC)
- [ ] Loss of command (timeout → coast to stop)
- [ ] Reverse polarity
- [ ] Shoot-through prevention (dead time) — LMG2100 has **no** internal interlock; MCU timer must generate complementary PWM with ~10–20 ns dead time (keep it short: GaN reverse conduction drops ~2–3 V)

## Mechanical / thermal

| Parameter | Value | Notes |
|---|---|---|
| Max board size | TBD | |
| Cooling | TBD | Natural convection / heatsink / forced air |
| Ambient temperature range | TBD | |
| Connectors (power / phase / signal) | TBD | |
