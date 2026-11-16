# MDM Collection

An annotated collection of four game/software projects, each developed with a design journal, assembled for *Materializing Design* (Fall 2026).

Unlike a conventional portfolio (a curated showcase of finished successes), this collection follows the Method for Design Materialization's commitment to **recoverability**: each project is included as a git submodule pinned to an exact commit, so its full history — dead ends, reversions, and journal entries included — can be checked out and scrutinized.

## Projects

| Project | Path | Journal |
|---|---|---|
| Phrenologist | `projects/phrenologist` | `Assets/Journal/` |
| Chiromancer | `projects/chiromancer` | `journal/` |
| mantic-writer | `projects/mantic-writer` | `journal/` |
| Cootie (game-a-week #7) | `projects/cootie` | `journal/` |

## Layout

- `projects/` — submodules (independent repos, pinned to specific commits)
- `annotations/` — annotations citing journal entries and commit SHAs
- `analysis/` — scripts that extract journals and git logs; output in `analysis/data/`
- `viz/` — visualizers built on that data

## Getting it

```sh
git clone --recurse-submodules https://github.com/wysiwyggins/mdm-collection.git
# or, in an existing clone:
git submodule update --init
```

To advance a project's pin: `git -C projects/<name> pull`, then commit in this repo. Each pin change is itself part of the record.

## References

- Method for Design Materialization — <https://materializing.design/mdm>
- Gaver, W. & Bowers, J. (2012). Annotated Portfolios. *interactions* 19(4).
