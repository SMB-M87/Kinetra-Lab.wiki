# feat(i4sim): route recovery plans in millimeters

*Pull request [SMB-M87/Kinetra-Lab#356](https://github.com/SMB-M87/Kinetra-Lab/pull/356), merged 2026-12-03 from `feat/i4sim-navigation-millimeters`.*

## What and why

Closes #241: the last step of i4sim's split, the adoption of SMB-M87/Kinetra#152.

Since SMB-M87/Kinetra#152, `kinetra::Navigation` measures its obstacle index cell, its departure and its tolerances in grid steps. Route recovery (`recover_route` in `labs/i4sim/src/simulation/routing.cpp`) therefore no longer divides every obstacle, the area, the start and the goal by a quarter cell and multiplies the route back: it plans in millimeters with `Navigation(min(cell_size) / 4, radius)`. The grid is the same (a quarter cell per step), the departure is still half a cell, the index cell one cell. `docs/factory-simulation-architecture.md` says so instead of describing the conversion.

**Recording change, approved by the user on 2026-12-03.** Planning in millimeters rounds differently from planning in quarter cells, so a mover that recovers drives a slightly different route and the run diverges from there. Only runs with route recovery change.

| Recorded result | Old | New | Why |
| --- | --- | --- | --- |
| Golden "the coordinated factory reproduces its recorded summary" (`test-environment`, seed 42, every coordination feature, route recovery included) | `distance_mm=25234.484 trajectory=f7f9510f81d3ef90` | `distance_mm=25235.108 trajectory=c4f4f3985adc7a04` | Route recovery's rounding; ticks 20000, completed 5, collisions 0, contact ticks 0, interactions 35 equal |
| Golden "a factory under the relief policies reproduces its recorded summary": scenario | `4320x2400`, seed 7, 12000 ticks | `4320x2400`, seed **149**, 12000 ticks | Seed 7 no longer makes way (`make_way_started=0`), so the case failed its own requirement; see below |
| Same golden: line | `completed=7 interactions=69 distance_mm=147149.550 trajectory=bb0fe2bedeb0422c right_of_way_granted=8 right_of_way_ended=8 make_way_started=1 make_way_unavailable=1 make_way_ended=1 stall_started=21 safety_stop=2 events=63 log=0256ca66448c9846` | `completed=6 interactions=67 distance_mm=148399.143 trajectory=2e927579fbb546e4 right_of_way_granted=12 right_of_way_ended=11 make_way_started=1 make_way_unavailable=0 make_way_ended=1 stall_started=33 safety_stop=0 events=90 log=b1b465e787e00f77` | Another seed, so another run; collisions 0 in both |
| `standard.recording.csv`, `reciprocal-relief` (Reciprocal with recovery, MAKE WAY, RIGHT OF WAY) | 50 runs as recorded | 48 of 50 runs differ, 267 values (runs per floor: `1680x960+` 9, `3840x2400` 10, `4320x2400` 10, `8640x4800` 10, `test-environment` 9) | Route recovery's rounding |
| `reciprocal-relief`, products (sum over 50 runs) | 2546 (mean 50.9) | 2555 (mean 51.1) | |
| `reciprocal-relief`, safety stops / stop ticks | 1439 / 1551 | 1526 / 1635 | |
| `reciprocal-relief`, stuck movers / stuck at the end | 127 / 1 | 129 / 5 | |
| `reciprocal-relief`, events | 17722 | 17745 (whole sweep 163,474 → 163,497) | |
| The seven other modes of the sweep (350 runs) | recorded | equal | No route recovery |
| Contacts, every mode | 0 | 0 | |

The direction of the coordinated factory's line is the reverse of the table in SMB-M87/Kinetra#152's *Lab's adoption*, which had its two columns swapped: `main` holds `25234.484 / f7f9510f81d3ef90` since a24deb66 (2026-11-30), and the adoption gives `25235.108 / c4f4f3985adc7a04`. The two values are the trial's.

**Why seed 149 tests what the golden means.** The case's subject is that a stalled mover gets the right of way and loses it again, and that a parked mover leaves for a refuge and is released; it `REQUIRE`s at least five grants and ends, one MAKE WAY trip started and ended, and no contact, before it compares. Making way is rare on `4320x2400`: with the same motion settings and 12,000 ticks, seeds 1–200 give a started trip only for 139, 149 and 166, and 139's trip does not end within the run. In seed 149 a parked mover starts making way at tick 11230 and the request ends `cleared` at 11658, i.e. the stalled mover got past and the parked mover was released, as in seed 7 before the change (started at 9478, `cleared` at 9915). The right of way is granted 12 times and ended 11 times, and no mover touches. So the same floor, policies and length test the same three things, with more right-of-way events than before. The test says why this seed in a comment. The floor, policies and tick count stay, so the case costs what it did.

The test guide (`labs/i4sim/tests/README.md`, trimmed in #349) no longer lists the scenarios; its paragraph on `standard.recording.csv` now says it was recorded again for this change.

## Verification

Locally, Kinetra at `dc119a0` (main's pointer), GCC:

- `release` preset: `ctest --preset release -j4`: 584 of 584 passed. Before recording, only the two goldens above failed among the 277 i4sim tests; every other golden and all pressure lines unchanged.
- `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` (Release): against the old recording, 267 differences, all in `reciprocal-relief`; against the new one, `Every run equals the recording` (81.5 s of a 150 s budget).
- `graphics` preset under `xvfb-run`: 644 of 644 passed, `kinetra_capture_smoke` included (after the merge of main as well).
- `dev` preset: the build has no warnings; `ctest --preset dev -LE soak`: 584 of 584 passed.
- Captures: `kinetra_capture` for the 12 i4sim scenes (`i4sim`, `i4sim-debug`, `i4sim-aids`, `i4sim-preview`, `i4sim-clip`, `i4sim-debug-clip`, the six showcase clips) with main's `routing.cpp` and with this branch's: 1,778 files, SHA-256 identical. No media refresh.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `check_test_input.py` on the test directories: clean. `check_copies.py --base origin/main --term "spatial query budget" --term "resolution-sized units"`: 0 places. `clang-format --dry-run --Werror` on the changed sources: clean.
- `main` (with #349 and the other README trims) merged in before this was opened; one conflict in `labs/i4sim/tests/README.md`, resolved by keeping main's trimmed text and updating its recording paragraph.

CI: see the checks of this pull request.

## Review notes

- One commit carries the behavior change and its recordings, so no commit has a red golden.
- The relief golden's new seed was found with a temporary search case (not committed) that ran the golden's exact setup for seeds 1–200.

---
_Generated by [Claude Code](https://claude.ai/code)_
