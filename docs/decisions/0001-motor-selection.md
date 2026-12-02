# 0001 — Target motor selection

- **Status:** Proposed
- **Date:** 2026-12-02
- **Area:** Motor

## Context

The controller is a learning project, with a single-motor belt-drive e-skateboard as the eventual application.
Constraints (see [`../requirements.md`](../requirements.md), Motor and Electrical):

- Price: target under US$100, hard max US$150.
- Must suit a 10S–12S skateboard pack (up to 50.4 V), and still spin on a ~30 V / 10 A bench supply during development.
- Hall sensors: needed for a smooth start from standstill with a rider on the board, and they allow a simple 6-step
  bring-up before sensored FOC.
- Published (or easily measured) R, L, Kv and pole-pair count for current-loop tuning.
- Nice to have: windings visible (open-frame outrunner).

## Options considered

| Option | Pros | Cons | Datasheet |
|---|---|---|---|
| **A. Flipsky 5065 200KV sensored** (~$57) | Standard e-skateboard motor; 6S–12S rating fits a 12S pack; Halls built in; 7 pp; 21 A rated / 38 A max gives clear current targets; windings visible through the bell | R and L not published (measure); low impedance means a stall or firmware bug can draw large current, so a hardware over-current trip is mandatory; needs a mount and pulley | Product page only |
| B. Flipsky 5065 270KV sensored (~$57) | Same frame; 64 mΩ published | **Rated only 3S–8S (41.5 V max)** — too low for a 10–12S skateboard pack | Product page |
| C. Scooter hub motor, 36–48 V (~$50–110) | Halls standard; slow and safe on the bench | Wrong form factor for a belt-drive skateboard; windings hidden; specs rarely published | — |
| D. StepperOnline 57BYB74-24-01 (~$22) | Fully specified (0.66 Ω, 1.47 mH, 4.4 V/krpm, 2 pp); Halls; 24 V / 5.2 A — very forgiving | Not a vehicle motor; enclosed can | Product page |
| E. ODrive D5065 270KV (~$89) | NTC on windings; rear shaft for an encoder | No Halls; priciest | ODrive motor guide |
| F. iFlight GM3506 gimbal + AS5048A (~$54) | Very safe; encoder included | Far too little current to exercise the power stage | Product page |

## Decision

**Proposed: Option A (Flipsky 5065 200KV sensored).** It is a real e-skateboard motor rated for a 12S pack, has Hall
sensors, and meets the budget and visible-windings preference.

Optional: Option D as a ~$22 bring-up motor that tolerates early firmware mistakes; move to A once the
over-current trip and current loop are proven.

## Consequences

- Bus: 12S (50.4 V max charge) → 60 V absolute max → 80 V minimum, 100 V preferred MOSFETs and gate driver.
- Current: 25 A continuous / 40 A peak phase current targets, from the motor's 21 A / 38 A ratings.
- Regen braking on the battery → bidirectional current sensing; bus OV clamp still needed for bench-supply use and
  for a BMS opening the pack during regen.
- Hall inputs (3× open-collector with pull-ups + filtering) and a sensor supply on the board; confirm the Hall
  connector type and supply voltage on arrival.
- Over-current protection in hardware (comparator → gate-driver disable), not firmware only.
- Buy the pulley variant or source a pulley; a 50 mm motor mount is required for bench use.
- Revisit if measured R/L are far from expectations, or if the application changes.
