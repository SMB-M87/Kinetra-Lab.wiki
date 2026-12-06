# feat(evo): the maze is a school: classes, graduates and their exam

*Pull request [SMB-M87/Kinetra-Lab#590](https://github.com/SMB-M87/Kinetra-Lab/pull/590), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

Every habitat of Evo starts from the pupils of the three labs' schools, and nothing a habitat brings forth is used again. #574 makes Evo's own habitats schools, so that the open world of a release (#575) can be founded by what was trained in them and the launcher can report it (#577). A habitat has no teacher that a pupil could imitate, so what a school in a habitat *is* had to be designed, and what it is worth had to be measured before every habitat gets one.

This is the issue's first step: one habitat, the maze. A run without a window that ends by writing its graduates as codes, and a measurement on eight seeds of those graduates against the pupils they began as.

## Decisions

By the agent's free hand (#263); the issue's open questions are answered here or stay open points.

| Decision | Why | Considered |
| --- | --- | --- |
| **A class is one run of a habitat on one seed**, for 900 simulated seconds, founded as the habitat founds itself: by that seed's pupils of the labs' schools. A **school** is the classes of seeds 1 to 8 | It is the habitat as it already runs, so *a habitat still runs on a seed* and a new habitat brings a school without new code. 900 s is twenty to thirty generations in the maze. Eight seeds because a claim only holds across seeds (#263) | A longer class: more generations per graduate, and a school of eight would no longer be held in a few minutes |
| **One graduate per class**: the living grazer with the most children, the oldest of equals | A class's population is close kin, so a sample of it says the same thing several times; eight classes give eight independent lines. One graduate also pairs cleanly with one pupil: the founder of its tribe | A sample of the population: more codes, no more information. The best fed or the oldest: a moment's luck, where children are what evolution in the habitat itself rewards |
| **The exam is a duel and a foraging trial against the pupil the line began as**: on the seeds 101, 102 and 103, which no class ran on, a duel each way round (six duels of 600 s) and a foraging trial of 60 s for each of the two | The duel asks who takes the habitat when both live in it; the trial asks who finds more food alone, the measure the labs' schools already report. Both ways round, because the first duelist's place is not the second's | The issue's *census* of each alone: the food limits how many can live, so two censuses mostly show the habitat's capacity, not the brain |
| **Both are examined as their codes hold them** | A graduate travels as a code, which rounds its weights. The exam measures what will be founded from the record, not what lived in the class | Examining the living brain: a result the stored graduate might not repeat |
| **A school's record is a text file**, `evo-school 1`: the course, then a line per graduate with its class's seed, tribe, generation, children, exam and code. `labs/evo/schools/maze.school` is the maze's | The launcher's report (#577) and the open world (#575) read it without holding a school; a diff of it reads | The codes alone: the report would have to hold the exam again, two minutes at every start |
| **Grazers only** | A class is the plain habitat, and the pupil a graduate is measured against is a grazer's founder | Hunters at school: an open point, with its own question of what a hunter's exam is |
| **The duel and the foraging trial move into `kinetra_evo_logic`** (`evo/trials.h`), the graduate, the exam and the record next to them (`evo/graduates.h`); holding a school (`evo/school/habitat_school.h`) is in `kinetra_evo_school`, because a class is founded by the labs' pupils | The exam needs what `main.cpp` and a test each had a copy of. The logic library keeps depending on Kinetra only | — |

Open points that stay with #574: hunters at school, know-how (in no code, #562), whether a release trains its graduates again when the rules change, and imitating a habitat's champions.

## Test plan

| Claim | Check |
| --- | --- |
| The graduate is the living grazer with the most children, the oldest of equals, as its code holds it; none where no grazer lives | `kinetra_evo:the graduate of a class…`, `…only hunters live has no graduate` |
| An exam is six duels both ways round and three foraging trials each, and counts from zero | `kinetra_evo:an exam is six duels…`: a walker against a sitter wins six, the sitter loses six, and the food is the trials' own sum |
| A class runs its habitat from its founders, pairs the graduate with its own line's founder, and is the same class every time | `kinetra_evo:a class lives in its habitat…` |
| A school holds a class per seed from that seed's founders and reports each | `kinetra_evo:a habitat's school holds a class per seed…` |
| A record reads back as written, also with Windows line ends, and every refusal says why | `kinetra_evo:a school's record reads back…`, `…read_school refuses…` |
| The stored maze school reads | `kinetra_evo:the maze's school of the release reads…` |
| The program holds a school, writes the record, and a graduate in it duels; wrong arguments are refused | `kinetra_evo_arguments:hold-school`, `:classes-alone`, `:hold-school-and-hunters`, `:classes-zero` |
| The moved duel and trial behave as before | `kinetra_evo:…` cases of `trials_tests.cpp`, `kinetra_evo_duel`, `kinetra_evo_arguments:tournament` |
| What the maze's school is worth | The measurement below, by `kinetra_evo --habitat maze --hold-school` |

## What and why

The maze is now a school. `kinetra_evo --habitat maze --hold-school FILE` holds a class per seed, takes each class's graduate through its exam and writes the school's record; the maze's school of seeds 1 to 8 is stored as `labs/evo/schools/maze.school`, for the open world (#575) and the launcher's report (#577) to read.

- **Refactoring first, in commits of their own.** The duel and the foraging trial were in `main.cpp` and in a test; they are now `evo/trials.h` in the logic library, with their own cases. The habitats' names moved from `main.cpp` to `habitat_name()` and `habitat_named()`. The strict reading of a record's lines, which the stored generation had, is shared with the school's record through a private header.
- **The school**: `evo/graduates.h` (the course, the graduate, the exam, a class, the record) in `kinetra_evo_logic`, and `evo/school/habitat_school.h` (`hold_school()`) in `kinetra_evo_school`.
- **The program**: `--hold-school FILE`, with `--classes N` and `--exam-seconds N`. It prints a row per class as the class ends.

**What the maze's school is worth**, measured on 2026-12-06 (seeds 1 to 8, pupils of all three labs' schools, 2 min 16 s in a Release build):

| Class | Line | Generation | Children | Duels won of 6 | Food eaten in the trials | Its pupil ate |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Demo | 22 | 5 | 6 | 1,155 | 222 |
| 2 | Demo | 18 | 6 | 6 | 1,166 | 216 |
| 3 | Demo | 22 | 4 | 6 | 1,184 | 261 |
| 4 | Demo | 28 | 4 | 6 | 1,176 | 1,043 |
| 5 | Demo | 28 | 4 | 6 | 1,060 | 319 |
| 6 | Demo | 25 | 4 | 6 | 1,067 | 54 |
| 7 | Demo | 22 | 5 | 6 | 1,107 | 1,144 |
| 8 | Demo | 19 | 3 | 6 | 698 | 79 |

The graduates won **48 of 48 duels** against the pupils they began as and ate **8,613 pieces of food where those pupils ate 3,338** (three trials offer one creature's line 1,260 pieces). So a class in the maze makes a line that outlives its pupil on every seed.

**What it does not show.** The same school in the meadow gives the same kind of exam (48 of 48, and 9,494 pieces against 3,979). And when the maze's graduates duel the meadow's graduates of the same seed, both ways round on the exam's seeds, the maze's win 23 duels and the meadow's 25, *in the maze and in the meadow alike*: in each pair the same graduate wins in both habitats (six to none in seven pairs, five to one in the eighth). The measurement shows nothing that the maze teaches and the meadow does not. In every class of both habitats the line of Demo's pupil took the habitat, so a school's eight graduates are of one lab's school. Both are open points in the README and decide what the next step of #574 is, before every habitat's school gives the open world a tribe of its own.

Part of #574

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` (warnings are errors): no warning. `ctest --preset dev -R '^kinetra_evo'`: 158 of 158 passed, before the school cases were shortened; after, the 19 cases that match `graduate|exam|class|school|hold` passed again on `dev`, and `kinetra_evo_arguments:hold-school` on `release` after the last commit.
- The new cases take about 37 s of the `dev` suite together (the exam 9 s, the class 9 s, the school 7 s, the program's 12 s); the slowest case of the suite before this change takes 23 s.
- The stored record holds: after the rebase onto `main` with the moved Kinetra pointer, `kinetra_evo --habitat maze --hold-school` wrote a file equal byte for byte to `labs/evo/schools/maze.school`.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `python3 tools/tidy/tidy_changed.py --base origin/main`: 11 runs clean. `clang-format --dry-run -Werror` on the changed C++ files: clean.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py --base origin/main`: clean.
- Not run locally: the `graphics` preset (`kinetra_evo_graphics`, `kinetra_smoke:evo`), which `main.cpp` calls for; the pull request's gate runs it.

## Review notes

- **The exam of the stored record is not held again by a test.** A class of 900 s and six duels of 600 s take too long for a suite; the case only reads the file. When the meadow's rules or a lab's school change, the stored graduates are of the rules before: the README's *Changing this module* says to hold the school again.
- **A class is the plain habitat**: no hunters, no settling, no patches. `--hold-school` refuses those options instead of ignoring them.
- **The cross measurement** (maze against meadow graduates) was made with the program's `--duel` in a loop and is not in the repository; the meadow's record was not stored, because the first step is the maze.
- **`--exam-seconds` sets the duels' length only**; a foraging trial stays the minute the labs' schools measure a pupil by.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
