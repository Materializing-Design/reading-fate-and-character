# Research Intent: Reading Fate and Character

## Statement

This collection holds four short interactive prototypes I made between 2024 and 2026: *Chiromancer*, *Phrenologist*, *mantic-writer*, and *Cootie*. Each one stages an act of reading signs, such as a palm, a skull, a set of characters, or a folded paper fortune teller. I made them to look into how ideas of **fate** and **character** end up in cultural artifacts like games, usually without anyone examining them. Building working sketches pushed my reading research forward and made me face, and question, my own assumptions about these subjects.

With this analysis I want to do two things. First, find out what I learned about fate and character by making these prototypes, and whether my thinking actually moved. Second, use the Method for Design Materialization to examine *how* I learned it, by reading each project's journal against its commit history. A third, practical aim is to find patterns worth carrying forward into future work and back into the prototypes, which can still be revised.

## Motivation

### Divination as a form of software art

A number of my friends and acquaintances have made interactive artwork that recreates divination rituals or draws on them. Some take their cue from the pop-culture versions of those rituals: horoscopes, personality quizzes, carnival love testers, telephone psychic lines. Rachel Simone Weil's *Electronic Sweet-N-Fun Fortune Teller* (2013) and *Tender Mystic Hotline* (2018) are examples. Playing them, I noticed that what keeps me playing is the feeling of poking at a system to see what it will produce. Divination systems are in some ways close to contemporary programmatic writing, so the two already fit together. I see an awareness of this in the work of Everest Pipkin and Allison Parrish, both of whom I consider mentors. What does it mean to tell the future, clearly within the bounds of a game or toy, when no one is under the illusion that the fortune will come true?

### Oracles built on LLMs

Over the last two years I came across two very similar tech-art projects that use LLMs to recreate coffee-ground fortune telling, each drawn from the artists' own culture:

- *Բաժակ Նայող* ([One Who Looks at the Cup](https://humanities.ucla.edu/news/danny-snelson-custom-artificial-intelligence-mass-moca/)) by Mashinka Firunts Hakopian and Danny Snelson (my *Soccerthon 88* collaborator and former advisor) runs on a local model. Local models are usually described as having less environmental impact than ongoing use of a commercial chatbot. A locally fine-tuned model still starts from a base model whose training used a lot of resources, though.
- *ምርቃት (mirik'at)* "[Blessings Generator](https://stalwart-crostata-661bd6.netlify.app)" by the late Betelhem Makonnen, Mayet, and Mihret Kebede uses LLM output where conventional code could probably have produced the same result.

After helping Betelhem build a newer version of the Blessings Generator website, I kept wondering what motivated both projects and what meanings they produce. That led to the question underneath this collection:

> **What does it mean that some people's first impulse in making software art is to make an oracle?**

My working hunch is that an oracle stages a confrontation with a machine that seems to be *saying something*, even when it's done as a joke. This is intermingled with the the distorting influence of a moneyed power that pushes technological determinism as an implicit reality, which funds and promotes culture in an effort to absorb and defang its critiques.

### Fate and character in dungeon games

These prototypes are also the first section of a long-term project researching early computer role-playing games and other games with "dungeon" themes. In CRPGs, fate and character are built into the mechanics. Character creation turns a person into quantified attributes, 'random' number generation stands in for chance, games deal with risk and uncertainty using deterministic math that is occluded. I grouped these elements as a first area of study and paired the two terms after Walter Benjamin's essay "Fate and Character" (1919). This essay deals with metaphysics and mythology rather than make ontological statements about whether the future can be predicted. [...]
In my experiments I don't want to make value judgments about fortune telling games, but I do want to understand what persistent themes and creative impulses are going unexamined when the computer is treated as an oracle.

## Research questions

**On the topic**

1. What assumptions about fate and character do games and digital toys carry with them, and what happens when a prototype puts those assumptions in the foreground?
2. Did my ideas about fate and character change over the course of making these four prototypes? I move between serious and humorous takes on the subject, and I'm not sure whether I progressed conceptually or just circled.
3. Why do artists (myself included) keep making oracles? How do other artists who have worked with this theme understand their own impulse?

**On how I work** (read through the MDM materials)

1. **Silent commits.** Which commits have no nearby journal entry that mentions their files or features? Weight them by diff size.
2. **Named vs. changed.** Which of the most-churned files do the journals never mention? These are blind spots.
3. **Kinds of journal entry.** How do entries divide into technical (how), conceptual (why), reflexive, and other voices, and how does that mix shift over a project?
4. **Questions asked vs. answered.** For each question a journal raises, was it answered later, settled silently in code, or dropped?
5. **Rhythm and deadlines.** What does the cadence of commits and journal entries look like: bursts, gaps, batch journaling, thinning near deadlines?

**On what carries forward**

1. **Text generation assets.** Could some version of `nameGenerator.js` go into Dungeon Mode Kit? *Ultima IV* and *V* begin with fortune-teller-led character creation, where tarot cards go along with morality tests. I riffed on this for the character creator in [Grotto](https://gitlab.com/grotto/grotto). Ultima also uses moon phases to time the gathering of reagents, while dungeon games usually don't track time underground at all.
2. **Seeding and time as "fate sources".** Pure RNG, a randomize button, a daily seed, and planetary hours can all be treated as different sources of fate. Could designers choose a fate source for battle outcomes beyond RNG plus item and skill modifiers? (computer datetime is routinely used as part of RNG, could that be made visible in a game the way I show the "planetary time" in Mantic Writer?)
3. **Lessons across projects.** Could something learned on one prototype improve the others?

## Materials

- **Four prototypes**, each included as a pinned git submodule so its full history can be recovered (see the [collection README](../README.md)), with a design journal for each.
- **Interviews** with other artists who have made work on this theme, starting with Rachel Simone Weil (`interviews/`). These test my reading of my own work against how others understand theirs (as time allows.)
- **The collection's own journal** (`journal/`), which records how this analysis was put together.

## Approach

Following MDM's commitment to recoverability, the analysis treats each project's journal as the account of higher-order design reasoning and the commits as the trail of material changes, then reads the two against each other.

- `data/journals.json`: date, text, questions, citations, and mentions of files or features
- `data/commits.json`: SHA, date, message, files, lines added/removed, and flags for journal-only or README-only commits
- Joined outputs: silent commits, churn vs. mentions, and possibly data visualization like a timeline for `viz/`

## Starting observations

- **The journals carry the narrative, not the commits.** Commit messages are mostly opaque ("tweak(s)", "bootstrapping, no version", "Update README.md"). My usual habit is a version number as the commit title with "Added / Changed / Fixed" bullets underneath. On prototypes without versions I floundered, and I should have used commit messages more deliberately.
- **Work keeps going after the reflection.** Chiromancer's reflection is dated 10-14, but tweak commits continue to 11-07. Phrenologist's journal ends 11-02 while code changes continue to 11-07. README edits cluster at the end.
- **Randomness vs. meaningful mapping** comes up as a topic in every project. A decision between a purely random result or one that is influenced by input, how to make the relationship visible without giving the player total control over output & what that means.
- **Novel input comes up repeatedly:** a slider on a palm line, a punchable head, a rotary knob and finger contacts, a one-button fortune teller.
- **Little branching.** I usually branch on big game projects, but these prototypes went mostly straight ahead on `main`. I need to check whether I branched at all.

This intent may shift as the analysis goes on. Changes to it will be recorded in the collection journal.

---

Possible scripts in this folder would read `projects/*` (journals and `git log`) and write to `data/`.
