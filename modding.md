# Modding guide (for agents and authors)

Mods extend or surgically change the game without editing the base tree. Prefer **JSON content + hooks**; use optional `mod.js` only when conditions/steps cannot express the logic.

**Content shapes** (dialog scripts, beat `when`/`do`, conditions, talk rules, map walls): [`authoring.md`](authoring.md), [`floorplans.md`](floorplans.md), [`recipes.md`](recipes.md). This file is the **package contract** — what goes in a mod, how it loads, and what not to expect.

**Reference catalogs** (shipped in the modder kit): [`modding/reference/events.md`](modding/reference/events.md) (bus events for `api.on` / beat `when.event`) and [`modding/reference/content-index.md`](modding/reference/content-index.md) (live content ids for hooks). JSON twins sit beside them. Regenerate with `npm run modding:ref`; pack the kit with `npm run pack:modding` → `dist/modding-kit.zip`.

Validate with `npm run validate:mod`. Schemas under [`modding/schema/`](modding/schema/) check `mod.json` and hook op names; content values are not fully schema’d — follow authoring + `npm run validate:mod`.

## Quickstart

```bash
# 1. Copy an example
cp -R mods/example-daytrip mods/my.modname

# 2. Edit mod.json (unique id), content/, hooks.json

# 3. Validate against the live game
npm run validate:mod -- mods/my.modname

# 4. Pack
npm run pack:mod -- mods/my.modname
# → mods/my-modname.anmod  (dots in id → dashes)

# 5. In game: Menu → Mods → Add from file (desktop) or Add from URL (Android)
#    Reload to apply enable/disable / new installs
```

## Scope and limits

**Good fit:** new dialogs/chats/actions/beats/locations/characters; small patches to base talk, scripts, and map locations; optional `mod.js` listening to game events.

**Awkward or out of scope:** rewriting long base story arcs line-by-line (use hooks for surgical text, not wholesale copy); shipping UI/CSS chrome; Node or filesystem access; treating `api.state` as writable. Audio files may live under `assets/` and be referenced by path, but there is no mod API to register new voiced-line catalogs or music banks — prefer game paths or keep media self-contained in content that already takes a path.

Duplicate **new** content ids: later-loaded mod wins. To change **base** content, use **hooks** (or `api.content.patch` / `register` in `mod.js`); do not re-post a whole base entry in JSON unless you intend a full replace.

## Package layout

A mod is a folder (or `.anmod` / `.zip`):

```
my.mod/
  mod.json              # required
  content/              # optional JSON registries (see kinds below)
  hooks.json            # optional patch ops
  assets/               # images, optional other media
  mod.js                # optional; set "entry": "mod.js" in mod.json
```

### `mod.json`

| field | required | meaning |
|---|---|---|
| `id` | yes | unique; `[a-z0-9][a-z0-9._-]*` — prefix new content ids with this |
| `name` | yes | display name |
| `version` | yes | mod semver string |
| `model` | no | modding model integer (default `1`; must match `MOD_MODEL_VERSION` in `js/mods/model.js`) |
| `gameVersion` | no | `*`, `1.3.4`, or `>=1.3.4` (default `*`) |
| `author` | no | shown in Mods UI when present |
| `description` | no | shown in Mods UI when present |
| `entry` | no | JS entry, usually `mod.js` |
| `depends` | no | other mod ids — those load first (see load order) |
| `priority` | no | lower loads first among peers (default `100`) |

### Load order

Enabled mods sort by **`priority` ascending**, then **`depends`** (dependencies before dependents; cycles error), then **`id`**. Example: a UI-helper mod with `"priority": 50` loads before a content mod at `100` that lists `"depends": ["helper.id"]`.

### Model versioning

`model` is the **modding contract** version (content kinds, hook ops, `mod.js` API). The game refuses to activate a mod whose `model` ≠ `MOD_MODEL_VERSION` (currently `1`). Bump `MOD_MODEL_VERSION` only for breaking package changes; update example mods and this doc in the same change.

### Saves

Each save envelope (`js/save.js`, format `version` 2+) records active mods:

```json
{
  "version": 2,
  "gameVersion": "1.3.4",
  "modModel": 1,
  "mods": [{ "id": "example.daytrip", "version": "1.0.0", "name": "Example Day Trip" }],
  "state": { }
}
```

Loading warns (toast) if active mods / versions / modding model differ from what the save listed.

## Content kinds (`content/*.json`)

Each file is a keyed object (same shapes as `js/data/*`). **No `s =>` functions in JSON** — use condition objects, hooks, or `mod.js`.

| file | registry | notes |
|---|---|---|
| `dialogs.json` | dialogs | `{ with, script }` — [`authoring.md`](authoring.md) |
| `chats.json` | chats | phone threads |
| `cutscenes.json` | cutscenes | `{ steps }` |
| `beats.json` | beats | `{ when, if?, do }` |
| `tasks.json` | tasks | |
| `actions.json` | actions | |
| `routines.json` | routines | |
| `storylines.json` | storylines | stages / hints; large prose still lives in scripts you add or hook |
| `conditions.json` | conditions | named `{ is: 'name' }` targets |
| `miniscenes.json` / `macroscenes.json` / `offscreen.json` | media beats | |
| `talk.json` | talk | `{ "anna": [ rules… ] }` — **prepended** before base |
| `also.json` | also | `{ "anna": ["actionId"] }` — **appended** |
| `items.json` / `jobs.json` | items / jobs | |
| `characters.json` | characters | see below |
| `maps.json` | maps | full interior **or** deep-merge into existing (e.g. `town.locations`) |
| `shots.json` / `keyholes.json` / `vfx.json` | camera / peeks / sound words | |

Image (and other) paths under the mod: `"assets/…"`. Game paths like `"img/chat-images/x.png"` stay as-is.

### Maps

```json
{
  "library": {
    "name": "Library",
    "parent": "town",
    "width": 800, "height": 500,
    "spawn": [400, 440],
    "walls": [], "doors": {}, "rooms": {}, "locations": {
      "desk": { "name": "Desk", "x": 200, "y": 200, "w": 40, "h": 30, "actions": ["exampleRead"] }
    }
  },
  "town": {
    "locations": {
      "library": {
        "name": "Library",
        "x": 560, "y": 320, "w": 100, "h": 60,
        "map": "library",
        "icon": "book"
      }
    }
  }
}
```

Drawing rules: [`floorplans.md`](floorplans.md). Location `actions` arrays **append** (deduped) when merging/patching.

### Characters

Single portrait (enough for a pin + talk):

```json
{
  "riley": {
    "name": "Riley",
    "desc": "Someone new in town.",
    "start": { "map": "town", "location": "park" },
    "known": false,
    "image": "assets/img/riley.png"
  }
}
```

Optional `variants` when outfits/expressions matter (same idea as base characters):

- `outfits` / `expressions` — names content may request
- `outfit` / `expression` — defaults
- `drawn` — list, or `{ outfit: [faces…] }`, of faces that exist
- `images[outfit][expression]` (or `[outfit].default`) — optional explicit paths under `assets/…`; otherwise the game expects `img/characters/<id>/<outfit>/<expression>.png`

## Hooks (`hooks.json`)

Array of ops applied after content merge. Base files are never rewritten on disk; disabling the mod restores base behaviour on next boot.

`target` is `kind.id` or `kind.id.nested.path` (e.g. `dialogs.annaSofa`, `dialogs.annaSofa.with`).

| op | fields | effect |
|---|---|---|
| `set` | `target`, `value` | set dotted path |
| `merge` | `target`, `fields` | shallow-merge object fields |
| `remove` | `target` | delete id or nested key |
| `appendScript` / `prependScript` | `target`, `lines` | dialogs/chats `script` |
| `prependTalk` / `appendTalk` | `character`, `rules` | talk rules |
| `appendAlso` | `character`, `actions` | ALSO action ids |
| `appendSteps` / `prependSteps` | `target`, `steps` | cutscene `steps` or beat `do` |
| `patchLocation` | `map`, `location`, `fields` | merge location; `actions` append |
| `replaceText` | `target`, `match`, `with` | literal string replace in subtree |

Example — add a park action without wiping base actions:

```json
[
  {
    "op": "patchLocation",
    "map": "town",
    "location": "park",
    "fields": { "actions": ["exampleSitBench"] }
  }
]
```

## Assets

Place files under `assets/` and reference `"assets/…"`. Typical uses: portraits, chat images, keyholes, mini/macro scenes, bed overlays, decor.

- Art notes: local ComfyUI default (`~/AI/image-generation/GUIDE.md`); Wiro alternate [`wiro.md`](wiro.md).
- Desktop serves unpacked packages from `userData/mods/<id>/` at `/mods/<id>/…`.
- Browser/Android use blob URLs from IndexedDB.

## `mod.js` API

```js
export function activate(api) {
  // return a deactivate function, or export deactivate separately
  return api.on('day:new', (ev) => {
    if (ev.day === 3) api.emit('notify', { text: 'Hello from a mod.' });
  });
}
```

| API | purpose |
|---|---|
| `api.modId` | this mod’s id |
| `api.content.register(kind, id, def)` | add/replace entry |
| `api.content.get(kind, id)` | read |
| `api.content.patch(kind, id, fields)` | shallow merge |
| `api.content.kinds()` | registry names |
| `api.hooks.apply(ops)` | same ops as `hooks.json` |
| `api.assets.url(relPath)` | resolved asset URL |
| `api.on` / `api.emit` | game event bus — names in [`reference/events.md`](modding/reference/events.md) |
| `api.state` | **read-only** live state — prefer beats/actions to mutate |

**Not available:** Node, `require`, `process`, arbitrary DOM writes, `file://` fetch.

Failed `mod.js` disables that mod for the session and shows the error in Mods UI; boot continues.

## Playtest

1. Edit the **folder**; run `npm run validate:mod -- mods/my.modname`.
2. Pack → install the `.anmod` in **Menu → Mods** → **Reload now**.
3. Re-pack and re-add (or replace) after changes; enable flags apply on the next launch.
4. Headless: `boot({ mods: ['mods/example-daytrip'] })` in `tools/lib/harness.mjs` (see `npm run smoke:mods`).

There is no separate “load unpacked folder from the Mods UI” path in browser builds — pack (or use the harness) for a full boot with your content.

## Platform load rules

| platform | install | persistence |
|---|---|---|
| Electron (mac/win/linux) | file picker + URL | packages on disk under userData; survive relaunch |
| Android | **HTTPS URL only** | enabled URLs + IndexedDB cache; re-fetch if cache missing |
| Browser / `http.server` | file + URL | IndexedDB + localStorage |

Enable/disable applies on **next launch** (use **Reload now** in the Mods panel).

## Agent checklist

1. Unique `mod.json` `id`; prefix new content ids.
2. Conditions as objects — no `s =>` in JSON.
3. Prefer hooks to edit base dialogs/talk/locations.
4. `location` / `at` filters use `'town.park'` form (map.location).
5. Run `npm run validate:mod -- <folder>`.
6. Pack with `npm run pack:mod -- <folder>`.
7. Test desktop file install; for Android host the `.anmod` on HTTPS.
8. Do not ship secrets, Node code, or minify the whole game into a mod.

## Examples

Three small shipped mods (validated by `npm run validate:example-mods`, exercised by `npm run smoke:mods` / `npm test`):

| folder | kind | what it shows |
|---|---|---|
| [`mods/example-daytrip/`](../mods/example-daytrip/) | content + hooks + `mod.js` | park action/dialog, once-beat, location patch, day:new toast |
| [`mods/example-hooks/`](../mods/example-hooks/) | hooks | `replaceText` on `annaChat`, `prependTalk` with a tiny aside dialog |
| [`mods/example-neighbor/`](../mods/example-neighbor/) | world | new character Riley, talk rules, town newsstand footprint |

## Runtime files (engine)

| path | role |
|---|---|
| `js/registry.js` | live registries + `KIND_FILES` |
| `js/mods/loader.js` | boot + install API |
| `js/mods/apply.js` / `hooks.js` | merge + patches |
| `js/mods/package.js` | zip reader |
| `js/mods/runtime.js` | `mod.js` activate |
| `js/mods/platform.js` | Electron / Android / browser |
| `desktop/preload.cjs` + `desktop/main.cjs` | disk mods + `/mods/` mount |
