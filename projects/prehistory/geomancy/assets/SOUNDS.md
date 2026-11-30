# Sounds (not copied)

These files from the local copy were left out to avoid duplication. Their original file dates are listed in `../PROVENANCE.md`.

- `0.wav`–`22.wav` are byte-identical to `projects/mantic-writer/assets/sounds/`. The sketch loads `./assets/<n>.wav`, so copy them back here to run it:

  ```sh
  cp projects/mantic-writer/assets/sounds/*.wav projects/prehistory/geomancy/assets/
  ```

- `grottoAudiosprite.ac3`, `.m4a`, `.mp3` and `.ogg` are byte-identical to *Didaktik Gama*'s `public/assets/sound/grottoAudiosprite.*` (first committed in `Didaktik-Gama@36eef3a`, 2023-12-31). `geomancy/sketch.js` does not use them. `grottoAudiosprite.json` is kept here.
