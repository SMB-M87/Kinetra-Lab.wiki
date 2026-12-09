# feat(evo): settling and the open world grow their food on plants under flow (#653 step 2b)

*Pull request [SMB-M87/Kinetra-Lab#692](https://github.com/SMB-M87/Kinetra-Lab/pull/692), merged 2026-12-09 from `evo/653-settling`.*

<!--
The description is the record of this change and becomes its design page in the wiki after the
merge. Template and rules: Kinetra's docs/workflow.md#the-pull-request-description and
docs/github.md#tracing-the-work-of-agents. Keep that template, Kinetra's copy of this file and this file the same.
-->

## What and why

Refs #653

Step 2b of #653's plan (merged in #684): settling and the open world grow their food on the plant layer under `--ecology flow`, and every place where energy or grains enter or leave is booked. `--ecology pieces` stays bit for bit.

- **Blocks.** `Plants` holds `PlantBlock`s. An enclosed world has one block over its box; the refactor commit keeps the flow meadow's fingerprint. The open world has one 16 by 16 block per revealed square, made when the square is revealed. Its start plants and soil join the books as `explored` and `grains_explored`; the first squares count as the start.
- **Sleeping squares.** A square no creature sees into, checked at the first tick of each second, is not updated. Its lying fruit, except the hand's, goes back into its cell's plants up to their capacity, the rest into the litter and the grains into the soil. It wakes as it stood. This is the conserved counterpart of the removal of far food, which does not run under flow. Each open block takes its second whole at a tick of its own.
- **Fruit budget.** The open world's plants bear at most `open_fruit_budget` (19) pieces a second. Each second, the bearing chance is scaled by the budget over the summed chances of the second before. `crowd_settings()` scales the budget with the population.
- **Settling.**
  - Sowing puts the sower's `sow_cost` into the plants of its field's cells (`sown`), and a seed ripens into those plants instead of a piece.
  - A field that holds seeds grows 2x (`field_growth`), and 4x with a running engine.
  - Mining's work goes to heat.
  - A working kiln's smoke stops fruit except on a field. It takes `smoke_loss` (2) soil grains a second to "lost" and kills `smoke_dieback` (3%) of the plants a second into the litter.
  - Fields, engines and smoke are cell marks (`PlantMark`), set each tick from the camps.
- **Losses and inputs.** Bare soil (plants below 2 units) erodes 2% a second, rounded up, to "lost". Every cell weathers 0.01 grains a second from rock, exactly over time.
- **Ledger.**
  - Energy: `at_start + light + imported + explored + returned + sown == plants + fruit + litter + heat + eaten`.
  - Bodies: `eaten/Q + body_imported == bodies + body_heat + (returned + sown)/Q`.
  - Grains: `soil + plants + fruit + litter + bodies + lost == at_start + arrived + explored + weathered`.
- **Lifted:** the refusals of `--settle` and `--habitat open` under flow. The speed table times the open rows under flow again, and the window draws the open world's plants. Under flow it draws no gray smoke floor over them, since the plants show the smoke.

## Decisions

Rows appended to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Open world layout | One block of 16 by 16 cells per revealed square, booked as explored; plants spread within a block, and an edge keeps the share of a missing neighbor | The grid does not cover the open world up front (8.7 KB a square). Only recolonizing a bare cell at a seam is slower; exchange across blocks is a follow-up |
| Sleeping squares | Awake while a creature, hunters included, sees into the square, checked once a second in a fixed order; asleep: no update and no catch-up; lying fruit back into plants up to capacity, the rest to litter, grains to soil | Food and tick cost follow the living, not the explored land. Waking the 3 by 3 squares around each creature kept 2.6 times as many cells awake |
| Fruit budget | `open_fruit_budget` 19 pieces a second, scaling the bearing chance by budget over last second's chances; scaled by `crowd_settings()` | A share of the fruit rate is knife-edge (table below), because every creature that wanders off wakes new land |
| Sowing, fields, engines, mining | Sow cost into the field's plants; field 2x, engine 4x growth; seeds ripen into plants; mining to heat | Fields keep their meaning through the plant layer |
| Smoke, erosion, weathering | Smoke stops fruit (except on fields), takes 2 grains a second to lost and kills 3% of plants a second; bare soil erodes 2% a second; weathering 0.01 grains a second | With the soil loss alone, spread kept the smoked plants thick (13 of 20 units against 14 beyond) and the camp did not pale. With the dieback: 6 units on soil 0 against 18 on soil 21, and paler on screen |
| Speed accepted | Open rows 1.5% to 7% slower than pieces; meadow within 3% | Flow is opt-in until #644. The spread is a third of a cell's cost; the follow-up is a faster `kinetra::spread()` |

Mean grazers on seeds 1/2/3 with a share of the fruit rate instead of a budget, waking 3 by 3 squares (pieces 93.6/91.0/92.0):

| Share | 0.015 | 0.02 | 0.0225 | 0.025 | 0.035 | 0.07 |
| --- | --- | --- | --- | --- | --- | --- |
| Grazers | 36/20/21 | 81/54/108 | 112/106/115 | 123/144/156 | ~211 | ~270 |

## Release video

- **Title card** Smoke over the camp
- **Plain narration** In the open world the land now feeds its creatures through plants as well. Where a tribe sows its field the plants grow faster; where its kiln smokes, the ground pales and the plants thin.
- **Programmer narration** The open world holds a block of plant cells per explored square, which sleeps where no creature looks. Sowing, smoke, erosion and weathering are booked like every other flow, and a test re-sums the open world every tick.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j3`: 373 of 373 (after merging main).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 30 of 30.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files. `tidy_changed.py --base origin/main`: 10 runs clean. `check_math.py`: nothing new. `check_docs.py` and `check_copies.py`: clean. The changed sources and tests also compile with Clang `-fsyntax-only -Werror`.
- **Pieces bit for bit.** Census and stored world (`--save-world`, sha256) of seven runs, release builds of the base (`evo/653-bodies`) and of this branch: identical. The runs are a meadow with Demo's hunters, a maze, a rift with tools, patches, a settling open world with hunters, minds with bodies and reward, and the release's open world. Every fingerprint test passes, and the stored open world is byte for byte the same.
- **Flow meadow fingerprint** unchanged: on the refactor commit and after. A new fingerprint of a settling open world of flow with hunters (120 s, seed 6) holds GCC Linux, CLANG64 and UCRT64 to the same world.
- **Books**, re-summed after every tick:
  - Settling open world with hunters, seeds 1-3, 10 simulated minutes. Energy outside bodies and grains are exact, bodies within 1e-9. Squares fell asleep 900 times and woke 857 times along the way; there were catches, returns, explorations and weathering.
  - Also: a world whose squares all sleep, and a block that sleeps and wakes.
- **Unit tests:** sowing goes into the field's ground cells only; sown 2x and engine 4x growth (`light` ratio); smoke (no fruit except on a field, `smoke_loss` to lost, marks cleared); erosion of bare but not covered soil; weathering's exact rate; returned fruit up to capacity.
- **Visible** (cells picked outside the camp's ground, the fire's light, huts and loose pieces, which are drawn over the plants; CI's first run on CLANG64 had picked one in the fire's light): a staged camp (one grazer knowing the ladder to smelting) with a kiln that smoked five minutes, drawn at noon in the open world. A cell in the smoke shows (38, 48, 24) against (25, 78, 22) beyond. The headless twin checks that mean soil in the smoke is below half of that beyond and that its plants are thinner.
- **Calibration** (settling open world, graduates, `--hunters demo`, 600 s, report every 10 s; grazers = creatures - hunters):

  | Seed | Grazers flow / pieces | Meals a second flow / pieces | Hunters flow / pieces | Fires flow / pieces | Fields, kilns |
  | --- | --- | --- | --- | --- | --- |
  | 1 | 99.8 / 93.6 (+7%) | 13.75 / 13.81 (0%) | 2.5 / 3.2 | 1 / 19 | 0 under both |
  | 2 | 91.8 / 91.0 (+1%) | 12.98 / 13.81 (−6%) | 2.6 / 3.4 | 3 / 17 | 0 under both |
  | 3 | 98.8 / 92.0 (+7%) | 13.88 / 13.66 (+2%) | 2.6 / 2.9 | 2 / 30 | 0 under both |

  Findings for #644, not tuned here ([comment](https://github.com/SMB-M87/Kinetra-Lab/issues/644#issuecomment-7560464724)):
  - Fires are far fewer under flow in the 100-creature world; gathering is half and fire tries a quarter.
  - No fields or kilns appear within 10 minutes under either ecology.
  - Hunters sit at the rescue floor of 2 under both.
  - In the speed table's 3000-creature open world the opposite holds: after 10 minutes flow has 1,621 camps and 262 fires against 805 and 70. Its tick costs 12.1 ms against 4.5 ms, almost all in the settling logic (`settle`, `free_site`, `lit`), with 0.25 ms in `Plants::update`.
- **Speed** (`--speed-table --seconds 10`, release, five rounds alternating pieces / flow, best of five; ticks a second):

  | World | Creatures | Pieces | Flow | Flow vs pieces |
  | --- | --- | --- | --- | --- |
  | meadow | 100 | 26,750 | 27,061 | +1.2% |
  | meadow | 300 | 7,474 | 7,510 | +0.5% |
  | meadow | 1,000 | 2,019 | 1,973 | −2.3% |
  | meadow | 3,000 | 593 | 583 | −1.7% |
  | open | 100 | 27,895 | 26,010 | −6.8% |
  | open | 300 | 7,889 | 7,774 | −1.5% |
  | open | 1,000 | 2,027 | 1,944 | −4.1% |
  | open | 3,000 | 570 | 545 | −4.4% |

  The open rows miss the 3% target, and that is accepted (decision row). A cell costs about 45 ns a simulated second, of which `kinetra::spread()` over two grids is about 18 ns. The follow-up is [Kinetra#254](https://github.com/SMB-M87/Kinetra/issues/254), a spread by index arithmetic.
- **Growth after 10 simulated minutes** (the risk asked for #644):

  | World | Blocks (memory) | Awake | Cells updated a tick | `Plants::update` | Tick, flow / pieces |
  | --- | --- | --- | --- | --- | --- |
  | 3000-row open | 1,634 (13.9 MB) | 333,568 cells | 5,559 | 0.25 ms | 12.1 / 4.5 ms |
  | 100-row open | 270 (2.3 MB) | 88 | 375 | 0.020 ms | 0.047 / 0.040 ms |

- Deferred to #644: eight-seed comparisons; settling census on longer runs; flow with `--movement body` and `--brain-kind mind`.

## Review notes

- Look first at `Plants::rest`, `return_fruit`, `set_marks`, `sow_field` and the new part of `update_cell` in `labs/evo/src/ecology.cpp`. Then look at `World::rest_squares`, `cover_revealed` and `plant_marks`, and the hooks in `tick`, `explore`, `mine_stone`, `settle` and `ripen_fields` (`world.cpp`, `settling.cpp`).
- The 2b plan asked for `open_fruit_share`; the orchestrator agreed to the budget instead (see the share table). Waking by the 3 by 3 squares around a creature was replaced by waking by sight to bring the cost down. `smoke_dieback` is new beyond the plan: without it the camp did not pale.
- The open world's blocks update whole at a tick of their own; the enclosed block still updates a slice a tick, which keeps the flow meadow bit for bit.
- Follow-ups:
  - Kinetra: `spread()` by index arithmetic, [Kinetra#254](https://github.com/SMB-M87/Kinetra/issues/254) (filed by the orchestrator; this session has no Kinetra access).
  - Spread across block seams.
  - The settling gap above (#644).

For the next worker:
- Calibrating a setting means a rebuild of `build-release` (about a minute). `cal.sh`-style census runs: `kinetra_evo --graduates --habitat open --settle --hunters demo --ecology flow --seed N --seconds 600 --report 10`, columns 2 (creatures), 14 (eaten) and 16 (hunters).
- The speed table's worlds come from `crowd_settings()`: any new world-level rate must be scaled there too. An unscaled fruit budget starved the 3000-row open world.
- A probe program linked against `build-release`'s static libraries (`libkinetra_evo_school.a`, `libkinetra_evo_logic.a`, the other labs' `*logic*.a`, `libkinetra_simulation.a`) times `Plants::update` on a copy of the world's `Plants`. `gdb -p PID -batch -ex "bt 8"` in a loop is a working sampler here; there is no `perf`.
- `GridCell` is `{row, column}`; the squares map in `Plants` and `rest()` takes `{column, row}` pairs, as `OpenTerrain` does.
- Tests: `hunter_rescue_below` rescues hunters into a world with `founders = hunters = rescue_below = 0`. Set it to 0 too for a world without creatures. clang-tidy wants `std::uint64_t{30} * ticks_per_second`, not an int product.
- The flow meadow's fingerprint test runs 60 s, and weathering at 0.01 grains a second adds its first grain at second 100: the fingerprint held only because the test is shorter. A longer flow fingerprint (step 3's world v8) sees weathering, and erosion where plants are below 2 units.
- Step 3 must store the blocks (by square), `awake`, the marks' list, `fruit_share_`/`chances_` and `weathering_` (or recompute them) for a mid-life restore of a flow open world.

Sessions: https://claude.ai/code/session_01X7aQDDSAhP5gdwxgAepC8j

https://claude.ai/code/session_01X7aQDDSAhP5gdwxgAepC8j

---
_Generated by [Claude Code](https://claude.ai/code)_
