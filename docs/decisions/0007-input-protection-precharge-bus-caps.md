# 0007 — Bus input protection, precharge and bus capacitance

- **Status:** Proposed
- **Date:** 2026-12-07
- **Area:** Power input / protection

## Context

- Bus: 12S pack, 44.4 V nominal, 50.4 V full, **60 V absolute max** (including regen); 30 V bench supply during
  development ([requirements — Electrical](../requirements.md#electrical)).
- Battery current up to 25 A continuous / 35 A peak; regenerative braking must be able to push current **back** into
  the pack.
- The LMG2100 half-bridges conduct in the third quadrant, so a reversed pack would short through all three
  bridges. Plugging a charged pack into empty bus capacitors causes a large inrush and a spark.
- Requested: ESD/transient suppression, reverse-polarity protection and fusing; then precharge; then bus capacitance.

## Decision summary

```
 BATT+ ──[ F1 40 A ]──┬───────────────────────────┬─────────────┬──► Bus+ (LMG2100 VIN ×3, LM5164)
                      │                           │             │
                   R_G1 100k                    D_TVS        C_BULK + HF ceramics
                      │                         SMCJ58A         │
   GATE_NODE ─────────┼── D_Z 12 V ──► N_SRC      │             │
   (≈12 V vs N_SRC)   ├── C_G1 1 µF ─► N_SRC      │             │
                      ├──────────────► Q1 gate    │             │
                      └── U_OPTO C→E ► Q2 gate    │             │
                          (LED ← PC9)   ├ R_GS2 470k ► N_SRC    │
                                        └ C_GS2 100 nF ► N_SRC  │
                                                  │             │
                                    Board GND ────┴─────────────┴──────────
                                          │
                          ┌── Q2 (D = board GND, S = N_SRC) ──┐
                          │                                   │
                          └── RT1 PTC 65 Ω ───────────────────┘
                                          │
                                        N_SRC
                                          │
                                 Q1 (S = N_SRC, D = BATT−)
                                          │
 BATT− ───────────────────────────────────┘
```

Q1 and Q2 are N-channel MOSFETs in **common-source, back-to-back** configuration in the negative lead:

- **Q1 (reverse polarity):** body diode conducts in the normal direction; gate fed from Bus+ through R_G1 and
  clamped to 12 V by D_Z, so it turns on whenever the polarity is correct and conducts both ways (regen works).
  With a reversed pack, D_Z forward-biases, the gate sits at −0.7 V and Q1 blocks.
- **Q2 (precharge bypass):** body diode **blocks** the charging current, so at plug-in the bus capacitors charge
  only through **RT1**. Once charged, the MCU turns Q2 on through the optocoupler and RT1 is bypassed.

## Options considered

### Reverse-polarity protection

| Option | Pros | Cons |
|---|---|---|
| **Low-side N-FET, gate from bus via resistor + Zener** | ~1.7 mΩ; conducts both directions (regen); no IC | Board GND sits I·R above BATT−; any other ground path to BATT− (CAN GND, debug probe) bypasses it |
| High-side P-FET + Zener | Common at low voltage | 100 V P-FETs have several times the R_DS(on) → many watts at 25–35 A |
| High-side ideal-diode controller | No ground offset | Blocks reverse current → **breaks regen** |

### Precharge control

| Option | Pros | Cons |
|---|---|---|
| **Resistor (PTC) + bypass FET, MCU-controlled** | Detects a bus that never charges (short) and refuses to close; MCU already measures V_BUS (PB12) | Needs a default-off gate drive (see below) |
| Same, with comparator or RC timer | No firmware | Timer closes on schedule even into a fault; comparator adds parts and a second voltage sense |
| Anti-spark connector only (XT90-S) | No circuitry | Only works while plugging in |

### Bus bulk capacitance

| Option | Pros | Cons |
|---|---|---|
| **4 × 220 µF 100 V low-ESR electrolytic (6 footprints) + ceramics at each half-bridge** | Ripple rating from 4 cans; ESR damps the battery-lead resonance | Through-hole, tall (12.5 × 25 mm) |
| All-ceramic | Small, low ESR | Undamped resonance with battery leads; needs dozens of 100 V MLCCs for the ripple current |
| Hybrid polymer | High ripple per can | Panasonic range tops out at 80 V with small capacitance |

## Decision

### Fuse, TVS and reverse-polarity FET

| Ref | Part | LCSC | Notes |
|---|---|---|---|
| F1 | Littelfuse **0456040.DR**, 40 A fast, 12.5 × 4.5 mm SMD | C720195 | 60 V DC: 600 A breaking capacity (72 V: 180 A); 1.05 mΩ cold → ~0.7 W at 25 A. In the Bus+ lead at the connector |
| D_TVS | Littelfuse **SMCJ58A**, 1.5 kW, unidirectional, SMC | C409417 (alt. Diodes SMCJ58A-13-F, C135180) | 58 V standoff, 64.4 V min breakdown, 93.6 V clamp at 16 A. **Placed after Q1/Q2** (Bus+ to board GND) — a unidirectional TVS at the connector would forward-conduct across a reversed pack |
| Q1, Q2 | Infineon **IPB020N10N5**, 100 V, 1.7 mΩ @ 10 V, D²PAK | C3009984 (403 in stock, 2026-12-07) | Alt.: IPT015N10N5 (TOLL, 1.5 mΩ, C108964 — only 8 in stock). ~1.5 W each at 25 A hot; give each a copper pour |
| D_Z | **BZT52C12**, 12 V 500 mW, SOD-123 | C353560 (alt. C43491) | Clamps GATE_NODE to 12 V; IPB020N10N5 V_GS max ±20 V |
| R_G1 | 100 kΩ 1 % 0603 | C25803 (Basic) | ≤ 48 V across it (75 V rating); ~0.5 mA into the Zener at 60 V |
| C_G1 | 1 µF 50 V 0603 | C15849 (Basic) | Reservoir on GATE_NODE so Q1's gate does not sag when Q2's gate is charged from it |

### Precharge

| Ref | Part | LCSC | Notes |
|---|---|---|---|
| RT1 | TDK **B59875C0120A070**, ceramic PTC, 65 Ω ±25 %, V_max 265 V, 9 mm disc | C125472 (1,210 in stock) | I_R 80 mA, I_S 120 mA, I_Smax 1 A at V_max. Inrush 0.78 A nominal (1.03 A at −25 %), τ = 65 Ω × 880 µF ≈ 57 ms, charged in ~0.3 s. If the bus is shorted or Q2 never closes, RT1 trips and limits itself |
| U_OPTO | onsemi **FOD817C3SD**, CTR 200–400 %, 70 V, SMD-4 | C241831 (Extended) | Isolates the MCU from GATE_NODE/N_SRC, which float relative to board GND during precharge. Phototransistor sees ≤ 12 V |
| R_LED | 1 kΩ 0603 | C21190 (Basic) | (3.3 − 1.2) V / 1 kΩ ≈ 2 mA → ≥ 4 mA collector capability, far more than needed |
| R_GS2 | 470 kΩ 0603 | C23178 (Basic) | Holds Q2 **off** by default |
| C_GS2 | 100 nF 50 V 0603 | C14663 (Basic) | Swamps Q2's Miller charge so the hot-plug dV/dt on its drain cannot lift the gate past V_th (~40 nC / 16 nF ≈ 2.5 V without it) |

**Default-off chain:** MCU unpowered, in reset or GPIO high-Z → LED off → phototransistor off → R_GS2 holds Q2
off → charging current must go through RT1.

**Firmware sequence (PRECHG_EN on PC9):**

1. Board powers up through RT1; the LM5164 starts at its 9.0 V UVLO and the MCU boots.
2. Measure V_BUS (PB12). Wait until it has settled (e.g. change < 0.1 V over 20 ms) and is above 10 V.
3. Drive PC9 high → Q2 turns on in ~3–5 ms (C_GS2 + gate charge from GATE_NODE).
4. Only then allow the gate drivers / PWM.
5. If V_BUS has not settled within ~2 s, keep Q2 off and report a precharge fault.

The final step when Q2 closes is small: the buck's ~10–40 mA through 65 Ω leaves V_BUS only ~0.5–2.5 V below the
pack, giving a brief current spike of ~100 A for ~20 µs (I²t ≈ 0.1 A²s, far below the fuse's melting I²t).

### Bus capacitance

| Ref | Part | LCSC | Notes |
|---|---|---|---|
| C_BULK ×4 (6 footprints, 2 DNP) | Rubycon **100ZLJ220MG412.5X25**, 220 µF 100 V, 2.21 A @ 100 kHz, 12.5 × 25 mm | C110144 (in stock) | 880 µF total; 8.8 A rated ripple at 105 °C (higher at lower temperature). Alt.: Rubycon 100YXJ220M12.5X25, C437639 (1.62 A) |
| Per half-bridge ×3 | 3 × 2.2 µF 100 V X7R 1210 + 1 × 100 nF 100 V X7R 0603 at VIN–PGND | C55151 (Samsung CL32B225KCJSNNE); 100 nF 100 V part TBD | Supplies the switching-edge current; place on the top layer with the return directly underneath (LMG2100 datasheet §8.4) |

Sizing:

- **Ripple current** sets the count: worst case ≈ 0.65 × I_phase = **16 A RMS** at 25 A with FOC (at ~60 %
  modulation, unity power factor); 12.5 A for six-step at 25 A, 17.5 A at the 35 A peak.
- **Voltage ripple:** ~0.25 V (capacitance) + ~0.3 V (ESR) ≈ 1 % at 35 A, 40 kHz.
- **Regen headroom:** 35 A ÷ 880 µF ≈ 40 V/ms → ~250 µs (10 PWM cycles at 40 kHz) from 50.4 V to 60 V if the BMS
  opens during regen. Firmware over-voltage response must act well within this.
- **Battery-lead resonance:** ~1 µH of leads with 880 µF rings at ~5 kHz (Z₀ ≈ 34 mΩ); the electrolytics' ESR
  damps it.
- **Precharge energy:** ½CV² ≈ 1.1 J at 50.4 V (1.7 J with all six fitted), dissipated in RT1 once per plug-in.

## Consequences

- **Ground offset:** board GND is not BATT−. Other grounds leaving the board (CAN GND, UART, servo, debug probe)
  must not also connect to BATT− elsewhere, or they bypass Q1/Q2 (and carry fault current if the pack is
  reversed). To be handled when the vehicle MCU's power and ground scheme is designed.
- **Fuse scope:** F1 protects wiring and the bench supply; it does not protect the GaN stage (firmware
  over-current does). A 12S pack can supply well over 600 A into a dead short, so the pack needs its own
  high-interrupt fuse or BMS cutoff on the skateboard.
- **Input-path loss** at 25 A: Q1 + Q2 ≈ 3 W, F1 ≈ 0.7 W — copper pours under both FETs and the fuse.
- **Q2 turns off slowly** (R_GS2 × C_GS2 ≈ 50 ms). It is a precharge bypass, not a fast disconnect.
- **Bench supply below ~15 V:** the buck's start-up current through RT1 drops V_BUS by up to ~2.5 V, close to the
  9.0 V UVLO at a 12 V input. Prefer ≥ 15 V for bring-up.
- **ESD on signal connectors** (Halls, servo, UART, CAN) is not covered here — separate TVS arrays, later PR.
- **Anti-spark connector** (e.g. XT90-S) is still recommended on the pack lead.
- **Pin budget:** PC9 → PRECHG_EN (GPIO out). Buck PGOOD stays on PC12.
- **Datasheets** for these parts are not yet in the repo (downloads are blocked from the design environment).
- **Revisit** if the bus capacitor temperature rise at bring-up is high (fit the two DNP cans), if the continuous
  current target rises, or if a high-side scheme becomes necessary for the vehicle ground design.
