# feat(i4sim): resolve wait-for cycles and seals when they close, behind a switch

*Pull request [SMB-M87/Kinetra-Lab#1563](https://github.com/SMB-M87/Kinetra-Lab/pull/1563), merged 2026-12-23 from `feat/246-wait-for-graph`.*

## What and why

Part of #246: step 3 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1428). It goes into the train after step 2 (#1450) and step 6a (#1527), both merged in here. Since f2a801b7 the train with Lab `main` 0f8d05cb and Kinetra 58122c9a is merged in too.

Under the guarantee, movers that wait for each other in a ring can stand still until a timer happens to fire: 332 s in the worst of the 150 runs below. Step 2 sees such a ring as a cycle in the wait-for graph; this step acts on it. Two switches in a variant's `planning` object, both off by default:

| Switch | What it does |
| --- | --- |
| `waitForGraph` | When a cycle closes, one of its members yields: it drives to a refuge nearby, lets the others pass and goes on; its destination stays. When a free mover on its parking place seals others in, the mover the graph names makes way. A cycle stays open until one of its movers has moved on, and a remedy that finds nothing is tried again every 0.15 s, each round with another kind of way (around, by a corner, to a refuge) and a wider search, from the third round on over the whole floor, at most 32 ways in one tick. After six remedies without progress the movers rest, first 2.4 s and at most 38.4 s, so the policies get a turn |
| `detourClearance` | Route recovery plans its detour for the mover's box, as the check that sends it on does. Before, a mover could stand on a waypoint of a detour planned with a radius, because the next leg was not clear for its box |

The timers stay as the last resort, and stay counted: a remedy that fails puts none of them back.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Who acts | The simulation's own graph (`wait_graph()`), read every tick | One definition of a cycle for the figures and the remedy |
| The remedy for a cycle | One member yields through Kinetra's `MakeWay` lifecycle, with a control of its own (`yields`, `yield_control`) | The lifecycle for seals exists; the mover keeps its goal, so production notices nothing |
| The remedy for a seal | Only where the chain ends at a mover that is free or waits for its taken parking place | One with a product leaves by itself |
| Who makes way | The holder the graph names, not the nearest parked mover on the route | The nearest one is not always the one that holds; that seal lasted |
| After making way | The mover stays at its refuge while its parking place is taken | It drove back into the traffic over that place |
| Two switches | `detourClearance` apart from `waitForGraph` | Next to the graph it takes the waiting from 210 to 177 mover-seconds per run (table below) |
| Order of refuges | With `routeTiesByTravel` on, by the travel rule of #380, in one helper (`Goals::place_order`); otherwise unchanged | A turned floor gives the turned answer |
| When a cycle ends | At its movers' progress, not when it leaves the graph (731c244f) | The yielding mover's new route can run into a third mover; the ring was then gone from the graph while both movers still stood, and no next round started |
| `stuck_movers` | A third gate in `planning-graph.json`: not worse than the policies, floor 0.5 per run | A pair that shuffles to and fro never stands still, so the other two gates miss it |
| Aisles that close | A yield's route is given up when the aisle it crosses closes (146f20eb) | Nobody may drive into a closed aisle, a yielding mover either |
| The detour's grid | Starts at 0, with four edge boxes to keep the mover on the floor (045f326c) | A gap of one 200 mm cell was lost; +7 % instructions per detour, against +280 % for a grid twice as fine |
| R1, a cycle stays open until its movers progress | Kept | It is this step's own criterion (every cycle resolved within 1 s): on d5911a16 it takes the late cycles from 5 to 1 in 150 runs. It ends as soon as the holder or the mover has moved since the remedy, or drives |
| The timers of the last resort | Go on over a remedy that fails, and over a new way (4f61afd3); a yield that let the other pass puts them back | Each yield put them back, so a head-on pair with its bay 5 cells back stayed locked for good where the policies part it |
| Progress | A mover is a whole cell nearer to its goal than it ever was in this wait | 10 mm from the spot was enough, so a yield of 12 mm started the rounds anew |
| A refuge from the third round on | Anywhere on the floor, across junctions too, where the other can pass and the way back stays open; any reachable place only in odd rounds | The nearest place won, however useless. Without the odd rounds, rings of three with a bay 3 to 5 cells back stay locked |
| The one that is let pass | Keeps a cell away until the other has turned aside, and is not asked to yield itself | It followed so closely that the other could not turn into the bay. It costs part of the extra waiting below |
| A mover whose new route after a yield cannot be planned | Keeps its old route | It gave up its goal for good |
| Making way for a seal | The mover's home is its refuge from the start of the trip, or its parking place when the refuge turns out to be taken (d44ef7f8) | A trip that ended on the way left it in the lane |
| `detourClearance` without the guarantee | Left as it is: a mover that touches a wall gets no detour, with the radius it does | Under the guarantee a mover stays 2 mm off the wall, and the switch is meant to run with it |
| The trace's two other repairs | Left out: R2, a smaller detour margin where a mover is pressed, and R3, a corner kept while the next leg cuts a standing mover | Neither shows a gain past its interval on longest standstill, late cycles or stuck movers (below) |
| A mover that is being let pass meets another (529b4155) | One more mover is asked, in a second lifecycle, so at most two yield to the same mover. A mover that stands aside no longer counts as the remedy of a cycle whose member waits for somebody else | Until then that cycle had no remedy before the first yield ended. Ending the first yield instead gave standstills up to 17.6 s (below) |
| A refuge in the first two rounds (dcc3abaa) | None whose straight way back to the mover crosses a station's processing place, taken as wide as the widest mover. The mover's own place does not count; from the third round on such a refuge does | A mover made way into a pocket, and was shut in when the next mover stopped at the station before it (`test-environment` seed 26). It looks at the stations' places, not at the goals movers have: in seed 26 the other mover got that goal in the tick in which the yield began |
| The search over the whole floor (bfeb9917) | At most 32 ways per search; the next round goes on at the distance where this one stopped, and starts anew when the holder changes. No place aside is sought when the mover already stands on the goal of the one it lets pass | One tick could plan 250 ways. In those searches nearly every place let the other pass, but the way back was shut from the start. One search that finds the reachable places was tried: on an open floor it rules nothing out |
| What counts as a remedy (ca2a2911) | A yield counts once for each of the two, whether it has arrived or not | It counted twice for the mover that is let pass, so that one rested after three yields. No run of 56 changed |
| Snapshot | A wait stores its holder, its remedies, its rest, how far its search came and the closest it came; a yield stores whom it lets pass and which of the two lifecycles it belongs to. So a restored run goes on as the unbroken one. Heading `i4sim-state 8` only when a switch is on, with the floor changes in it, 0 of them included; 6, or `main`'s 7 for a changed floor, otherwise | Saved state with the switches off stays byte for byte as on `main`. `main` had taken 7 for a floor that changes |
| A floor that changes during a run (#1613, 67c3ed21) | Every wait and yield is dropped. A yielding mover gets a new way to its own goal; one that makes way, or stands at a refuge, goes home | The graph finds a cycle that is left in the next tick, and no refuge of the old floor is a goal on the new one |

Tried and removed: a remedy for idle movers that hold a product (no seal any more since #1450), and leaving out the direction of a refuge that failed (every interval includes 0).

## Figures

`planning-graph.json`: every traffic policy under the guarantee, against the same with both switches, five floors, 30 seeds, 600 s after 60 s of warm-up, Kinetra 3228e312. The 150 runs with both switches are of f8202a80, which is 6a163308 with the repair of the refuges ([Bench run 51411156091](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51411156091)); the 150 of the policies, which the repair does not touch, are those on 6a163308 ([Bench run 51391543233](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51391543233)). On the head, with the train merged in, the policies and both switches give the same runs for seeds 12 and 26 on all five floors (20 runs, every column but the times). Contacts and invariant violations are 0 in every run.

| | Policies | Both |
| --- | --- | --- |
| Longest standstill, s | 332.3 | 11.4 |
| Runs with every standstill within 10 s | 128 of 150 | 148 |
| Runs with every cycle within 1 s | 54 of 150 | 148 |
| Cycles open for over 1 s, all runs together | 509 | 2 |
| Stuck movers, all runs together | 485 | 310 |
| Waiting, mover-seconds per run | 295 | 181 |
| – in or behind a cycle | 58 | 1 |
| – behind a seal | 15 | 1 |
| – behind no other mover | 81 | 40 |

Both switches against the policies alone, with 95 % intervals (bootstrap over the seeds):

| Floor | Products per hour | Waiting | Longest standstill, s |
| --- | --- | --- | --- |
| All | +0.6 % [+0.3, +1.0] | -39 % [-41, -37] | 332.3 to 11.4 |
| `test-environment` | +1.9 % [-0.1, +5.2] | -67 % [-80, -44] | 332.3 to 9.6 |
| `1680x960+` | +0.1 % [-0.1, +0.3] | -33 % [-39, -28] | 1.5 to 0.8 |
| `3840x2400` | +0.0 % [-0.4, +0.4] | -25 % [-32, -18] | 20.0 to 4.1 |
| `4320x2400` | +2.6 % [+1.5, +3.7] | -57 % [-59, -55] | 16.0 to 11.4 |
| `8640x4800` | +0.1 % [-0.4, +0.5] | -24 % [-26, -22] | 27.6 to 8.4 |

**Against the gates, both switches:**

| Gate | Result | Misses |
| --- | --- | --- |
| Longest standstill at most 10 s | **Missed** in 2 of 150 runs | `4320x2400` seeds 12 (10.1 s) and 23 (11.4 s) |
| Every cycle at most 1 s | **Missed** in 2 of 150 runs | `8640x4800` seeds 6 (1.17 s) and 29 (1.28 s) |
| Products per hour not worse | Passed | |
| No contacts | Passed: 0 | |
| No more stuck movers | Passed: -1.17 per run [-1.49, -0.84] | More than the policies in 19 single runs, fewer in 56 |

**The repair of the refuges against 6a163308**, 150 runs with both switches, of which 120 changed (none on `1680x960+`):

| | 6a163308 | With the repair | Difference, 95 % |
| --- | --- | --- | --- |
| Runs with a standstill over 10 s; longest | 1; 11.5 s | 2; 11.4 s | longest standstill per run -0.13 s [-0.55, +0.30] |
| Runs with a cycle over 1 s; longest | 1; 1.04 s | 2; 1.28 s | longest cycle per run +0.01 s [-0.02, +0.04] |
| Stuck movers, all runs together | 329 | 310 | -0.13 per run [-0.42, +0.15] |
| Waiting, mover-seconds per run | 189 | 181 | -4.4 % [-6.2, -2.5] |
| Products per hour | 984.2 | 988.4 | +0.4 % [+0.1, +0.7] |

**So the Bench seeds alone show more misses, 2 before and 4 now.** Every run that misses a gate on either head:

| Run | Gate | Policies | 6a163308 | With the repair |
| --- | --- | --- | --- | --- |
| `test-environment` seed 26 | Standstill | 2.5 s | **11.5 s** | 1.8 s |
| `4320x2400` seed 12 | Standstill | 12.5 s | 3.0 s | **10.1 s** |
| `4320x2400` seed 23 | Standstill | 3.0 s | 2.1 s | **11.4 s** |
| `8640x4800` seed 21 | Cycle | 3.30 s | **1.04 s** | 0.74 s |
| `8640x4800` seed 6 | Cycle | 2.01 s | 0.67 s | **1.17 s** |
| `8640x4800` seed 29 | Cycle | 5.03 s | 0.55 s | **1.28 s** |

In the two standstills a mover waits behind one that stands still with a product, not in a cycle. The two cycles are not explained.

Seeds outside the Bench, run locally on both heads for 660 s; the count is of runs that miss either gate:

| Floor and seeds | Seen before the repair was written | 6a163308 | With the repair |
| --- | --- | --- | --- |
| `test-environment` 201 to 320 | No | 4 of 120 | 1 |
| `4320x2400` 101 to 160 | No (101 to 124 were used for the second review's repairs) | 4 of 60 | 1 |
| `8640x4800` 101 to 116 | No | 2 of 16 | 2 |
| Together | | **10 of 196** | **4** |
| `test-environment` 1 to 60 and 101 to 160 | **Yes**: the repair was chosen on these, out of eight variants; 1 to 30 are Bench seeds | 5 of 120 | 0 |

The last row is no evidence for the repair, and is not in the 10 and 4.

**The repair does not change how often a gate is missed.** The reviewer ran 110 more unseen seeds: 3 runs miss before it and 6 after. Together with the 10 and 4 above and the 2 and 4 of the Bench seeds that is 15 before and 14 after in 456 runs ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1563#pullrequestreview-6487006200)). What it does is remove the traced defect and cut the waiting. Three of the five standstills over 10 s traced there are at the parking place (3628,2332) of `4320x2400`: a mover stops 130 mm short of it while another stands on the next place, which is work for step 5.

**What the repair costs:** on `4320x2400` the longest standstill rises by 0.72 s per run [+0.10, +1.37], over 90 runs (Bench seeds 1 to 30 and 101 to 160), and the runs with one over 5 s go from 12 to 25. Of 17 such standstills traced, 15 are behind a mover that stands still with a product and 2 have no holder; none is in a cycle. They are of the same kind as before, but more frequent, and why is not traced.

**Where its gain comes from:** on `test-environment` half of it or more is not the pocket. A mover that stands in or against a station's place has a way back that always crosses that place, so it no longer yields in the first two rounds, and another mover does. Waiting on the 120 seeds of the last row, in mover-seconds per run: 36.6 on 6a163308, 28.9 with the repair, 33.6 when only true pockets are left out, and 36.7 when such a mover may still yield. In 20 runs of 660 s there the yields go from 271 to 161.

**The head before that, 6a163308 against 89d1914e** ([Bench run 51345968454](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51345968454)), 150 runs with both switches: the five misses of 89d1914e were gone and two others came; waiting -0.4 % [-1.7, +0.9], products -0.1 % [-0.3, +0.1], stuck movers -0.04 per run [-0.26, +0.21].

What held the mover in the two runs over 10 s on 89d1914e, from a trace; on 6a163308 they stay at 9.3 s (seed 8) and 6.1 s (seed 27). In both it drives home to a parking place in the second row and stands before the front row of parked movers. Route recovery sends it down the same straight leg every 1.2 s.
- `8640x4800` seed 8: the graph names a parked mover without a product, but that one is shut in by its neighbours and finds no way out in 83 rounds (a seal of 12.4 s). The tenth recovery goes around.
- `8640x4800` seed 27: the movers in front have a product assigned, and those are never asked to make way. It ends when the mover is sent to a staging place first.

**The second review's repairs**, 152 local runs of 660 s with both switches (Release, only seeds 1 to 8 and 14 are also in the Bench run, so not to be compared with the tables above). "Before" has the bounded search and the count, but not the second yield:

| | `4320x2400`, 112 runs | `8640x4800`, 16 runs | `test-environment`, 24 runs |
| --- | --- | --- | --- |
| Longest standstill, s | 17.2 to 10.8 | 12.3 to 9.3 | 11.5 to 11.5 |
| Runs with a standstill over 10 s | 6 to 3 | 2 to 0 | 2 to 2 |
| Runs with a cycle over 1 s | 3 to 1 (1.92 to 1.11 s) | 1 to 0 | 0 to 0 |
| Longest standstill per run, s | -0.30 [-0.89, +0.23] | -0.22 [-1.07, +0.56] | +0.49 [-0.03, +1.23] |
| Products per hour, per run | +1.3 [-2.8, +5.5] | -6.8 [-17.3, +4.9] | +0.8 [-0.5, +2.5] |

So the counts over the gates fall, but no mean in this table moves past its interval. Contacts 0. `4320x2400` seed 8, the review's case: longest cycle 1.75 to 0.27 s, longest standstill 2.0 s. The other way the review names, ending the first yield, on `4320x2400` seeds 101 to 124: longest standstill 17.6 s, 3 runs over 10 s, a cycle of 5.62 s, +2.16 s per run [+0.40, +4.24].

**The slowest tick**, `8640x4800`, both switches, Release, 660 s:

| Seed | 89d1914e | 6a163308 |
| --- | --- | --- |
| 1 | 127.3 ms | 6.7 ms |
| 5 | 74.1 ms | 9.0 ms |
| 8 | 109.6 ms | 6.5 ms |
| 14 | 79.1 ms | 5.4 ms |

Ticks over 16.7 ms in these four seeds: 1 to 6 per run before, none on 6a163308. One job on a 4-core machine; beside the runs of 6a163308 another build used one core.

With the repair, each tick timed as the least of 3 to 5 repeats of the run, on a busy machine:

| Seed | 6a163308 | With the repair |
| --- | --- | --- |
| 1 | 4.3 ms | 7.3 ms |
| 8 | 4.5 ms | 9.3 ms |
| 116 | **21 to 24 ms** (tick 92059, in two measurements) | 3.8 ms |

**That no tick takes over 16 ms is not proven, for either head.** With the repair seed 116 is another run, so its 3.8 ms does not show that the slow tick of 6a163308 is gone; that tick is not traced.

**A lock that no remedy reaches.** One of several trial versions left `4320x2400` seed 269 with a standstill of 143 s: two movers pressed together at exactly the 2 mm clearance, which steering does not part although the way of one is free. The second yield did not cause it: switched off 116 s earlier, the run stays the same. 6a163308 does not show it in that seed, but nothing here rules it out; it belongs to the steering.

**The repairs of both reviews against d5911a16**, the head before them, 150 runs with both switches, now with the repair of the refuges: waiting +2.1 % [+0.2, +4.1] (177 to 181 mover-seconds per run), products +0.3 % [-0.0, +0.6], longest standstill -0.1 s [-0.6, +0.3], stuck movers +0.05 per run [-0.22, +0.31]. On 6a163308 waiting was +6.8 % [+5.0, +8.7]. So the repairs of the reviews cost waiting on these floors. Most of it comes from the cell of distance: in a trial on three of the floors (90 runs) waiting was 100 on d5911a16, 111 with it and 103 without. It stays because a test needs it; without it 2 of those runs were over 10 s instead of 1, and 3 had a late cycle instead of 1.

**The locked pair and rings.** Both arrive, in a lane with one bay, every policy on:

| Bay, cells back | Policies alone | With `waitForGraph` | d5911a16 |
| --- | --- | --- | --- |
| 3 | 16.2 s | 14.4 s | arrives |
| 5 | 31.0 s | 16.4 s | not in 480 s |
| 8 | 46.8 s | 19.4 s | not in 480 s |

Rings of three, 18 starts at each of 8 distances of the bay: the policies leave 100 of 144 locked after 240 s, `waitForGraph` none (longest 48.8 s). Of the starts that the policies do part, single ones are up to 6 s later with the switch; summed over the seven starts of the test, no distance is.

**The switches one by one**, 600 runs on dfe81995, before the repairs ([Bench run 51290713894](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51290713894)):

| | Policies | `detourClearance` | `waitForGraph` | Both |
| --- | --- | --- | --- | --- |
| Longest standstill, s | 332.3 | 24.9 | 25.0 | 14.6 |
| Cycles open for over 1 s, all runs together | 509 | 431 | 4 | 1 |
| Stuck movers, all runs together | 485 | 425 | 352 | 303 |
| Waiting, mover-seconds per run | 295 | 239 | 210 | 177 |

**The open cycle, one change apart.** d5911a16 without 731c244f's reopening, 150 runs with both switches, run locally, before the repairs:

| | Without | With | Difference per run, 95 % |
| --- | --- | --- | --- |
| Cycles open for over 1 s | 5 | 1 | -0.027 [-0.053, -0.007] |
| Runs with a standstill over 10 s | 0 (longest 9.5 s) | 3 (longest 14.6 s) | longest standstill +0.22 s [-0.10, +0.59] |
| Stuck movers | 293 | 303 | +0.07 [-0.21, +0.33] |
| Products per hour | 987.2 | 985.6 | -0.2 % [-0.4, +0.1] |

So it does what it is for, cycles, and makes nothing worse past its interval; but the three runs over 10 s only occur with it, and 150 runs cannot tell whether that is chance.

**R2 and R3, each beside both switches**, before the repairs ([Bench run 51291451831](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51291451831), a throwaway branch):

| | Both | With R2 | With R3 |
| --- | --- | --- | --- |
| Runs with a standstill over 10 s; longest | 3; 14.6 s | 6; 14.1 s | 1; 20.3 s |
| Runs with a cycle over 1 s | 1 | 3 | 4 |
| Longest seal, s | 8.1 | 14.2 | 4.4 |
| Longest standstill per run, against both | | +0.17 s [-0.31, +0.64] | -0.03 s [-0.51, +0.46] |
| Stuck movers per run, against both | | -0.21 [-0.53, +0.11] | +0.13 [-0.14, +0.40] |
| Products per hour, against both | | +0.6 % [+0.3, +1.0] | +0.1 % [-0.2, +0.4] |

**Speed**, the mean (the slowest tick is above). In the Bench run on 6a163308 both switches give 3.3 % [+2.4, +4.3] more ticks per second over all floors (`3840x2400` -2.4 % [-3.6, -1.1]). Before the search for cycles in an empty graph was taken out (d5911a16) they cost 4.1 %. The Bench run of the repair shows 25 % more ticks per second than that one, but **most of that is the runner**: the 30 runs of `1680x960+`, which did not change, show 22 % too. No policies ran beside it, so what the repair does to the speed is not measured there; seven pairs of runs on a busy machine here lie between -16 % and +13 % in time per tick, with no direction.

## The train merged in (f2a801b7)

The merge 67c3ed21 keeps both sides whole. Three things had to be decided:

- Saved state with a planning switch gets the heading `i4sim-state 8`; 7 is `main`'s changed floor, which this step had used for its own. Headings 6 and 7 read and write as on `main`.
- A floor that changes drops every wait, yield and second yield; the graph finds what is left in the next tick.
- `Goals::resume(mover, destination)` is `main`'s; this step's `resume` is now `end_yield`.

No run changed: 196 runs of the policies and of both switches equal 6a163308's in every column but the times.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-geometry-planning`: rows of more than one area).

A step of a merge train, so this local run is the build evidence, on e4843060 with Kinetra 58122c9a.

- `cmake --build --preset dev` for the table's i4sim and bench targets: no warnings. `ctest --preset dev` with `'^kinetra_i4sim'` (937), `'^kinetra_bench'` (52) and the bench adapters and bench smokes of Dotio, Demo and Evo (64), with `long` and `soak`: 1053 of 1053.
- The i4sim targets with the `graphics` preset: no warnings; `ctest --preset graphics` with `'^kinetra_i4sim'` (1064) and `'smoke:i4sim'` (2): 1066 of 1066.
- `kinetra_bench run labs/i4sim/experiments/standard.json --jobs 1 --events --recorded labs/i4sim/experiments/standard.recording.csv`: "Every run equals the recording", so with the switches off nothing changes.
- `tidy_changed.py --base origin/integration/optimisation-geometry-planning --build build-dev`: 22 runs clean.
- `kinetra_lab_scene_file_tests`: 19 of 19.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` and clang-format: clean.
- Tests of the refuge's repair, 3: movers sent to the stations before a pocket after the yield has begun, which a check on the goals of movers misses; the pocket as the only refuge, taken in the third round; the mover's own place. All three fail without the repair, and at least one fails when the own place counts, when the stopped mover is taken too narrow, or when movers' goals are read instead. Each takes 0.01 s, so none goes into `over_budget.txt`. Two older tests that count yields in the factory have other seeds, because no mover yields in the old ones any more; their checks are the same.
- Tests of the merge: a floor change every 160 ticks of a yield and of a second yield, one while a mover makes way for a seal, and random edits on the wait-for graph; a snapshot fails when it loses how far a search for any place came.
- `python3 -m unittest discover -s tools/quick/tests`: 26 of 26.
- New tests of the second review's repairs, 20: a second mover that meets the one being let pass, on a floor and tick by tick; a search that stops and goes on, also after a snapshot; one count per yield; a snapshot during a rest, while two movers yield to one and in the tick in which a yield has cleared; a yielding mover at a protected exit; the rest of a seal; the timers of a passing partner. Each rule was taken out once and a test failed.
- Tests of the first repairs: the head-on pair with its bay 1 to 13 cells back and rings of three, both against the policies alone; the timers over a failed remedy; the rest; the conditions that end a reopened cycle; a trip out of a lane that ends on the way; a snapshot whose yield names a mover beyond the fleet. The reviewer's pair was seen to fail on d5911a16, and each condition of the loop that reopens a cycle fails a test when it is taken out.
- `a cycle whose remedy runs into a third mover is tried again until its movers progress` has another scene, with the same expectations. In the old scene the repairs make it worse: one cycle of over 1 s and a standstill of 2.8 s, where d5911a16 had none and 0.7 s; all arrive after 8.8 s, against 7.2 s before and 9.4 s under the policies. The new scene fails without the reopening, and on d5911a16.
- The 30 seeds: [Bench run 51411156091](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51411156091), 150 of 150 runs with both switches, on f8202a80, before the merge of the train; see Figures.

Not run: the 30 seeds on the head itself (20 of the runs were compared, see Figures); the graphics suites of the other applications, and their other suites (only their bench adapters ran); Windows; the fuzzers; the speed on a quiet machine.

## Review notes

Most of the change is `make_way.cpp`: `CycleWorld` is the lifecycle's view of a cycle, and the existing view of a parked blocker gained the graph's holder and rounds. With the switches off the old paths run unchanged; the standard recording and the golden tests show it.

Known and left:

- A mover at a goal that the operator gave it, away from its parking place, never makes way (`can_make_way`). Two of them can seal a lane for good, with or without a change of the floor.
- In a seal, one make-way trip can still count twice for the mover that is let pass (4 of 15 trips in `8640x4800` seed 1, without effect; found by the reviewer in round 3).

### For the next worker

- `MakeWay::observe` reads the graph each tick; a wait keeps its round, its holder, the round in which it failed, its remedies, its rest and how far its search came. `CycleWorld` is stepped twice per tick, for the first and the second yield; `Yield::second` says whose a yield is.
- The two runs that were over 10 s on 89d1914e came from a parking place behind other parking places; step 5 can take that away. The one of 6a163308, `test-environment` seed 26, was the pocket and is repaired. The two that are over it now, `4320x2400` seeds 12 and 23, wait behind a mover that stands still with a product.
- `parking_conflict` decides whether a mover that made way goes home; step 5, which changes parking places, must keep that in mind.
- A variant's `planning` object holds this step's switches and step 6a's `planOnly`; `parse_variant_planning` reads all three.
- A new saved field goes under heading 8, never into 6 or 7.
- Six seeds are too few for the longest standstill; judge it on 30.
- With both switches seals are 1 of 181 mover-seconds of waiting; congestion is half.

Sessions: worker: subagent of the manager · [manager](https://claude.ai/code/session_01PNJvEpx3ppsQApc7WixfPR) · [third manager](https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA) · [second manager](https://claude.ai/code/session_01PNJvEon4mhQX5bTPEazWfb) · [first manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 503.3k tokens written (≈ 774 pages) · 106.7M read · $81.13 at 2026-12 prices, 21:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpx3ppsQApc7WixfPR","role":"manager","written":503277,"read":106725963,"usd":81.13,"model":"opus","at":"2026-12-23T21:10:40Z"} -->

https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA

---
_Generated by [Claude Code](https://claude.ai/code)_
