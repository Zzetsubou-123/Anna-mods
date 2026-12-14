# Recipes — adding things step by step

Walkthroughs for the common additions. `docs/systems.md` is the reference for
each system; `docs/authoring.md` for content formats; `docs/floorplans.md` for
drawing maps. Every recipe ends with `npm run validate` (content references)
and, for maps, `npm run paths` (reachability) and `npm run render` (a picture
of the floorplan in `tools/out/`).

## 1. A new location on an existing map

A location is an entry in that map's `locations` (`js/data/home.js`,
`office.js`, `cafe.js`, or `town` inside `js/data/locations.js`). Three kinds,
decided by its fields:

| kind | fields | what entering does |
|---|---|---|
| simple | `actions: [...]` | dims the map, shows the actions in the panel |
| sub-map | `map: 'cafe'` | switches to that map |
| scene | `background: '<svg…>'` or image URL | shows the picture instead of the map |

```js
// in HOME.locations (js/data/home.js)
plant: {
  name: 'The plant',
  x: 700, y: 160, w: 30, h: 30,          // hit box in map units (also a pathfinding obstacle)
  svg: bush(715, 175, 14),               // drawing from js/data/symbols.js, or your own SVG markup
  actions: ['waterPlant'],               // ids from js/data/actions.js
  desc: 'Still alive. Barely.',          // optional: panel subtitle + tooltip
},
```

Other optional fields: `icon` (name from `js/ui/icons.js`, drawn with the label
when there is no `svg`), `visible: s => …`, `closed: s => …` (shown but not
enterable, e.g. opening hours), `enterable: false` (tooltip only; can host
characters), and any presentational field may be a function of state (name,
desc, icon, actions, svg).

Then:
1. Make sure the hit box doesn't block a doorway or corridor (`npm run paths`
   tells you if something became unreachable).
2. If characters should stand there, it's now a valid routine target
   (`'home.plant'`) and dialog place (`at: 'home.plant'`).
3. `npm run validate`.

## 2. A new action

```js
// js/data/actions.js
waterPlant: {
  name: 'Water the plant',
  desc: 'It\'s been a while.',
  cost: 0,                               // parts of the day (0 allowed); fn(s) ok
  energy: 2,                             // optional; money: 10 for a price
  available: { notFlag: 'plantWatered' },// optional condition (docs/authoring.md)
  vfx: 'bath',                           // optional sound word (js/data/vfx.js)
  dialog: 'annaPlant',                   // optional dialog to start afterwards
  run: s => { s.flags.plantWatered = true; return 'The plant looks grateful. Possibly.'; },
},
```

List the id on one or more locations' `actions`. A log line is whatever `run`
returns. Add `miniscene: 'id'` to pop a picture bubble, `transition: { title }`
for big moments.

## 3. A new building on the town map

Two parts: a footprint on `town`, and (if you can go inside) an interior map.

**Footprint** — in `js/data/locations.js`, `MAPS.town.locations`:

```js
library: {
  name: 'Library',
  icon: 'book',                          // js/ui/icons.js — add the Lucide path there first if it's missing
  closed: afterDark,                     // opening hours helper at the top of the file
  x: 560, y: 320, w: 100, h: 60,
  map: 'library',                        // enterable: switches to that map
},
```

Keep it clear of the roads (`roads` are preferred by the pathfinder, houses
are obstacles). Characters' own homes use `svg: house(...)` + `enterable: false`.

**Interior** — new file `js/data/library.js`, registered in `MAPS`:

```js
import { interior } from './floorplan.js';
import { bookshelf, desk, chair, doormat } from './symbols.js';

const ROOMS = { hall: { name: 'Reading room', floor: 'M60 40 H740 V460 H60 Z', label: [72, 450] } };
const WALLS = [
  [60, 40, 740, 40], [60, 40, 60, 460], [740, 40, 740, 460],
  [60, 460, 380, 460, [1, 0]], [420, 460, 740, 460, [0, 1]],   // front door gap 380..420
];
export const LIBRARY = interior({
  name: 'Library',
  spawn: [400, 440],                     // just inside the front door
  rooms: ROOMS, walls: WALLS,
  windows: [[100, 37, 120, 6, 'down']],
  lights: [{ x: 400, y: 250, r: 160, kind: 'ceiling' }],
  decor: `<g class="decor">${bookshelf(80, 60, 300, 30)}</g>`,
  doors: { front: { name: 'Front door', hinge: [380, 460], closed: [420, 460], open: [380, 420], isOpen: false, exit: true } },
  locations: {
    desk: { name: 'Reading desk', x: 300, y: 200, w: 100, h: 60, svg: desk(300, 200, 100, 40, 'top'), actions: ['playGames'] },
  },
});
```

```js
// js/data/locations.js
import { LIBRARY } from './library.js';
export const MAPS = { home: HOME, office: OFFICE, cafe: CAFE, library: LIBRARY, town: { … } };
```

`interior()` fills parent `town`, 800×500, and empty lamps/windows/lights/decor.
Door gaps must sit on wall ends (the validator checks). Drawing rules, symbol
sizes, wall `ext` flags and the pathfinding constraints are in
`docs/floorplans.md`; `npm run render library` draws it so you can look.

Then: `npm run validate`, `npm run paths` (every location reachable from the
spawn, routine stand points exist), and if a character should go there, add
the place to their routine (`'library.desk'`).

## 4. A new character

1. Pictures: `img/characters/<id>/<outfit>/<expression>.png` (upper body,
   transparent). Start with `casual/neutral.png`.
2. Entry in `js/data/characters.js`:
   ```js
   ben: {
     ...character('Ben', 'Runs the library. Whispers even outside.', 'male_old_placeholder.png', { map: 'library', location: 'desk' }),
     ...variants('ben', ['casual'], ['neutral', 'happy'], { drawn: ['neutral'], aspect: 1160 / 1552, head: { x: 0.5, y: 0.25, h: 0.3 } }),
   },
   ```
   `head` is where the face is in the picture (fractions), used for the map
   pin / chat avatar crop. `known: true` if the player knows them from day one
   (their pin shows on other maps before you've met).
3. What they say: a dialog in `js/data/dialogs.js` and a rule in
   `js/data/talk.js` (`ben: [{ dialog: 'benHello' }]`) — "Talk to Ben" then
   appears wherever he stands.
4. Where they are when: `js/data/routines.js` (`ben: { default: { daily: true, slots: { morning: 'library.desk', night: 'away' } } }`).
5. Optional: a phone thread (`js/data/chats.js`), a job they employ you for
   (`js/data/jobs.js`), beats that react to meeting them (`character:met`).
6. `npm run validate` (checks the pictures exist, places, outfits, expressions).

## 5. A new conversation

Write it in `js/data/dialogs.js` in the script shorthand (lines, `choose`,
conditional blocks, `{voice:id}`), then hook it up one of three ways:
- situational: a rule in `js/data/talk.js` (`{ if: { at: 'cafe.table' }, dialog: 'maraTable' }`),
- from a thing: an action with `dialog: 'id'`,
- scripted: a `'dialog id'` step in a beat, cutscene or storyline stage.

Use `{name}` for the player, `{anna}` for character names. Write **direct speech** (full spoken sentences, not telegram fragments — `docs/anna-voice.md`, `tools/lib/writing-bible.mjs`). Anna's Inworld voice is Yuki (`docs/tooling.md`):
`npm run tts -- --voice Yuki --text "…" --match "…"`.

## 6. A story reaction or chain

A new arc gets its own file in `js/data/story/` (copy the shape of `story/work.js`), with its storyline, dialogs, chats, scenes, beats, tasks, actions and talk rules together; add it to `PARTS` in `story/index.js`.


- One-off reaction to an event: a beat in `js/data/beats.js`, or in the arc's file
  (`when: { event: 'location:entered', location: 'library' }`, `once: true`, `do: [...]`).
- A longer arc: the story file from the paragraph above. The stage shape is in `docs/authoring.md`. Simulate with `npm run story <id>`.
- A full scene with camera and transitions: `CUTSCENES` in that file (everyday scenes stay in `js/data/cutscenes.js`), started
  by `on: 'event'` or a `'cutscene id'` step.

## 7. Ship as a mod (instead of editing the base game)

When the content should be optional / redistributeable, follow [`docs/modding.md`](modding.md): create `mods/<id>/` with `mod.json`, `content/*.json`, optional `hooks.json` / `assets/` / `mod.js`, then `npm run validate:mod` and `npm run pack:mod`. Players install via Menu → Mods (desktop file or HTTPS URL on Android).

## 8. Checklist

- `npm run validate` — every id, place, picture and `{variable}` resolves.
- `npm run paths` — after any map or location change.
- `npm run check` — after code changes (syntax, import cycles, headless boot).
- `npm test` — before handing off something larger.
- Update `docs/systems.md` / `docs/authoring.md` / `docs/floorplans.md` if a
  data shape or convention changed. For mods, update `docs/modding.md`.
