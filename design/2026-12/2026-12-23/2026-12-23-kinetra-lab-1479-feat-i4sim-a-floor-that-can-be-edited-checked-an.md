# feat(i4sim): a floor that can be edited, checked and written, headless

*Pull request [SMB-M87/Kinetra-Lab#1479](https://github.com/SMB-M87/Kinetra-Lab/pull/1479), merged 2026-12-23 from `feat/492-floor-edit`.*

## Problem

i4sim can only load a floor from a file. The blueprint editor needs a floor that can be changed, checked and written, without a screen. This is step 1 of the plan in #1472.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What an edit returns | A new `Blueprint` with the piece it touched and the ids that went, or a typed `EditRefusal` | Kinetra's undo history keeps values; the screen words the refusal |
| How a piece is named | Its kind and its index in the floor's list | Zone ids are not unique in a file. A move keeps the index; a delete shifts the ones after it |
| A station's stop | Below, left, above, right: the first side that is on the floor, not blocked, without a piece and without another station's stop | TURN takes the next one. A station that moves or is copied tries its own side first |
| A piece on a stop | Refused (`station_stop`) | An edit never covers a stop; walls around it can still close it off, and that is a problem of the floor |
| A mover that reaches into a cell | The cell counts as occupied | Shipped movers stand off the grid, several to a cell |
| A station in cells that are not square | Every cell that the simulation blocks for it must be free, as its own cell must | The simulation blocks a square of the cell's longest side; `FloorPlan` says which cells those are |
| An edit that makes a station already on the floor block more cells | Refused when a mover's or a stop's box reaches into such a cell (`cell_occupied`, `station_stop`) | In cells that are not square, a station under a wall blocks its second cell once the wall goes |
| A piece in the last column or row, in cells that are not a whole number wide | The edit makes the floor's side reach at least to the piece's far edge, in the last digits of a `float` | The far edge is rounded apart from the side, and from about 262 m the difference passes the 0.01 mm that the file format allows |
| How `floor_problems` finds a route | The connected cells once per mover model, with `WeightedGrid::search`. Where they do not decide (a piece off the grid, a stop next to its mover), `clearance_route` does, as in the simulation | One search per mover and stop took seconds on a large floor |
| Opening a floor | Movers and stations stay as they are; the zones become one wall per cell that they block | The blocked cells come from `FloorPlan` itself, so there is no second notion of them |
| A smaller floor | Movers, walls and stations that no longer fit are removed and named in `Edit::removed`. A station that only loses its stop turns to a free side first | The screen can say what went, and undo brings it back |
| A station that stands beside the floor | Resizing keeps it while its stop is on the floor and the file's limits allow it | The simulation runs such a floor |
| A station that some mover reaches, but an order does not | `stations_apart`: the station, the station `from` which it cannot be reached, and the mover's model; once per station | One mover carries an order past all its stations, and the simulation picks a station without looking for a route. A screen can say "An APM4220 at Kuka_1 cannot reach Viper_1" |
| Largest floor | 10,000 cells, and 10,000 units of a kind | A snapshot reads at most 10,000 zones |
| A mover larger than the floor's `moverMaxExtent` | Allowed when it fits a cell; the value stays | Raising it would move the stops of the shipped stations, for `1680x960-` off the floor |
| Missing stations | Reported for each kind that supports a step of a recipe which no station on the floor supports | A lever can be placed by two kinds |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every edit and every refusal, new ids, resizing | `floor_edit_tests.cpp` | Targeted |
| Read, write, read gives an equal floor for all shipped blueprints and fixtures; same messages as `load_blueprint` | `floor_format_tests.cpp` | Targeted |
| Opening keeps units, blocked cells, borders, junctions and corridors, and the same fingerprint after 400 ticks | `floor_edit_tests.cpp`, all shipped blueprints and fixtures | Targeted |
| Each problem is found; the five factory floors have none; a showcase misses only its stations | `floor_problems_tests.cpp` | Targeted |
| A stop is out of reach exactly when the simulation finds no route, on 363 random floors; the largest floor cut in two is judged in time | `floor_problems_tests.cpp` | Targeted |
| A wall or a stop in the last cell keeps the floor writable, in cells that are not a whole number wide | `floor_rules_tests.cpp` | Targeted |
| Any row of edits leaves a floor that the simulation takes, in square and other cells; sizes, stations beside the floor and a floor cut in two | `floor_rules_tests.cpp` (tester) | Targeted |
| The starting floor finishes orders with a fixed seed | `floor_edit_tests.cpp` | Targeted |
| Broken text never crashes the reader, and what it reads can be written, reads back equal and opens | Blueprint fuzz target | Targeted |

## What and why

Part of #492

- `floor_edit.h`: open a floor, a starting floor, place, move, copy, turn, delete, resize, and what is in a cell.
- `floor_problems.h`: no movers, a missing kind of station, a mover in a blocked cell, a stop that no mover reaches, a station that an order cannot reach. It asks `FloorPlan` for blocked cells, and gives the same answer as the simulation's `clearance_route`.
- `blueprint.h`: `parse_blueprint` reads text and shares all its code with `load_blueprint`; `format_blueprint` writes today's JSON. The definitions got `==`.

Nothing in `presentation/`, `control/` or `simulation/` changed, and no golden or fingerprint test changed.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`: rows of more than one area, because of `CMakeLists.txt`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev -j4 --target` with the 15 targets that `verify_impact.py` names | passed, no warnings |
| `ctest --preset dev -j4 -R '(^kinetra_(i4sim\|bench))\|(^kinetra_verify_impact$)'` | 596 of 617 passed; the 21 `kinetra_i4sim_pressure` cases failed to open their blueprint, see the next row |
| `cd build-dev && ./kinetra_i4sim_pressure_tests` | 21 of 21 passed. The failure is the local setup: with `CCACHE_BASEDIR` set, the tests' `__FILE__` is a relative path, which CTest's working directory does not resolve |
| `kinetra_i4sim_floor_tests` (new) | 61 cases, 49,845 assertions passed; also with `ctest --preset dev -j4 -R '^kinetra_i4sim_floor:' --repeat until-fail:5` |
| `cmake --build --preset fuzz --target kinetra_i4sim_blueprint_fuzz`, `ctest --preset fuzz -R '^kinetra_i4sim_blueprint_fuzz:'` | passed, 17,604 inputs; four runs of 4 minutes with other seeds, 863,313 inputs, found nothing |
| `tidy_changed.py --base origin/integration/i4sim-blueprint-editor` | 9 runs clean |
| `clang-format --dry-run --Werror` on the changed C++ files | passed |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py` (same base), `check_docs.py` | passed; the mathematics allowlist did not change |

The graphics suite was not run: nothing that draws changed. The first four commits were built together, not one by one; of the four fixes after the tester, each was built and tested in the floor suite. The six commits after the review were built and tested together.

Checked by hand after the review, not in a test:

- `floor_problems` agreed with a route per mover and stop on 135,000 random floors in nine cell sizes.
- 12,582 floors with cells of 100 to 500 mm and 1,101 to 10,000 columns could all be written with a wall in the last column.
- Before the fix the two tests that shared a file failed 37 times in 100 parallel rounds, and no round of 100 failed after it.
- `floor_problems` in a release build:

| Floor | Before | After |
| --- | --- | --- |
| `8640x4800`, no problem | 0.7 ms | 1.8 ms |
| `8640x4800`, walls round all 64 stops | 412 ms | 1.8 ms |
| 100 × 100 cells, a wall across, 20 stations behind it, 53 movers | 1.7 s | 4 ms |
| The same with 203 movers | 7.0 s | 7 ms |
| 100 × 100 cells, a wall across, 40 stations, 203 movers of 7 models | 7.3 s | 36 ms |
| 100 × 100 cells, a wall across, 200 stations, 1,500 movers of 7 models | not measured | 58 ms |
| 100 × 100 cells, a wall across, 468 stations, 1,500 movers of 7 models | not measured | 118 ms |

Checked by hand before the review: two complete floors in one, with a wall between them, stop finishing orders within five minutes (11, 2 and 12 orders for seeds 1 to 3), so `stations_apart` is right there too. Of 150 floors with random walls and stations, 118 had no problem; 8 of those still came to a standstill, or left a mover without a route, within ten minutes. Every station can be reached past the walls there, so this is movers blocking each other, which `floor_problems` does not judge.

## Review notes

### For the next worker

Step 2, the screen:

- Start with `open_floor(load_blueprint(path))` or `starting_floor(name)`. Every edit takes a floor and returns `EditResult`, a `std::variant<Edit, EditRefusal>`. Push `Edit::floor` on the undo history and select `Edit::piece`; after an undo or a delete, check the selection again, because it is an index.
- Cells are cell numbers of `kinetra::WeightedGrid`, as in `FloorPlan` and picking. `floor_cell(floor, position)` gives the one under a point, `pieces_in(floor, cell)` what is there, with the piece that stands in it first.
- `place_unit(floor, model, cell)` places movers and stations; `place_wall` places one cell, so a stroke calls it per cell and skips the refused ones.
- `floor_problems(floor)` took 2 ms on `8640x4800` in a release build, and 4 to 60 ms on floors of 100 × 100 cells with up to 200 stations: call it after an edit, not every frame.
- An edit in the last column or row can make `dimension` a rounding step or two larger, in cells that are not a whole number wide: hundredths of a millimetre at 262 m, about a millimetre at 5 km. Take the number of columns from the grid, not from a comparison of `dimension`.
- `FloorProblem::from` is set only for `stations_apart`; `model` is then the mover's model, and for `station_missing` the station's.
- In cells that are not square a station blocks a second cell; `pieces_in` names the station only in its own cell. No shipped floor has such cells.
- `Simulation` throws on a floor with `mover_blocked`; the other problems only keep orders from finishing.
- `format_blueprint` throws `std::runtime_error` for an empty name or one that is not UTF-8, so check a typed name first.
- The shipped stations have their stop in a diagonal cell or farther away. The first TURN or move brings it to one of the four sides.
- With `CCACHE_BASEDIR` set, run the pressure tests from `build-dev`, not through CTest.

### Known limits

- A floor without a reported problem can still lock up: 8 of 118 random floors did. Every station was reachable past the walls, so movers blocking each other is the likely cause; this was not traced. `floor_problems` does not judge it.
- `resize_floor` works out the size of a grid of n cells itself (`length_of`, with `std::nextafter`), because Kinetra has no function for it. It moves to Kinetra before the train goes to `main`, not before this step merges: a small Kinetra step beside step 2, which moves the engine pointer anyway. The last column does not wait for it.
- `floor_problems` grows with stations × stations and stations × movers: 118 ms (release) with 468 stations and 1,500 movers on 100 × 100 cells. It was not measured in the browser.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpVxgNmhUQrk2znAUR) · [tester](https://claude.ai/code/session_01PNJvEpdpTWUSW5SRLW8h2B) · [reviewer](https://claude.ai/code/session_01PNJvEoUsfjyrqugbNmumYm) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
