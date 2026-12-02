# hardware

```
hardware/
├── libraries/          Project-wide KiCad libraries (shared by every board)
│   ├── bldc.kicad_sym  Custom symbols (create in KiCad's Symbol Editor)
│   ├── bldc.pretty/    Custom footprints
│   └── 3dmodels/       STEP models for custom footprints
├── <board-name>/       One folder per KiCad project, e.g. controller/, gate-driver-test/
│   ├── <board-name>.kicad_pro / .kicad_sch / .kicad_pcb
│   ├── sym-lib-table, fp-lib-table   (project-specific library tables)
│   └── fab/
│       └── revA/       Gerbers, drill, BOM, pick-and-place, PDF schematic — for revisions actually ordered
├── simulation/         LTspice / ngspice: gate drive, snubbers, current-sense filter, bootstrap sizing
├── calculations/       MOSFET loss, thermal, shunt sizing, bus capacitance — spreadsheets or notebooks
└── mechanical/         Enclosure, heatsink, board outline / mounting DXF, STEP exports
```

## Creating a board

1. In KiCad: **File → New Project**, save inside `hardware/` with "Create a new folder for the project" checked
   (e.g. `hardware/controller/controller.kicad_pro`).
2. Add the shared libraries as **project-specific** libraries using paths relative to the project, so the repo
   works on any machine:
   - Symbol library: `${KIPRJMOD}/../libraries/bldc.kicad_sym`
   - Footprint library: `${KIPRJMOD}/../libraries/bldc.pretty`
   - 3D models in footprints: `${KIPRJMOD}/../libraries/3dmodels/<model>.step`
3. Commit the `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `sym-lib-table`, and `fp-lib-table`.
   (`.kicad_prl` and backups are ignored — they're per-user state.)

## Library rules

- Any symbol/footprint not in KiCad's stock libraries goes in `libraries/`, never in a personal global library —
  otherwise nobody else can open the schematic.
- Footprints downloaded from vendors (SnapEDA, Ultra Librarian, manufacturer sites) must be checked against the
  datasheet's land pattern before use. Note the source in the footprint's description field.

## Revisions and fab outputs

- The board revision (`rev A`, `rev B`, …) goes on the silkscreen and in the schematic title block.
- When a revision is ordered: export outputs into `<board>/fab/revX/`, commit, and tag `hw-<board>-revX`.
- After ordering, that revision's folder is frozen. Fixes go into the next revision, and are logged in
  `docs/bring-up/<board>-revX.md`.
