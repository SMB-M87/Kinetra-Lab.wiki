# refactor(i4sim): adopt Kinetra's box moves and box routes

*Pull request [SMB-M87/Kinetra-Lab#314](https://github.com/SMB-M87/Kinetra-Lab/pull/314), merged 2026-12-02 from `refactor/i4sim-box-moves-routes`.*

## What and why

Refs #241. Step 3 of i4sim's class split, Lab's half of slices 2 and 3 ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)): i4sim adopts the box moves that SMB-M87/Kinetra#142 extracted from it (`clear_box_move`, `swept_path_overlaps`, `box_body`, in [physics.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/simulation/physics.h)) and the box routes of SMB-M87/Kinetra#143 (`route_around_boxes`, `shortest_clear_path`, `fitting_point`, `WeightedGrid::cell_size`, in [box_route.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/simulation/box_route.h)). Lab's pointer is already at the merge of both (#311), so this pull request changes only i4sim and its documentation. **No recorded result changes and no capture changes.**

One commit per Kinetra pull request, each a mechanical replacement of the code that pull request took from i4sim:

1. **Box moves (Kinetra#142).**
   - `safety_stop.cpp`: `clear_move` goes; SAFETY STOP calls `kinetra::clear_box_move` with its `flush_mm` (0.001 mm) as the new `flush` argument.
   - `traffic.cpp`: `box_over` goes for `kinetra::box_body`. `Traffic::refuge_clear` tests each other corridor's exit pocket against the whole retreat with `swept_path_overlaps`, and the movers leg by leg with the index queried over `swept_box_bounds` (in place of the hand-built `Aabb`).
   - `make_way.cpp`: `crosses_region` goes for `swept_path_overlaps`.
   - `goals.cpp`: `Goals::parking_conflict`'s leg loop is one `swept_path_overlaps`.
2. **Box routes (Kinetra#143).**
   - `routing.cpp`: the `shortest_clear_path` template and the body of `refine_route` go; `refine_route` is now one call of `kinetra::route_around_boxes` with i4sim's options: `clearance` 2 mm, `corner_margin` 3 mm (named `corner_margin_mm`) and `max_nodes` 256 (named `refine_node_budget`). The cell size it reads is the grid's (`WeightedGrid::cell_size`), the blueprint's cell size the floor plan built the grid with.
   - `simulation.cpp`: `fitting_goal` goes; `Simulation::send_manual` calls `kinetra::fitting_point`.

Each commit also names the functions in the i4sim README (SAFETY STOP, waiting for a producer, the Shift-click control) and in `docs/factory-simulation-architecture.md` (corridor recovery's refuge check, route refinement with its three options, manual goals).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Keep `refine_route` | Yes, as a four-line wrapper that fills `BoxRouteOptions` from the mover | `grid_route` and `clearance_route` both refine; one place holds i4sim's tolerances, as named constants beside it |
| `refuge_clear`'s order | Exit pockets first, over the whole route with `swept_path_overlaps`; then the movers leg by leg | The function returns one boolean and its tests have no side effect, so the order changes no result; the pockets are a handful of boxes, the movers need a query per leg |
| `routing.cpp`'s include of `<limits>` | Dropped (only the removed Dijkstra used it); `box_route.h` and `<cstddef>` added | Include what is used |

**The mathematics allowlist does not shrink**: none of its 67 lines was in the removed code (`clear_move`'s slab test, the Dijkstra and `fitting_goal`'s clamp held no counted case; `check_math.py --list` is unchanged for i4sim).

## Recording

Nothing recorded changes.

- **Golden and pressure lines.** `KINETRA_PRINT_GOLDEN=1 ./build-headless/kinetra_i4sim_golden_tests` and `... kinetra_i4sim_pressure_tests` (Release): the 12 golden and 20 pressure lines printed at the base and after **each** refactor commit are identical (`diff` of the whole output, source paths normalized).
- **Standard sweep**, Release, after each refactor commit: `./build-headless/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`** on `99ac7a8` and `b587af3`.
- **Every `kinetra_i4sim` case**, Release, after each refactor commit: `ctest --test-dir build-headless -R i4sim -j4`, **268/268 passed**, the contact soak (`kinetra_i4sim_contact`, 9 cases) among them.
- **i4sim captures.** `xvfb-run -a ./build-graphics/kinetra_capture DIR` with all 12 i4sim scenes (`i4sim`, `i4sim-debug`, `i4sim-aids`, `i4sim-preview`, `i4sim-clip`, `i4sim-debug-clip` and the six showcase clips), from the branch and from `main` (`c2fa35d`) built the same way: `diff -r` finds **no difference** (1778 files).

## Cost

`kinetra_i4sim_motion_benchmark --ticks 200000`, Release (headless preset), `main` (`c2fa35d`) and the branch alternated five times on the same machine; the median `elapsed_ms` per layout and seed. Every result column is identical in all twenty runs of each configuration.

Default configuration (exercises SAFETY STOP's `clear_box_move` every tick, and `route_around_boxes` for departures and obstructed movers):

| Layout, seed | `main` | Branch | Change |
| --- | ---: | ---: | ---: |
| test-environment, 42 | 336 | 303 | −9.8% |
| test-environment, 915839214 | 315 | 292 | −7.3% |
| 3840x2400, 42 | 896 | 893 | −0.3% |
| 3840x2400, 915839214 | 888 | 912 | +2.7% |
| 8640x4800, 42 | 10348 | 11177 | +8.0% |
| 8640x4800, 915839214 | 10764 | 11341 | +5.4% |
| **Total** | 23547 | 24918 | **+5.8%** |

Every policy (`--profile reciprocal --parking-traffic --junction-traffic --corridor-traffic --make-way --departure-check`; exercises also the refuge check, the exit pockets, MAKE WAY's region test and the parking conflict):

| Layout, seed | `main` | Branch | Change |
| --- | ---: | ---: | ---: |
| test-environment, 42 | 669 | 682 | +1.9% |
| test-environment, 915839214 | 687 | 668 | −2.8% |
| 3840x2400, 42 | 1568 | 1564 | −0.3% |
| 3840x2400, 915839214 | 1520 | 1549 | +1.9% |
| 8640x4800, 42 | 22524 | 23160 | +2.8% |
| 8640x4800, 915839214 | 22953 | 22821 | −0.6% |
| **Total** | 49921 | 50444 | **+1.0%** |

The large floor's +5 to +8% under the default configuration is not the replaced code. A control build, the branch with the old `safety_stop.cpp` and `routing.cpp` restored, runs `main`'s code on every path the default configuration takes (the other changed functions run only under the traffic policies), and on `8640x4800`, seed 42, alternated three times, it took 11336 to 11661 ms against `main`'s 10163 to 10869 and the branch's 10858 to 11921. With only `safety_stop.cpp` restored it took 10963 to 11032 (four runs) against `main`'s 10499 to 10554 and the branch's 11196 to 11568. On this cloud machine, code placement moves this run by up to 10%; the replaced functions are the same arithmetic, out of line in Kinetra plus a check of their input. The policy runs, with every changed function in use, are within 3% per run. The standard sweep took 131 s and 135 s (budget 150 s).

## Verification

Ubuntu 24.04, GCC 13; Kinetra pointer `4507e4c` (unchanged by this pull request). After #311 merged, `origin/main` (`c2fa35d`, with #312) was merged into the branch; the runs below are on the merge.

- After each refactor commit: goldens, pressure lines, every i4sim case and the sweep above.
- `cmake --preset dev && cmake --build --preset dev` (whole tree, 160 compile units, Lab and Kinetra warnings on): passed, **no warnings**.
- `ctest --preset dev -LE soak -j4`: **575/575 passed** (the preset's filter ran the 15 soak cases too, the contact soak among them).
- `cmake --preset graphics && cmake --build --preset graphics` (whole tree): no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on every tracked C++ file (257): clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git grep` for `clear_move\b`, `box_over`, `crosses_region`, `fitting_goal` in Lab: nothing. `git diff --check`: clean.
- `python3 tools/verify/verify_impact.py`: Targeted (i4sim logic, and the two Markdown pages); its commands (`check_docs`, `check_copies`, the i4sim targets in `dev` and `ctest --preset dev -R '^kinetra_i4sim'`) are covered by the runs above.

## Review notes

- Compare the removed code with Kinetra's: `git show 99ac7a8^:labs/i4sim/src/simulation/safety_stop.cpp` against `clear_box_move` in Kinetra's `src/simulation/physics.cpp`, and `git show b587af3^:labs/i4sim/src/simulation/routing.cpp` and `...simulation.cpp` against Kinetra's `src/simulation/box_route.cpp`. The arithmetic is the same expressions in the same order; the tie rules (y cut on an entry tie, x on an overlap tie; the first of equal paths; the first of equally near fitting points) are i4sim's.
- What differs is validation only, on paths no run takes: `clear_box_move` throws for a nonfinite argument or a negative extent, gap or flush; `route_around_boxes` for a nonfinite start or waypoint or a negative tolerance; `fitting_point` for nonfinite or negative half extents, and it returns nothing for a blocked or out-of-grid target, which `send_manual` already rejects as `blocked` before the call. i4sim's mover positions, routes and half extents are finite, and its tolerances are positive constants.
- `box_body` sets `Shape::box` where `box_over` left the default shape; `swept_box_overlaps` reads only the position and half extents, so the pockets test the same.

---
_Generated by [Claude Code](https://claude.ai/code)_
