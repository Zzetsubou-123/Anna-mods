# Authoring cheat-sheet

How to write dialogs, chats, beats, cutscenes, routines and tasks. All of this compiles to the runtime shapes in `docs/systems.md`; the compiler is `js/author.js`. Run `node tools/validate.mjs` after editing — it checks every reference and compiles every script.

## Shorthands used everywhere

| thing | write | meaning |
|---|---|---|
| place | `'home.sofa'`, `'town'`, `'away'` | map + location; `away` = not on any map |
| part of day | `early`, `morning`, `noon`, `afternoon`, `evening`, `night` (or 0–5) | |
| line | `'anna(laughing): Text.'`, `'you: Text.'`, `'Text.'` | speaker(expression): text; no prefix = the default speaker |
| voiced line | `'anna: Morning. {voice:goodMorning}'` or `{ text, voice: 'goodMorning' }` | plays the recording from `js/data/voice.js` when a dialog line is shown. Chat scripts ignore it. A trailing `{voice:id}` also works inside a `text: s => …` function (stripped at show time). Choice `text` may be a function too. |
| flag change | `{ set: 'metAnna' }`, `{ set: { likes: '+1', mood: 'bad' } }` | `+n`/`-n` increment numbers |
| condition | `{ job: 'cafe', flag: 'x', slot: 'evening' }` or `s => …` | all keys must hold |

**Condition keys**: `flag`, `notFlag` (name or list) · `job` (`'cafe'`, `true` = any, `false` = none) · `day`, `money`, `energy`, `food` (`3`, `'>=3'`, `'<10'`) · `item` (`'condomsSmall'` = have one, or `{ condomsNormal: '>=2' }`) · `weather` (`'rain'` or list) · `slot` (name or list) · `at` (`'home.sofa'` or `'home'`) · `map` · `with` (character standing where you are) · `task` (done) / `taskOpen` · `beat` (fired) · `cutscene` (played) · `chat` (thread exists) · `not: {…}` or `not: [{…}, {…}]` (every entry must fail) · `any: [{…}]` · `fn: s => …` · `storyline: 'id'` (arc running) · `stage: 'id.stage'` · `storyDone: 'id' | 'id.stage'` · `is: 'name'` (named conditions, `js/data/conditions.js`) · `rel: { compulsion: '>=2' }` (`relationship.js`) · `confine: true` (held in place during a date) · `topic: 'id'` (the single most-recent talk topic, `flags.talkTopic` — e.g. `caught`, `gambling`). Never write two `not:` keys on one object — the second overwrites the first; use `not: […]` or `not: { any: […] }` instead.

**Text variables** (`js/text.js`, filled wherever text is shown): `{name}` the player's name (set in the main menu, default Charly), `{anna}` her name (same menu, default Anna), `{guest}` her date's name (same menu, default Marcus; shows as Someone until `bullRevealed`), any other character id → their name, `{day}`, `{money}`, `{flag:x}`, `{item:condomsSmall}` (how many you hold). Work in dialog and chat lines, bubbles, log lines, notices, transitions, action names, task and storyline text. Write `{anna}` / `{guest}` instead of the literal name. `npm run validate` rejects unknown `{…}`.

## Dialogs — `js/data/dialogs.js`

```js
annaSofa: { with: 'anna', script: [
  'Hey. You\'re in front of the TV.',                 // Anna (default speaker)
  { choose: [
    ['The dishes are still in the sink.', 'They\'re soaking.',
      { choose: [
        [{ text: 'Two days now.', set: { annaAnnoyed: '+1' } }, 'anna(annoyed): Don\'t make the face.'],
        [{ text: 'Fine, I\'ll do them.', set: { annaOwesYou: '+1' } }, 'anna(laughing): You are a saint.'],
      ]}],
    ['What are you watching?', 'Something with boats.'],
    [{ text: 'Are you hiring?', if: { job: false } }, 'Always.', { end: true }],
    ['Sorry.'],                                        // reply with no follow-up
  ]},
  'Mm.',                                              // every branch rejoins here (unless { end: true })
]},
```

- **Situational lines**: `{ if: { flag: 'trashFull' }, then: ['anna(annoyed): The bin is doing a thing.'] }` shows a block only when the condition holds; a single line can carry `if` too (`{ text: '…', if: {…} }`); `text` may be a function of state (`{ text: s => s.stats.food ? 'Chop something.' : 'Nothing to cook.' }`). Prefer a `choose` after the block (it then attaches to whichever line was shown last, including every sibling/`roll` variant nested inside an outer `{ if }`); a `choose` inside an `if` is fine too — skipped blocks still continue to whatever follows.
- A `choose` attaches to the line before it. Each branch is `[reply, ...follow-up items]`; the reply can be an object with `if`, `set`, `run`, `story`.
- `story: 'wedding'` on a reply (or on the dialog / chat, which marks every reply) bookmarks that option while the arc is running. `starts: 'netorase'` bookmarks an action or reply that can open an arc, until that arc begins. Hovering the icon shows the arc's title. A reply that sets a flag the current stage is waiting on is marked the same way, with no `story` field. Hidden while that arc is on hold.
- Branches **rejoin** at the next item after the `choose`; `{ end: true }` inside a branch stops the dialog there instead. The same marker inside a sibling `{ if, then }` refusal still lets later `if` blocks run when that refusal is skipped (the shown path stops; the skip path continues).
- `{ run: s => … }` / `{ set }` as an item applies when the *next* line is shown. A bare `{ run }` immediately before sibling `{ if, then }` roll variants also fires once when the first sibling's condition is tested (so `fn: s => s.flags.roll === N` sees the new roll). An always-shown bridge line before the variants still works and is clearer when the run should be visible in the transcript.
- Start one: an action with `dialog: 'id'`, a step `'dialog id'`, or inline in a step: `'anna(laughing): One line.'` / `{ dialog: ['…', '…'] }`.
- Expressions in `anna(laughing)` must exist for that character (`characters.js` variants). A face with no picture for the outfit she is wearing shows neutral.

## Who says what where — `js/data/talk.js`

"Talk to X" appears automatically wherever X is standing; the first rule whose `if` holds picks the dialog (keep an unconditional fallback last):

```js
anna: [
  { if: { at: 'home.kitchen' }, dialog: 'annaKitchen', desc: 'She has a knife. In a cooking way.' },
  { if: { slot: ['evening', 'night'] }, dialog: 'annaEvening', cost: 1 },
  { dialog: 'annaSofa' },
],
```

Fields: `if`, `dialog`, `cost` (parts of day, default 0), `energy`, `name`, `desc`, `story` (bookmark the button while that arc is running), `only` (true = hide ALSO and location actions; the panel shows just this button). For one-off conversations that aren't "talk to", use an action with `dialog:` or a beat.


`ALSO` in `js/data/talk.js` lists actions offered wherever a character stands, next to "Talk to …" (each still filtered by its own `available`). Story parts append their own (`hotwife.js` adds `confessFantasy`, `askDate` and `askMaraDate` for Anna; the base list has `dateAnna`, `sleepWith`, `giveFlowers`, and `giveLingerie` on Anna, and `inviteMara` on Mara). Couple outings: `js/data/outings.js` (walk / café / dinner are cards; beach is the interactive map on clear days; once `hasBaby`, dinner / park drop — postpartum keeps `babyWalk`, café with the pram, and clear-day beach). Mara hangouts use `MARA_OUTINGS` in the same file (dinner card; beach map with Mara and Anna both in bikini, gated on `flags.annaBeach` after a couple beach date).

## Chats — `js/data/chats.js`

Same format with `thread` instead of `with`. Lines are the character's messages, `you:` lines are yours, `choose` replies are yours. Image message: `{ image: svgOrUrl, text }` (a path is shown as a photo; a string starting with `<` is inline markup; saved to the gallery once per path). Voice memo: `{ audio: 'memoMissYou', text }` — `audio` is a `VOICE` id or file path; the bubble is playable and the clip is saved to the gallery (once per audio id). `{ text, pause: ms }` waits that long before the message: quiet, then a short typing indicator. Chat scripts still ignore trailing `{voice:id}` (dialog-style auto-play); use `audio` for memos. Start: `'chat id'`, `'chat id open'`, `'chat id modal'` (phone opens and locks until the script ends).

**Group chats:** use a free `thread` id (not a character), plus `title` and `participants: ['anna', 'mara']`. Prefix every line with a speaker (`anna:`, `mara:`, `you:`). The phone shows stacked avatars, the title in the list/header, and a name label on each bubble. Example: Hotwife `girls` thread (`girlsUnlock`, `girlsAfterMara`, …) after the first Mara home date.

## Beats — `js/data/beats.js` (event reactions & chains)

```js
firstTrash: {
  when: { event: 'chore:trash' },                         // event + payload filters
  if: { notFlag: 'trashPraised' },                        // optional condition
  once: true,                                             // or `after: 'otherBeat'`
  do: ['anna(laughing): Oh. You actually took it out.'],
},
maraCheckIn: {                                            // (illustrative)
  when: { event: 'cutscene:end', cutscene: 'intro' },
  once: true,
  delay: { days: 1, slot: 'morning' },                    // run `do` later
  do: ['chat maraAfterShift open'],
},
frontDoorAtNight: { when: { event: 'door:open', door: 'home.front' }, if: { slot: 'night' }, cancel: true, do: ['notify It is late.'] },
```

`when` filters compare keys to the event payload (`door`/`location` take `map.id`, `slot` takes a name; others equal-compare, e.g. `dialog: 'maraIntro'`, `id: 'buyFood'`, `day: 2`). `cancel: true` vetoes a before-event. `queue: true` defers `do` to the scene queue (`priority`, optional `sceneIf` for the ready-check — defaults to `if` — and `drop` to remove a waiting beat). Chains: `after`, flags (`do: ['flag x']` + `if: { flag: 'x' }`), or `delay`. Event names: header of `js/events.js`.

## Steps (beats `do`, cutscene `steps`)

```
'anna -> home.sofa'          walk (waits)        'anna => home.sofa'   place instantly
'you -> 240,200'             the player walks     'you => 240,200'      place the player
'anna -> 215,140'            walk to a free spot on the current map (she then "stands" there, no location)
'door home.bedroom close'    set a door open|close silently (no door events, so no beats fire)
'room living dark'           setRoomDark: 'dark' | 'lit' | 'auto' (clear the override)
'routines pause'             hold everyone's routine during a scene
'routines resume'            unpause and catch up to the slot that waited
'routines release'           unpause without catching up; everyone stays until the next part of the day
'anna says Coming.'          speech bubble above her pin (fades after ~3.5 s); 'anna says [slot] Coming.' held — see Durations
'you says I could sneak…'    same, above the player pin (ids `you` / `player`)
'anna says Morning. {voice:goodMorning}'   voiced bubble; 'voice goodMorning' plays audio by itself
'outfit anna casual'         'expression anna laughing'   outfit id is the picture folder; hyphens are fine (`wedding-dress`)
'anna(laughing): Hi.'        one-line dialog     'dialog id'           { dialog: [lines] }
'chat id [open|modal]'       'task id'           'routine anna dayOff' 'cutscene id'
'camera bed 1.8 900'         target zoom ms      'camera reset'        target: player | character | location | x,y
'wait 300'  'log …'  'notify …'  'sfx name'  'flag name[=value]'  'item condomsSmall +3'  'emit event:name'
'offscreen firstDate at sofa'   timed through-the-wall cues (data/offscreen.js), at a target
'confine Stay put.'  'release'  hold Charly in place / let him go (blocks doors via a beat)
'vfx cooking at anna'        sound word + random sound, at a character / location / door / x,y (default: player)
'miniscene cooking at anna 3000'   picture bubble (`js/data/miniscenes.js`, 4:3 unless `aspect`) at the same targets, optional ms
'miniscene "Anna folds laundry." at anna'   placeholder bubble with just that text (no entry needed)
'miniscene cooking at anna move'   the trailing token is ms or a hold keyword — see Durations
'macroscene chastityCheck' / 'macroscene clear'   full-height left dialog backdrop (`js/data/macroscenes.js`)
{ transition: { story: true, title, text: [...], tone } }   { scene: { image, cast } } / { scene: null }
{ transition: { kind: 'preface', tone, pages: [{ layout: 'image', image, title, text }, { layout: 'cast', people: [{ who: 'you'|'anna', line }] }, { layout: 'secret', title, text }, { layout: 'day', title, text, note, done }] } }
{ player: { map, location, x, y } }   { run: s => … }   { character: 'anna', walkTo: {...}, await: false }
```

## Storylines — `js/data/story/` (long arcs, branching)

The block below is the shape. The shipped arcs are `story/work.js` (`job`), `story/marriage.js` (`wedding`), `story/hotwife.js` (`netorase`), `story/chastity.js` (`chastity`) and `story/debt.js` (`debt`); write a new one the same way and add it to `PARTS` in `story/index.js`. Do not copy their scenes into these docs.

```js
wedding: {
  title: 'The question',
  on: { event: 'task:done', task: 'findJob' },   // or start it with a 'story wedding' step
  start: 'ring',
  stages: {
    ring:     { title: 'A ring', tasks: ['saveForRing'], log: '…',
                progress: s => ({ label: 'Ring fund', value: Math.min(s.stats.money, 250), goal: 250 }),
                next: [{ if: { task: 'saveForRing' }, stage: 'proposal' }] },
    proposal: { title: 'Ask her', enter: ['flag annaNotYet=false', 'notify …'],
                next: [{ if: { flag: 'annaSaidYes' }, stage: 'planning' }, { if: { flag: 'annaNotYet' }, stage: 'patience' }] },
    patience: { title: 'Not yet', next: [{ if: { flag: 'annaReady' }, stage: 'proposal' },   // loop back
                                         { days: '>=7', stage: 'drifted' }] },                                   // timeout
    drifted:  { title: 'Drifted', end: true, log: '…' },
    planning: { title: 'Plans', tasks: ['saveForWedding'], enter: ['chat maraWedding'], scene: ['anna says [slot] …'],
                next: [{ if: { task: 'saveForWedding', flag: 'weddingSet' }, stage: 'eve' }] },
    eve:      { title: 'Tomorrow', next: [{ days: '>=1', stage: 'day' }] },
    day:      { title: 'The wedding', end: true, scene: ['cutscene weddingDay'] },
    …
  },
}
```

- A stage runs `enter` steps at once (light things: flags, tasks, chats, bubbles) and `scene` steps through the scene queue (one scene per part of the day, so arcs don't talk over each other; `priority` lower = first). The entry finishes — event, tasks, `enter` steps, queued scene — before the next rule is applied, so a cascade emits in path order. A stage scene is dropped from the queue once that stage is no longer current.
- `next` is tried top to bottom; the first rule whose `if` holds (and whose `days` — days spent in this stage — matches) wins. Loops and timeouts are just rules. `end: true` ends the arc there.
- Gate content on the arc: conditions `stage: 'wedding.proposal'`, `storyline: 'wedding'`, `storyDone: 'wedding.day'` work in actions (`available`), dialogs, beats, talk rules. The example's `propose` action is listed on the sofa and in the park and shows only at that stage with Anna present; the dialog's outcome sets the flag the stage branches on.
- `sceneIf: {…}` on a stage makes its scene wait until the condition holds (e.g. `{ is: 'bothHome', slot: ['afternoon','evening'] }`).
- `holds: ['otherArc']` on a stage pauses that arc while the stage is current: it doesn't advance, its queued scenes wait, and its `stage:` conditions are false (so gated actions and talk rules disappear). Early `netorase` stages hold `wedding` this way.
- Repeated tests belong in `js/data/conditions.js` as named conditions, used as `{ is: 'dateReady' }` (or a list = all). Unknown names fail validation.
- When several stages share plumbing (one beat, one scene shape), drive it from a small per-stage table in that story file (see `HOTEL` and `hotelNight()` in `story/hotwife.js`) rather than copying beats per stage.
- `open: true` on a stage = an intentional plateau (the arc waits there for future content; the validator won't call it stuck).
- `log` may be a function of state; `progress(s)` draws a bar on the arc's card in the tasks menu (Journal), which also shows the stages reached so far — return `{ label, value, goal, money? }` (`money: true` prefixes `$` on the numbers; omit it for counts like shifts). Storylines and stages have a `title` only — keep titles plain about what the arc is ("Marriage", "Work").
- `hint` is a short "what now" line, shown in the journal and as a quiet line under the place name. A string (`'Talk to Mara about your pay.'`) is the thing to do; once the next rule's condition already holds and only its `days` is left, that line is replaced with a wait ("until tomorrow", "a couple of days", "N more days") — a stage that is only a day gate needs no `hint` at all. A function `s => text` is shown as written (use it when the next step changes, e.g. ask her / she needs a day / you're short for the room); return `''` to fall through to the wait line. Not shown while the arc is on hold, or during a dialog or cutscene.
- `leads: [{ when: {…}, text }]` lists optional avenues on the stage, drawn under the hint as an "Untried" list (journal and side panel). Each entry shows while `when` holds — usually "not tried yet", the condition flipping once the player did the thing (keep a sticky flag for it). Omit `when` to always show; `text` is a string or fn(s). Use these on plateau (`open: true` or slow) stages so the player can see what's still to discover instead of the same hint looping; keep the arc-advancing action in `hint` and put everything else here.
- `bookmark: ['work', 'talk:mara']` marks those side-panel buttons with a bookmark while the stage is current. Hovering the icon shows the arc's title. Hidden while the arc is on hold, and while only a `days` gate is left. A button whose `available` — or the talk rule that produced it — names this stage (including through a named condition) is marked the same way, so a stage-gated action like `propose` needs no list. An action or talk rule may also set `story: 'id'` (or a list) to mark the button whenever that arc is running and the button is showing, or `starts: 'id'` to mark it only until the arc begins.
- Steps: `'story wedding'` starts an arc, `'story wedding planning'` enters a stage. Beats can play through the same queue with `queue: true`.
- Check with `npm run story wedding --graph` and simulate branches with `npm run story wedding --pick last`.

## Cutscenes — `js/data/cutscenes.js`

Any object step can carry `if: {…}` and is skipped unless it holds, e.g. `{ if: { notFlag: 'confronted' }, dialog: 'annaConfront' }` (so a scene doesn't repeat a talk the player already had).

Pacing: put a `'wait 400'`–`'wait 900'` after a camera move and before a dialog, and after a sound like a door, so beats land. `'time evening'` only moves forward (it advances the clock, firing `slot:change`); asking for an earlier part of the day does nothing. Prefer `'anna -> place'` (a visible walk) over `=>` (jump cut) when the player is watching.

`{ on: 'game:start', once: true, steps: [...] }` — same steps; input is blocked while it plays; camera and scene reset at the end. Trigger from a beat with `'cutscene id'`.

## Routines — `js/data/routines.js`

```js
anna: { default: { daily: true, slots: {
  early:     { at: 'home.sofa', outfit: 'casual' },
  morning:   { at: 'away', outfit: 'casual', say: 'Off to work.' },   // say: speech bubble as they set off
  afternoon: { at: 'home.kitchen', vfx: 'cooking', miniscene: { id: 'cooking', duration: 'move' } },   // vfx: sound word, miniscene: picture bubble on arrival (held until she moves on)
  night:     { at: 'home.bed', instant: true },                       // instant: no walking, just there
  afternoon: { steps: [{ at: 'home.kitchen', wait: 4000 }, 'home.sofa'], loop: false },
  evening:   'home.sofa',
}}, dayOff: { daily: false, slots: { morning: 'town.park' } } },
```

Missing slot = no change. `daily: false` plays one day then returns to `default`. Switch with `'routine anna dayOff'`. On a sequence, `wait` (default 3s) is how long they stay after arriving; the walk there does not count.

## Tasks — `js/data/tasks.js`

```js
trash: { title, desc, source: 'anna', on: 'chore:trash', repeat: true, done: { notFlag: 'trashFull' } },
cook:  { title, desc, on: { event: 'action:performed', id: 'buyFood' }, done: { fn: s => s.flags.mealsCooked >= 1 }, reward: s => 'log line' },
```

## Actions — `js/data/actions.js`

`{ name, desc, cost, money?, energy?, available: {condition}, run: s => 'log line', dialog?, transition?, vfx? }`, then list the id on a location.

## Voiced lines — `js/data/voice.js`

`goodMorning: 'audio/voiced-lines/good-morning.mp3'` — then end any text with `{voice:goodMorning}`: dialog lines, `says` steps, quoted mini-scene text; or set `voice` on a line object, a `say`/`miniscene` object, or a mini-scene entry (`cooking: { image, voice: 'sizzle' }`). A `{voice}` suffix in a chat script is stripped and not played. A file path works in place of an id for one-offs. One recording plays at a time, the next cuts it, the sound toggle mutes it, and a dialog ending stops it. Generic emotion placeholders: `fHey` / `fLaugh` / `fReally` / … (Ashley, other women) and `mHey` / `mHmm` / `mMorning` / … (Dennis, other men) in `js/data/voice.js`; Anna has her own `anna*` set. `npm run voice` prints the recording script (`--missing` for what's still to record, `--all` for every line). `npm run tts -- --voice Ashley --text "…" --match "…"` generates a line with Inworld TTS and inserts the `{voice:id}` suffix wherever the match text occurs (`docs/tooling.md`). The suffix also works on routine `say` strings and on mini-scene placeholder text.

## Durations — `js/holds.js`

Speech bubbles and mini-scenes take a `duration`: a number of ms, or a keyword that holds them until something happens — `'slot'` (next part of the day), `'move'` (that character next moves or speaks), `'scene'` (the running cutscene or dialog ends), `'action'` (the player's next action). A mini-scene on `'scene'` fades out before a dialog step in that cutscene; the dialog waits until the picture is gone. A speech bubble on the same hold stays. Leaving the map ends everything. Where: the trailing token of the `miniscene` step, `[keyword]` after `says`, `duration` on a `{ character, say }` step, `{ text, duration }` / `{ id, duration }` for `say` / `miniscene` on routine entries and actions, `duration` on a mini-scene entry. A new mini-scene at the same target replaces a held one.

## Mini-scenes — `js/data/miniscenes.js`

`cooking: { image: 'img/miniscenes/….jpeg', duration?: 4000, width?: 120, aspect?: 4/3, dy?: 0, animate?: 'bob' | 'zoom' | { type, period?: ms } }` — a small picture inside a speech bubble, cover-cropped to the bubble. `aspect` is width/height (default 4:3); set it when the picture is not 4:3, or the crop cuts the subject. `dy` is map units added after the bubble is placed (positive moves it down). `bob` shifts it up and down (scaled up so the move stays inside the frame); `zoom` pulses it larger and back. `period` is the half-cycle in ms (default 640). `tv: { text: '…' }` is a placeholder that shows the text (larger, italic) in the same bubble until there's a picture pointing at a character, location, door or point. Use via the step `'miniscene cooking at anna [ms]'`, `miniscene: 'cooking'` on a routine entry (shown on arrival) or on an action (shown at the location). The validator checks that the image file exists.

## Macro-scenes — `js/data/macroscenes.js`

`chastityCheck: { image: 'img/macroscenes/….png', aspect?: width/height }` — a full-height picture on the left of the stage over a darkened game, as a backdrop for dialog. `aspect` sets how far right the frame reaches (height × aspect; capped at the stage width). Step `'macroscene chastityCheck'` before a dialog, `'macroscene clear'` (or `{ macroscene: null }`) after. Cleared automatically when a cutscene ends. Story parts may export `MACROSCENES` (hotwife: `joinCaged0`–`2` and alt `joinCaged2_0`–`2` for locked join nights — first join always original, later 50/50; `caughtSpying` behind `annaCaughtPeekingDate`).

## Keyhole peeks — `js/data/keyholes.js`

`dateBedroom: { name, hint, image | fn(s), shot?, catchable?, riskPerSec?, photoRisk?, catchAt? }` — full-screen peek with a movable keyhole mask (`js/ui/keyhole.js`). Open with `emit('keyhole:open', { id })` from an action (after `set()` — use `queueMicrotask`). Optional `shot` is a Camera app id; catchable peeks emit `keyhole:caught` for a story cutscene. Home-date bedroom peek is not catchable mid-look (end-of-date catch if still outside the study); bath peek is; beach stall / debt office are not. Art: `img/keyholes/keyhole_bath.png`, `keyhole_sex_1_{condom,raw}.png`, `keyhole_sex_2.png`, `keyhole_press_{condom,raw}.png` (male date peeks pick sex_1, sex_2, or press at random), `mara_anna_1.png` / `mara_anna_2.png` (Mara nights), `beach_stall_{condom,raw}.png` (`beachStall`), `casino.png` (`debtOffice`).

## Sound words — `js/data/vfx.js`

`cooking: { text: ['sizzle', 'chop chop'], sounds: ['sizzle', 'chop'], size? }` — a comic-font word popping up on the map, with one of `sounds` (names from `js/sfx.js`) played at random; `sounds: []` for a silent word. Add a vector shape above the word, or instead of it: `icon: 'bed'` (any name from `js/ui/icons.js`) or `shape: '<path …/>'` (outline, viewBox 0 0 24 24) / `shape: { svg, filled: true }` (solid). Shapes get the same white halo + ink treatment automatically, whatever colours the markup has — e.g. `heart: { shape: { svg: HEART, filled: true }, sounds: [] }`, `sleep: { shape: ZZZ }`. Use via `vfx: 'cooking'` on an action (shown at the location), `vfx` on a routine entry (shown when the character arrives), or the step `'vfx cooking at anna'`. Doors and lamps make theirs automatically.

## Characters — `js/data/characters.js`

`character(name, desc, imageFile, start, head?)` + `variants(id, outfits, expressions)`; pictures under `img/characters/<id>/<outfit>/<expression>.png`. `known: true` = the player knows them from the start. Otherwise their pin stays off other maps and off `enterable: false` spots (someone else's house on town) until you meet them (any dialog or chat, or `meet(id)`). On a map you share they still appear at places you can walk into, so you can meet them.

## Places that are only places

A location with `enterable: false` (e.g. another character's house, drawn with `svg: house(...)`) shows a tooltip and can host characters in routines, but can't be clicked or entered. Unmet characters there do not get a pin.
