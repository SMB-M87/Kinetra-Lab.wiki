# perf(i4sim): RUN and EDIT on a floor whose stations no mover reaches

*Pull request [SMB-M87/Kinetra-Lab#1676](https://github.com/SMB-M87/Kinetra-Lab/pull/1676), merged 2026-12-24 from `perf/1642-i4sim-run-unreachable-stations`.*

## Problem

On a floor whose stations no mover can reach, RUN does not take 90 seconds but hours. Measured on one wall between 4,000 movers and 2,700 stations (100x100 cells, release build, 4 shared cores, up to about 30% noise):

| Step | Wall | Same floor, no wall |
| --- | --- | --- |
| `floor_problems` | 1.8–2.3 s | 0.17–0.18 s |
| EDIT opens (`FloorDraft`) | 2.6 s | 0.16 s |
| One edit | 2.2–2.7 s | about 0.2 s |
| RUN, `Simulation` constructor | about 17,200 s, extrapolated from 6 movers | about 28,400 s, extrapolated from 40 movers |
| RUN, first tick | 8.0 s | 2.9 ms |
| RUN, 200 ticks | about 138,000 s, extrapolated | 0.5 s |

At 500 movers and 337 stations the constructor was measured in full: 32.9 s with the wall.

Where it goes:

1. **The constructor**, 99.9%: `enclosed` asks for each mover and each station whether a route exists, 10.8 million questions. Each floods the mover's whole side of the wall (about 1.6 ms) to answer "no".
2. **Each tick**, 99.9%: every waiting order asks every free mover for a route to its station again, and one order is added per tick. At 125 movers and 84 stations, 942,375 questions in 200 ticks were 10,500 distinct ones, already answered in the constructor.
3. **`floor_problems`**, so EDIT too: the same 10.8 million pairs at 0.17 µs each.

A quick "no" inside `WeightedGrid::path` alone was tried and is not enough: the constructor still took 7.7 s and a tick still grew with the number of waiting orders (92 ms at tick 200).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What answers "can never get there" | A label per open cell: cells joined through a shared side have the same label. Different labels mean that neither `path` nor `clear` can succeed for a body with a size, because both refuse to cut a blocked corner | One pass over the cells, then a comparison of two numbers. Equal labels promise nothing, so every other question is still asked as today |
| Where it lives | Kinetra, beside `WeightedGrid`, as its own small type with tests; Lab's `FloorPlan` builds it once | No game rule in it, and no mathematics in Lab. Kinetra has no such query. Blocked cells change in two places only: `FloorPlan`'s constructor and restoring a snapshot, which builds the labels again. A closed aisle leaves them as they are |
| Constructor | Group the stations' goals by label; a mover is asked only about goals with its own label, and a mover without any is enclosed at once | Same answers without the futile floods. The caller in `simulation.cpp` changes, `routing.cpp` does not |
| Ticks | `Production` groups the movers by label once per update, and `allocate_mover` looks only at the group of the order's goal | Movers do not move during that update, and the movers left out could only answer "no route". The order of the others stays the same |
| `floor_problems` | A stop's search passes over a mover with another label at the cost of comparing two numbers, and each mover's place is looked up once | Same problems in the same order. The order in which places are searched stays as it was too: when a mover fills its cell to the last bit, a step can be free one way and not the other, so that order can matter |
| A floor too large for its movers | When a mover's half extent is not above 4 float epsilons of the floor's length, all of the floor counts as one area and every question is asked as before | Rounding loses the mover's size there, and `clear` lets it slip between two walls that meet in a corner. Only a floor longer than about 118 km gets there, which a floor file can hold |
| What stays byte-identical | Every run: its events, end state, snapshots and recordings, the `enclosed` flags, and the list of problems | Only questions whose answer is always "no" are skipped; they have no side effect and draw no random number |
| Target at 4,000 and 2,700, release build | Constructor under 1 s, 200 ticks under 2 s in total, `floor_problems` and one edit under 0.3 s | About what the same floor without the wall costs outside its constructor |
| Left out: the packed floor that can be reached | Its own issue, #1677 | Without the wall the constructor is as slow, for another reason: hemmed-in movers try all stations and fail on the other movers (`route_around_boxes`, 67%). 500 movers take 12.6 s. Labels cannot help there, so this change does not make every crowded floor start fast |
| Left out: an opening too narrow for a mover | Stays as slow as today | The label ignores a body's size. The editor only places movers that fit a cell, so this needs a floor file from outside the editor |
| Where it lands | `main`, alone, after its Kinetra pull request | See the files below |

**Files.** Kinetra: a new header, source and test, and the rows of its impact table. Lab: `floor_plan.{h,cpp}`, `simulation.cpp` (the constructor's loop), `production.{h,cpp}` (`allocate_mover` and one member), one line in `state.cpp` (restoring a snapshot), `floor_problems.cpp` and the tests.

- `goals.cpp`, `disruptions.cpp`, `make_way.cpp` and `routing.cpp` are not touched, nor are the presentation, the editor and the pressure tests.
- Shared with open pull requests: `production.{h,cpp}` and `simulation.cpp` with #1571, #1639 and #1650; `simulation.cpp` with #1563; `state.cpp` with #1563, #1571 and #1639; `floor_plan.{h,cpp}` with #1571.
- #1571 plans its own routes in `assign_together`, behind its choice. It can use the same labels there, in that train.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The floor can be repeated | `walled_floor(movers, stations)` in the tests and `kinetra_i4sim_motion_benchmark --walled 4000x2700`; in this first commit | Quick, benchmark |
| Different labels never hide a route | Kinetra: random grids, positions and body sizes, both tie rules; wherever labels differ, `path` is empty and `clear` is false. Also blocked corners, edges between cells and points off the floor | Quick |
| The `enclosed` flags are the same | Small floors with rooms and walls: each flag equals the answer from asking every goal | Quick |
| Runs stay byte-identical | The golden and snapshot suites; and end-state and event-log hashes of base against branch for every shipped blueprint, several seeds, both tie rules, and floors with rooms where some movers can reach a station | Quick, by hand |
| A restored run goes on the same | Restore a snapshot on a floor with rooms and compare with the run that went on | Quick |
| The problems are the same | The existing suite, and base against branch on random floors with walls and rooms | Quick, by hand |
| The floor stays allowed | It is built, its problems are listed and it runs ticks | Quick |
| The times | The benchmark before and after, alternating, best of five where the old code finishes; the full size after | By hand |

## What and why

RUN and EDIT on a floor full of movers and stations that no mover can reach now answer in a fraction of a second instead of hours, and the floor stays allowed. The floor knows which open cells are joined, so a mover is asked only for a route it could have. A run, its snapshots and the list of problems come out the same as before.

Release build on 4 cores with nothing else running; today's main (354abb46 with the benchmark's `--walled` option) against this branch, taken in turn, best of five:

| Wall between 4,000 movers and 2,700 stations | Before | After | Target |
| --- | --- | --- | --- |
| RUN, `Simulation` constructor | about 17,200 s, extrapolated (see *Problem*) | 1.7 ms | under 1 s |
| RUN, 200 ticks | about 138,000 s, extrapolated | 0.14 s | under 2 s |
| `floor_problems` | 1.60 s | 0.038 s | under 0.3 s |
| EDIT opens | 1.53 s | 0.036 s | |
| One edit | 1.54 s | 0.038 s | under 0.3 s |

| Other floors | Before | After |
| --- | --- | --- |
| 125 movers, 84 stations, wall: constructor | 335 ms (one run) | 0.1 ms |
| The same: 200 ticks | 27.7 s (one run) | 2.1 ms |
| 4,000 and 2,700 without the wall: `floor_problems` · one edit | 167 · 170 ms | 170 · 173 ms |
| 250 and 169 without the wall: constructor · 200 ticks | 1,479 · 58 ms | 1,517 · 58 ms |
| `8640x4800.json`: 20,000 ticks | 1,165 ms | 1,138 ms |

The floors without the wall are the control: their differences lie within the spread of the five runs.

The labels are SMB-M87/Kinetra#929. `main` already records the Kinetra commit that holds them (2c171376), so this pull request no longer moves the pointer.

Closes #1642

## Verification

Risk level: Full (raised). `tools/verify/verify_impact.py` says Targeted now that `main` records the pointer itself; the level stays at the Full it had while this branch moved the pointer.

On 3c0bb7ee, which holds `main` at 0c97bdcf and the tester's tests, all passing:

| Check | Result |
| --- | --- |
| `ctest --preset dev -R '^kinetra_(i4sim\|bench)'`, slow and soak tests included | 878 of 878 |
| `ctest --preset graphics -R '^kinetra_(i4sim\|bench)'` | 1,012 of 1,012 |
| `ctest --preset fuzz -R '^kinetra_i4sim_blueprint_fuzz:'` | 1 of 1, 20 seconds |
| `python3 tools/tidy/tidy_changed.py --base origin/main` | clean |
| `clang-format --dry-run --Werror` on the changed files | clean |
| `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_test_input.py` (Kinetra's), `check_logic_io.py --base origin/main`, `check_math.py --base origin/main` | nothing new |

On a3fdd279, in `external/Kinetra`: `ctest --preset dev -R '^kinetra_grid_areas:'`, 22 of 22.

**Byte-identical, by hand, release build.** Hashes of the event log, end state (snapshot text), run summary, movers, routes and orders after every tick, `enclosed` flags and problems, main (354abb46 with the benchmark's `--walled` option) against this branch:

- 547 of 547 cases the same: every shipped blueprint and scenario with three seeds and both tie rules, floors with rooms, restored runs, restored runs with other walls, changed floors, walled and open floors.
- 110,000 random floors the same in problems, `enclosed` flags and the snapshot after 150 ticks. They include movers on edges, on blocked cells and off the floor, cells that fit a mover to the last bit, and floors too large for their movers. The first 80,000 were compared with this branch's first commit as base (c2329dbb), the last 30,000 with main.
- The pointer alone, before any use of the labels, changed none of the 547.

These hashes and the timings were taken with Kinetra at ef06555e for main and at 7603e492 or its parent for this branch; the final pointer differs from 7603e492 in three skill pages only, and the commits after them change tests only.

**Recording files (`--record`)**, release build, main (0c97bdcf) against 943b2d2d: 53 floors (the shipped blueprints and scenarios, the floor files of the tests, and 34 floors with walls and rooms) with three seeds each, 20,000 ticks (10,000 for `1680x960-`).

- With `--replay`: 159 of 159 files byte-identical.
- With `--control-port`: 133 of 159 byte-identical. The other 26 differ only in an idle line at tick 0 and the frame numbers after it, which depend on the clock; main against itself differs in the same way. Without them, 159 of 159 are the same.
- Not covered: the other tie rule, which no option of the program sets, and commands, floor edits or restored snapshots during a recording. The hashes above cover the tie rules and the restored runs.

## Review notes

- **What can hide a route.** A label skips a question only when it differs. A blocked cell and a place off the floor have -1. No goal with that label can be chosen for an order, and the constructor refuses a mover that starts there. `floor_problems` accepts such a mover and answers as before: its stop is out of reach.
- **`FloorPlan::area`** is 0 everywhere on a floor too large for its movers, so nothing is skipped there. The test with two walls that meet in a corner fails when that guard is taken out.
- **Groups of movers in `Production`** are scratch: emptied at the start of each update, built at the first order that needs them, not in the snapshot.
- **Each new test was seen to fail** with the code broken on purpose: no labels made again after a restore, labels of other walls after a restore, groups kept from an earlier update, a mover without goals of its own area counted as free, a floor without stations counted as enclosing, the guard for large floors taken out, and every mover asked again (stopped after 150 s).
- The packed floor that can be reached is as slow as before: SMB-M87/Kinetra-Lab#1677.
- A second worker session took the pull request over from a3fdd279: it merged `main`, added the comparison of the recording files and changed no code. The tester found nothing and added five tests.

### For the next worker

- For the writer: the wiki page `I4sim-tests-experiments.md` describes `kinetra_i4sim_motion_benchmark` and does not name its `--walled MOVERSxSTATIONS` option yet.
- No test in CTest runs `--walled` (a nit of the review, left as it is): `--walled 12x9 --ticks 1` beside the benchmark's test of duplicate seeds would notice when the option breaks.
- `FloorPlan::area(position)` answers "can never get there" for any two places: equal numbers promise nothing, different numbers rule a route out. SMB-M87/Kinetra-Lab#1571 can use it in `assign_together`.
- Whoever changes the blocked cells of `grid_` after the constructor must build `areas_` again, as `FloorPlan::restore_state` does. A closed aisle does not change them.
- Keep the order in which `floor_problems` searches places. On 84 of 60,000 random floors with cells of about a mover's size, `WeightedGrid::clear` was free one way and not the other.
- `test::room_floor(seed)` gives a small floor cut into rooms, `test::walled_floor(movers, stations)` a full one with a wall; the benchmark's `--walled 4000x2700` times the latter.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpi3TWZT5jdj6jYJzW) · [manager](https://claude.ai/code/session_01PNJvEpZVVnebXe3Xji6xBJ) · [earlier tester, no report here](https://claude.ai/code/session_01PNJvEoCd7EWXDdktj4J93A) · [tester](https://claude.ai/code/session_01X7aQDFsdC16By5JiF4RDXT) · [reviewer](https://claude.ai/code/session_01X7aQDFGUq9we2kUxUL6NKV) · [second worker](https://claude.ai/code/session_01X7aQDFpQxk4RntZeja5sTx) · [orchestrator](https://claude.ai/code/session_01PNJvEoeWMLKER6iKSxocsH)

Effort: 74k tokens written (≈ 115 pages) · 9.82M read · $6.23 at 2026-12 prices, 19:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpi3TWZT5jdj6jYJzW","role":"worker","model":"opus","written":74471,"read":9821001,"usd":6.23273794,"at":"2026-12-23T19:48:50Z"} -->

Effort: 46.6k tokens written (≈ 72 pages) · 9.4M read · $6.34 at 2026-12 prices, 01:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFpQxk4RntZeja5sTx","role":"worker","written":46610,"read":9367284,"usd":6.34,"model":"opus","at":"2026-12-24T01:14:20Z"} -->

https://claude.ai/code/session_01PNJvEpZVVnebXe3Xji6xBJ

---
_Generated by [Claude Code](https://claude.ai/code)_
