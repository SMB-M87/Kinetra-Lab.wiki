# feat(evo): every scenario, showcase, floor and difficulty in the school (#633 step 1)

*Pull request [SMB-M87/Kinetra-Lab#682](https://github.com/SMB-M87/Kinetra-Lab/pull/682), merged 2026-12-09 from `evo/633-catalogue`.*

## Problem

The labs' schools watched only part of what the labs offer: 5 of Demo's scenarios, 3 of i4sim's 6 showcases and none of its 5 factory floors, and Dotio only on medium. Lessons were one flat list, so a crowded scene filled the school and drowned the small ones.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Shape of a curriculum | `Subject` (name, lessons, weight) and `Curriculum` in `lessons.h`; `teach(brain, curriculum, ...)` draws a subject by its weight, then one of its lessons. The flat `teach(brain, lessons, ...)` stays as it was | Weights leave room for the matrix (step 2) and for mixed-lab courses (Boids); the old flat call keeps every test that teaches a list |
| Weight | Every subject weighs one, whatever its number of lessons | By lesson count, terrain (29k lessons in 30 s) and the floors would drown the doorway and the two-mover showcases. Recorded in `labs/evo/decisions.md` |
| Demo's scenarios | All with agents: 11; gravity is left out | Gravity's falling shapes have no agent to watch (0 lessons in 30 s; a test holds that) |
| i4sim | `watch_i4sim(I4simCourse{blueprint, seed, seconds})` runs any bundled blueprint as its session does: a scenario if it has one, a workload floor otherwise; corridor recovery is built again by i4sim's public `RestartTimer` | Only i4sim's public headers; the enum call stays for the shuttle tests |
| Dotio | `DotioCourse::difficulty`, the school's own `DotioDifficulty` enum | The school's public headers keep the labs' own headers out (the labs link privately) |
| Stored schools | Not held | #651's last step holds them once with this curriculum (#633's comments); only a live `--school` / `--hold-school` run changes |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every Demo scenario with agents gives lessons; gravity has none | `kinetra_evo:the curriculum names every scenario of Demo with agents...` | Unit |
| Every i4sim showcase and floor gives lessons within range; bad blueprints and zero seconds refused | `kinetra_evo:every showcase and factory floor of i4sim...` | Unit |
| Corridor recovery restarts | `kinetra_evo:i4sim's restarting scene is built again...` (40 s gives more than 1.5× the lessons of 20 s) | Unit |
| Dotio at each difficulty | `kinetra_evo:the school watches Dotio at every difficulty` | Unit |
| Subjects drawn by weight, not by lessons; weighted error; nothing to draw changes nothing; negative weight refused | `kinetra_evo:a curriculum draws its subjects by weight...` | Unit |
| A schooled founder is the recipe's pupil | recipe test rewritten to `i4sim_curriculum()` | Unit |
| No recorded fingerprint moves | all `kinetra_evo` tests; `--unschooled --seconds 120` census identical to main (md5) | Unit/program |

## What and why

Refs #633 (step 1 of 5: the catalogue; then the matrix of variations, lessons recorded per build if needed, debug layers through attention, and the Boids teacher, which closes it).

Each lab's school now teaches its whole catalogue as subjects of a weighted curriculum: Demo's 11 scenarios with agents for 30 s each, Dotio's three difficulties for two minutes each, and i4sim's 6 showcases and 5 factory floors for 20 s each. That comes to about 110,000 lessons, against 38,500 before. Each subject weighs one.

## Release video

- **Title card** The whole school
- **Plain narration** The pupils now watch every scene of every lab, so a newborn creature already finds its food almost as well as an evolved one.
- **Programmer narration** A curriculum is a list of weighted subjects; teaching draws a subject, then a lesson, so a crowded scene no longer drowns a small one.

## Verification

Local, on this head: `kinetra_evo_tests` and `kinetra_evo` (dev) and `ctest -R '^kinetra_evo' -LE 'soak|slow'`: 300 of 300 green after the fixes. clang-format 23.1.5, a clang `-fsyntax-only -Werror` pass over the changed sources, `tidy_changed.py` (9 clean), `check_math`, `check_docs`, `check_copies`, `verify_impact` all clean. No drawing changed, so the graphics preset was not run here; CI runs it.

**Start time** (Release, `kinetra_evo --school all --seconds 1`, best of five, alternating with a build of main): **1.69 s → 5.61 s**. Per school: Demo 80,696 lessons (was 28,877), Dotio 25,299 (8,842), i4sim 5,692 (842).

**Exam error per lab** (mean squared error, pupils of seeds 1–3, examined on the lessons of the unseen seeds 101–103; old = the five showcases / medium / three showcases, new = the whole catalogue; "zero" is a brain that predicts no acceleration):

| Lab, seed | Old pupil on old / new exam | New pupil on old / new exam | Zero on old / new |
| --- | --- | --- | --- |
| Demo 1 | 0.1055 / 0.1632 | 0.1217 / **0.1517** | 0.1410 / 0.1869 |
| Demo 2 | 0.1060 / 0.1603 | 0.1179 / **0.1475** | 0.1402 / 0.1844 |
| Demo 3 | 0.1062 / 0.1614 | 0.1111 / **0.1450** | 0.1361 / 0.1847 |
| Dotio 1 | 0.0277 / 0.0273 | 0.0274 / **0.0268** | 0.0291 / 0.0283 |
| Dotio 2 | 0.0299 / 0.0309 | 0.0289 / **0.0297** | 0.0313 / 0.0321 |
| Dotio 3 | 0.0245 / 0.0262 | 0.0254 / 0.0270 | 0.0266 / 0.0282 |
| i4sim 1 | 0.0014 / 0.0021 | 0.0016 / **0.0015** | 0.0016 / 0.0016 |
| i4sim 2 | 0.0013 / 0.0020 | 0.0015 / **0.0014** | 0.0016 / 0.0016 |
| i4sim 3 | 0.0014 / 0.0021 | 0.0016 / 0.0016 | 0.0016 / 0.0016 |

On the whole catalogue the new pupil is better in 7 of 9, on the old five showcases worse (it no longer specializes). The old i4sim pupil does worse than zero on the new exam (overfit to three scenes); the new one is at about zero on i4sim's floors, where movers mostly cruise.

**Duels against the ancestor** (`--hold-school --seed 11 --classes 3`, every habitat, main vs this branch; the graduates against the pupils they began as):

| Habitat | Main: won/level/lost, graduates ate, pupils ate | This branch |
| --- | --- | --- |
| meadow | 18/0/0, 3470, 1351 | 18/0/0, 3551, **3407** |
| maze | 18/0/0, 3391, 1132 | 18/0/0, 3539, **3365** |
| rift | 18/0/0, 3591, 1351 | 18/0/0, 3604, **3407** |
| open | 15/0/3, 2917, 1451 | 15/0/3, 3152, **3019** |

The duel scores are unchanged; the new pupils forage in their exam about 2.5× better than the old ones, and their graduates slightly better as well. Deferred to the #644 batch: eight seeds, and "kept only if the exams do not get worse".

## Review notes

- Look at `teach(Brain&, const Curriculum&, ...)` in `labs/evo/src/lessons.cpp` (two draws per step; zero-weight and empty subjects never drawn) and the generalized `watch_i4sim(I4simCourse)` in `labs/evo/src/school/i4sim_teacher.cpp` (the shuttle showcases give the same lessons as before; the restart).
- An overload trap: `teach(brain, {}, ...)` is now ambiguous; `brain_tests.cpp` writes `evo::Lessons{}`.
- The launcher's Evo row uses `grazer_founders(seed, Schools::all)`, so its start grows from about 1.7 s to about 5.6 s in Release.

**For #644**
- The price of weighting by subject: the new pupil is worse on the old five showcases' exam (Demo 0.111–0.122 against 0.106 for the old pupil, on seeds 1–3); it is better on the whole catalogue. Whether that is kept is the batch's call.
- Start in a Debug build: the whole school (`--school all`) takes a minute or more. In tests, only i4sim's full curriculum is built in Debug: the recipe test (`a founder that went to school…`, about 10 s in `dev`) and `kinetra_evo_arguments:school-i4sim` (about 4 s). No test builds Demo's or Dotio's full curriculum in Debug; the ASan job (Debug) runs these two. The launcher's runtime test builds `Schools::all` plus Demo's hunter, under the `graphics` preset (Release).

**For the next worker**
- Start from fresh `origin/main` (`git fetch` first): this session's `origin/main` was stale, and the branch had to be rebuilt on the real main.
- The school's public headers must not include a lab's headers (the labs link `PRIVATE` to `kinetra_evo_school`); use the school's own enum (see `DotioDifficulty`).
- Dotio's 20 s games give about the same number of lessons on medium and hard; compare lesson contents, not counts.
- Per-scenario Demo lessons in 30 s: terrain 29,316, rally 9,971, chaos 11,992, swarm 8,976, others 1.5k–4.2k. The 8640x4800 floor is the slowest i4sim subject.
- Measuring outside the tests: a scratch `.cpp` linked against `build-release`'s `.a` files (see `ninja -t commands kinetra_evo`) needs `i4sim-blueprints/` beside the binary.

Sessions: https://claude.ai/code/session_01X7aQDEq4NZwjKYUfTYHf2d

https://claude.ai/code/session_01X7aQDEq4NZwjKYUfTYHf2d

---
_Generated by [Claude Code](https://claude.ai/code)_
