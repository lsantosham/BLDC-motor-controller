# docs

| Folder / file | Purpose |
|---|---|
| `requirements.md` | Top-level spec. Every part choice should trace back to a line here. |
| `decisions/` | Design decision records — one file per significant choice (part selection, topology, control method). Copy `0000-template.md`. |
| `reviews/` | Design review notes: schematic review, layout review, pre-fab checklist. Name as `YYYY-MM-DD-<board>-<stage>.md`. |
| `bring-up/` | Bring-up and test logs per board revision: what was powered, what was measured, what broke. Name as `<board>-revA.md`. |
| `images/` | Diagrams, scope captures, and photos referenced from the docs above. |

Why decision records: six months from now, "why did we pick this gate driver?" should have a written answer
with the alternatives that were rejected — not just the part that ended up on the board.
