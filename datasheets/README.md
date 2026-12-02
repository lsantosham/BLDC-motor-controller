# datasheets

Reference documents for every part under consideration, sorted by function. [`INDEX.md`](INDEX.md) lists each part,
its role, and whether it's selected, a candidate, or rejected.

| Folder | Contents |
|---|---|
| `mcu/` | Microcontroller datasheet, reference manual, errata, dev-board docs |
| `gate-driver/` | Gate driver ICs (half-bridge / three-phase pre-drivers) |
| `power-stage/` | MOSFETs, and any power modules |
| `current-sense/` | Shunt amplifiers, Hall-effect current sensors, shunt resistors |
| `power-supply/` | DC-DC converters, LDOs, bias supply parts |
| `passives/` | Bulk and ceramic capacitors (ripple current / DC-bias curves), magnetics |
| `protection/` | TVS diodes, fuses, reverse-polarity / ideal-diode controllers, NTCs |
| `communication/` | CAN / RS-485 / isolated interface transceivers |
| `connectors/` | Power, phase, and signal connectors |
| `sensors/` | Position sensors (Hall, encoders), temperature sensors |
| `motor/` | The target motor's datasheet and any test data |
| `app-notes/` | Application notes, reference designs, and white papers (not tied to one part) |

## Naming

`<Manufacturer>_<PartNumber>.pdf` — e.g. `TI_DRV8353.pdf`, `Infineon_IPT007N06N.pdf`.
For secondary documents append a suffix: `ST_STM32G474_RM.pdf` (reference manual), `ST_STM32G474_errata.pdf`.
App notes: `<Manufacturer>_<AppNoteNumber>_<short-title>.pdf`, e.g. `TI_SLVA714_bootstrap-circuitry.pdf`.

## When adding a datasheet

1. Drop the PDF in the matching folder using the naming rule above.
2. Add a row to `INDEX.md`.
3. If it becomes the selected part, link the decision record in the index row.
