# docs(evo): plan for energy and matter that flow and are conserved (#653)

*Pull request [SMB-M87/Kinetra-Lab#684](https://github.com/SMB-M87/Kinetra-Lab/pull/684), merged 2026-12-09 from `evo/653-energy`.*

<!--
The description is the record of this change and becomes its design page in the wiki after the
merge. Template and rules: Kinetra's docs/workflow.md#the-pull-request-description and
docs/github.md#tracing-the-work-of-agents. Keep that template, Kinetra's copy of this file and this file the same.
-->

A plan only: this draft holds the plan of #653 and its decision rows in `labs/evo/decisions.md`. The steps below are each a pull request of their own, by a fresh worker.

## Problem

Food in Evo appears from nothing: `World::grow_food()` adds `food_per_second` pieces at free points or in patches (#561), fields ripen seeds (#563) and the hand scatters pieces. Energy enters and leaves in about ten places in `labs/evo/src/world.cpp` and `settling.cpp`, and nothing balances them:

| Where | Today | Not conserved because |
| --- | --- | --- |
| `grow_food`, `ripen_fields`, `scatter_food` | a piece of `food_energy` appears | no source |
| `eat` | `min(limit, energy + food_energy)` | what is above the limit vanishes |
| `hunt` | the hunter gains `prey_energy * mass` (0.6) | unrelated to what the prey held; the rest of the prey vanishes |
| `breed_and_die` | the parent pays what the child gets | balanced, but a death (starved below zero, aged, caught) takes its energy away |
| `tick` | rest, speed and call cost, mining, sowing | spent into nothing, not into heat |
| `founder_creature`, `rescue` | a body with `birth_energy` | no source |
| open world `grow_food` | far pieces are removed to grow near | food vanishes |

There is no matter at all, no light, no temperature, and no number a test or the observatory could hold to a budget. #653 asks for a world with a budget: light from a star fixed by plants, passed up the food web with losses, and returned with matter to the soil, visible and checked.

It leans on four issues that are not done and not in this sprint: #642 (a star per universe), #632 (the ground layer), #637 (carcasses), #645 (scavengers). The plan takes the smallest part of each that a budget needs and leaves the rest to them:

| Issue | Taken by #653 | Left for the issue |
| --- | --- | --- |
| #642 | one star per world, a day of light and a temperature that follows it | seasons and axial tilt, a star per universe, luminosity as a law, the multiverse |
| #632 | one soil nutrient per cell of the plant grid, erosion of bare soil, smoke's loss | wear by feet and roads, moisture, climate and regions, the other overlays |
| #637 | a dead body's energy and grains go at once into the litter of its cell | a carcass that lies, shows its cause and fades; birth at half size |
| #645 | the ledger split by level (plants, grazers, hunters) | scavengers as a level, eating by size |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Today's world and its fingerprints | `--ecology pieces\|flow` (`WorldSettings::ecology`), `pieces` the default until the #644 batch decides | Every step proves that every fingerprint, the stored open world, the school duels and the speed table hold bit for bit, as `--movement` and `--brain-kind` did; the batch gets today's world as its control. A re-recording now would cost all 51 fingerprint references in `labs/evo/tests`, `worlds/open.world`, the duels and the speed table, before anyone has seen the flow world live; if the version makes `flow` the default, that happens once, together with #651 step 4's holding of the schools |
| What creatures eat | Fruit: pieces of today's radius and `food_energy`, born by the plants of a cell at a free point in it, at most `fruit_per_cell` pieces on a cell | Smell, the attractor, a mind's attended food, `eat()` and the index of places keep their meaning, so the schools' lessons hold; #653 adds no sense (light and temperature are not inputs), so brains, lessons and genomes stay as they are; a piece needs no new state (its cell follows from its position, its grains are a constant). Patches become what plants make: `--patches` with `flow` is refused |
| Plants as a layer | A grid of 2-unit cells: plants (energy quanta), soil grains, litter (energy quanta and grains), fruit count; 640 cells in the meadow, 19,200 in the speed table's 3,000-creature world, 16 by 16 per explored square of the open world | Two bodies per cell is fine enough to see plants spread; the open world allocates a block with the square it explores, as its terrain does |
| Cost per tick | Each cell is updated once a simulated second: one slice per tick, as many slices as a second has ticks (derived from `tick_seconds`, not a fixed 60), in a fixed order (320 cells a tick in the largest world at 60 ticks a second); plants spread by moving a share of a full cell to its four neighbors, exactly. The world keeps every compartment's total incrementally, updated by each booking, and never re-sums the grid in a tick; only the conservation test re-sums cells and bodies and compares | Every cell every tick would cost the largest world more than half its tick (19,200 cells against 0.5 to 1.8 ms); the slices cost no spike, and a fixed order keeps the three compilers alike. Target: at most 3% on every row of the speed table with `--ecology flow` against `pieces` |
| Where the grid lives | Kinetra: a dense grid of cells over a rectangle (`kinetra::CellGrid<T>`, row-major, `cell_of(point)`, neighbors) and an exact integer spread to the four neighbors that keeps the sum, in its own pull request before step 1; growth, decay and fruit stay Evo's | A raster that moves amounts between neighbors is a mechanism without a game rule (boundary rule), and Kinetra has `grid_cell` but no field of values |
| Nutrient units | Whole grains, `std::int32_t` per cell and body, `std::int64_t` sums; a piece of fruit carries `fruit_grains` | The nutrient ledger is then an equality: soil + plants + fruit + bodies + litter + lost = start + weathered + arrived, every tick |
| Energy units | Outside creatures (light taken, plants, fruit, litter, heat) in quanta of 2^-16 units, `std::int64_t`; a creature's energy stays `float`, and every change is booked as `double(after) - double(before)` (exact for two floats within 2^29 of each other); what a receiver did not take (above its limit, below zero, rounding) is booked to heat | The creatures' float is what senses, brains and thresholds read; changing its type changes today's world. Booking the rest to heat balances each transfer by construction, so the test catches a transfer nobody booked (order of a unit), not rounding |
| "Within rounding" | light taken + arrivals − (plants + fruit + litter + bodies + heat) within 1e-9 of the energy that flowed in the run, checked every tick; the integer part exactly | Only the double sums round. The world is bit for bit the same on GCC (Linux), CLANG64 and UCRT64, so the residual is too, and the test runs in the CI gate on all three |
| The star | One per world, day of `day_seconds` (240): light at noon times `max(0, kinetra::sin(2π t / day))`; temperature `T_mean + T_swing * sin(...)` in kelvin, lagging the light by an eighth of a day | One `kinetra::sin` per tick per world. A day of four minutes shows 2.5 days in the ten simulated minutes a release stores |
| Arrhenius | Growth, respiration and decay rates times `kinetra::exp((E/R) (1/T_ref − 1/T))`, `E/R` = 6,000 K, `T_ref` = 293 K (about doubles per 10 K), once per tick per world | Kinetra's `exp` (a double result rounded once to float) is how every Evo use of an exponential stays deterministic (Schwefel's factors of #650 already); one call per tick needs no table |
| Bodies, death and dung | A body holds grains up to `body_grains * mass`; a meal's surplus grains drop as dung into its cell's soil; a birth needs grains as well as energy; a death puts the body's energy and grains into the litter of its cell; litter decays into heat and soil grains by Arrhenius | Two currencies matter only when both can limit (stoichiometry); the litter is the smallest part of #637 that closes the books |
| Hunters | A catch passes `catch_share` of the prey's own energy and grains to the hunter, the rest to litter | A fixed 0.6 units creates or destroys energy at every catch; the share is a rule, the efficiency it yields is measured |
| Losses and inputs | Kiln smoke stops fruit in its reach and takes `smoke_loss` grains from the soil there to "lost"; bare soil (plants below a cover) erodes to "lost"; every cell weathers `weathering` grains a second from rock; founders, rescue and the hand are imports | So the soil can run down where tribes overgraze and smoke, and recovers slowly, and the books still balance |
| Settling under `flow` | Sowing puts the sower's `sow_cost` into the plants of its field's cells; a field's cells grow at `field_growth` (2) and an engine's at twice that; nothing else of the ladder changes | Fields keep their meaning (more food where a tribe works), now through the plant layer |
| Calibration | Under `flow` at default settings, the meadow's fruit energy per simulated second, averaged over a day, is set within ±20% of today's `food_per_second * food_energy`; step 1 states the measured value | Populations stay comparable, so the #644 comparison of flow against pieces measures the budget, not more or less food |
| Trophic efficiency | Measured: the observatory writes per minute what each level took in and passed on; efficiency = the next level's intake over a level's intake | Lindeman's ~10% is a finding; eight seeds wait for #644 |
| Stored worlds | World v8 holds the grids, the star's clock and the plants' random stream; `pieces` worlds are written as before, v2–v7 read as before; a `flow` world stays one; until step 3 a `flow` world refuses to be stored (`--save`, the window's store) | As movement and brains treat their kinds; storing the layers is the last step, so the first ones are judged by sight |

## The steps, one PR each

Five pull requests: 0 (Kinetra), 1, 2a, 2b, 3.

Every step: `--ecology pieces` stays bit for bit (every fingerprint test, world hash before and after); math only through Kinetra's public functions; decisions appended to `labs/evo/decisions.md`; eight-seed comparisons deferred to #644.

### Step 0 (Kinetra): a grid of cells and an exact spread

- `kinetra::CellGrid<T>` in `kinetra/simulation/`: cells of one size over an `Aabb`, row-major, `cell_of(point)`, `center(cell)`, four neighbors; `spread(grid, share)` for integer `T` that moves `floor(amount * share / 4)` to each neighbor inside the grid, in a fixed order, sum kept exactly.
- Tests: sum before equals after on random grids, edges and corners, a point on a cell's border, the order, a grid of one cell. Its test target goes into Kinetra's impact table.
- Merged before step 1; step 1's Lab PR records Kinetra main.

### Step 1: a star and plants (`--ecology flow`, enclosed habitats)

- `WorldSettings::ecology`, `--ecology`; refusals: `--patches`, `--settle` and the open habitat (until step 2b), storing (until step 3).
- The star and temperature; the plant grid with soil grains and litter; growth by light, grains and Arrhenius (Liebig: the scarcer one limits); respiration and dieback into litter; spread to neighbors; fruit as pieces from the plants' stream (`plants_`); food at the start as fruit of the seeded plants; defaults calibrated to today's food energy a second (±20%), with the measured value in the PR.
- The ledger for what step 1 holds (light, plants, fruit, litter, soil, heat), with creatures' eating and metabolism booked; founders and rescue as imports.
- **Visible**: the meadow darkens at night and brightens by day; plants as a green layer under the creatures, soil paler where it is poor; fruit appears on green cells. Check: a graphics test draws the layer at noon and midnight (`kinetra_evo_graphics`).
- **Tests** (headless): plants grow by day and shrink at night; a single seeded cell spreads to its neighbors within a stated time; a cell without grains grows nothing; a warmer world (T_mean + 10 K) grows faster by about two; the nutrient ledger is exact and the energy residual within bound for 10 simulated minutes on seeds 1 to 3; one fingerprint of a flow meadow with the default movement and brain kind, recorded (combinations with `--movement body` and `--brain-kind mind` go to the #644 batch); all pieces fingerprints unchanged.
- **Speed**: the speed table with `--ecology flow`, best of five against `pieces`, release preset; target at most 3%.

### Step 2a: bodies in the budget (enclosed habitats)

- Grains in bodies, births that need both, dung, a death into the litter, hunters by `catch_share`, the hand's food as an import.
- The ledger now covers every place a creature's energy and grains change, in the meadow, maze and rift, with hunters.
- **Visible**: where many died, the green comes back stronger. Check: a headless test that a cell with litter grows more within a minute than its twin without.
- **Speed**: the meadow rows of the speed table with `flow`; same target.

### Step 2b: settling and the open world

- Fields and engines through the plant layer, smoke and erosion to "lost", weathering; the open world's blocks per explored square; the open world's removal of far food is off under `flow`. The refusals of `--settle` and the open habitat with `flow` go.
- The ledger covers every row of the table under Problem; the conservation test runs in the settling open world with hunters too.
- **Visible**: the ground under a busy camp pales and its plants thin. Check: a graphics test of the settling open world.
- **Speed**: the open settling rows of the speed table with `flow`; same target.

### Step 3: seen and measured, and stored

- The flows panel in the window: a diagram per minute of light taken → plants → grazers → hunters, with litter, soil and heat, widths by energy; the trophic efficiency per level beside it.
- The observatory's `ledger.jsonl`: compartments, flows and efficiency per minute; `kinetra_evo_observatory` reads it.
- World v8 stores a flow world (grids, star clock, `plants_` stream); a stored-mid-life test, byte for byte round trip; v2–v7 read as before.
- **Visible**: the release scene of the energy diagram for v0.3.0's video (`tools/capture/releases/`). Check: a graphics test of the panel and a capture of the scene.
- Deferred to #644: flow with `--movement body` and `--brain-kind mind`; trophic efficiency on eight seeds, flow against pieces, and the decision on the default.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Today's world stays as it is | Every fingerprint test, the stored open world byte for byte, a world hash before and after each commit (each step) | Targeted, CI on three compilers |
| Matter is conserved | Nutrient ledger equality every tick, 10 simulated minutes, seeds 1–3, meadow (step 1), with hunters (step 2a), settling open world with hunters (step 2b) | Targeted, CI |
| Energy is conserved | Residual within 1e-9 of the energy that flowed, same runs | Targeted, CI |
| The star | Light zero at night, peak at noon; temperature lags; rates double per ~10 K | Targeted |
| Plants are a layer | Spread from one cell, dieback at night, no growth without grains, fruit only on green cells, at most `fruit_per_cell` | Targeted |
| Bodies close the books | Death and dung into the cell's litter, litter decays to soil and heat, a birth without grains waits, a catch passes its share | Targeted (step 2a) |
| Kinetra's spread | Sum kept exactly, edges, order | Kinetra targeted (step 0) |
| Visible | Graphics tests of layer, panel and scene | `graphics` preset, headless |
| Speed | Speed table flow against pieces, best of five, release preset | Measured per step, reported in a short table |
| Stored | v8 round trip, mid-life restore under the same rules | Targeted (step 3) |
| Trophic efficiency, flow against pieces | Eight seeds | Deferred to the #644 batch |

## What and why

Refs #653

The plan for #653 and the decision rows that set its rules; no code. Approved and merged, it lets a fresh worker take step 0 (Kinetra) and step 1.

## Verification

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- Docs only: no build or test.

## Review notes

- The issue was labelled `now`; the project-sync dispatch on Kinetra was refused in this session (no Kinetra access) and was run by the orchestrator.
- Review round 1 (orchestrator): step 2 split into 2a and 2b; a calibration row; incremental totals; slices from `tick_seconds`; no new senses; the three compilers named; step 1 records one flow fingerprint only.

For the next worker:
- Energy enters and leaves in `World::eat`, `hunt`, `breed_and_die`, `tick` (metabolism), `grow_food`/`grow_piece`, `rescue`, `founder_creature`, `scatter_food`, and in `settling.cpp` (`mining_energy`, `sow_cost`, `ripen_fields`, `run_engines`): every one needs a booking under `flow`, and none may change under `pieces`.
- `kinetra::exp` and `kinetra::sin` are in `kinetra/simulation/math.h`; call them once per tick per world, not per cell.
- The speed table's worlds come from `crowd_settings()` (`labs/evo/include/evo/crowd.h`), area scaled by population/100.

Sessions: https://claude.ai/code/session_01X7aQDE9jFfdkvZthzL7TZ3

https://claude.ai/code/session_01X7aQDE9jFfdkvZthzL7TZ3

---
_Generated by [Claude Code](https://claude.ai/code)_
