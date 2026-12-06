# feat(evo): the open world of the release is founded by the schools' graduates

*Pull request [SMB-M87/Kinetra-Lab#595](https://github.com/SMB-M87/Kinetra-Lab/pull/595), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

The open world of a release is to be *the combination of everything that was learned up to this release* (#575), with *a tribe per school, so a viewer can tell by color where a line was trained* (#574). Until now the launcher's OPEN WORLD was founded anew at every start from the pupils of the three labs' schools on the launcher's random seed: nothing of Evo's own schools was in it, and no two people saw the same world. Since #593 every habitat has a stored school whose graduates are compiled in. This pull request founds the first world of the release from them. Storing the world so that the next release carries on from it is the next step of #575 and not in here.

## Decisions

By the agent's free hand (#263), on #575's open questions.

| Decision | Why | Considered |
| --- | --- | --- |
| **A world of graduates has a founder per graduate and a tribe per school**: the school's place among the habitats (0 the meadow's, 1 the maze's, 2 the rift's, 3 the open world's) | A tribe is what the window colors and the census counts, so a viewer and a measurement both tell the schools apart | The tribe of the lab's school the line began in: all 32 graduates are of Demo's line, so the world would be of one color |
| **The founders come class by class, a school in turn** | A world makes its 48 creatures from its founders in turn: 32 founders in that order give twelve of each school, where school by school would give sixteen, sixteen, eight and eight | Raising the world's creatures to 64, two of each graduate: it changes how the world starts for the sake of an order |
| **The open world has one seed, `evo::open_world_seed`, and the launcher's OPEN WORLD takes it whatever the launcher's seed** | #575's question *which seed OPEN WORLD takes*. The world of a release is one world: the same for everyone who opens it, and, once it is stored, the same place in the release after | The launcher's seed when `--seed` is given: two kinds of OPEN WORLD under one name. `kinetra_evo --graduates --habitat open --settle --seed N` gives any other |
| **That seed is 4** | Of the seeds 1 to 12 it is the one on which the four tribes live together longest (measurement below). The choice is for the viewer; no seed keeps four tribes | Seed 1, for no reason but being first: two tribes are gone within ten minutes |
| **`--graduates` is an option of any run**, not a mode of its own | The world of the release is then a line of options like every other row of the launcher (`--graduates --habitat open --settle --seed 4`), and graduates can be measured in any habitat, with hunters or patches | `--release-world`: one word, and nothing else could be founded from graduates |
| **The census names its tribe columns by the schools of the run**: `demo`, `dotio`, `i4sim`, or with `--graduates` `meadow`, `maze`, `rift`, `open` | A fourth tribe needs a fourth column, and the three labs' names would be wrong for it | A column per tribe number: the census of every other run would change |
| **OPEN WORLD no longer waits for a school** | Its founders are compiled in; only the other rows' founders go to the labs' schools, at the first start of one of them | — |

## Test plan

| Claim | Check |
| --- | --- |
| A founder per graduate, a tribe per school, a school in turn; the release's schools give a world twelve creatures of each | `kinetra_evo:a world of graduates has a founder per graduate…` |
| `--graduates` holds no lab's school and counts per habitat's school; it is refused with `--school` | `kinetra_evo_arguments:graduates`, `:graduates-and-school` |
| Every other run's census is unchanged | the cases that match a census: `kinetra_evo_arguments:school-i4sim`, `:hunters`, `kinetra_evo_generations`, `kinetra_evo_duel`, `:tournament` |
| The launcher's OPEN WORLD is the open, settling world of the graduates on the world's seed, with four tribes of equal size; the other rows are as they were | `kinetra_graphics:Evo starts each launcher configuration with its schooled tribes and its selected settings` |
| What becomes of the four tribes | The measurement below |

## What and why

- **`evo::graduate_founders()`** and **`evo::open_world_seed`** in `evo/graduates.h`; **`kinetra_evo --graduates`**, with census columns named after the run's schools.
- **The launcher's OPEN WORLD** founds from them, on that seed, without a school.

**What becomes of the four tribes**, measured on 2026-12-06 with `kinetra_evo --graduates --habitat open --settle --seconds 1800` on the seeds 1 to 12. Living grazers of the meadow's, the maze's, the rift's and the open world's school:

| Seed | After 10 min | After 15 min | After 30 min |
| --- | --- | --- | --- |
| 1 | 69, 0, 0, 30 | 91, 0, 0, 3 | 101, 0, 0, 0 |
| 2 | 56, 59, 0, 0 | 14, 86, 0, 0 | 0, 99, 0, 0 |
| 3 | 79, 0, 23, 3 | 98, 0, 7, 0 | 73, 0, 30, 0 |
| **4** | **51, 6, 29, 21** | **20, 0, 33, 44** | **0, 0, 48, 70** |
| 5 | 9, 90, 1, 0 | 0, 112, 0, 0 | 0, 114, 0, 0 |
| 6 | 0, 71, 2, 32 | 0, 89, 0, 21 | 0, 85, 0, 0 |
| 7 | 20, 64, 0, 18 | 57, 42, 0, 0 | 58, 46, 0, 0 |
| 8 | 108, 1, 0, 0 | 113, 0, 0, 0 | 102, 0, 0, 0 |
| 9 | 70, 0, 1, 26 | 101, 0, 0, 10 | 117, 0, 0, 0 |
| 10 | 67, 3, 23, 0 | 77, 0, 15, 0 | 118, 0, 0, 0 |
| 11 | 0, 40, 17, 50 | 0, 30, 25, 51 | 0, 103, 0, 3 |
| 12 | 8, 0, 0, 90 | 18, 0, 0, 86 | 0, 0, 0, 106 |

**The schools do not share a world for long.** After half an hour one tribe has the world on eight seeds of twelve, and two share it on four. Which school's tribe is the largest differs with the seed (the meadow's on six, the maze's on four, the open world's on two), which is #590's finding once more: the schools' graduates are level, so the seed decides. For *a tribe per school* to last in the open world, something has to let lines live side by side; that is an open point in the README and a question for the rest of #575, because a stored world that carries on from this one would soon be of one or two schools.

Part of #575

## Verification

- `ctest --preset dev -R '^kinetra_evo|^kinetra_menu:|^kinetra_launcher:'` after `cmake --build --preset dev` of their targets (warnings are errors, none): 181 of 181 passed.
- `ctest --preset graphics -R '^kinetra_graphics:Evo starts|kinetra_evo_graphics|kinetra_smoke:evo|kinetra_smoke:launcher'`: 20 of 20 passed; the launcher's whole graphics suite (`kinetra_graphics|kinetra_smoke:launcher`) passed too.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 5 runs clean. `clang-format --dry-run -Werror` on the changed C++ files: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py --base origin/main`: clean.
- The tour does not visit the open world (`tools/capture` names neither the row nor the habitat), so no scripted chapter changes.

## Review notes

- **OPEN WORLD looks different from this pull request on**: four tribes in four colors instead of three, and the same world at every start. RESTART in the debug menu still goes to the next seed.
- **The seed was chosen on runs without a window.** In the window the camera reveals terrain too, so the world a viewer sees can part from the measured one; the measurement says what to expect, not what frame shows it.
- **Not in here**: storing the world (the brains, the camps, know-how and diligence) and founding the next release from it, and the launcher's tabs (#577), which will name the tribes' schools; the window shows them as T0 to T3 for now.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
