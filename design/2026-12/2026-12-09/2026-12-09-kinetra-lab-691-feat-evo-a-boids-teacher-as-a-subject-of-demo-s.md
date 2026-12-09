# feat(evo): a Boids teacher as a subject of Demo's school (#633)

*Pull request [SMB-M87/Kinetra-Lab#691](https://github.com/SMB-M87/Kinetra-Lab/pull/691), merged 2026-12-09 from `evo/633-boids`.*

## Problem

#633's last step, moved here from #652: a teacher of Reynolds' flocking (separation, alignment, cohesion) whose lessons are a subject of a school, as the labs' scenes are. It must be default off until #644's batch decides, and every founder, fingerprint and stored school must stay as it is.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the rules live | Kinetra: `flock_forces()` and `contain()` in `kinetra/simulation/flocking.h` (Kinetra#253, recorded on Lab main by #690) | Flocking is an engine mechanism. The scene, its arena and its lessons belong to the lab |
| The scene | `watch_boids()`: three flocks of 16 in a walled 60 × 60 arena. Boids have a creature's size (radius 0.5), top speed 4 and acceleration 8, flock radius 5 and separation radius 1.5. Starts are drawn from the seed; 60 ticks a second; semi-implicit Euler with the speed capped | Close to a creature's scale and within its sense reach (6), so the lessons describe situations a creature meets |
| The lessons | As the other teachers take them: ten a second, the other boids as kin, the walls as obstacles, **no attractor**, action `to_body(Δv / 0.1 s, facing) / max_acceleration` | A boid heads for no point of its own; cohesion's target is what the kin objects already carry |
| Which school | A subject "boids" of weight one, **in Demo's curriculum only** (orchestrator's decision) | Demo is the steering lab; one school, not three |
| Option | `--school-boids`, off (`Watching::boids`); also for `--hold-school`, whose reflex pupils it changes | The subject is added only with the option, so without it the subjects, the draws and the founders are byte for byte as before |
| Determinism | Only + − · / and square roots, through Kinetra; the lessons are held to a recorded fingerprint; every draw of the start in a statement of its own | Recorded fingerprints must hold on GCC, CLANG64 and UCRT64. CLANG64 caught `a(random) * b(random)`, whose operands GCC and Clang evaluate in opposite orders |
| Keep it on? | **Off** until #644 | Demo's pupils with flocks lose head-to-head (see Verification) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Lessons within range, of boids that sense kin and walls and turn, and head for nothing | `school_tests.cpp`: 10 s on seed 7 | unit |
| Deterministic on every platform | The same course twice gives the same lessons; a fingerprint of 2,880 lessons (seed 3, 6 s), the same under GCC Debug, GCC Release and Clang Release (`build-clang`, preset `ci`) | unit |
| Refusals | No time, no flocks, more than 256 boids | unit |
| The subject in Demo's school | `kinetra_evo_arguments:school-boids`: `--school demo --school-boids` gives 95,096 lessons (80,696 + 14,400) | unit |
| Off changes nothing | Release founder codes, main vs branch | manual (below) |

## What and why

The Boids teacher of #633: Reynolds' flocks as a subject of Demo's school, behind `--school-boids` (off). It also brings in the #688 review nit: the comment above `check()` in `lessons.cpp` now describes `check()`.

Closes #633

## Verification

- `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow'`: all pass on the merged head (Kinetra f2ce868); tidy clean; clang-format 23.1.5 clean; `check_math.py` nothing new (the teacher's one root goes through `kinetra::normalized`); `check_docs.py`, `check_copies.py` clean. The new and changed files compile with Clang `-fsyntax-only -Werror`.
- **Bit for bit, off:** Release `--code` of main (a202e0f) vs this branch, for `--school demo|dotio|i4sim|all`, `--unschooled`, `--school all --brain-kind mind` and `--school demo --hunters demo`, each on seeds 1–3: all 21 byte-identical.
- **Start time** (Release, `grazer_founders(1, all)` reflex, best of three): **5.27 s off, 5.63 s on**. The runs spread over 5.3–6.4 s, so this is within the noise.
- **Exam error** (pupils of seeds 1–3, examined on the curricula of 101–103; Dotio and i4sim pupils are identical on and off):

| Kind | Demo off → on (seeds 1 / 2 / 3) | Demo pupil on the boids' own lessons, off → on |
| --- | --- | --- |
| reflex | 0.1517→0.1459 / 0.1475→0.1490 / 0.1450→0.1505 | 0.1001→0.0904 / 0.0918→0.0898 / 0.0939→0.0926 |
| mind | 0.1424→0.1425 / 0.1465→0.1505 / 0.1573→0.1583 | 0.0939→0.0894 / 0.0918→0.0991 / 0.0955→0.0940 |

- **Duels:** `kinetra_evo --hold-school --seed 11 --classes 3` (reflex, maze), off: 18/18 wins, graduates ate 3,551 and pupils 3,407; with `--school-boids`: 18/18, 3,517 and 3,437. Head-to-head, Demo pupil with flocks vs without, on the exam seeds both ways, seeds 11–13: **reflex 3 won, 15 lost; minds 6 won, 12 lost**.
- Conclusion: the flocks are learnable and hardly change Demo's exam, but Demo's pupils duel worse with them. The option stays off (decision row).
- Deferred: the eight-seed measurement (#644).

## Review notes

- `labs/evo/src/school/boids_teacher.cpp` is the new teacher. `tick()` computes every acceleration from the state before the tick, then moves all boids. The boid itself is among the mates, and `flock_forces()` skips a mate where it stands.
- `labs/evo/src/school/curricula.cpp`: the subject is appended only with `Watching::boids`. It is one scene of `demo_seconds` on the run's seed, outside the matrix of cells.
- `main.cpp`: `--school-boids` reaches the founders and `--hold-school`.

**For the next worker**
- `flocking.h` came in through a Kinetra PR and a Lab pointer PR. Develop against the Kinetra branch with `git checkout FETCH_HEAD` in `external/Kinetra`, but never commit that pointer: the stop hook will keep asking, so answer it instead.
- Never put two random draws in one arithmetic expression: the order of a product's operands is unspecified, and GCC and Clang differ (CLANG64 caught it here). A local `CC=clang CXX=clang++ cmake --preset ci -B build-clang` reproduces CLANG64's numbers.
- `check_math` refuses `std::sqrt` in a new Lab file even where the allowlist mentions it; `kinetra::normalized` gives the same bits for a unit vector.
- With the boids subject, Demo's lesson count is exact across compilers (95,096 on seed 1), so the argument test pins it.
- `--hold-school` holds reflex pupils only; minds' duels need a scratch program, see #688.

Sessions: https://claude.ai/code/session_01X7aQDDRdCHBLFcix4wB1zk

https://claude.ai/code/session_01X7aQDDRdCHBLFcix4wB1zk

---
_Generated by [Claude Code](https://claude.ai/code)_
