# 0006 — Logic power supply: 5 V buck (LM5164) and 3.3 V LDO (TLV75533P)

- **Status:** Proposed
- **Date:** 2026-12-06
- **Area:** Power supply

## Context

- Two low-voltage rails are needed ([requirements — Electrical](../requirements.md#electrical)):
  - **5 V** for the three LMG2100R044 VCC pins, 4.75–5.25 V ([decision 0002](0002-power-stage-switches.md)).
  - **3.3 V** for the STM32G474 (VDD and, through a filter, VDDA) and the TCAN3413 transceiver
    ([decisions 0003](0003-mcu-selection.md), [0004](0004-can-transceiver.md)).
- Both rails are made on-board from the motor bus: 12S pack (44.4 V nominal, 50.4 V full, 60 V absolute max) and a
  30 V bench supply during development. The regulator must start and run from about 10 V up to 60 V.
- Load budget: about 0.3 A on 5 V including the 3.3 V rail; design for 0.5 A. 3.3 V budget about 150 mA:

  | 3.3 V load | Current | Source |
  |---|---|---|
  | STM32G474 at 170 MHz | ~30 mA core (Run, peripherals off) + ADCs, op-amps, DACs; allow ≤ 80 mA | DS12288 Table 21: 29.5 mA typ / 31 mA max at 25 °C |
  | TCAN3413 | 50 mA typ / 60 mA max, only while driving dominant bits; µA in standby | SLLSFS8A ICC, RL = 50 Ω |
  | LEDs, pull-ups, Hall pull-ups, misc. | ~10–20 mA | estimate |
  | **Total** | **~150 mA worst case, well under 100 mA on average** | |

- A linear regulator straight from the bus is not an option: (48 V − 5 V) × 0.3 A ≈ 13–14 W.

```mermaid
flowchart LR
    BUS["Motor bus<br/>10–60 V"] --> BUCK["LM5164<br/>sync. buck, 320 kHz"]
    BUCK --> V5["5 V rail<br/>4.84–5.16 V"]
    V5 --> LMG["3× LMG2100R044 VCC"]
    V5 --> LDO["TLV75533P<br/>LDO"]
    LDO --> V3["3.3 V rail"]
    V3 --> MCU["STM32G474 VDD"]
    V3 --> CAN["TCAN3413"]
    V3 --> FB["Ferrite + caps"] --> VDDA["G474 VDDA / VREF<br/>(shunt bias, ADC ref)"]
    BUCK -. PGOOD .-> MCU
```

## Options considered

### Bus → 5 V

| Option | Pros | Cons | Datasheet |
|---|---|---|---|
| **TI LM5164** (6–100 V, 1 A sync. buck, COT, SO PowerPAD-8) | Full design procedure with equations (Eqs. 10–26) and an example BOM, so values are calculated rather than tuned on the bench; 100 V input leaves 40 V margin over the 60 V max; diode emulation and 10.5 µA sleep current at light load; integrated FETs | LM5164DDAR out of stock at LCSC (2026-12-06); needs a Type 3 ripple-injection network; ~2× the cost of the SY8501 | [`power-supply/TI_LM5164.pdf`](../../datasheets/power-supply/TI_LM5164.pdf) |
| Silergy SY8501 | Cheaper and in stock at LCSC | Preliminary datasheet with little design guidance, so the loop and passives would need bench tuning; lower efficiency at our ~0.3 A load than the LM5164 | — |
| Linear regulator from the bus | Simplest | ~14 W dissipation | — |

### 5 V → 3.3 V

| Option | Pros | Cons | Datasheet |
|---|---|---|---|
| **TI TLV75533PDBVR** (fixed 3.3 V, 500 mA LDO, SOT-23-5) | Used successfully in earlier projects; 238 mV max dropout at 500 mA; ±1 % (to 85 °C); 46 dB PSRR at 100 kHz cleans up buck ripple; stable with 1 µF ceramic; foldback current limit, thermal shutdown, active output discharge; LCSC C404027, ~$0.07 | Dissipates (V5 − 3.3 V) × I; SOT-23-5 has a high RθJA (see Consequences) | [`power-supply/TI_TLV755P.pdf`](../../datasheets/power-supply/TI_TLV755P.pdf) |
| Second buck (5 V or bus → 3.3 V) | Higher efficiency | Saves < 0.3 W; adds switching noise next to the analog front end; more parts | — |

## Decision

**Proposed:** LM5164 buck for 5 V, followed by a TLV75533PDBVR LDO for 3.3 V.

The deciding factor for the buck is that the LM5164 can be designed from its datasheet and work first time on the
bench, which is worth the wait for stock. The LDO is a part already proven in earlier projects, and its ~0.25 W loss
is negligible next to the power stage.

### LM5164 component values (5 V out, sized for the full 1 A rating)

| Item | Value | Basis (LM5164 datasheet, SNVSAU4A) |
|---|---|---|
| Switching frequency | **R_RON = 39 kΩ → 320 kHz** | Eq. 12: R_RON (kΩ) = V_OUT × 2500 / f_SW (kHz). 39 kΩ is the nearest JLCPCB Basic value to the 41.2 kΩ / 303 kHz first calculated. On-time 260 ns at 60 V in, well above the minimum |
| Inductor | **47 µH, shielded, I_sat ≥ 2 A, DCR ≤ 0.2 Ω** | Eq. 20 with 30–50 % ripple of 1 A at 44.4 V → 29–49 µH. 47 µH gives 0.19–0.30 A pk-pk over 12–60 V (0.43 A at −30 % tolerance, 60 V); peak ≈ 1.2 A at the full 1 A load. I_sat must be above the 1.5 A peak current limit |
| Output capacitors | **2 × 22 µF, 25 V, X7R, 1210** | Eq. 21: ≥ 4.7 µF for 0.5 % (25 mV) ripple. ~16 µF each remains at 5 V DC bias. Second capacitor is margin for gate-driver and CAN load steps |
| Input capacitors | **2 × 2.2 µF, 100 V, X7R, 1210**, at VIN–GND close to the IC | Eq. 23: ≥ 1.5 µF at 12 V in, 1 A, 0.5 V ripple; TI recommends ≥ 2.2 µF of X7R/X7S. Roughly half the nominal value remains at 48 V DC bias, so two are needed |
| Input damping | **10 µF, 100 V electrolytic, ~0.5 Ω ESR** — footprint, DNP unless the buck is > ~5 cm from the bus bulk capacitors | Damps the resonance of the input wiring inductance with the ceramics |
| Feedback divider | **R_FB1 = 470 kΩ, R_FB2 = 150 kΩ, 1 %** | Eq. 10: 1.2 V × (1 + 470/150) = 4.96 V, plus the ripple-injection offset below ≈ 5.00 V. Both are Basic parts (453 k / 143 k are not) |
| Ripple injection (Type 3) | **R_A = 200 kΩ, C_A = 3.3 nF, C_B = 47 pF C0G** | Eq. 24: C_A ≥ 10 / (f_SW × R_FB1‖R_FB2) = 275 pF. Eq. 25 → 14 mV at FB at 12 V in (TI minimum 12 mV), 21 mV at 44.4 V (TI target 20 mV), 22 mV at 60 V. Eq. 26: C_B = 47 pF ↔ 66 µs settling (56 pF ↔ 79 µs); 47 pF is the nearest Basic C0G value |
| Bootstrap capacitor | **2.2 nF, 50 V, X7R**, BST–SW | Absolute-max table allows only 1.5–2.5 nF — **do not fit the usual 100 nF** |
| EN/UVLO divider | **R_UV1 = 1 MΩ (VIN–EN), R_UV2 = 200 kΩ (EN–GND)** | EN threshold 1.5 V rising / 1.4 V falling → on at 9.0 V, off at 8.4 V. Bench testing from 12 V up still works |
| PGOOD | 100 kΩ pull-up to 3.3 V → spare G474 GPIO | Open drain. Firmware holds PWM off until the 5 V gate-drive rail is in regulation |

Output voltage tolerance: the injected ripple raises the DC output by about half its amplitude × the divider ratio
(≈ 7–11 mV at FB → +29…+45 mV at the output, ≈ 5.00 V nominal). With V_REF 1.181–1.218 V and 1 % resistors the
worst case is **4.84–5.16 V**, inside the LMG2100's 4.75–5.25 V.

### Bill of materials — LCSC part numbers (checked 2026-12-06)

JLCPCB **Basic** parts carry no extended-part loading fee. No Basic part exists for the 47 µH inductor or the
1210 capacitors; every small-signal part is Basic.

| Ref | Value | Part | LCSC | Library | Stock / price (1+) |
|---|---|---|---|---|---|
| U | LM5164, SO PowerPAD-8 | TI LM5164DDAR (alt. LM5164QDDARQ1) | — (out of stock) / C2072225 | Extended | — |
| L | 47 µH ±30 %, I_sat 2 A, DCR 100 mΩ, 10.2 × 10 mm | Sumida CDRH105RNP-470NC | C225032 | Extended | 5,172 / $0.61 |
| L (alt.) | 47 µH ±20 %, I_sat 2.35 A, DCR 122 mΩ, 10.4 × 10.3 mm | SXN SMDRH105R-470MT | C10166 | Extended | 2,614 / $0.19 |
| C_OUT ×2 | 22 µF 25 V X7R 1210 | Murata GRM32ER71E226KE15L | C21397 | Extended | 89,717 / $0.35 |
| C_OUT (alt.) | 22 µF 25 V **X5R** 1206 | Samsung CL31A226KAHNNNE | C12891 | **Basic** | 3.15 M / $0.07 |
| C_IN ×2 | 2.2 µF 100 V X7R 1210 | Samsung CL32B225KCJSNNE | C55151 | Extended | 54,688 / $0.16 |
| C_DAMP (DNP) | 10 µF 100 V electrolytic, 6.3 × 7 mm | ROQANG RVT2A100M0607 | C72482 | Extended | 56,098 / $0.03 — ESR not listed; check before fitting |
| C_BST | 2.2 nF 50 V X7R 0603 | — | C1604 | **Basic** | |
| C_A | 3.3 nF 50 V X7R 0603 | Samsung CL10B332KB8NNNC | C1613 | **Basic** | |
| C_B | 47 pF 50 V C0G 0603 | Samsung CL10C470JB8NNNC | C1671 | **Basic** | |
| R_RON | 39 kΩ 1 % 0603 | UNI-ROYAL 0603WAF3902T5E | C23153 | **Basic** | |
| R_FB1 | 470 kΩ 1 % 0603 | UNI-ROYAL 0603WAF4703T5E | C23178 | **Basic** | |
| R_FB2 | 150 kΩ 1 % 0603 | UNI-ROYAL 0603WAF1503T5E | C22807 | **Basic** | |
| R_A, R_UV2 | 200 kΩ 1 % 0603 | UNI-ROYAL 0603WAF2003T5E | C25811 | **Basic** | |
| R_UV1 | 1 MΩ 1 % 0603 | UNI-ROYAL 0603WAF1004T5E | C22935 | **Basic** | |
| R_PG | 100 kΩ 1 % 0603 | UNI-ROYAL 0603WAF1003T5E | C25803 | **Basic** | |
| U (LDO) | TLV75533PDBVR | TI | C404027 | Extended | ~14,000 / $0.07 |
| C_LDO_IN, C_LDO_OUT | 1 µF 50 V X5R 0603 | Samsung CL10A105KB8NNNC | C15849 | **Basic** | |

Notes:
- The Sumida inductor is the primary for its published datasheet; the SXN part is a cheaper, similar-size
  alternative — compare land patterns before swapping.
- The Murata X7R output caps match the design; the Basic X5R 1206 alternative still gives ≥ 10 µF at 5 V but X5R
  is only specified to 85 °C — acceptable only if the board stays cooler than that near the buck.
- 0603 thick-film resistors are rated 75 V working voltage; R_A (≤ 55 V across it) and R_UV1 (≤ 60 V) stay below it.

### TLV75533P application

| Item | Value | Basis (TLV755P datasheet, SBVS320A) |
|---|---|---|
| Part | **TLV75533PDBVR**, SOT-23-5 (IN 1, GND 2, EN 3, NC 4, OUT 5) | LCSC C404027 (JLCPCB Extended); ~14,000 in stock, from ~$0.07 (2026-12-06) |
| Input headroom | 5 V rail 4.84–5.16 V → ≥ 1.54 V above 3.3 V | Dropout ≤ 238 mV at 500 mA, 125 °C — never in dropout in steady state. 5.16 V is inside the 5.5 V recommended max; absolute max is 6.0 V |
| Output accuracy | 3.27–3.33 V (±1 %, −40…85 °C); ±1.5 % to 125 °C | G474 VDD range is 1.71–3.6 V. The ADC references VDDA, so the shunt bias network is ratiometric ([decision 0005](0005-current-sensing.md)) |
| C_IN | **1 µF, 50 V, 0603** (C15849, Basic), at the IN pin | Datasheet: ≥ 1 µF required, ≥ 0.47 µF effective after DC-bias derating (rule of thumb −50 %) |
| C_OUT | **1 µF, 50 V, 0603** (C15849, Basic), at the OUT pin | Same rule. The MCU and CAN decoupling on the 3.3 V net adds to this; keep the total under the 200 µF recommended max (expected ~10–15 µF) |
| EN | Tied to IN | No sequencing needed for rev A |
| Current limit | 560 mA min (brick-wall), 355 mA into a short (foldback) | Far above the 150 mA budget |

## Consequences

- **Sourcing:** set an LCSC stock notification for the LM5164DDAR. The automotive **LM5164QDDARQ1** (LCSC C2072225)
  has the same package and pinout and can be fitted if it is in stock first. The committed LM5164 datasheet is Rev A
  (January 2019); TI lists Rev D (February 2026) — replace it with the latest revision before layout and re-check
  the equations. The TLV755P datasheet committed is Rev A (May 2018); TI's current revision is Rev D
  (September 2024), which adds the DYD package and updates some curves — re-check the DBV thermal data against it.
- **LDO thermal:** P = (V5 − 3.3 V) × I. At the 150 mA worst case and 5.04 V in, P ≈ 0.26 W; with the Rev A DBV
  RθJA of 231 °C/W (JEDEC board) that is a ~60 °C rise, so TJ stays below 125 °C up to ~65 °C ambient. The real
  average load is lower because CAN only draws its 50–60 mA while driving dominant bits. Give the IN, OUT and GND pins
  generous copper. If bring-up shows the LDO running hot, TI's thermally enhanced SOT-23-5 (DYD, Rev D datasheet)
  is the first thing to check — confirm its footprint and pinout before treating it as a drop-in.
- **LM5164 bias loss:** the LM5164 has no auxiliary VCC input and always draws its bias from VIN (600 µA typ active
  → about 30 mW at 48 V). Accepted.
- **Start-up:** the LDO follows the buck's soft-start ramp, passing through dropout. TI warns that an LDO can
  overshoot slightly when it leaves dropout on a slow input ramp (Fig. 27). Check the 3.3 V start-up on the scope at
  bring-up; if overshoot is a problem, gate EN from the LM5164 PGOOD (that would need PGOOD pulled up to 5 V and the
  MCU monitoring pin to be 5 V-tolerant).
- **Reverse current:** do not let a debug probe or USB-UART adapter supply 3.3 V into the board while it is
  unpowered — that back-feeds the LDO's body diode into the 5 V rail. Use target-voltage sensing only on the probe.
- **Noise:** the LDO's 46 dB PSRR at 100 kHz (roughly the same near 300 kHz in the typical curves) reduces the buck's
  ≤ 25 mV ripple to well under 1 mV on 3.3 V. VDDA gets a further ferrite + capacitor filter.
- **Layout:** keep the LM5164 input loop (VIN caps → VIN/GND pins) tight; keep the SW node, inductor and ripple-injection
  network away from the shunt Kelvin traces and op-amp inputs; solder the PowerPAD to a GND pour with vias.
- **Revisit** if the 5 V load grows past ~0.6 A (e.g. if the LMG2100R026 is used at a higher PWM frequency) or if a
  wider bench-supply range below 10 V is needed (lower the UVLO divider).
