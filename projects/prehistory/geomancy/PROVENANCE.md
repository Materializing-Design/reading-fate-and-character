# Provenance: geomancy

- **Source:** a local copy of my website's `/p5/geomancy/` directory (published at wileywiggins.com/p5/geomancy/), copied 2026-11-29. `.DS_Store` excluded.
- **Version control:** none for this copy. The sketch it comes from *is* versioned: *Didaktik Gama*'s `public/scripts/geomancy.js`, first committed as "full geomancy sketch" (`Didaktik-Gama@92dc4ab`, 2024-04-26).
- **What it is:** a standalone web version of that sketch, the "Geomancy sketch" mentioned in the 2024-07-19 studio notes. A random geomantic chart is cast from true/false values, drawn in Libuše tiles over `geomancy_stage.png` with oscillator tones, and its final figure is named from the sixteen geomantic figures (*Via*, *Cauda Draconis*, … *Populus*).
- **Difference from Didaktik Gama** (compared with `Didaktik-Gama@e0eb72c`, 40 changed lines): the socket.io connection is removed, along with the `sendJudgeName` hand-off that made the final figure the console's "judge", and the 12-second return to `home.html` is commented out. Any key reloads, instead of the console's navigation keys. Sound paths are flattened to `assets/`.
- **Dates:** every file except `sketch.js` carries the same timestamp (2024-07-06 23:38), so they were copied in bulk from Didaktik Gama. `sketch.js` was last saved on 2024-07-22, three days after the "word" sketch and in the same days that the `judge` word lists are dated.
- `p5.js` here *is* the p5 library (v1.9.4), unlike in `word/` and `judge/`. `index.html` loads p5 from a CDN anyway.
- **Sounds removed from this copy** (see `assets/SOUNDS.md`): the `.wav` files are byte-identical to mantic-writer's, and the four `grottoAudiosprite` audio files are byte-identical to *Didaktik Gama*'s (`36eef3a`). They are still listed in the dates table below.

## Original file dates

| Modified | Bytes | File |
| --- | --- | --- |
| 2024-07-06 23:38:14 | 774662 | `assets/0.wav` |
| 2024-07-06 23:38:14 | 728886 | `assets/1.wav` |
| 2024-07-06 23:38:14 | 820206 | `assets/10.wav` |
| 2024-07-06 23:38:12 | 131430 | `assets/11.wav` |
| 2024-07-06 23:38:14 | 463574 | `assets/12.wav` |
| 2024-07-06 23:38:14 | 793542 | `assets/13.wav` |
| 2024-07-06 23:38:14 | 689758 | `assets/14.wav` |
| 2024-07-06 23:38:14 | 1725072 | `assets/15.wav` |
| 2024-07-06 23:38:14 | 1838270 | `assets/16.wav` |
| 2024-07-06 23:38:14 | 524990 | `assets/17.wav` |
| 2024-07-06 23:38:14 | 787646 | `assets/18.wav` |
| 2024-07-06 23:38:14 | 1050302 | `assets/19.wav` |
| 2024-07-06 23:38:14 | 774662 | `assets/2.wav` |
| 2024-07-06 23:38:12 | 73848 | `assets/20.wav` |
| 2024-07-06 23:38:14 | 524990 | `assets/21.wav` |
| 2024-07-06 23:38:14 | 524990 | `assets/22.wav` |
| 2024-07-06 23:38:14 | 745494 | `assets/3.wav` |
| 2024-07-06 23:38:14 | 642550 | `assets/4.wav` |
| 2024-07-06 23:38:14 | 695678 | `assets/5.wav` |
| 2024-07-06 23:38:14 | 420078 | `assets/6.wav` |
| 2024-07-06 23:38:14 | 883280 | `assets/7.wav` |
| 2024-07-06 23:38:14 | 864622 | `assets/8.wav` |
| 2024-07-06 23:38:14 | 1180630 | `assets/9.wav` |
| 2024-07-06 23:38:14 | 2160012 | `assets/grottoAudiosprite.ac3` |
| 2024-07-06 23:38:12 | 1884 | `assets/grottoAudiosprite.json` |
| 2024-07-06 23:38:12 | 1420282 | `assets/grottoAudiosprite.m4a` |
| 2024-07-06 23:38:14 | 2305087 | `assets/grottoAudiosprite.mp3` |
| 2024-07-06 23:38:14 | 998540 | `assets/grottoAudiosprite.ogg` |
| 2024-07-06 23:38:14 | 87315 | `assets/images/geomancy_stage.png` |
| 2024-07-06 23:38:14 | 182010 | `assets/spritesheets/libuse40x30-cp437.png` |
| 2024-07-06 23:38:12 | 10112 | `assets/spritesheets/spriteData.json` |
| 2024-07-06 23:38:12 | 2390 | `globals.js` |
| 2024-07-06 23:38:12 | 457 | `index.html` |
| 2024-07-06 23:38:12 | 5112832 | `p5.js` |
| 2024-07-06 23:38:12 | 200064 | `p5.sound.min.js` |
| 2024-07-22 17:59:00 | 6228 | `sketch.js` |
| 2024-07-06 23:38:12 | 71 | `style.css` |
