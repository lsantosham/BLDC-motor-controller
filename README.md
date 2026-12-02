# BLDC-motor-controller

Designing a custom BLDC motor controller — hardware (KiCad), firmware, and supporting tools.

## Repository layout

```
BLDC-motor-controller/
├── docs/            Requirements, design decisions, design reviews, bring-up notes
├── hardware/        KiCad projects, shared libraries, simulations, calculations, mechanical
├── firmware/        Code that runs on the controller's MCU
├── software/        Host-side tools: telemetry/tuning GUIs, test scripts, data analysis
└── datasheets/      Component datasheets and app notes, sorted by function, with an index
```

Each top-level folder has its own README describing its conventions.

## Where to start

1. [`docs/requirements.md`](docs/requirements.md) — what this controller has to do (voltage, current, motor, control method).
2. [`datasheets/INDEX.md`](datasheets/INDEX.md) — every part under consideration and its status.
3. [`docs/decisions/`](docs/decisions/) — why each major part / architecture choice was made.
4. [`hardware/`](hardware/) — the KiCad design itself.

## Conventions at a glance

| Thing | Convention |
|---|---|
| Hardware revisions | `rev A`, `rev B`, … on the silkscreen; git tag `hw-<board>-revA` when sent to fab |
| Firmware releases | Semantic versions, git tag `fw-v0.1.0` |
| Datasheet file names | `<Manufacturer>_<PartNumber>.pdf`, e.g. `TI_DRV8353.pdf` |
| Design decisions | One numbered file per decision: `docs/decisions/NNNN-short-title.md` |
| Branches | `main` is always reviewed; work on `hw/<topic>`, `fw/<topic>`, `docs/<topic>` and merge via PR |
