---
Author: Wiley Wiggins
Date: 2026-11-30
Project: Reading Fate and Character
---

![Mantic Writer](../projects/mantic-writer/journal/images/IMG_6482.jpg)

# Mantic Writer: reading the archive against itself

This is the first attempt at a project analysis for the collection. It reads the design journal of [mantic-writer](../projects/mantic-writer) against its commit history, using the [Method for Design Materialization](https://materializing.design/mdm), and works through the questions set out in the [research intent](../analysis/README.md). I start with mantic-writer because it is the most recent project, the most fully journaled, and the one whose final entry already asks an analytic question: "how much the original concept of this survived in the 'let's just make it into an interaction that feels good' transformation" ([2026-11-29-party](../projects/mantic-writer/journal/2026-11-29-party.md)).

[The published MDM analyses](https://materializing.design/analyses) I used as examples are written by someone other than the designer. This one is a self-analysis, so the archivist, the designer and the analyst are the same person. MDM already treats archives as "a subjective form of data".

## Materials and method

**Corpus**

- 12 journal entries in `projects/mantic-writer/journal/`: one from 2024-07-19 (the *Didaktik Gama* studio notes) and eleven from 2026-11-11 to 2026-11-29, with 7 photographs.
- 34 commits on a single branch (`main`), `f471e8d` to `10720f9`. There are no other branches.
- The project README, which works as an operational record.
- The code itself, especially the initial commit (`mantic-writer@2f5d04f`), which preserves the sketch inherited from *Didaktik Gama*.
- **The prehistory** (detailed under "The Original Concept, in Layers"):
  - the public history of [Didaktik Gama](https://github.com/wysiwyggins/Didaktik-Gama), which isn't a collection project: the geomancy sketch, `judge.js` and the unused OSC/DMX light code
  - the unversioned sketches published at wileywiggins.com/p5/, now copied into [`projects/prehistory/`](../projects/prehistory/): [`word`](../projects/prehistory/word/PROVENANCE.md) (the sketch the 2024 studio notes embed), [`geomancy`](../projects/prehistory/geomancy/PROVENANCE.md) and [`judge`](../projects/prehistory/judge/PROVENANCE.md) (the direct source of mantic-writer's initial commit). These can be dated only by file modification times, which are weaker evidence than commits
  - ten Didaktik Gama blog posts (2019, 2024) tagged `didaktik`, copied from the Obsidian vault into [`projects/prehistory/journal/`](../projects/prehistory/journal/README.md), which serve as the prehistory's journal

**Procedure** (by hand, see "Method notes" at the end for what should become scripts)

1. Build a dual timeline of commits and journal entries, using `git log --stat` and commit timestamps.
2. Answer the five "how I work" questions from the intent statement.
3. Open-code each journal section and each commit message, then group the codes into themes.
4. Return to the topic questions: fate, character and the oracle impulse.

Commits are cited as `mantic-writer@sha` and journal entries by file, following [annotations/README.md](../annotations/README.md).

## Timeline

| Date | Commits (±lines, main files) | Journal | Event |
| --- | --- | --- | --- |
| 2019-10-24 | — | [Greek pattern poems](../projects/prehistory/journal/19-10-24-Greek_pattern_poems.md) | The Technopaegnia link I am referring to in 11-11 |
| 2024-04 -> 05 | DG `936b9aa` (04-27), `3fa47bd` (05-07): geomancy passes its figure on as the "judge", DG `b94cb70`, `fe28e18` (05-08 -> 10): OSC/DMX light code | — | *Prehistory in Didaktik Gama.* Light code never tested |
| 2024-04-25, 05-10 | — | [show essay drafts](../projects/prehistory/journal/2024-04-25.md) | The Libuše tileset named after a prophetess who lives with "the past below and the future above", glyphs as "symbols with intrinsic meanings" |
| 2024-06-15 | — | [studio notes 6-15-24](../projects/prehistory/journal/2024-06-15-studio-notes-6-15-24.md) | A "prophesy generator" that would connect to the geomancy sketch is planned and dropped before the show |
| 2024-07-01 | — | [studio notes 7-1-24](../projects/prehistory/journal/2024-07-01-studio-notes-7-1-24.md) | *Didaktik Gama* show opens. Anticipating that visitors "touch roughly" |
| 2024-07-19 | "word" sketch (website `/p5/word/`, unversioned, `sketch.js` saved 12:06) | [studio notes](../projects/mantic-writer/journal/2024-07-19-studio-notes.md) | Show has "just wrapped". Words on the grid, imagined in a room with tones and matching light |
| 2024-07-29 | DG `e0eb72c` "added ideogram generator, 'judge'" (+345 `judge.js`, +182 `nameGenerator.js`, word lists) | [1.3 beta version notes](../projects/prehistory/journal/2024-07-29-didaktik-gama-1.3-beta-version-notes.md) | Titles, glyph hover names and sound added |
| 2026-02-09 | Website `/p5/judge/` (unversioned): tarot, hexagram and zodiac word lists added | — | Never used |
| 2026-11-09 | Website `/p5/judge/`: `sketch.js` with the GPIO touch hook, resize handling, local `lib/` | — | Two days before the repo, byte-identical to `mantic-writer@2f5d04f:sketch.js` |
| 2026-11-11 | `f471e8d`, `2f5d04f` (+11,687: corpora, sounds, spritesheet, `sketch.js`, `nameGenerator.js`), `610e45e` | [mantic-writer](../projects/mantic-writer/journal/2026-11-11-mantic-writer.md) | Sketch imported from *Didaktik Gama*. "Struggling to find what it is about" |
| 11-12 | `d8ccecb` (journal only) | [sandbox](../projects/mantic-writer/journal/2026-11-12-sandbox.md) | TAG Sandbox workshop: chord input, saved cards, attract mode, Austin's Nano ESP32 |
| 11-14 | `b847962` (+1,249: firmware, `input.js`, `archive.js`, `tilemaps.js`, README +333) | [knob-tilemaps](../projects/mantic-writer/journal/2026-11-14-knob-tilemaps.md) | **Installation version.** Chord becomes seed, knob, chance button, save/attract, pre-made maps |
| 11-15–17 | — | — | Gap |
| 11-18 | `c5909dd`, `70d65db` (resize hotkey, keyring), `acf6959` (daily seed, `serve.py`), `ff30622` (+571: `boot.js`, `quicken.js`, README rewrite) | [building](../projects/mantic-writer/journal/2026-11-18-building.md) | Electronics shop, Foulab. Daily seed makes me want a clock |
| 11-19 | `0913056` (Pi performance), `083bad0`, `c2a19bd`, `5fd8188` | [props](../projects/mantic-writer/journal/2026-11-19-props.md) | Vintage-store props, against a single large conductive prop |
| 11-20 | `04db0d8` (+212: `planetaryHours.js`, touch indicators, attract mode disabled), `d5f4ac5` | [planetary-hours](../projects/mantic-writer/journal/2026-11-20-planetary-hours.md) | Clock moves into the UI |
| 11-21–22 | `04e5754` (1 s hold), `d692cc0`, `523b26c`, `2b161da` (images) | [physical-interface](../projects/mantic-writer/journal/2026-11-21-physical-interface.md) | Birch board, cardboard prototype, anxiety about tools |
| 11-23 | `84b8d9b` (skills word list, sprites) | [fabrication-and-juice](../projects/mantic-writer/journal/2026-11-23-fabrication-and-juice.md) | Acrylic panel. "Not theatrical enough", loader planned |
| 11-24 | `836a1e1` "Theatrical juice" (+398: `loader.js`, complementary tint), `897e959` | [testing](../projects/mantic-writer/journal/2026-11-24-testing.md) | Panel wired, two fingers and the pot dead |
| 11-25 | `98c746a` (pot test firmware), `141b621`, `eec8b24`, `d4f1bf4` | [repair](../projects/mantic-writer/journal/2026-11-25-repair.md) | Bad crimps, bad pot. "Done? Done!" Radio Snack site visit |
| 11-26 | `ef80d42` (hour seed, single-pad random, idle quickening), `5b0117b` (−610 refactor) | — | Last-second tweaks |
| 11-28 | `09ecd1f`, `7affb28`, `be944b2` (augury birds), `c101a43` (loader audio), last at 16:26 | — | **Party** (evening) |
| 11-29 | `8136b7c` (00:16), `10720f9` (11:29, images) | [party](../projects/mantic-writer/journal/2026-11-29-party.md) | Written just after midnight, extended "after sleeping on it" |

## Findings by research question

### 1. Silent commits

These are the commits with no nearby journal entry that names their features, roughly in order of how much they change the piece:

| Commit | Size (code) | What it did | Journal trace |
| --- | --- | --- | --- |
| `ff30622` "Added some easter eggs" | +282 `quicken.js`, +155 `boot.js`, +72 `sketch.js` | Boot screen and **quickening**: about 1 in 100 figures turn into a 30-second cellular automaton with a glitching title | One line added to the 11-18 entry a day later: "Added a bunch of easter eggs and a boot screen like Didaktik Gama's". "Quickening" appears in no journal entry, only in the README |
| `5b0117b` "tidying up" | +208 / −610 across 11 files | Refactor, removes `_probe.js` and the orphaned `p5.js` | None. Housekeeping, but the largest diff after the installation build |
| `ef80d42` "Last second tweaks" | +65 / −32 | The **hour joins the seed**, a single pad was meant to give an instant random figure (not tested before show, didn't work), quickening can fire when idle | None. The 11-20 entry adds the hour to the *display*. Making it part of the *seed* is a change to the fate model that was never written up |
| `70d65db` "tweaks" | +67 `sketch.js` | Tile-size hotkey for projectors, keyring flag | Cut *out* of the journal (see below) |
| `be944b2`, `7affb28`, `c101a43` | ~60 total, `loader.js` | Augury birds, "less goofy loader text", enveloped blips | None |

The silent work isn't random. It clusters in two places: the sketch's **temporal and fate machinery** (quickening, the hour seed, idle chance) and the **theatre of the loader** after it was first announced. The journal covers the physical struggle in detail. It barely mentions the parts of the code that most directly stage "fate".

One erasure is worth recording for recoverability. On 11-19, `mantic-writer@0913056` removed a line from the 11-18 entry: "One issue, the Rpi is asking to unlock the default keyring every time it opens chromium." The problem had been solved (`--password-store=basic`, `70d65db`), and the journal was edited to drop it, not to resolve it. The journal is being kept partly as a clean account, not a log. Git still holds the line.

### 2. Named vs. changed

`input.js`, `sketch.js` and `loader.js` churn a lot. Journals don't talk about:

- the knob's sticky zone boundaries
- the complementary tint of text against the background (`836a1e1`, in the commit message only)
- the knob slider's "opposites": the 11-23 entry proposes "gender icons", and the code (`input.js`) ends with five random pairs: FEMALE_SYMBOL/BOW_AND_ARROW, LAST_QUARTER_MOON/APOLLO, SALT/SULFUR, HYPHEN_MINUS/PLUS_SIGN, WATER/TORCH_ON_WALL. (I remember wanting it to be vaguer.) The 11-25 commit calls these "a couple more 'opposites' symbols", but they were somewhat reasoned out from alchemical symbols
- the loader's lines: CALCULATING SYNASTRY, CONSULTING THE EPHEMERIS, CASTING PROXY NATIVITY, GEOMANTIC SELF CHECK, TEMPTING FATE, AUGURY SIMULATION, ADJUSTING GENIUS LOCI, "A TALISMAN HAS BEEN DECIDED..." all of these were last second tweaks that I thought made it sound more serious

A blind spot is in the assets: `tarot_interpretations.json` (2,593 lines), `hexagrams.json` and `zodiac.json` came over in the initial commit, but I never actually used them (they were grabbed from Darius Kazemi's [Corpora Project](https://github.com/dariusk/corpora), which is often a starting place for me). The explicitly divinatory corpora are dormant passengers. The figure names come from adjectives, artifacts, monsters, metals, settings and occupations, wordstuff I use in a lot of projects, including *Dungeon Mode Kit*.

Attract mode shows a declared change in the other direction. On 11-20 the journal says "I am not going to bother with the saving signs and attract mode in this version", and `04db0d8` adds `ATTRACT_ENABLED = false`. Forgot to remove it from the README, because I assumed I might turn it back on for another version.

### 3. Kinds of journal entry

Coding each entry by its dominant voice gives an arc: **concept -> feedback -> specification -> materials -> anxiety -> evaluation**. The 2024 notes and 11-11 are conceptual, 11-12 is social, 11-14 is technical in a documentation voice (see Notes), 11-18 to 11-21 are material, and 11-29 is evaluative. The conceptual voice disappears between 11-12 and 11-23, the stretch with the most code. It comes back in the affective and ethical asides of 11-21 to 11-25 as *worry*, not as theory: "I feel like there is some additional twist that would make this really click" (11-24). The worry is about fit and audience, but also the project's conceptual uncertainty.

### 4. Questions asked vs. answered

| Question (entry) | Outcome |
| --- | --- |
| Introduce glyphs one at a time "as a form of writing, with the title on top a translation"? (11-11) | Lives on as the tile-by-tile placement in the sketch (which someone said should possibly be slower) |
| Bilaterally symmetrical arrangements, like Technopaegnia? (11-11) | Dropped silently. The reference goes back to a [2019 post](../projects/prehistory/journal/19-10-24-Greek_pattern_poems.md) tagged `didaktik`, the oldest item in the lineage |
| An unfamiliar input, "an arrangement of buttons on a rotary knob"? (11-11) | Answered by the Sandbox session (chord) and the build (knob + pads) |
| Are the Tiled pre-made maps "counter to the feel of the project"? (11-14) | Deferred ("maybe it's not worth worrying about"), never revisited. Still in the code |
| Material questions: solder on copper tape (11-18), what the ignition switch is for (11-18), router at the woodshop or Foulab (11-21) | Made moot by circumstance: bolts and cap nuts on reuse-centre acrylic cut with a hacksaw, the switch dropped with attract mode |
| A clock prop? (11-18) | Answered in software: planetary-hours UI (11-20), then hour in the seed (11-26, silent) |
| "Would people think to touch them?" (11-19) | Answered at the party: yes. "You touch it and it gives you a mystery phrase" |
| How to induce people to use the knob — gender icons? (11-23) | Implemented as random opposites, but the party results suggest losing the fragile knob |
| Long theatrical wait vs. repeated identical results? (11-23) | Settled partly in code: single-pad instant random (`ef80d42`) added but didn't work. No loader on quickening (`09ecd1f`). Reopened at the party: "holding the contacts down should have some kind of actually loading thermometer" |
| Is the random text and colour "enough"? (11-24) | Open. "Maybe that is enough and I should let this one be what it is" |
| Room light matching the screen (2024) | **Already written once, then forgotten.** In May 2024 Didaktik Gama got code to send sketch colours over OSC to a Pi meant to drive DMX lights (`Didaktik-Gama@fe28e18`), probably carried over from the Pi lighting control in my MFA project *Doors*. The Pi was never set up, so the code never ran. The projector "didn't give the effect I was hoping for", and on 11-29 DMX is proposed as if it were new (another reason to journal I guess!) |
| Sound (2024: "an accompanying tone or percussive sound") | Imagined in the notes, not in the "word" code. Added in `judge.js` ten days later. At the party "you couldn't hear the sound of the sketch … at all" |

Most physical and interaction questions are answered, usually by circumstance. The two conceptual ones, the 2024 room of colour and tone and the 11-24 question of what the project is *for*, stay open. The two features that carried the 2024 concept into the room, sound and coloured light, were the ones the party environment cancelled.

### 5. Rhythm and deadlines

- **An 18-day sprint in bursts.** Code peaks on 11-14 (the installation version, +1,249) and the evening of 11-18, then pauses for three days (11-15 to 11-17) after the biggest build. From 11-21 to 11-23 fabrication crowds out code, and the repo records the work only as photographs, which fits MDM's point that the archive must hold more than code.
- **Journals announce work ahead and then go quiet.** The loader is journaled on 11-23, the day before it exists. After "Done? Done!" (11-25), nine more commits touch code with no journal entry, the pattern the intent statement already flagged for Chiromancer and Phrenologist. Journaling is also retroactive: lines added to an earlier entry (`0913056`), a misdated entry renamed (`5fd8188`), the party entry written in two sittings.
- **Commit messages thin out toward the deadline:** "tweaks", "last second tweaks", "Last second tweaks", "tweaks", "tweaks".

## Themes

### Seeded figures

The idea here was that if you ever got the same arrangement of tiles twice, they would have the same name and background color. Even though the chances of this were slim, they meant that this was an internally consistent language of forms. This came in handy when I switched to the carnival-love-tester-machine style installation, where it was common to touch the same conductive points in the same hour, which gave consistent results (but was also counterproductively a little boring, the same problem I had with other sketches like Chiromancer.)

The seed is older than the project. The 2024 `judge.js` placed its glyphs at random but seeded the *name* from the finished arrangement (`Math.seedrandom(key)` on the tiles' positions, keys and flips), so a figure always had the same name. *Mantic Writer* keeps that step and then adds a second step in front, the body seeds the figure, and the figure seeds the name.

The decisive design move was made on 11-14: "Same chord, same seed, same figure. That makes the pads a kind of fixed lexicon instead of a slot machine." From then on the project keeps adding new *sources* to the seed, each a different kind of fate:

- the body (the chord, `b847962`)
- the knob (variation, `b847962`)
- the calendar (daily seed, `acf6959`)
- the planetary hour (`04db0d8` for display, `ef80d42` in the seed)
- chance itself (the random button, and quickening as a property "part of the seed")

The README now describes a figure's identity as `48.50.53~3@2026-11-18h4`: a chord, a variation, a planetary day and an hour.

The journal states the motivation once: the inputs should feel like "some kind of bodily contact, something that feels like it's measuring the character of the participant, there should also be a clock" (11-18). That is *fate and character* as an input specification: character through the hands, fate through the clock (a bad metaphor, since clock-time is something very different than Fate, but whatever.) In ["The Survival of the Antique"](2026-11-26-The-Survival-of-the-Antique.md) I wrote that "stats plus world state plus a seeded random number generator is a computable fate". mantic-writer builds that sentence literally, and it adds the twist that the world state is astrological time.

The pressure on this model came from the opposite side. The deterministic lexicon felt "a little less magic with less variaton" (11-14), because hands land in the same clusters. Each new seed source can be read as a way to restore the *feeling* of chance without giving up the fixed mapping. The project's real design problem was how much fate to allow before it reads as a slot machine, and how much character before it reads as a lookup table. Writing this now, I feel like conductive pins that are sensitive to pressure or heat somehow that add variation based on how hard you press would have solved this!

### Theatre as the Appearance of Calculation

![acrylic panel with contacts and knob](../projects/mantic-writer/journal/images/IMG_6437.jpg)

On 11-23 the journal decides the piece is "not theatrical enough to be entertaining at a party", after time playing with Rachel Simone Weil's NES ROM [*Electronic Sweet-N-Fun Fortune Teller*](https://partytimehexcellent.itch.io/electronic-sweet-n-fun-fortune-teller). The answer is a loader that measures the body: "the contacts are love testing or whatever, measuring the body/character… 'testing' words for a loading screen." `836a1e1` "Theatrical juice" builds it, and the silent commits of 11-28 keep elaborating it.

Benjamin, quoted in Friedlander, says the fortune-teller's technique can only "couple cards, planets, or whatever gives the appearance of calculation" (Friedlander 2024, 112). The loader does exactly that, deliberately decoupled from the real calculation: `loader.js` draws its lines with `crypto.getRandomValues` ("Not Math.random, which figure naming reseeds"), so the theatre is true randomness and the figure is strict determinism. The visitor sees the first and receives the second.

The party feedback showed issues with how I did theater. The gap between touching the contacts and the loading sequence "made it a little hard to understand", and the proposed fix is to put the theatre back *into* the touch: a thermometer, lights under the contacts that intensify while held. The theatre works when it reads as measurement, and fails when it reads as delay.

### Variation Against Legible Control

The knob is the clearest case of a feature added to solve a conceptual problem (same-y results) that the environment then removed. It was introduced on 11-14 "to shake this up a little". It was retrofitted with alchemical opposites on 11-23 to 11-25 "to induce them to use the knob". At the party "a small child or someone blaming a small child" popped it off, and "people twisted the knob and nothing happened". My verdict is "lose the knob and adjust the main interaction instead" (11-29). This is the second show where that happened ("As with the last show [*Doors*] where something had a potentiometer"). The repetition is itself a finding for the cross-project analysis. Past experience like Fantastic Arcade had already given the general lesson: "In an arcade space people are eager to touch, often touch roughly. Some people will have shallow attention and some people will have unexpectedly very deep attention and an experimental mindset" ([2024-07-01](../projects/prehistory/journal/2024-07-01-studio-notes-7-1-24.md)).

### The Original Concept, in Layers

The 11-29 entry asks the project's central question: "how much the original concept of this survived". It answers from memory: "The ORIGINAL concept wasn't even divination figures, it was 'words' created out of two dimensional writing with the tileset… Initially there wasn't a definition phrase, just an arrangement and a sound and a color, which was very meditative." The sketch is older than the repo, but its earlier layers survive in the prehistory sources, and read together they show the concept accumulating.

**0. Didaktik Gama (2024-04 -> 07).** Before any of these sketches, the material already had 'prophecy' as a theme. The tileset I made that all of them draw from is called *Libuše*, named after the Czech prophetess, who I had been using as a stand in for not fate exactly but the malleability of myth beyond the horizon of history in worldbuilding projects like nations and religions. In the Didaktik Gama show essay she "exists in a vertical simultaneity of time, with the past below and the future above", and the glyphs work "as letterforms that can be written in four directions or animated, and as symbols with intrinsic meanings" ([2024-04-25](../projects/prehistory/journal/2024-04-25.md), [2024-05-10](../projects/prehistory/journal/2024-05-10.md)). Didaktik Gama was first imagined as a fantasy console, an invented vintage computer built around a Raspberry Pi. That hardware never got built: the show ran as an Electron app on a PC, projected. Its first sketch was a [geomancy roller](https://wileywiggins.com/p5/geomancy/) whose result was passed on as the "judge" to other sketches, though by June I admitted it "didn't actually do much other than say what the last geomancy judge was" ([studio notes 6-6-24](../projects/prehistory/journal/2024-06-06-studio-notes-6-6-24.md)). On 2024-06-15 I planned and then dropped "a prophesy generator that would connect to the geomancy sketch at the beginning", so as not to add bugs before the opening ([studio notes 6-15-24](../projects/prehistory/journal/2024-06-15-studio-notes-6-15-24.md)). The writing-and-time idea of the 2024 notes grew from a body of work about prophecy, in which the glyphs' writing direction *was* a model of time.

**1. "word" (2024-07-19, website `/p5/word/`, outside version control).** File dates put `sketch.js` at 12:06 on the day of the studio notes (posted 11:13, "Here's a code sketch I did with building out these 'words'"). The whole sketch:

- a random pastel background
- glyphs tinted with its complement (`300 - red(baseColor)`…)
- 2 to 10 glyphs grown from the centre, each attached to a random free neighbour, each with a 50% chance of flipping
- a 10% chance of inverting the frame
- a new word on any key, click or touch

It has no title, no glyph names and no sound (`p5.sound` is loaded but never called). So the memory is right about this layer, except for sound: in 2024 sound belonged to the imagined room, not the code. The published post captioned the embedded sketch "*click for a new word*" ([7-19-24](../projects/prehistory/journal/2024-07-19-studio-notes-7-19-24.md), the repo copy lacks the line). "word" is the one layer in the lineage that left the prophetic frame out. Even so, the same post imagines the words "as divination runes or something". The complementary tint is the oldest surviving material decision. `mantic-writer@836a1e1` extended it to the lettering ("complimentary tinting from figure on other text") two years later.

**2. `judge.js` in Didaktik Gama (`Didaktik-Gama@e0eb72c`, 2024-07-29).** Ten days later the word sketch was added to Didaktik Gama as an "ideogram generator". As far as I remember it was never part of the 2024 show. I think I added it afterwards because I expected another showing, and the party may have been the first time anyone outside the studio saw it, though I can't be sure. The version notes call it "another divination sketch that makes randomized but seeded ideograms" ([2024-07-29](../projects/prehistory/journal/2024-07-29-didaktik-gama-1.3-beta-version-notes.md)): *another*, after geomancy. It is, in effect, the prophecy generator dropped on 06-15. It came with:

- `nameGenerator.js`, a Tracery grammar of titles ("The #monster# of #metal#", "#character# of the #metal# age") built from the dungeon word lists
- hover-to-name for each glyph
- one of 23 kalimba/drum samples played at a random rate

The file name matters. In [geomancy](https://en.wikipedia.org/wiki/Geomancy) the Judge is the figure that sums up the reading, and Didaktik Gama's geomancy sketch sends its final figure on under that name (`socket.emit('sendJudgeName', …)`, `Didaktik-Gama@3fa47bd`). `judge.js` never sends a judge name itself. It takes the *title* "judge", not the job. Calling the ideogram generator "judge" put it in Didaktik Gama's divinatory slot, where the 7-19 notes had already imagined the words as runes. I can see that ideas I'm not conscious of enough to write about are being carried from project to project.

**3. The website's `judge` folder (2026-02-09 -> 2026-11-09, `/p5/judge/`, outside version control).** A standalone copy of the judge sketch, sitting next to `word`. Its `sketch.js` (saved 2026-11-09 15:46) is byte-identical to the one `mantic-writer@2f5d04f` imports two days later. Compared with the 2024 `judge.js`, it has:

- dropped the socket connection and the "after 20 figures go to `patterns2.html`" hand-off
- gained a hook for "a touch on the GPIO panel" in an Electron build, plus resize handling and a matching page background
- the three unused divinatory word lists, all dated **2026-02-09**. Didaktik Gama never had them

The word lists show that, nine months before the party, I was already thinking of feeding the figures from explicitly divinatory sources, and then never wired them in. The Electron GPIO hook was for running the installation straight off a Raspberry Pi, a plan dropped once Austin loaned me his Nano (see Notes).

**4. mantic-writer (2026-11-11 -> 11-28).** Here the party context:

- *removes* the per-glyph names, on the Sandbox group's advice: "Knowing the individual glyph names distracts from the work your brain does to try to understand how they form the overarching concept" (11-12)
- makes the input meaningful (the chord as seed)
- adds theatre: the loader, the talisman, rare cellular automata animation glitch

So the answer to "how much survived" has two sides. The *word* layer survives almost intact as the figure itself: the typed-on adjacent tile additions, flips, inversion odds and complementary tint are all still in `sketch.js`. The *meditative room* (sound and light at the scale of the space) did not get realized. And the divination framing that the 11-29 entry blames on the party was there first. Memory tells the story of a pure concept compromised by context. The record shows a project about prophecy that had a brief moment of pure writing on 2024-07-19, which every later context (Didaktik Gama 1.3, the 2026 revision, the party) pulled back toward the oracle. mantic-writer extended that framing, but it didn't start it. "word" is the exception, not the origin. The 11-11 entry names the split in its own way: "it seems to come from an undefined fantasy world but uses characters from our world and has names written in english… (It's from a dungeon world!)"

### Making Away From Home

![cardboard prototype, nut caps arranged like fingertips](../projects/mantic-writer/journal/images/IMG_6430.jpg)

The physical form came from scarcity, and the journals say so directly:

- "I have a hand router back in Austin, and plenty of interesting junk that would have made for a better physical interface but I have to work with what I have here" (11-21)
- the Concordia woodshop needs a booked consultation
- the makerspace has no CNC or laser cutter
- Foulab access is uncertain

The designed object came from what was available: random home depot bolts, a board I didn't use, a cardboard mock-up of fingertips, then a sheet of white acrylic from the creative reuse centre, hacksawed and drilled, with cap nuts for contacts. I didn't achieve the imagined object, a "carnival love-tester style conductive switch", a "metal palm-print", a goblet surrounded by keys. Even so, the hand-shaped layout carried the character-measuring idea from the love-tester photo (`523b26c`) through to the final panel. On this project the material constraint did less damage to the concept than the social context did.

The affective record peaks here, "I am feeling anxious about this, and I wish I had anticipated having to build something" (11-21).

### Ambivalence Toward the Subject

Running under the whole project is an ethical and aesthetic hesitation about divination:

- "If I dug into the subject matter more I might be percieved [as] mocking other artists like Paloma, who invited me to do this and who is genuinely engaged with Tarot from a traditional spiritualist angle" (11-24)
- "my feelings about the divination aspect are still very conflicted" (11-29)
- "a baby toy for adults… which nowadays I suppose is another confrontation with the machine" (11-25)

The last phrase restates the working hypothesis in the intent statement: "an oracle stages a confrontation with a machine that seems to be *saying something*, even when it's done as a joke". It arrived first in a self-deprecating aside. The dormant tarot and hexagram corpora are the material form of this ambivalence, and since they date from February 2026 the hesitation is older than this project. The traditions are present in the repo but not read.

## Conclusion

Against the topic questions in the intent statement:

1. **What assumptions does the prototype put in the foreground?** That fate can be produced by *seeding*: a hand combined with a planetary hour and run through a deterministic procedure. mantic-writer makes the seed visible, nearly speakable, in a way games normally hide, yet visitors experienced only the theatre. They described "a mystery phrase", not a lexicon.
2. **Did my thinking move?** Within the project, from *writing* to *reading*, and from "what is it about?" (11-11) to "how much fate before it's a slot machine?" (11-14 onward). The 11-29 verdict, "a little bit mediocre at both the thing it no longer was and the thing it was trying to become", judges fit to context. The fate/character ideas went mostly unjournaled, and the theory in [*The Survival of the Antique*](2026-11-26-The-Survival-of-the-Antique.md) caught up with the build only near the end, on 11-26, two days before the party. Across the lineage some of it is circling: the colour-matched room light, the "touch roughly" lesson and the Technopaegnia reference were all in the 2019 and 2024 record, and none is cited back. An archive I don't reread can't stop me from rediscovering my own findings, which is the strongest argument here for MDM's recoverability.
3. **Why make an oracle?** The impulse is mine, not the party's: "word" became the *judge* within ten days, probably before anyone had seen it. An oracle is a form a stranger can approach without explanation ("You touch it and it gives you a mystery phrase"), which supports the hunch that it is the default *legible* form for generative text in public. The journals' discomfort suggests the legibility costs something.

## What carries forward

- **Fate sources** (carry-forward question 2). mantic-writer already has a working vocabulary of chord, variation, daily, hourly (planetary), random and quickening, with a readable seed format. `planetaryHours.js` and the seed string are directly reusable in Dungeon Mode Kit, which could show a "planetary hour" the way this sketch shows it in the corner.
- **`nameGenerator.js`** (carry-forward question 1). The grammar is dungeon-native already (monsters, metals, settings, occupations). The unused tarot, hexagram and zodiac corpora are a ready second grammar for a fortune-teller character creator in the *Ultima* lineage.
- **Interaction lessons for other projects** (carry-forward question 3):
  - Two shows now argue against an unprotected potentiometer.
  - Feedback should be continuous with touch (a thermometer, lights), not a separate loading sequence.
  - The bystander interview ("what does it do?") worked as a playtest method and should be reused.
- **If mantic-writer is shown again:** drop the knob, make holding the contacts drive the loader, start the colour light from the old DMX code (`Didaktik-Gama@fe28e18`, *Doors*) instead of from scratch, reconsider whether to show the hour and day all the time instead of on the hour.

## Method notes for the collection pass

Doing this by hand showed which steps could become scripts in `analysis/`:

1. **Timeline join.** Commits (SHA, timestamp, files, ±lines) next to journal entries, including commits that edit *earlier* entries (retroactive journaling turned out to be informative).
2. **Silent-commit weighting.** Code lines per commit, with flags for commits that touch only journal/images or only README.
3. **Named vs. changed.** Identifiers and asset files cross-checked against journal text. A simple grep for each corpus file name found the unused tarot data. That check should be run on every project.
4. **Journal diffs.** Lines *removed* from journals (`git log -p -- journal/`) should be extracted. The deleted keyring line was only found this way.
5. **Lineage outside the repo.** A project's first commit is not its beginning. For each project, check whether the initial commit imports code from elsewhere (here: `Didaktik-Gama` geomancy -> `p5/word` -> `Didaktik-Gama@e0eb72c` -> `p5/judge` -> `mantic-writer@2f5d04f`) and diff the layers. Also look for the journal of each earlier layer where it lived outside the repo (here, blog posts later moved to Obsidian). Finding and dating the ancestors can't be scripted, but diffing the initial commit against known ancestors can be.

## Notes and Questions

- The 11-14 entry was written in the same commit as 333 README lines and is close to them in register ("Cmd/Ctrl-S saves the figure on screen…"). That entry is more documentation than reflection, and it should be weighted differently.
- Should the intent statement add a "journal erasures" question next to "silent commits"? (here's a place where objectivity comes into question, if I erased something, I generally don't want to restore it.)
- Was the word/judge sketch ever shown in public before the party? I remember it as added after the 2024 show for a later showing, but nothing in the record confirms whether that showing happened. If it didn't, the party was its first presentation, and "every later context" that pulled it toward the oracle had no audience until then.
- Dead ends: hexagram and zodiac word lists were sparked by an idea but discarded without comment in February 2026? The Electron GPIO build of 2026-11-09 was for when I was planning on running everything off a raspberry pi without an attached arduino but scrapped when Austin loaned me his nano.

## References

Benjamin, Walter. 1978. "Fate and Character." In *Reflections: Essays, Aphorisms, Autobiographical Writings*, edited by Peter Demetz, translated by Edmund Jephcott. New York, Schocken Books.

Friedlander, Eli. 2024. *Walter Benjamin and the Idea of Natural History*. Cultural Memory in the Present. Stanford, CA, Stanford University Press.

Kazemi, Darius. *Corpora*. <https://github.com/dariusk/corpora>.

Method for Design Materialization. <https://materializing.design/mdm>. Published analyses, <https://materializing.design/analyses>.

Weil, Rachel Simone. 2013. *Electronic Sweet-N-Fun Fortune Teller*. NES ROM. <https://partytimehexcellent.itch.io/electronic-sweet-n-fun-fortune-teller>.

Wiggins, Wiley. 2024. *Didaktik Gama*. <https://github.com/wysiwyggins/Didaktik-Gama>.

Wiggins, Wiley. 2026. "The Survival of the Antique." Reading Fate and Character journal, 2026-11-26. [`journal/2026-11-26-The-Survival-of-the-Antique.md`](2026-11-26-The-Survival-of-the-Antique.md).
