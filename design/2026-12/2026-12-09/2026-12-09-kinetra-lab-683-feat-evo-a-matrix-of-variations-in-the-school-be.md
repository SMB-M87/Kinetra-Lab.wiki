# feat(evo): a matrix of variations in the school, behind --school-cells (#633 step 2)

*Pull request [SMB-M87/Kinetra-Lab#683](https://github.com/SMB-M87/Kinetra-Lab/pull/683), merged 2026-12-09 from `evo/633-matrix`.*

Follows #682 (merged).

## Outcome

The matrix is merged **behind an option, off by default**: `--school-cells N` (1 to 8; default 1). One cell is the lab's own scene alone, which gives exactly step 1's lessons and founders: a test checks the founder's code byte for byte, and a 30 s run with hunters gives the same output (md5) as #682's binary. `--school-cells 3` is the matrix measured below. It stays off until the #644 batch shows that it helps (decision row in `labs/evo/decisions.md`). The batch tries a longer own cell, no 1.25 extremes, and `--movement body`.

## Problem

After step 1, each subject is watched once, in one form: one seed, the lab's default speed and steering. A pupil can then learn the particular scene instead of what holds in every form of it (#633, *Variation*).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What varies | Demo: `tuning().motion` speed scale (`max_speed`, `max_acceleration` together) and steering (`separation_weight`, `horizon`); agent count only in `terrain`, the one scenario whose population `Simulation(count, …)` sets. i4sim: `configure_motion()` speed scale, after the scenario is applied; the floors already cover floor sizes. Dotio: `settings().movement_multiplier` and `active_spawn_limit` (enemy count) on top of each difficulty. Each axis has three values: low, the lab's own, high (for example a speed of ×0.75, ×1, ×1.25) | Only what the labs' public headers expose; no lab changes |
| Seeds | Each cell also draws a lab seed | A seed changes a scene's random parts: terrain, the Dotio map and spawns, the floors' workload |
| Sampling | Per subject, the school draws 3 cells of its matrix (variant and seed) from a stream seeded by the run's seed, separate from the pupil's stream. The first cell is always the lab's default on the run's seed | Watching the whole matrix (3^3 cells × seeds per subject) would not fit the start budget. A stream of its own leaves the pupil's random start where it was. The default cell keeps step 1's lessons as a part of every school |
| Weight | A subject's cells pool into the subject, still of weight one | Variation must not change how much a scenario counts |
| Time | With more than one cell, each is watched for half a subject's step-1 time (Demo 15 s, Dotio 60 s, i4sim 10 s); one cell is watched for the whole time | Start under 10 s in Release (measured 7.8 s). Step (c), recording lessons per build, stays off unless the start passes about 20 s; over budget, cut the cell time and keep the cell count |
| Demo's agent count in authored scenes | Not varied, and no Demo issue for now: one is filed only if the #644 exams show that the count matters (recorded in the decision row) | Demo's layouts fix their homes; the count applies only to terrain. The school changes no lab |
| Dotio's enemy limit | `lround` of the scaled limit, under an allowlist exception in `tools/math_check/allowlist.txt` | A count, not a position on a grid; as `crowd.cpp`'s (#649) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A variant changes what the teacher does | Demo, i4sim and Dotio: a faster variant's lessons differ from the default's, with actions still within ±1 and senses in range | Unit |
| The first cell is step 1's watch | the first cell's lessons are the start of step 1's longer watch of the same scene, lesson for lesson (Demo, i4sim) | Unit |
| Sampling is deterministic per seed, and another seed draws other cells | curriculum built twice for one seed, and for two seeds | Unit |
| Pupil's start unchanged | the recipe test: the founder is the pupil of the same stream, taught the matrix curriculum | Unit |
| No fingerprint moves | all `kinetra_evo` tests; `--unschooled` census identical to main | Unit/program |
| Measured, not asserted | exam error per lab on unseen seeds, step 1 against step 2, on step 1's exam and on the matrix; duels on seeds 11–13 in all four habitats; start time best of five | In the PR |

## What and why

Refs #633 (step 2 of 5: the matrix of variations).

With `--school-cells 3` each subject of a lab's school is watched in three cells: the lab's own scene on the run's seed, then two variations drawn per seed. A variation varies the agents' top speed, separation and horizon (Demo), the starting agents of Demo's terrain, Dotio's movement and enemy limit, and i4sim's top speed, each by 0.75, 1 or 1.25, with a new lab seed. The cells pool into their subject, which keeps weight one.

## Verification

Local, on this head: the evo suite (`ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow'`) passes 328 of 328, including `kinetra_evo_arguments:school-cells` and its refusal. clang-format 23.1.5, a clang `-fsyntax-only -Werror` pass over the changed sources, `tidy_changed.py` (9 clean), `check_math` (with the one exception above) and its own tests, `check_docs`, `check_copies` and `verify_impact` are clean. No drawing changed.

**Fingerprints:** none moved (all evo tests). `--unschooled --seconds 120` gives the same census, by md5, as step 1 and as main. The stored schools are not held.

**Start time** (Release, `kinetra_evo --school all --seconds 1`, best of five, alternating with a build of step 1, #682): default (one cell) 6.03 s for step 1 against 5.83 s here, the same within noise. With `--school-cells 3`: 5.70 s → 7.82 s, under the 10 s budget. Lessons: Demo 104,233 (step 1: 80,696), Dotio 36,242 (25,299), i4sim 8,631 (5,692).

**Exam error per lab** (pupils of seeds 1–3, examined on the unseen seeds 101–103; "step-1 exam" = each scene once, longer, as #682 teaches; "matrix exam" = the matrix curriculum of the unseen seed):

| Lab, seed | Step-1 pupil on step-1 / matrix exam | Matrix pupil on step-1 / matrix exam | Zero |
| --- | --- | --- | --- |
| Demo 1 | 0.1517 / 0.1516 | 0.1519 / **0.1513** | 0.1869 / 0.1908 |
| Demo 2 | **0.1475 / 0.1402** | 0.1638 / 0.1543 | 0.1844 / 0.1795 |
| Demo 3 | 0.1450 / 0.1492 | **0.1422 / 0.1446** | 0.1847 / 0.1909 |
| Dotio 1 | **0.0268 / 0.0274** | 0.0277 / 0.0283 | 0.0283 / 0.0289 |
| Dotio 2 | **0.0297 / 0.0278** | 0.0302 / 0.0283 | 0.0321 / 0.0300 |
| Dotio 3 | **0.0270 / 0.0278** | 0.0285 / 0.0296 | 0.0282 / 0.0297 |
| i4sim 1 | 0.0015 / 0.0015 | 0.0015 / **0.0014** | 0.0016 / 0.0016 |
| i4sim 2 | **0.0014** / 0.0016 | 0.0015 / 0.0016 | 0.0016 / 0.0018 |
| i4sim 3 | 0.0016 / 0.0015 | **0.0015 / 0.0014** | 0.0016 / 0.0015 |

On these seeds the matrix does **not** help yet. Demo and i4sim are mixed. Dotio is a little worse on all three seeds and both exams, and its matrix pupil on seed 3 is at about zero.

**Duels against the ancestor** (`--hold-school --seed 11 --classes 3`, every habitat; step 1 against this branch; graduates against the pupils they began as; step 1's numbers reproduce #682's exactly):

| Habitat | Step 1: won/level/lost, graduates ate, pupils ate | Matrix |
| --- | --- | --- |
| meadow | 18/0/0, 3551, 3407 | 17/0/1, 3555, 3402 |
| maze | 18/0/0, 3539, 3365 | 17/0/1, 3526, 3183 |
| rift | 18/0/0, 3604, 3407 | 18/0/0, 3591, 3402 |
| open | 15/0/3, 3152, 3019 | 13/0/5, 3204, 2962 |

The pupils are about as good or slightly worse foragers. The graduates win a little less often against them, and eat about the same.

Deferred to the #644 batch: eight seeds, and whether the matrix is switched on ("kept only if the exams do not get worse"). On these three seeds it is not better, and Dotio's exam is slightly worse. Likely causes to try there: the halved watch of the lab's own scene, and the 1.25 speed extremes.

## Review notes

- Look at `labs/evo/src/school/curricula.cpp`: the cell stream (`std::seed_seq{lab, seed, place}`, apart from the pupil's `mt19937(seed)`), and the draws that do not depend on the scenario (terrain's agent draw is taken for every Demo scenario).
- The variations are applied through public APIs only: Demo `tuning().motion` after construction, i4sim `configure_motion()` after the scenario (also on a restart), Dotio `simulation().settings()` before the first advance, then `dotio::validate()`.
- Debug cost: the recipe test now builds i4sim's matrix curriculum (about 21 s in `dev`, was 10 s).

**For the next worker**
- `main` moves fast in this sprint: check `mergeable_state` after every merge on main. `labs/evo/decisions.md` and `labs/evo/tests/README.md` conflict almost every time; keep both sides.
- `--hold-school --seed 11 --classes 3` for all four habitats takes about 6 minutes per binary in Release; run the base and the new binary in parallel.
- Demo's terrain with 48 starting agents gives *fewer* lessons in its first second than with none (it spawns its own near the camera); compare lesson contents, not counts.


Sessions: https://claude.ai/code/session_01X7aQDEq4NZwjKYUfTYHf2d

https://claude.ai/code/session_01X7aQDEq4NZwjKYUfTYHf2d

---
_Generated by [Claude Code](https://claude.ai/code)_
