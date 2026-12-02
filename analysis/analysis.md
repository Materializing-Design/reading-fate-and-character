# Research Intent: Reading Fate and Character

## Statement

This collection holds four short interactive prototypes I made between 2024 and 2026: *Chiromancer*, *Phrenologist*, *mantic-writer*, and *Cootie*. I made them to look into how ideas of **fate** and **character** end up in cultural artifacts like games. Building working sketches pushed my reading research forward and made me consider my own assumptions about these subjects.

This repository is intended as a workspace to practice the [Method for Materializaing Design](https://materializing.design), and is part of MDM related coursework done in Fall of 2026 at Concordia University.

## Motivation

### Divination as a form of software art

The fortune telling as a parlor game has its origins in the 19th century preoccupation with spiritualism and the re-enchantment of the modern world. Its survival in digital games carries with it associations with the computer as both a symbol of the future and as a machine of prediction. I've noticed an increasing number of tech-related art projects that deal with these themes with differing levels of self-consiousness.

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
6. **Lessons across projects.** Could something learned on one prototype improve the others?

## Materials

- **Four prototypes**, each included as a pinned git submodule so its full history can be recovered (see the [collection README](../README.md)), with a design journal for each.
- **Interviews** *I'd like to add interviews with other developers, but I need to check first for ethics clearance to include them in this project.*
- **The collection's own journal** (`journal/`), which records how this analysis was put together.

## Approach

Following MDM's commitment to recoverability, the analysis treats each project's journal as the account of higher-order design reasoning and the commits as the trail of material changes, then reads the two against each other.

- `data/journals.json`: date, text, questions, citations, and mentions of files or features
- `data/commits.json`: SHA, date, message, files, lines added/removed, and flags for journal-only or README-only commits
- Joined outputs: silent commits, churn vs. mentions, and possibly data visualization like a timeline for `viz/`, Possible scripts in this folder would read `projects/*` (journals and `git log`) and write to `data/`.
 *check first for existing scripts and visualizers*

This intent may shift as the analysis goes on. Changes to it will be recorded in the collection journal.
