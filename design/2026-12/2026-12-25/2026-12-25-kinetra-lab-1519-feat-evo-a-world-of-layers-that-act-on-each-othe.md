# feat(evo): a world of layers that act on each other (plan)

*Pull request [SMB-M87/Kinetra-Lab#1519](https://github.com/SMB-M87/Kinetra-Lab/pull/1519), merged 2026-12-25 from `feat/632-evo-layers`.*

## Problem

A world of Evo is one layer. Food falls at random near creatures and homes, at one steady rate, whatever happened there before. So a place cannot be used up, no time of year is lean, and the maze feeds as well as the meadow. #632 asks for layers that act on each other, with every effect measured.

One world does have a ground: the one under a star (`--ecology flow`), with soil and plants. The large world of the launcher's cards refuses it, so no player meets it. This plan gives the worlds whose food falls in pieces a ground, a climate and places with a character of their own.

## The layers after this plan

| Layer | Acts on the one above | Acts on the one below | Step |
| --- | --- | --- | --- |
| Creature | Its feet and its meals wear the ground | Learns, as today | 1 |
| Ground | Decides where food falls, and how much once it is poor all round | A worn field ripens more slowly | 1 |
| Tribe and camp | Ash of its fire feeds the ground, smoke of its kiln wears it | Teaches, as today | 1 |
| Climate | A lean and a rich half of the year, opposite in north and south | Sets how fast ground recovers and food grows | 2 |
| Place | | Meadow, maze, rift and river bank each have their own richness and recovery | 2 |
| Universe | | Every number above is one setting, so a universe (#642) is a world with other numbers | None: #642, #584 |

## What a probe showed

Throwaway code, not in this branch. The large world from the meadow (`--graduates --settle --one-founder --habitat regions`), seeds 1–8, 30 simulated minutes. Living and moved are medians over the seeds; *moved* is how far the middle of all grazers shifts per minute.

| World | Living | Moved | Families that died out | Reached a field |
| --- | --- | --- | --- | --- |
| Today | 24.6 | 10.7 | 1 of 8 | 7 of 8 |
| Ground of 8 units, worn to 60% | 17.1 | 16.2 | 2 | 3 |
| The same, food tries three places | 13.9 | 15.9 | 5 | 4 |
| The same, worn less | 23.0 | 11.1 | 3 | 5 |
| Ground of 32 units, worn to 60% | 20.9 | 11.5 | 0 | 7 |
| Seasons of ±60%, no ground | 25.1 | 9.9 | 0 | 8 |

- **Strong wear moves families, and kills them.** They shift about half as much again, but the middle of a small family also jumps more by chance, so this does not yet answer the issue's question. Step 3 measures it properly.
- **Where food falls matters as much as how much.** With three tries almost no food is lost (2%), and still more families die: food moves away from home.
- **Seasons alone did no harm** on these seeds.
- **The crowded open world hardly notices.** Its living went from 125 to 121, on ground that stayed near 100%.

So the ground cannot simply be switched on. It starts as an option, and becomes the rule only when step 3 finds numbers that keep families alive.

## Decisions

Decided by the agent, as Evo's own rules ask; the user's feedback comes at the version.

| Decision | Choice | Why |
| --- | --- | --- |
| How fine is the ground? | Cells of 8 units, the size of the observatory's territory cell; 16 to a square of the open world | This replaces "one value per explored square" of 2026-12-07. A square of 32 units puts a camp, its kiln's smoke (8 units) and its field on one value, so a pale camp cannot be seen. The probe's families did better on 32, so step 3 measures both |
| What is stored | Only cells that differ from their place's own richness | Untouched land costs nothing, and the land is endless |
| How much is one meal? | Wear follows from one number, `balance`: how rich ground stays when the world's whole food supply is grazed evenly over its start area | One fixed wear per meal would strip a meadow with 14 pieces per second and not show in ONE LINE with 2 |
| What rich ground does | Three places are drawn for each piece, and one is chosen by its richness. The piece fails only as far as the three are poor on average | Food moves first and shrinks later. Fresh ground loses nothing. Richness may pass 1, so bodies (#637) and graves (#640) can feed it |
| Fire | Its ash feeds the camp's cell, a working kiln's smoke wears the cells it reaches | A camp then both gives and takes |
| Food from your hand | Wears nothing | It did not grow there |
| Seasons | A year of 1200 seconds: four days with their nights. A straight rise and fall around 1, half a year apart over 160 units north to south | The yearly food stays equal, so only its timing changes. No sine is needed. The maze is rich when the meadow is lean, which gives a reason to move |
| Seasons and food around creatures (step 2, #1567) | A piece that falls around a creature follows the season of its place, divided by the mean season over all creatures | Creatures gather where it is summer, so without this the open world got about 1.2 times its yearly food; now it is within 3%. The price: a group that lives together without a home feels no winter. With `--patches` the open world still gets about 1.2 times its yearly food; no world has both by default |
| `--ecology flow` | Refused together with the ground or the seasons | It has its own soil and its own day |
| Default | Off in every world. Step 4 would have switched it on for the large world if step 3's bar had been met; it was not (#1584) | "What is off changes nothing": all fingerprints and stored worlds hold. The user sees no invisible rule, because the layer to see it by comes in the same step |
| A third state, `watch` | Wear is counted, but food ignores it | The control for step 3: the same world as today, with the same measurements. It also gives the clean cost of the layer |
| Kinetra | No change. The ground is a game rule in its own files, `ground.h` and `ground.cpp` | Evo's own rules let a mechanism start in Evo; it moves when a second user appears |
| How the ground looks (25 December) | Option B of the sketches: the soil itself turns pale where it is worn, and LAB's layer GROUND gives percentages. Decided by the orchestrator on the user's leave of that day; the user has not looked at the pictures | It shows a used-up place without a layer switched on. The colors, the strength and the percentages stand together in one place, so another choice of the user costs one small change |
| What the picture follows (25 December) | The ground's real richness, only in a world with `--ground on`; every other world draws as before | The layers stay off by default (step 3), so no picture without a ground may change |
| Universes | Not built here | #642 and #584 hold them. Here their laws become settings |
| Stores | Not built here | #580. Seasons give a store its reason |

## Order and merging

```mermaid
flowchart LR
    S1["1 Ground"] --> S2["2 Climate and places"] --> S3["3 Eight seeds"] --> S4["4 See it, switch it on"]
    T481["#481's train on main"] --> S4
    U["The user's choice of a sketch"] --> S4
    S1 -.-> I637["#637, bodies feed the ground"]
```

*Takeaway:* steps 1 to 3 wait for nobody; only step 4 needs #481 and the user.

The steps come together on a train of their own, `integration/632-evo-layers` (agreed by the orchestrator, 23 December). Each step gets CI's light checks; the whole gets one full run before `main`. #1500 is in, so the train started from there. Steps 1 to 3 and step 1 of #637 are on `main` (#1601, #1649). #637 can start from the train once step 1 is in. This pull request stays the plan and becomes step 4, which closes the issue.

**Overlap with #481** (`integration/481-evo`, #1508): it moves the drawing out of `presentation.cpp` and touches `labs/evo/CMakeLists.txt`, `tests/test_worlds.h`, `open_terrain.*`, `session.cpp` and `tools/verify/impact.md`. Steps 1 to 3 touch none of these except one line of `CMakeLists.txt` for the new files. Their tests keep their own helpers. Step 4 draws, so it starts from a branch that has #481.

## Step 1: the ground

- **Branch** `feat/632-ground`. **Depends on** nothing. **Level** Full, because of `main.cpp`.
- **Files:** new `labs/evo/include/evo/ground.h`, `src/ground.cpp`, `tests/ground_tests.cpp`; `world.h` and `world.cpp` (`eat`, `grow_food`, `grow_piece`, a system after `WorkCamps`), `settling.cpp` (ash, smoke, ripening), `world_state.cpp`, `tick_systems.h`, `observatory.cpp`, `main.cpp`, `tests/world_check.cpp`, `CMakeLists.txt`.
- **What it brings:** `--ground on`, `watch` or `off`, in every world whose food comes in pieces. Once per simulated second the worn cells recover, and feet and smoke wear them. The choice of a place draws from a random stream of its own.
- **Stored worlds:** version 12, only with a layer on: a line `layers` with names and values, and one line per cell that differs. A large world without layers stays version 11.
- **Observatory:** a new file `ground.jsonl`, each minute one line per tribe (mean richness under its grazers and at its camps) and one for the world (worn cells, the poorest, pieces that did not grow).
- **For the next step:** richness and recovery of a cell come from one function of its position, which step 2 fills in.

## Step 2: climate and places

- **Branch** `feat/632-climate`. **Depends on** step 1. **Level** Full.
- **Files:** new `climate.h`, `climate.cpp`, `climate_tests.cpp`; `ground.cpp`, `world.cpp` (`grow_food`), `world_state.cpp`, `observatory.cpp`, `main.cpp`, `world_check.cpp`, `CMakeLists.txt`.
- **What it brings:** `--seasons on`, which works with and without the ground. With the ground on, the large world's places differ: the maze is poorer, the closed rift has lain fallow and starts rich, and ground near the river recovers twice as fast. The meadow and the land between are ordinary.
- **Stored worlds:** more names on the line `layers`; the season follows from the clock and is not stored.
- **Observatory:** `ground.jsonl` also gives the season at each tribe's middle, and the mean richness per place.
- **From step 1 (#1530):** `ground_place(point)` is the one place for richness and recovery; a place's own richness stays at or below `settings.richest`. A stored `layers` line now requires a ground: loosen that for seasons alone. A layered world's recorded value in `world_check.cpp` moves with these rules; check the new one with GCC and Clang.
- **For the next step:** each layer has its own switch, so one can vary at a time.

## Step 3: eight seeds, and the numbers

- **Branch** `feat/632-layers-measured`. **Depends on** step 2. **Level** what `verify_impact.py` names.
- **Files:** `tools/evo_observe/examples/layers/*.json`, `distill.py` with its tests for the new file, and the settings' defaults in `ground.h` and `climate.h`.
- **The question:** do tribes move when their ground wears out? Measured as the share of a tribe's cells it still uses five minutes later, against `watch` on the same seeds. New camps on richer ground than the old ones are the second sign. Neither depends on the middle of a small family.
- **Runs:** ground, seasons, both and `watch`; cells of 8 and 32; the release's open world and the four starts of the large world. Eight seeds each.
- **From step 1 (#1530):** by calculation, a field in full use wears its cell down to about 0.15 of ordinary richness with the starting numbers; measure it first. `--save-world` is refused with `--one-founder`, so these runs use `--observe` and `ground.jsonl`.
- **The bar for switching it on:** from each start at most one family more dies out than in `watch`, and at most one fewer reaches its goal. If no setting meets it, the layers stay an option, and the finding says so.

## Step 4: see it

- **Branch** `feat/632-evo-layers`, this pull request, into `integration/632-evo-layers`. **Depends on** steps 1 to 3 and #481's train, all on `main`. **Level** Full. The train's pull request closes #632.
- **Decided on 25 December:** option B of the [three sketches](https://claude.ai/artifact/PjtsGp6qrJ2MUebfNyUv7D) (Dutch, private to the user), see *Decisions*. Keep every number of the look in one place.
- **From step 3 (#1584):** no setting met the bar on seeds 1 to 8 and 9 to 16, so the layers stay off in every world and no fingerprint is recorded again. The soil shows only in a world started with `--ground on`; the launcher's four cards stay as they are, and `regions_settings` does not change.
- **Files:** `overlays.h`, `overlays.cpp`, `presentation/lab_view.cpp`, `presentation/world_drawing.cpp`, `docs/cards.md`, their tests, and one case in `tests/newcomer.cmake` (from #1601's review: a creature sent into a world with `--ground on --seasons on`, stored and run on).
- **What it brings:** you see the soil under a busy camp turn pale in 2D, 2.5D and 3D, and LAB's layer GROUND says how rich it is, in percentages, with a card that explains it.
- **For the next step (#637, step 2):** say where the soil's color is computed, because grass where a body lay follows the same richness.

## Resume here

Step 4 is built and tested here and waits for its reviewer; after it come step 2 of #637 (#1577) and the train's pull request into `main`, which closes #632. Delete this section before the merge.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | Every recorded fingerprint and the stored open world stay as they are; no new random draw | Each step |
| `watch` changes nothing | The same creatures, food and streams as `off` after ten minutes | Step 1 |
| Grazing wears, rest heals | A grazed cell gets poorer and returns to its own richness in the stated time, from above and from below | Step 1 |
| Food follows the ground | Over many pieces, the share per cell follows richness; fresh ground loses none | Step 1 |
| Ash, smoke, feet, fields, the hand | One test per rule, each with a twin world without it | Step 1 |
| A restored world is the stored one | Store, restore, run on: the same file; versions 2 to 11 still read; an unknown name or a value out of range is refused | Steps 1, 2 |
| The same on every compiler | A layered world in `kinetra_evo_world_check` | Steps 1, 2 |
| Seasons keep the yearly food | The food proposed over whole years equals that without seasons, in north and south | Step 2 |
| Each place its own ground | Richness and recovery at a point in each place | Step 2 |
| Watching changes nothing | An observed layered run equals the same one unobserved | Steps 1, 2 |
| Do tribes move? | Eight seeds against `watch` | Step 3 |
| What a layer costs | `watch` against `off`, release build, run alternately, best of five: at most 3% slower. Ten simulated minutes of the open world took 5.1 to 6.3 s on this machine, against the issue's 3.9 s, so only the comparison counts | Steps 1, 2 |
| Every world shows the layer, with a card | Explain and graphics suites | Step 4 |

## Questions for the version's text

1. Should a family that stays too long go hungry, or is a pale camp enough to see?
2. Is a year of twenty minutes too long for one sitting?
3. In a world with seasons, a group of creatures that lives together without a home feels no winter, because seasons may move food but not add any. Is that right, or should every group feel the winter, at the price of more food in total?

Said in the text without a question: a world with both seasons and `--patches` gets about 1.2 times its yearly food.

Also said in the text: no setting met the bar, so the ground and the seasons are off unless you ask for them (`--ground on`, `--seasons on`). Asking the question of step 3 again from the repository is #1599, for v0.4.0.

## What and why

The plan for #632 in four steps, and its fourth step: you see a used-up place. Steps 1 to 3 are on `main`.

- **The soil turns pale where it is worn**, in 2D, 2.5D and 3D, blended between its cells of 8 units. Camps, the glow of a fire, smoke and water lie over it. It follows the ground's real richness, so the maze (60%) is pale by nature.
- **LAB has a sixth layer, GROUND:** thin cell lines, a percentage per cell, a legend inside the SEE row and two cards, for the button and for the cells. Zoomed out, cells join until a number fits, and a number is then the average of every cell of the land in its square, wherever the window cuts it.
- **Only in a world started with `--ground on`.** With `off` or `watch` every world draws as before and LAB keeps its five buttons. No default, card of the launcher, fingerprint or stored world changes.
- **One place for the look:** the colors, the strength, the thresholds, the legend's names and the sizes stand in `labs/evo/include/evo/presentation/ground_look.h`.
- **A case in `newcomer.cmake`:** a creature sent into a world with `--ground on --seasons on`, stored and run on, ends as the world that ran the whole time (from #1601's review).

A reader has to learn that pale soil means less food, how to switch GROUND on, and what its percentages count from: 100 is ordinary ground, 0 is worn out, 150 is the richest.

Part of #632; the train's pull request closes it.

## Release video

- **Title card:** A place can be used up
- **Plain narration:** Where many creatures eat, walk and burn, the soil turns pale and gives less food. The numbers say how rich each piece of ground still is.
- **Programmer narration:** Every cell of 8 units keeps its own richness; meals, feet and smoke lower it, ash and time bring it back. The picture blends the cells, and the layer GROUND prints them.
- **To film:** `kinetra_evo --habitat meadow --settle --graduates --ground on --seed 1`, ten minutes in, at the camp with the kiln in the upper right; then LAB with GROUND on. The stored open world is no good for this: its few creatures hardly wear the ground.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`, rows of more than one area). All on head `5a9d1c98c`, with the tester's 8 tests and the fixes for tester and reviewer, except where the table says otherwise; Linux, GCC, software OpenGL.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_explain_tests kinetra_evo_control_tests kinetra_evo_record_tests kinetra_evo_bench_adapter_tests kinetra_evo_world_check kinetra_bench kinetra_evo` | passed, no warnings |
| `ctest --preset dev-fast -j3 -R '^kinetra_evo\|^kinetra_bench_standard:evo\|^kinetra_capture_video_tools$\|^kinetra_evo_explain:'` | 1155 of 1155 passed |
| `cmake --build --preset graphics --target kinetra_evo kinetra_evo_presentation_tests kinetra_runtime_tests`, then `ctest -L graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo\|^kinetra_graphics:'` in `build-graphics` | 148 of 148 passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `make_cards.py --check` | passed |
| `python3 tools/math_check/check_math.py --base origin/main` | passed, nothing new |
| `clang-format --dry-run --Werror` on the changed files; `python3 tools/tidy/tidy_changed.py --base origin/main` | passed; 11 runs clean |
| `clang++ -fsyntax-only` with `-Wshadow -Wconversion -Wsign-conversion -Werror` on each changed `.cpp` | passed |
| `ctest --preset dev -R '^kinetra_evo_bench_standard$'` (label `soak`, asked by `tools/verify/impact.md`) | passed: every run equals the recording, 48.3 s of a budget of 300 s |
| Pictures of eight worlds without a ground or with `--ground watch`, in three views, PLAY and LAB | 48 of 48 the same, byte for byte: `a8a79a078` against the base `4f8e4f19`, and `5a9d1c98c` against `6f955eb9b` |
| `kinetra_evo_world_check` on Windows, sanitizers, the other tests labelled `soak` or `slow` | not run; the train's pull request runs the gate |

**Cost per frame of the soil.** On `5a9d1c98c`. Release build, 1280 by 800, software OpenGL, run alternately, best of five. The same stored world is drawn with the soil and, on `watch`, without it, so both draw the same creatures. *Before* is `6f955eb9b`, which cut a far cell as finely as a near one.

| World | View | With soil | Without | With soil, before |
| --- | --- | --- | --- | --- |
| Open world, zoomed out | 2D | 5.70 ms | 5.58 ms | 5.63 ms |
| | 2.5D | 25.6 ms | 23.9 ms | 25.4 ms |
| | 3D | 32.4 ms | 31.1 ms | 32.5 ms |
| Open world, nearer | 2D | 4.23 ms | 3.97 ms | 4.21 ms |
| | 3D | 24.8 ms | 22.8 ms | 24.9 ms |
| Meadow worn nearly everywhere, whole | 2D | 5.36 ms | 4.82 ms | 5.44 ms |
| The same, near | 3D | 42.3 ms | 31.3 ms | 44.2 ms |
| Worst case: open world, every cell at random | 3D | 47.1 ms | 23.6 ms | 58.8 ms |
| The same, near | 3D | 39.2 ms | 19.1 ms | 47.2 ms |

In a fully worn meadow seen from near, the soil costs about a third more in 3D; when every cell differs from its neighbor, about double. A real graphics card was not measured.

**Cost per frame of the layer GROUND.** Measured on `6f955eb9b`, because a joined square at the window's edge now reads all its cells. The same way, in LAB, with the layer on and off, at the farthest zoom of each window; *before* is the program without the fix.

| World | Window | View | Layer on | Layer off | Layer on, before |
| --- | --- | --- | --- | --- | --- |
| Open world, cells one by one | 1280 by 800 | 2D | 8.41 ms | 6.52 ms | 8.33 ms |
| | | 2.5D | 32.1 ms | 29.1 ms | 31.5 ms |
| | | 3D | 37.1 ms | 31.7 ms | 36.1 ms |
| Open world, cells joined | 1920 by 390 | 2D | 8.84 ms | 7.41 ms | 8.74 ms |
| | | 2.5D | 27.2 ms | 24.3 ms | 27.8 ms |
| | | 3D | 34.9 ms | 28.4 ms | 34.3 ms |
| Open world, cells joined | 360 by 800 | 2D | 7.78 ms | 6.23 ms | 7.85 ms |
| | | 3D | 22.0 ms | 19.4 ms | 21.8 ms |
| Meadow worn nearly everywhere, whole | 1280 by 800 | 2D | 6.86 ms | 6.59 ms | 6.83 ms |
| | | 3D | 33.0 ms | 31.7 ms | 32.4 ms |

The fix costs nothing that can be told from the noise: rows whose cells do not join, where nothing changed, differ by as much. The layer adds 1.4 to 1.9 ms in 2D and 2.6 to 6.5 ms in 3D in the open world, whose ground fills the window, and 0.3 to 1.4 ms in the meadow, whose land is small. An earlier version of this description gave only the meadow's numbers.

## Review notes

### For the landing

- Decided with the orchestrator on 23 December: steps 1 to 3 go to `main` once #1584 is in, all off by default, without waiting for the user's sketch. They land through a pull request of their own, whose head is not this plan's branch; the train stays alive for #637.
- Answer the check that #1567's reviewer proposed for the review checklist: *when a rate gets a factor per place or state, recheck every other rate that is defined as a share of it*. Proposed answer: take it over; it found a real fault in step 2, and no tool can check it. The checklist is Kinetra's, so the orchestrator places it.
- The same for the check that #1530's reviewer proposed: *when a cost is scaled by a live rate, list every source of what it is charged on, and test one that does not follow that rate*. Proposed answer: take it over too, as one line together with the one above, because both ask to follow a rate to everything that depends on it.
- From #1601's review, for step 4 or #637: a case in `labs/evo/tests/newcomer.cmake` that sends a creature into a world with `--ground on --seasons on`, stores it and runs on. By hand it passes.

- The check that this step's reviewer proposed: *when a test says that one thing is drawn over another, sample a point where those two are the only things drawn, and first require the upper one's color there*. Proposed answer: take it over; the old camp test stayed green in any order.

### The review of 25 December

| Point | Resolution | Commit |
| --- | --- | --- |
| Camp test samples the flame | Camp ground, glow and smoke each sampled where nothing lies above them; fails with the soil drawn last | 09252f3b3 |
| GROUND in every world | Both loops over all worlds also run with the ground on; only `--ecology flow` is left out, because it refuses a ground | 09252f3b3, 3d25517e1 |
| A tap on the legend switches a layer | The legend returns no hit | 3d25517e1 |
| Help loses patches, squares and the rift | The box lies right over the world's own and takes no grid | eb5b03b15 |
| `kinetra_evo_bench_standard` | Run, passed; see *Verification* | |
| Lines and legend unseen by a test | One picture test each | 09252f3b3 |
| The card in the maze | "The paler, the poorer" | d8fa89967 |
| `blend_pixels` in 3D | It did not bound the cost; now a cell's size on screen does | 5a9d1c98c |

Of the nits, the legend's sizes, `std::logic_error` and the bodies on the card are done. The intersection of two boxes stays as it is: that is a function for Kinetra.

### Shared files

Files that #615's plan also names, changed by additions only:

- `labs/evo/include/evo/application.h`: `SeeLayer::ground` and one private `bool`. `see_layers` keeps its five.
- `labs/evo/src/application.cpp`: one case each in `see_label`, `sees` and `toggle`.
- `labs/evo/docs/cards.md` and the generated `src/cards.h`: two cards.
- `labs/evo/tests/newcomer.cmake` and one word in `labs/evo/CMakeLists.txt`: the case `layers`.

Not touched: `presentation/session.cpp`, `presentation/end_screen.*` and the launcher. Also shared within Evo: `presentation/presentation.cpp` (the card of the cells, right after the world's own) and `tests/test_worlds.h` (a world with worn cells; its search now throws `std::logic_error`).

### What to look at

- The user has not seen these colors. Another choice is a change in `ground_look.h` alone.
- `SeeRow::buttons` is now a vector, because the row has five or six buttons; `see_row_layers` says which.
- The renderer has no public triangle with a color per corner, so the blend is drawn as small boxes. `soil_parts` cuts a cell by its size on screen, at most one box per `blend_pixels` in each direction plus one, and skips cells outside the window. A test holds that to 2.5 boxes per 10 by 10 pixels in every view. In 3D the blend in the distance is slightly coarser than before the review.
- **The stored open world hardly shows any of this:** after a minute with `--ground on` its poorest worn cell stood at 97%. That matches the probe above.

### For the next worker

- For #637, step 2: the soil's color is computed in `WorldDrawing::draw_soil` and `blend_soil` (`src/presentation/world_drawing.cpp`) from `ground_look::pallor`; the richness comes from `richness_grid` (`overlays.h`), which is empty unless the mode is `on`. Richness above 1 has no color of its own yet: that is the place for grass where a body lay.

- The first commit is empty, so that the plan can be read before the code.
- In the probe, pieces were refused one point at a time. Choosing one of three by richness, as decided above, was not probed; expect other numbers in step 3.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoL9o8ErrJW8uGvfqw) · [tester](https://claude.ai/code/session_01PNJvEnnH9QHuc3YraUHStc) · [reviewer](https://claude.ai/code/session_01PNJvEmcsZWBxaHcRCqNMsS) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: 193.0k tokens written (≈ 297 pages) · 34.5M read · $23.97 at 2026-12 prices, 17:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmrU8Kno1dFUyiBG5E","role":"manager","written":192984,"read":34467578,"usd":23.97,"model":"opus","at":"2026-12-25T17:57:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
