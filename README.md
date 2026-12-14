# Anna Netorase — modding kit

Game version and catalogs are stamped inside `reference/`.

| path | what |
|---|---|
| `modding.md` | Package contract, hooks, `mod.js`, playtest |
| `reference/events.md` (+ `.json`) | Bus events for `api.on` / beat `when.event` |
| `reference/content-index.md` (+ `.json`) | Live content ids (`dialogs.*`, `actions.*`, maps, …) |
| `schema/` | JSON Schema for `mod.json` and hooks |
| `authoring.md` / `floorplans.md` / `recipes.md` | Content shapes |
| `examples/` | Sample mod folders + `.anmod` packs |

Validate a mod against a full game checkout with `npm run validate:mod -- <folder>`.
Regenerate catalogs after game content changes: `npm run modding:ref`.
