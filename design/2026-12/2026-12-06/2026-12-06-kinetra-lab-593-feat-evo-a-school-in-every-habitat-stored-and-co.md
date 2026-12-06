# feat(evo): a school in every habitat, stored and compiled in

*Pull request [SMB-M87/Kinetra-Lab#593](https://github.com/SMB-M87/Kinetra-Lab/pull/593), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

#590 made the maze a school and measured it. #574 asks for a school in every habitat, with graduates that are *stored in the repository for a release and carried in its zip, so a start does not wait for a school and the report can name them*. The open world of the release (#575) is to be founded from them and the launcher is to report them (#577); neither can hold four schools at a start, which takes about ten minutes.

## Decisions

By the agent's free hand (#263).

| Decision | Why | Considered |
| --- | --- | --- |
| **Every habitat has a school held by the same course**: the classes of seeds 1 to 8, 900 s each, and the exam of #590 | One course makes the four schools comparable, and a new habitat's school is one more run of `--hold-school` | A course per habitat (a longer class in the open world, hunters in the maze): it would say more about each habitat and nothing could be compared; it is #592 |
| **The open world's class is the plain open world**, without settling | A graduate is a brain in a code. Know-how and diligence, which settling adds, are in no code (#562), so a class could not hand them on | Settling classes: what they teach is lost with the code |
| **The records are compiled into `kinetra_evo_logic`** from `labs/evo/schools/<habitat>.school` (`evo::stored_schools()`) | A program, the launcher and the tour then have the schools wherever they are started from, with nothing beside the executable to lose. The text files stay the source, so a change of a school reads as a diff | Files beside the executable, as i4sim's blueprints are bundled: every target that founds from graduates would need the copy step, and a moved executable loses them |
| **A test holds every habitat to having a school**, over `evo::habitats` | *A new habitat brings a school with it* is then checked, not remembered | — |
| **No test holds a stored school against today's rules** | Whether a release trains its graduates again when the rules change is an open question of #574, and #575 lets the open world carry on from brains of the release before. A test would decide it | A case that repeats one graduate's foraging trials and compares: cheap, and it would fail on every change of the meadow's rules |
| **`kinetra_evo_hold_schools`**, a target no build runs, holds the four schools again into the source tree | The way to renew them is then one command, and the same for every habitat | A script: it would have to find the build's program |
| **`kinetra_evo --stored-schools`** prints a row per school | What the launcher's report (#577) will show can be read and tested now | — |

## Test plan

| Claim | Check |
| --- | --- |
| Every habitat has a stored school of eight examined graduates of classes 1 to 8, held by the default course, whose graduates beat their pupils | `kinetra_evo:every habitat has a stored school…` |
| A school's exams add up | `kinetra_evo:the exams of a school add up to its totals` |
| The program reports the four schools and refuses other options with it | `kinetra_evo_arguments:stored-schools`, `:stored-schools-and-seed` |
| The stored records are what the program writes today | `kinetra_evo_hold_schools` on a Release build leaves the four files unchanged |

## What and why

Every habitat of Evo now has a school, and a program has them without holding one.

- **Three more records**: `labs/evo/schools/meadow.school`, `rift.school` and `open.school`, held as the maze's was in #590 (`kinetra_evo --habitat NAME --hold-school`).
- **Compiled in**: `labs/evo/CMakeLists.txt` writes the four texts into a source file of `kinetra_evo_logic`; `evo::stored_schools()` reads them once, `evo::stored_school(habitat)` gives one, and `evo::exam_totals()` adds a school's exams up. `evo::habitats` lists the habitats, and a case holds each of them to having a school.
- **`kinetra_evo --stored-schools`** prints a row per school, and the target **`kinetra_evo_hold_schools`** holds the four again into the source tree.
- **A fix found on the way**: `--hold-school` emptied the file it writes for as long as the school took. A build that ran meanwhile compiled in an empty school, which is how it showed. The record is now replaced only when the new one is whole.

What the four schools came to, measured on 2026-12-06 (pupils of all three labs' schools; eight classes of seeds 1 to 8 each):

| School | Duels won against their pupils | Food eaten in the trials | Their pupils ate | Generation of the graduates |
| --- | --- | --- | --- | --- |
| Meadow | 48 of 48 | 9,494 | 3,979 | 23 to 28 |
| Maze | 48 of 48 | 8,613 | 3,338 | 18 to 28 |
| Rift | 48 of 48 | 9,068 | 3,979 | 18 to 30 |
| Open world | 48 of 48 | 8,426 | 3,655 | 17 to 27 |

In every habitat a class makes a line that outlives the pupil it began as, on every seed. What the exam does not show, as #590 found for the maze and the meadow, is anything one habitat teaches and another does not; and all 32 graduates are of Demo's line. Those questions, with the issue's other open ones (hunters at school, training again at a release, imitating champions), are now #592, so this pull request closes #574: the schools exist, are stored and are carried, for #575 to found the open world from and #577 to report.

Closes #574

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` (warnings are errors): no warning. `ctest --preset dev -R '^kinetra_evo'`: 161 of 161 passed. The same suite on `release`: 161 of 161.
- **The stored records are what the program writes today**: `cmake --build build-release --target kinetra_evo_hold_schools` held the four schools again in 8 min 14 s and left `labs/evo/schools/` without a change (`git status`), on `main` at `364911e` with the Kinetra pointer it has.
- The fix: a school interrupted after three seconds left the record that was there byte for byte as it was (`timeout 3 kinetra_evo --habitat maze --hold-school` on a copy of `maze.school`).
- `./build-dev/kinetra_evo --stored-schools` prints the four rows of the table above.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 5 runs clean. `clang-format --dry-run -Werror` on the changed C++ files: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py --base origin/main`: clean.
- Not run locally: the `graphics` preset, which `main.cpp` calls for; the pull request's gate runs it.

## Review notes

- **The generated source** (`stored_school_texts.cpp`, in the build tree) holds each record as one raw string of about 5 kB. Configuring again when a record changes is arranged with `CMAKE_CONFIGURE_DEPENDS`.
- **The lists of habitats in `CMakeLists.txt`** (for the texts and for the target) repeat `evo::habitats`: a record too many fails the build by the array's size, and a record too few or in another order fails the case over the stored schools.
- **No test for the fix itself**: a program test would have to interrupt a run. The check above was done by hand.
- **The rift's pupils ate what the meadow's ate**, to the piece: a rift is a meadow until its gate breaks, and no pupil breaks it in a minute's trial.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
