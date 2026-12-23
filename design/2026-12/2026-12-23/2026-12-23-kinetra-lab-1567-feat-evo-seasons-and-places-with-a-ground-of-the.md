# feat(evo): seasons, and places with a ground of their own (#632, step 2)

*Pull request [SMB-M87/Kinetra-Lab#1567](https://github.com/SMB-M87/Kinetra-Lab/pull/1567), merged 2026-12-23 from `feat/632-climate`.*

## Problem

With step 1's ground, a place can be used up, but every place is alike and every hour gives the same food. So a tribe has no reason to be somewhere else later. This is step 2 of the plan in #1519: a year that makes food come and go, and places that each have their own ground. Both are off by default.

## Decisions

The plan's decisions hold. What it left open:

| Decision | Choice | Why |
| --- | --- | --- |
| How the season gives food | More pieces are proposed (summer's rate, 1.5 times), and each stays with the chance of the season at its own point | Food rises and falls at each place, and a fixed place gets its yearly food, on average. Scaling the rate of the whole world would give north and south one season |
| Food that falls around creatures (the open world; in the large world the pieces that do not fall around a home, after the first fire) | The season at the piece's point is divided by the mean season over the living creatures. When that mean is below 1, more pieces are proposed, so that none is lost | Creatures gather in summer, so the open world got 1.2 times its yearly food (step 3, #1584). Seasons should move food, not add any. The price: a world whose creatures all live in one place feels no winter. The mean counts as at least 0.01, which only a swing above 0.99 can reach. Homes, the first ground and patches are fixed places and keep their food as it was |
| Patches that start around creatures (`--patches`, in the open world and, after the first fire, in the large world) | Left as they are: they still get about 1.2 times their yearly food where creatures stand in summer | A new patch starts around a random creature, so patches follow the creatures into summer too. The figure comes from the reviewer's model, not from a run. No world has patches together with seasons by default, and step 3 runs none |
| Order with the ground | The ground chooses the place, then the season decides whether the piece was there at all | A piece the season refuses counts nowhere: not as refused by the ground, not toward a patch's 160, and it takes no room in a full world. A piece of a patch without any clear place (its patch lies in a wall) falls by the season at the patch's center, so a walled patch lasts as long as an open one |
| Which food follows the season | Food that grows wild, patches included. Not: food at the start, a field, the rift's store, food from your hand | A field that feeds in winter is a reason to farm. One test covers a field and the hand, another the start |
| Which random stream | The world's own stream for places | A world with seasons is another world anyway, so a stored one needs no extra stream |
| From south to north | The season shifts evenly with the distance and goes on: half a year at 160 units, a whole year at 320 | One number describes it, and the land is endless. At the maze's middle (112 north) the shift is 0.35 of a year: rich (1.2) when the meadow is leanest (0.5) |
| Where the year starts | At the ordinary season, rising, at the height of the first meadow | Founders meet no winter in their first ten minutes |
| The maze | Richness 0.6 | First guess for step 3 |
| The rift | Its own richness is 1.5, and it recovers at a quarter of the pace | "Lain fallow and starts rich" as one place with two numbers. A normal pace would make it the best field forever; at a quarter, what is eaten there stays gone for long |
| Near the river | Within 16 units of the water, on both banks and along its whole length: recovery 2 | The river is endless too. The bank comes before the meadow where they overlap |
| What a place's recovery applies to | Only ground below its own richness. Fed ground fades at the ordinary pace everywhere | Otherwise the bank would take away more than a fire gives, and a camp there could not feed its cell |
| Ash, feet, smoke and meals | None of them follows the place: each is the same amount everywhere. Ash therefore feeds the bank as it feeds the meadow. Feet and smoke are held against the place's own recovery: a kiln (1.5) does not wear rested bank (2), and two creatures in one cell (0.4) wear the rift (0.25) | "Heals twice as fast" and "slow to heal" mean just this: how much use a place can bear. Scaling the wear as well would cancel the difference |
| The line of a place in `ground.jsonl` | It counts the cells that `ground_place` gives to the place, inside the places' boxes. The near bank lies in the meadow's box and counts for the river. A place without a cell of its own (very wide cells) has `null` | A worn bank must not show up as a worn meadow |
| The highest richness | Not below any place's own, in every world; the refusal names both settings, as `'richest' is lower than 'rift_richness'` | A place could never return to its own richness |
| Small worlds and the open world | No places, whatever their coordinates | Places are those of the large world |
| `watch` | The places count there too, and food still ignores them | Step 3 compares `on` with `watch`, so both need the same ground |
| Stored worlds | The line `layers` holds a ground, seasons, or both; a number without its layer is refused. Each place's numbers are always written | A number that is ignored would mislead. Version 12 has not been released, so it needs no older form |
| A stored world without seasons | `--seasons on` gives it some; a world that has them keeps them | As `--ground` |

Settings, one name each: `year_seconds`, `swing`, `half_year_distance` (`ClimateSettings`); `places` (richness and recovery of the meadow, the maze, the rift and the river) and `river_reach` (`GroundSettings`). In a stored world they are words on the line `layers`, so step 3 can vary them there. The names there are `year`, `swing` and `half_year_distance` for the seasons, and `meadow_richness`, `meadow_recovery`, `maze_richness`, `maze_recovery`, `rift_richness`, `rift_recovery`, `river_richness`, `river_recovery` and `river_reach` for the places. The ground's own `recovery_seconds` is called `recovery` there. Any other name is refused.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | Every recorded fingerprint of a world without layers is unchanged; four worlds stored by the program of before this step are byte for byte the same | Local, `kinetra_evo_world_check` |
| The season's shape | Straight rise and fall, opposite at 160 units, mean 1 over a year for four sets of numbers at seven heights | `climate_tests` |
| Seasons keep the yearly food | Five years in a meadow, north and south each, with the ground off, watched and on; in between, the summer half gets more | `climate_tests` |
| Food around creatures keeps its yearly amount | Five creatures that walk along with the summer, and five of which four stay in winter, for a whole year in the open world, with the ground off and on: the pieces that fell are within 3% of those meant, and the one in summer gets its larger share. Without the repair 42% too many and 24% too few | `climate_tests` |
| Only food around creatures is evened out | The large world in winter: before the first fire all food follows the season (0.5), after it the 70% around the home still does (0.65 in all) | `climate_tests` |
| A refused piece counts nowhere | Poor ground, a full open world, and patches, in the open and in a wall, each against the same world without seasons | `climate_tests` |
| What ignores the season | Start food; a field and the hand in the deepest winter | `climate_tests`, `ground_tests` |
| Each place its own ground | Richness and recovery at a point in each place, the river's reach, other numbers, and a small world without places | `climate_tests` |
| Ash works on the bank | A fire at the river start and one in the meadow each bring their cell to 1.1 in 60 seconds; fading, smoke and feet on the bank and in the rift | `ground_tests` |
| The line of a place | River richness 1.3, and one worn cell at a time: near bank, far bank, inland, and up the bank outside the places' boxes | `climate_tests` |
| A restored world is the stored one | All six habitats, with the ground off, watched and on; each refusal of a bad line | `climate_tests`, `world.cmake` |
| Watching changes nothing | An observed world with seasons, with and without a ground, equals the unobserved one | `climate_tests` |
| The same on every compiler | The open world with a ground, the same with seasons too, and the large world with both | `kinetra_evo_world_check` |

## What and why

- **`--seasons on|off`**, for every world whose food comes in pieces, with or without `--ground`. A year lasts 1200 seconds, four days with their nights. Wild food rises to 1.5 times and falls to half, half a year apart over 160 units from south to north. Food that falls around creatures is the exception: there it is the season at the point divided by the creatures' mean season, so between a third and three times the usual.
- **Places:** with a ground, the large world's maze is poorer, the rift is rich and slow to heal, and the ground near the river heals twice as fast. Fed ground fades equally fast everywhere.
- **Observatory:** `ground.jsonl` is now also written for seasons alone. It gives the season at each tribe's middle, and for the large world one line per place with the mean richness of the cells that belong to it (the near bank is the river's) and its season. `run.json` holds the numbers of both layers. On the line of the world, `poorest_changed` (step 1's `poorest`) is the lowest richness among the *changed* cells, or 1 if none is below 1: an untouched large world says 1, while its maze stands at 0.6.
- Refused with `--ecology flow`; schools, exams and tournaments do not take the option.

What a reader must learn: what a season does to food and what it leaves alone, and how the places of the large world differ.

Part of #632

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/632-evo-layers`). The base is the train, so CI runs only light checks and these local runs are the evidence. They ran on the tree of `1200b0135`, before I split it into commits, with the train at `53187499c` merged in (step 1, `main`, and Kinetra at `3228e312`). After the full test run only a variable in one new test was renamed; the 69 tests of #632 and the world check then ran again and passed.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev -j3 --target <the eight targets it names>` | Passed, no warnings |
| `ctest --preset dev -j2 -R <its pattern>` | 979 of 979 passed, the tester's nine (unchanged) and `kinetra_capture_video_tools` among them |
| `cmake --build --preset graphics -j1 --target kinetra_evo_presentation_tests kinetra_evo` | Passed, no warnings |
| `ctest --preset graphics -j2 -L graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'` | 76 of 76 passed (software rendering) |
| `kinetra_evo_world_check`, GCC (`dev`) and Clang (release) | Passed in both. The unlayered fingerprints are unchanged; `native_layered_world` moved in this step, because its line `layers` now names the places; two values are new. The review's fixes moved one of those two, `native_turning_world` (open world with seasons); both compilers give the same new value |
| `python3 tools/tidy/tidy_changed.py --base origin/integration/632-evo-layers` | 12 runs clean |
| Clang's full warnings, `-Wshadow` among them, as errors (syntax only) on each changed `.cpp` | Clean |
| `clang-format`, `check_math.py --base origin/main`, `check_logic_io.py`, `check_comments.py`, `check_copies.py`, `check_docs.py` | Clean, no new allowlist line |

CI's one failure on `cf3855bcc` was Clang on Windows, which refused the name `beyond` in a test of step 1. #1530 fixed it.

**The review's fixes, each tried without itself:** the place's recovery for fed ground too; the box's average for a place's line; no division by the mean season; no extra proposals when that mean is below 1; the division for homes too; room made before the season had its say. Each time at least one test failed.

One existing test had to change its setup: `a full open world gives up no food for a piece that the season refuses`. Its only creature no longer has a winter, so far food was cleared away before the test could see it. It now runs with 1 piece a second instead of 20. Its checks are the same, and it still fails when room is made too early.

The three measurements below are of `cf3855bcc`, before the tester's and the reviewer's findings were fixed; I did not repeat them. The open world with seasons gets less food now, so its two columns under *Cost* are out of date.

**Off against the program of before this step** (`56f6d09f2`), release: the open world and the large world for 600 s, a maze with nights and a meadow of patches for 300 s. The four stored worlds and printed tables are identical.

**Each rule tried without itself:** I took 30 rules out one at a time (the season ignored in the rate or at a point, room made before the season had its say, a field or the hand made to follow the season, places in every world, one recovery for all, a stored season lost, and so on). Each time at least one of the new tests failed, and each new test failed at least once. One rule, the room in a full world, first went unnoticed; its test is sharper now and fails without it. The 18 rules that the later commits did not touch were tried before step 1's fixes came in.

**Cost**, `kinetra_evo --open-world --seconds 600`, release, processor time, run alternately with nothing else running:

| Measurement | `off` | `watch` | Seasons | Ground and seasons |
| --- | --- | --- | --- | --- |
| Best of five | 2.18 s | 2.28 s (+4.6%) | 2.72 s (+25%) | 2.69 s (+23%) |
| Best of five, again, twice | 2.38 and 2.35 s | 2.51 and 2.68 s (+5.5%, +14%) | | |
| Best of twenty, order swapped each round | 2.17 s | 2.15 s (-0.9%) | | |
| Median of the same twenty | 2.40 s | 2.41 s (+0.4%) | | |
| Instructions, counted by `callgrind` | 28.40 billion | 28.43 billion (+0.1%) | | |

- **`watch`:** all three rounds of five are over the bar of 3%. But the same command took between 2.18 and 4.90 s on this machine, so five runs cannot show 3%. The twenty runs and the instruction count, which has no noise, put the layer far below the bar.
- **Seasons** play another game, with more creatures (170 against 83 at the end), so their extra time is not the layer's own cost. I did not measure that cost apart.
- **Not in these figures:** `--open-world` has no places, so the cost of looking up a cell's place, mostly once a second for each creature and each worn cell, is left out.

**Not run:** Windows, the web build, the sanitizers, and the graphics suites of the launcher, all on this head.

## Review notes

- `Ground::choose` no longer counts a refused piece; the world does, after the season had its say (`Ground::refuse`). Two of step 1's tests now count the refusals themselves, and one expects a new message for a line without any layer.
- `grow_food`'s search for room is now `make_room`, with the same steps in the same order.

### For the next worker

- **Patches with seasons do not keep the yearly food** where new patches start around creatures. The repair, when someone needs it: divide by the mean season over the patches, and test it as for loose food.
- `food_season` asks the season of every creature on every tick, and the figures for seasons under *Cost* are from before that. Measure it before seasons are switched on anywhere.
- `Ground::mean_richness(Aabb)` is now used only by a test.

- **The open world with seasons now gets its yearly food**, no longer 1.2 times as much. Results of step 3 measured before `1200b0135` that this makes out of date: the open world with seasons, and every row with seasons in the large world, where part of the food falls around creatures after the first fire.
- **Fires on the bank now feed their cell** (`e85a88b1b`), which makes the rows of step 3 with the ground on out of date for the river start, and for families from elsewhere that camp within 16 units of the water.
- **Two cell sizes do not compare the same ground near the river.** A cell belongs to the bank by its center: of the meadow's 54 units, the bank takes 14 with cells of 8 and 22 with cells of 32.
- Before the open world's food was put right: in four of the six small runs over two years (meadow and open, seeds 1 to 3), numbers with and without seasons were close; the open world of seeds 2 and 3 went opposite ways. Too few to conclude from.
- To vary a number, change it on the line `layers` of a stored world. There are no options for the numbers. Below 1.5, `richest` needs a lower `rift_richness` too, also in a world without places.
- `poorest_changed` in `ground.jsonl` is not the poorest ground. For that, read `richness` on the lines of the places.
- Judge a layer's cost by instruction count (`valgrind --tool=callgrind`) or by twenty runs or more.

Sessions: [tester](https://claude.ai/code/session_01PNJvEoJvNX4XPgn6cAhsbM) · [reviewer](https://claude.ai/code/session_01PNJvEoydYTZu5y8MC2VMAs) · [manager](https://claude.ai/code/session_01PNJvEnkXyEYamLZdRMuMwy) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV), before it [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 325.5k tokens written (≈ 501 pages) · 56.8M read · $44.04 at 2026-12 prices, 08:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnkXyEYamLZdRMuMwy","role":"manager","written":325514,"read":56764438,"usd":44.03880126,"model":"opus","step_model":"opus","at":"2026-12-23T08:49:46Z"} -->

https://claude.ai/code/session_01PNJvEnkXyEYamLZdRMuMwy

---
_Generated by [Claude Code](https://claude.ai/code)_
