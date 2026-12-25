# feat(evo): roads grow where loads are carried home (#580, step 1)

*Pull request [SMB-M87/Kinetra-Lab#1746](https://github.com/SMB-M87/Kinetra-Lab/pull/1746), merged 2026-12-25 from `feat/580-roads`.*

Step 1 of the plan in #1742: roads that grow where loads are carried home, without a picture. Off by default.

## Problem

In Evo a load carried home leaves no trace. #580 asks for a road where loads often go, on which everyone is faster. This step brings the rule, its storage and its measurements, so that step 2 can settle the numbers and decide whether it is switched on.

## Decisions

The plan's decisions stand. These were made while building:

| Decision | Choice | Why |
| --- | --- | --- |
| Where a walker looks for a road | One point, 4 units (two squares) ahead, in nine directions up to 50 degrees aside. The worth of a direction is its wear, counted up to 6 crossings, minus 1 − cos of the turn | One lookup a direction, the fewest there can be. It was chosen as the best of six variants on 12 seeds, but that ranking does not hold: over 48 other seeds all six link about as many camps. See *The look-ahead* under *Verification* |
| What closes a direction | Whatever stops the walker: walls, the shut gate and, in the large world too, the river. `walled_off`, which smell and food use, still lets them cross water | `World::blocked` is asked only by a walker looking for a road, with roads on |
| Ties | Straight on wins. Between two equal sides, the smaller turn, then left | A walker does not flip between equal roads |
| Ground in a camp | Within 4 units of any camp nothing wears; within 4 units of its own camp a walker goes straight in | One number, `camp_edge`, for both |
| When it is looked up | At each decision, every 6 ticks: who wears the ground and who is carried by a road are flags of the creature until the next one | Looking it up each tick cost more than the 3% allowed. A creature that leaves a road keeps its pace for at most 6 ticks |
| Energy | Counted against the higher top speed, and the share is capped at 1 when roads are on | Else who brakes after leaving a road would pay for more than full speed |
| River trips | `way_across` keeps its route. The walk wears ground, but does not bend to a road | As the plan asks |
| What it is after | `World::goal_of` is the camp; `World::attractor_of` is the point it steers at, on a road up to 50 degrees aside. The inspector's words and the goal lines read `goal_of`, the brain reads `attractor_of` | A detour over a road does not change where a load goes |
| Sense of speed | With roads on, speeds are felt as a share of the top speed or of the creature's own speed, whichever is higher | A brain learned in its school that full speed is 1. Who left a road felt 1.5 |
| Fading | Inside the system `WEAR GROUND`, once a simulated second | **Differs from the plan**, which named a system of its own. That would have changed the tick's list of systems for every world, and the expected values of two existing tests. The result is the same |
| In a stored world | The `layers` line names the settings and the sums walked. Then come the worn squares in order, and the creatures with either flag | A world stored between two decisions runs on as the original. A world without roads stores nothing new |
| With `--ecology flow` | Refused | That ecology is stored in a format without these rows |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | Every recorded fingerprint in `kinetra_evo_world_check`; the stored open world after 600 s, byte for byte against the base | Targeted |
| `watch` equals off, tick for tick | `road_tests.cpp`, in every habitat | Targeted |
| Wear, half-life, detour, ties, walls, near a camp | `road_tests.cpp` | Targeted |
| No load is drawn to a road behind water, stone or a shut gate, in the large world and in the rift | `road_tests.cpp` | Targeted |
| Only a load on its way home wears; a cart counts for three | `road_tests.cpp` | Targeted |
| Faster for another tribe and a hunter too, for no more energy a unit | `road_tests.cpp` | Targeted |
| A restored world runs on as the original, also between two decisions | `road_tests.cpp`, and "a stored open world with roads" in `world_check.cpp` | Targeted |
| GCC and Clang play the same | "open world with roads" in `world_check.cpp`, a new fingerprint | Targeted |
| `--roads` in the command line and with a stored world | `mode_options.cmake` | Full |

## What and why

Part of #580

- `--roads on`, `watch` or `off`. `watch` counts wear and changes nothing else.
- `evo::Roads` (`roads.h`, `roads.cpp`): wear per square of 2 units, `wear`, `fade`, `aim`, `survey`. It knows nothing of the world; camps and walls come in as arguments.
- `roads.jsonl` in an observatory, once a minute: squares worn and road, the largest group, camps, camps linked and their share, the loaded distance and its share on road since the line before.

**Additions in shared Evo files**, for the other managers in `labs/evo`: `world.h` (`WorldSettings::roads`, `Creature::wears_road` and `on_road`, `settle_target` returns an `Errand`, `move` and `move_body` take a pace), `world.cpp`, `settling.cpp`, `world_state.cpp` (rows after the carcasses), `observatory.{h,cpp}`, `main.cpp`, `mode_options.cmake`, `world_check.cpp`, `CMakeLists.txt` (`target_sources` lines).

## Verification

Risk level: Full (verify_impact.py)

The base is a train, so these local runs are the build evidence. All on head `101a804b5`, in a container with 4 cores, except where a line names another commit.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target` the eight targets `verify_impact.py` names, and its `ctest --preset dev -R '^kinetra_evo\|…'` | passed, 1176 of 1176, the soak run and the patches of the videos included |
| `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo\|^kinetra_graphics:(settings pause toggle\|SCENARIOS in demo)'` | passed, 99 of 99 (software Mesa) |
| `kinetra_evo_world_check`, Release, GCC and Clang | passed, 29 checks with each; the fingerprint of the world with roads is the one recorded before |
| `--open-world --seconds 600 --save-world`, without the option and with `--roads off`, against the base commit | the same file, byte for byte. With `--roads watch` the file differs only in the version, the settings and the rows of the roads |
| `tidy_changed.py` | passed, 13 runs clean |
| `clang-format`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `check_math.py --base origin/main` | passed |

On the way, the first full run failed two tests that pin the tick's list of systems; the fade moved into `WEAR GROUND`, and the tests stayed as they were.

**Cost**, instructions counted by cachegrind over `--open-world --seconds 600` (Release, GCC):

| Run | Instructions | |
| --- | ---: | --- |
| Base commit | 28,599,979,959 | |
| `off` | 28,610,508,862 | +0.04% |
| `watch` | 28,816,457,475 | +0.8%, the same world |
| `on`, at `40bb70e4f` | 25,418,866,804 | **Another, smaller world, so this total says nothing about the cost.** The functions of the roads take 1.8% of it |

The 1.8% is the count of the functions with roads in their name and the check for a camp; code the compiler inlined elsewhere is not in it.

**What the roads do**, medians over seeds, mean over the second half of each run, all measured on `101a804b5`:

| World | Mode | Camps linked | Loaded distance on road | Living |
| --- | --- | ---: | ---: | ---: |
| Large, seeds 1 to 12, 1800 s | `watch` | 0.30 | 0.34 | 24.9 |
| Large, seeds 1 to 12, 1800 s | `on` | 0.45 | 0.43 | 23.0 |
| Large, seeds 13 to 60, 1800 s | `watch` | 0.33 | 0.32 | 22.2 |
| Large, seeds 13 to 60, 1800 s | `on` | 0.47 | 0.44 | 24.6 |
| Meadow, 3 seeds, 900 s | `watch` | 1.00 | 0.78 | 175.6 |
| Meadow, 3 seeds, 900 s | `on` | 1.00 | 0.87 | 185.6 |

Before the river was seen, on `b3c9aa110`, `on` linked 0.53 on seeds 1 to 12 and 0.49 on seeds 13 to 60. Seeds 13 to 60 played no part in any choice, so they are the ones to go by: there `on` links more than `watch` in 34 of the 48 seeds, on seeds 1 to 12 in 6 of the 12.

**The look-ahead:** the six variants, built again as throwaway code on this head, camps linked:

| Looks at | Seeds 1 to 12 | Seeds 13 to 60 |
| --- | ---: | ---: |
| 4 units (this pull request) | 0.45 | 0.47 |
| 2 and 4 units | 0.46 | 0.50 |
| 2 and 4 units, detour weighted 0.7 | 0.56 | 0.49 |
| 6 units | 0.52 | 0.48 |
| 3 and 6 units | 0.53 | 0.46 |
| 2, 4 and 6 units | 0.48 | 0.47 |

On the 12 seeds the choice would now fall out otherwise: the single point at 4 units is the lowest there. On the 48 other seeds the six lie within 0.04 of each other, so 12 seeds were too few to choose on. Nothing was tuned again; step 2 does that.

## Review notes

- No existing test, recording or limit was changed. `native_road_world` in `world_check.cpp` is a new recording.
- **The recorded world does not cover the sense of speed.** In its 1200 ticks nobody is above its top speed beside a road, so the fix leaves its fingerprint as it was. `road_tests.cpp` covers it, with both kinds of movement.
- Read `Roads::aim` and `World::live` first: they hold the choices.

### For the next worker

- **What the bar should read:** `linked_share`, the mean over the second half of a run, as a median over seeds, **against `watch` on the same seeds**, and never alone: ground that is only trodden links camps too. In the meadow it is 1.00 for `watch` as well, so read `on_road_share` there, weighted by `loaded_distance`.
- In the open world hardly a road forms in 1800 s (linked 0.01, on road 0.03).
- The GOAL rows of the brain panel show what is felt, so on a road they point at the aimed point, while the goal line ends at the camp. The card "Its goal" says they are the same; step 4 should settle that when roads are switched on.
- Seeds differ widely, from 0.00 to 0.80 for camps linked. Twelve seeds cannot rank the variants of `aim`; measure on about 48. A run of 1800 s in the large world takes about 2 seconds.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkckbHwxktyMBSRCxX) · [tester](https://claude.ai/code/session_01PNJvEnboMiYvYhzr4cTgAN) · [reviewer](https://claude.ai/code/session_01PNJvEoNja6mUjQQ8L3zS2q) · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW)

Effort: 423.9k tokens written (≈ 652 pages) · 60.1M read · $35.29 at 2026-12 prices, 22:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkckbHwxktyMBSRCxX","role":"manager","model":"opus","step_model":"opus","written":423892,"read":60060718,"usd":35.28814008,"at":"2026-12-25T22:06:57Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
