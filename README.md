# MGM-collections

An annotated collection of four game/software projects, each developed with a design journal, assembled for *Materializing Design* (Fall 2026).

This collection follows the Method for Design Materialization's commitment to **recoverability**: each project is included as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) pinned to a commit, so its full history — dead ends, reversions, and journal entries included — can be checked out and scrutinized.

## "Reading Fate and Character"

The selected repositories are all short interactive prototypes related to ideas of fortune telling, reading signs, fate and character. The development periods span 2024-2026 with the majority of work taking place in 2026.

## Projects

| Project | Path | Journal |
| --- | --- | --- |
| Phrenologist | `projects/phrenologist` | `Assets/Journal/` |
| Chiromancer | `projects/chiromancer` | `journal/` |
| mantic-writer | `projects/mantic-writer` | `journal/` |
| Cootie (game-a-week #7) | `projects/cootie` | `journal/` |
| *Prehistory* (geomancy, word, judge) | `projects/prehistory` | `PROVENANCE.md` (unversioned sketches, plain directories) |

## Layout

- `projects/` — submodules (independent repos, pinned to specific commits), plus `projects/prehistory/` for unversioned ancestor sketches copied in as plain directories
- `annotations/` — annotations citing journal entries and commit SHAs
- `analysis/` — scripts that extract journals and git logs; output in `analysis/data/`
- `viz/` — visualizers built on that data

## Getting it

```sh
git clone --recurse-submodules https://github.com/wysiwyggins/reading-fate-and-character.git
# or, in an existing clone:
git submodule update --init
```

A submodule is "pinned" because this repo records a specific commit SHA for each project rather than tracking a branch — cloning the collection always yields exactly the recorded state, even if the project's own repo has moved on. See [Pro Git: Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for a walkthrough and the [`gitsubmodules` reference](https://git-scm.com/docs/gitsubmodules) for details.

To advance a project's pin to the latest commit on its remote branch: `git submodule update --remote projects/<name>`, then commit in this repo. Each pin change is itself part of the record.

## References

- Method for Design Materialization — <https://materializing.design/mdm>
- Pro Git, "Git Tools – Submodules" — <https://git-scm.com/book/en/v2/Git-Tools-Submodules>
- `gitsubmodules` documentation — <https://git-scm.com/docs/gitsubmodules>
