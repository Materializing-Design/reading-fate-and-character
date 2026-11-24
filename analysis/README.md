# Analysis

## Design as Research

The collected projects, all by Wiley Wiggins (me) represent steps in a project to research ideas about character and fate as they fall implicit and often unexamined into cultural artifacts like games. Creating functioning interactive sketches served as a catalyst for both reading research and for clarifying and questioning my own predispositions to these subjects.

## Background

I have had a number of friends and aquaintences who made interactive artwork recreating, or drawing inspiration from, divination rituals. Or (in my friend Rachel Weil's case) inspired by the versions of these sorts of interactions that we might find in pop culture, i.e. horoscopes, personality quizzes, carnival 'love testers', telephone psychic readings. Playing Rachel's games *Electronic Sweet n' Fun* (2013) and *Tender Mystic Hotline* (2018), I find that what motivates play for me is the feeling of experimentally interacting with a system and seeing what reusults it provokes. Divination systems feel in some ways similar to contemporary programmatic ways of writing, so there's already a harmony there. There is an awareness of this I see in the work of say, Everest Pipkin or Allison Parrish, both of whom I consider mentors.

Over the last two years I noticed two very similar tech-art projects that both used LLM's to replicate coffee ground fortune telling rituals, each originating in the culture of the artist recreating it. One project, Բաժակ Նայող ([One Who Looks at the Cup](https://humanities.ucla.edu/news/danny-snelson-custom-artificial-intelligence-mass-moca/)) by Mashinka Firunts Hakopian and my Soccerthon 88 collaborator and former advisor Danny Snelson uses a local model, which is typically described as having less environmental impact than continued use of a commercial chatbot. While a local model is fine-tuned locally, it still works off of an initial model that is trained in a resource intensive process. Another similar project, the late Betelhem Makonnen, Mayet, & Mihret Kebede's ምርቃት (mirik’at) "[Blessings Generator](https://stalwart-crostata-661bd6.netlify.app)" uses LLM output where conventional code might have been able to produce the same result. After helping Betelhem with a newer version of the website for blessings generator, I was left wondering about the motivations and meanings produced from both of these projects.

After starting work on a long-term project researching early computer role-playing games and other games with "dungeon" themes, I clustered game elements related to fate and character as my first section of study. I paired "fate" and "character" after the name of a Walter Benjamin essay ...

## What to look for

### First impressions from a skim

- Commit messages are mostly opaque ("tweak(s)", "bootstrapping, no version", "Update README.md"). The journal does the narrating. I'm used to commit messages usually being a version number as a title and then the message as "Added" "Changed" "Fixed" bullets. I floundered a little bit on prototypes without versions and I should have been more thoughtful with their usage.
- Work keeps going after the reflection. Chiromancer's reflection is dated 10-14 and additional tweak commits run to 11-07. Phrenologist's journal ends 11-02 and code changes continue to 11-07. README edits cluster at the end.
- My doubt is about my own ability, not about the design (chiromancer, 09-14). "I failed to start out with a clearly defined, testable idea."
- Randomness versus meaningful mapping keeps coming back as a topic in every project.
- Novel input recurs: a slider on a palm line, a punchable head, a rotary-knob and finger-contacts, a one-button fortune teller.
- I Usually have branches for big game projects but these prototypes were mostly straight ahead on a main branch. Check for any times I did branch.

### How I work questions

1. **Silent commits.** Commits with no journal entry nearby that mentions their files or features, weighted by diff size.
2. **Named vs. changed.** The most-churned files that the journals never mention are blind spots.
3. **Kinds of journal entry.** Code entries as technical/how, conceptual/why, reflexive, or other voices, and track how the mix shifts over a project.
4. **Questions asked vs. answered.** Follow each journal question: answered later, settled silently in code, or dropped?
5. **Rhythm and deadlines.** Commit and journal cadence: bursts, gaps, batch journaling, thinning near deadlines.

### Patterns that could be reusable

 1. **Text generation assets.** I think that some version of the `nameGenerator.js` could go into Dungeon Mode Kit but I'm not sure how yet. Ultima IV and V started with fortune teller character creators where tarot cards accompanied morality tests (I did something vibing off this for the character creator in [Grotto](https://gitlab.com/grotto/grotto)). Ultima games also had moon phases etc as time to collect different reagents. Dungeon games usually don't track time underground. I'll have to think about it.
 2. **Seeding and time.** Pure RNG, the randomize button, daily seed, planetary hours as modes of one "fate source". It might be interesting to let designers pick fate sources for battle outcomes other than just RNG with item and skill mods. What if planetary time gave magic items bonuses
 3. **Inter project lessons.** Are there lessons learned on one prototype that could improve the others? These prototypes can still be updated and improved.

### The research topic

- Have my ideas about the topic cluster changed over the course of creating them? I slip in and out of serious and humerous thoughts on the subject and I'm not sure if I have conceptually progressed

### Data to extract

- `data/journals.json`: date, text, questions, citations, file/feature mentions
- `data/commits.json`: sha, date, message, files, +/-, journal-only / README-only flags
- Joined outputs: silent commits, churn vs. mentions, a timeline for `viz/`
- Done by hand: journal-entry coding (lens 3) and the pipeline table (lens 10)

---

Scripts that read `projects/*` (journals + `git log`) and write to `data/`.
