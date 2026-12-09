# feat(evo): the labs' debug layers as a second lesson target (#633 step d)

*Pull request [SMB-M87/Kinetra-Lab#688](https://github.com/SMB-M87/Kinetra-Lab/pull/688), merged 2026-12-09 from `evo/633-debug-layers`.*

## Problem

#633 asks that what a lab's debug view shows becomes a second lesson target beside the acceleration, so that a pupil learns where its teacher was heading. The constraints: no new outputs or genes, no change to any lab, and default off so that every fingerprint, founder and stored school stays as it is.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which debug signal | The **encounter** of the AIDS layer: the neighbor the teacher's steering answered in the last tick (`demo::MotionAids::encounter` via `Simulation::record_aids()` + `record().aids()`, `i4sim::MoverAids::encounter` via `record_aids()` + `motion().aids()`). The lesson only stores it when that neighbor is among its objects; the slot is found by the direction and nearness `sense()` gives it (`school/encounter.h`) | The route front, goal and chase target already reach the pupil as the attractor sense and the `food` object. The encounter is new information, and it is an object, so a target in the attended value's own scale is met by heeding it fully (the orchestrator's change to the plan). Recording only observes, in both labs |
| Dotio | Contributes nothing | It shows no encounter. `Enemy::wanted()` is a direction, not an object |
| How it is learned | For a mind under `Teaching::school`: `L = |y − a|² + 0.5 · |v − x_e|²`, with `v` the attended value and `x_e` the encounter object's nine numbers. Its gradient enters `learn_attention` through `toward += w(v − x_e)` (the factor 2 left to `rate`, as for the action) | `v` depends on the attention weights alone, so only the query and the keys move. A reflex brain, a life, weight zero, an empty slot or no encounter take the step bit for bit as before |
| Option | `--school-debug-layers`, off. A `Watching { cells, encounters }` replaces #683's `cells` argument in the curricula, founders and `hold_school` | Default off keeps every lesson and pupil. `--hold-school` refuses it, because its pupils are reflex brains (#651 step 4 holds minds) |
| Step (c), lessons once per build | Dropped (decision row, [comment](https://github.com/SMB-M87/Kinetra-Lab/issues/633#issuecomment-7558149674)) | The start with every course takes ~5.7 s |
| Keep it on? | **Off** until #644 | It teaches the attention as intended, but Demo's pupils lost duels with it (see Verification) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The second target moves only query and keys, along its gradient | `mind_tests.cpp`: compared with a finite difference of the action error plus 0.5·|v − x_e|²; every gene before the query equal to plain learning | unit |
| Bit for bit when not taken | weight 0, life, reflex brain, empty slot → genome equal; `teach()` without weight on lessons with encounters equals lessons without | unit |
| It teaches attention | A pupil taught toward the hunter heeds it > 1.2× more | unit |
| Lessons with the debug layers are the same lessons plus encounters | Demo crossing and i4sim junction, 10 s, on vs off: senses, action and objects equal; each encounter is a moving object's slot | unit |
| Slot matching | `encounter_slot` finds kin, stranger and hunter; none beyond range, where nothing stands, or at the attractor | unit |
| Reflex founders unchanged with the option | i4sim founder code with `{1, true}` == default | unit |
| Program | `kinetra_evo_arguments:school-debug-layers`, `hold-school-debug-layers` | unit |

## What and why

Step (d) of #633: the labs' debug layer AIDS becomes a second lesson target. It enters through a mind's attention and is behind `--school-debug-layers` (off). Step (c) is dropped. The Boids teacher, step (e), follows in its own PR, which closes #633.

Refs #633

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow'`: 355/355 passed, after merging main (`178460d`).
- **Bit for bit, off:** Release founder codes (`--code`) of main (`d9346e1`) vs this branch, for `--school demo|dotio|i4sim|all`, `--unschooled`, and `--school all --brain-kind mind`, each on seeds 1–3: all 18 byte-identical. Reflex `--school all --seed 1 --code` with `--school-debug-layers` is identical to without. Every fingerprint test passes.
- clang-format 23.1.5 `--dry-run --Werror` clean; `tidy_changed.py --base origin/main` clean (rerun after the merge); `check_math.py` nothing new; `check_docs.py`, `check_copies.py` clean; `verify_impact.py` run. Graphics not run: nothing drawn changes, and default behaviour is byte-identical.
- **Start time** (Release, `grazer_founders(1, all)` with minds, best of three): **5.7 s off, 6.7 s on**.
- **Measurements with minds** (a scratch program linked against the Release libraries; seeds 1–3 taught, examined on the curricula of 101–103):

| Lab | Lessons with an encounter | Action exam error off → on (seeds 1 / 2 / 3) | Attention on the encounter off → on |
| --- | --- | --- | --- |
| Demo | 13,469 of 85,614 (15.7%) | 0.1424→0.1403 / 0.1465→0.1490 / 0.1573→0.1500 | 0.31/0.30/0.29 → 0.53/0.45/0.51 |
| i4sim | 682 of 5,692 (12.0%) | 0.00170→0.00165 / 0.00152→0.00152 / 0.00147→0.00147 | 0.28/0.32/0.31 → 0.69/0.74/0.63 |
| Dotio | 0 | identical (identical pupils) | — |

- **Duels with minds, seeds 11–13.** Classes of 900 s in the maze, as `--hold-school` holds them but with `brain_kind = mind` and examined as there: off 18/18 duel wins (graduates ate 1182/1194/1188, pupils 993/1160/1120); on 17/18 (1157/1195/477, pupils 646/1184/1039). Head-to-head, pupil with the option vs pupil without, on the exam seeds both ways round: **Demo 2 won, 16 lost**; i4sim 9–9; Dotio's pupils are the same brain (its 2–2–2 on seed 13 is noise in the duel itself).
- Conclusion: attention learns to heed the encounter, and the action error does not get worse, but Demo's pupils duel worse. The option stays off; the #644 batch may try a smaller weight.
- Deferred: the eight-seed measurement (#644).

## Review notes

- Look at `learn_attention` in `brain.cpp` (the one new term) and `lessons.cpp::learn` (it passes a target only when the weight is > 0 and the lesson has an encounter).
- `Watching` replaces #683's `std::size_t cells` parameters. The call sites in `main.cpp`, the launcher (default arguments) and the tests still compile unchanged except one test (`{1}`).
- Demo's encounter is "where the neighbor stood when the body steered" (one tick earlier). The teacher takes the neighbor now nearest that point, if the point still lies within its body, then matches the slot with the same formula `sense()` uses (tolerance 1e-4). i4sim gives the neighbor's index, so it is exact.

**For the next worker**
- An i4sim course needs `record_aids()` again after its restart (a new `Simulation`).
- `--hold-school` always teaches reflex brains (`habitat_school.cpp`), so minds' duels need a scratch program: `World` with `settings.brain_kind = mind`, then `graduate_of()` + `examine()`. A 900 s class of minds takes about a minute in Release.
- `ctest --rerun-failed` reruns an old failure list from other presets (unbuilt labs) and ignores `-R`; run the evo set plainly.
- Grazer founders draw the labs' pupils from one stream with a fixed number of draws per pupil, so changing how Demo learns leaves Dotio's and i4sim's founders (and their stream) as they were.

Sessions: https://claude.ai/code/session_01X7aQDDRdCHBLFcix4wB1zk

---
_Generated by [Claude Code](https://claude.ai/code)_
