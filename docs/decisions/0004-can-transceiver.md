# 0004 — CAN transceiver

- **Status:** Proposed
- **Date:** 2026-12-02
- **Area:** Communication

## Context

CAN-FD is the primary command interface ([decision 0003](0003-mcu-selection.md)). The STM32G474 runs on 3.3 V, so a
3.3 V-only transceiver avoids a separate 5 V transceiver supply. In the skateboard, CAN wiring runs next to a
12S pack (50.4 V full charge) and the motor phase leads, so a short or mis-plug can put pack voltage on CANH/CANL,
and motor return currents can shift ground between boards. UBC Solar uses the TCAN332DR, so it was the starting point.

## Options considered

| Option | Pros | Cons | LCSC (2026-12-02) |
|---|---|---|---|
| TI TCAN332DR | Familiar from UBC Solar; 3.3 V only; SOIC-8 | **±14 V bus fault protection** — not survivable if pack voltage reaches the bus; specified to **1 Mbps** (only TCAN332G does 5 Mbps CAN FD); ±12 V common-mode | C73651, ~$1.45–2.11 |
| **TI TCAN3413DR** | 3.3 V only; **±58 V bus fault protection**; ±30 V receiver common-mode; CAN FD to 5 Mbps (8 Mbps in simpler networks); VIO pin (1.7–3.6 V logic); standby with remote wake; same SOIC-8 footprint and pins 1–4, 6, 7 as TCAN332 | Pin 5 (VIO) and pin 8 (STB) must be connected (NC on TCAN332) | C22433320, in stock, ~$0.77 |
| TI TCAN3414DR | As TCAN3413 but pin 5 is shutdown instead of VIO | No VIO (not needed, but 3413 is cheaper here) | C22396693, in stock, ~$1.66 |
| TI TCAN1042(V) | ±58 V (±70 V H-variants), automotive grade | Needs a 5 V VCC; V variant needed for 3.3 V logic | — |

## Decision

**Proposed: TCAN3413DR.** Same package and core pinout the team already uses, but it survives pack voltage on the
bus and supports CAN FD — at about half the price of the TCAN332DR.

## Consequences

- Pin 5 (VIO) → 3.3 V with its own bypass capacitor; pin 3 (VCC) → 3.3 V with bypass.
- Pin 8 (STB) → MCU GPIO. Its internal pull-up keeps the transceiver in standby (receive-only, wake on bus
  activity) until firmware drives it low — a safe default at power-up.
- Footprint stays compatible with TCAN332: its pins 5 and 8 are no-connects, so a TCAN332 can be fitted on the same
  pads as a fallback (losing the ±58 V protection and CAN FD data rates). Confirm against the TCAN332 pinout table.
- 120 Ω split termination (2 × 60 Ω + 4.7 nF to GND), selectable, fitted only at the bus ends.
- Optional CAN ESD/TVS diode footprint at the connector; the transceiver's ±10 kV IEC ESD rating may be enough.
- Bit rates proposed: 1 Mbps arbitration, up to 5 Mbps data phase; confirm against cable length and node count.
