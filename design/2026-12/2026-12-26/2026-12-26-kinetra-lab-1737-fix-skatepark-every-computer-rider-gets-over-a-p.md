# fix(skatepark): every computer rider gets over a part

*Pull request [SMB-M87/Kinetra-Lab#1737](https://github.com/SMB-M87/Kinetra-Lab/pull/1737), merged 2026-12-26 from `ext/1691-riders-follow-lines`.*

**Built, tested and in its second review round** (head 3d4a2eac, 26 December). The plan had its "go" from orchestrator 28 on 25 December, 17:24 UTC. *Problem*, *Decisions* and *Measured with the prototype* are the design as it was planned, with the prototype's figures; the figures of the final code are in *Verification* and under *Resume here*, and what was added while building (the run-up that climbs, the end of the head start, when a part counts as ridden) is in the last rows of *Decisions*.

## Problem

In WATCH some computer riders cross no part in 120 s: 14 of 360 in Yard, Quarters all around and Bowl over seeds 1 to 15 (2, 3 and 9), measured on 75ab2d84, which is #1708. With the physics of #1673, #1689 and #1690 under it, 17 of 360 (1, 4 and 12). That keeps the seed-1 check "every computer rider crosses a part within 120 s" red on that stack.

**Cause, traced per rider and per try.** The 14 are not a special kind of rider; they are the unlucky ones. A try over a line is a rehearsal, and only 7 to 14% of the tries succeed, so a rider crosses only 3 to 5 parts in 120 s. If every try in a park had the same chance, 1.1, 1.7 and 7.4 riders would miss out by chance alone. Two things keep the chance low:

- **Other riders' bookings.** They refuse 38 to 46% of the tries, and the booked resting place, which lasts until the next plan, is the strongest single reason. In 30 to 47% of those refusals the rider was already over the line in the rehearsal. The whole ride is then thrown away, although 60 to 73% of the refused tries end well without the others.
- **A pop that comes too late.** The pop moment is drawn from 0 to 1.2 m before the edge. Aimed right, a hop drawn under 0.4 m succeeds in 11% (ledge) or 36% (kicker) of the tries, above it in 64% or 68%.

| Test of the cause, seeds 1 to 15 (alone: 1 to 120) | Riders without a part: Yard / Quarters / Bowl | Crossings per rider |
| --- | --- | --- |
| 8 riders, today | 2 / 3 / 9 of 120 | 4.8 / 4.9 / 2.9 |
| One rider alone | 0 / 0 / 0 of 120 | 22.7 / 17.3 / 25.2 |
| 8 riders who ignore each other's bookings | 0 / 0 / 0 | 15.9 / 14.9 / 20.8 |
| 8 riders, 8 times the thinking budget | 0 / 0 / 1 | 10.9 / 7.7 / 5.5 |

So the missing lines over the bowl and the quarters, which the issue names as the cause, are not enough to explain it: the Yard has lines over both parts, and one rider alone always crosses a part there and in the other two.

### What the two patches on the issue did

| Patch | Fixed | Did not fix |
| --- | --- | --- |
| At most 2 riders per part with a line | 0 riders without a part in the three parks, seeds 1 to 15 | It leaves the low chance per try as it is and takes riders away: 4, 4 and 2 instead of 8. Not run on other parks, seeds or the stack |
| Turns (a rider waits while another has crossed fewer parts) | 0 riders without a part, all 8 riders stay | 14% fewer crossings, and the last first crossing in the Bowl at 115 of 120 s |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Another place to stop | When a rehearsed plan has reached the next hand-over but its way to rest is refused, the rider goes back to that hand-over and tries at most 2 other places to stop | The ride that already worked is kept. For rides 28% of the first and 21% of the second places succeed, against about 10% for a new try |
| Who thinks first | After the riders that stand still for over a second, those that have not crossed a part yet, where their region has a line | It gives the budget to the riders this issue is about. "Fewest crossings first" lost 6 to 8% of the crossings in Quarters |
| The latest pop | Not after the front wheels reach the edge while the push still builds up: half the wheelbase, the wheel radius and the speed times the build-up time | It follows from the board, not from a table |
| What a rider books | A stretch of 0.1 s that strays over half of `spare_room` from its straight booking is booked tick by tick | Riders strayed up to 0.16 m; one variant touched for one tick |
| Where another stop may be | Only on level ground | On other ground a rider rolled 0.11 m off its booked rest |
| Number of riders | All 8 stay in Bowl, Quarters and Yard; the default does not change. Decided by orchestrator 28, 17:26 UTC on 25 December, on the leave the user gave the orchestrator | Fewer riders are not needed to reach the goal |
| Thinking budget and clearances | Unchanged | Not needed to reach the goal |
| A part whose run-up climbs (the bowl) | A line is marked `uphill` when its first run-up climbs more than 0.2 m per m. Within 20 m of the run-up, a wish for it is one plan: the route, then the crossing at 1.5 to 3 m/s, no pop but for a hop, handed over 2.5 s after it began | Every plan must end at rest on level ground and the hill north of the bowl (15°, normal 0.966) is not level, so no leg could end on that run-up: 39 legs reached it over 12 seeds and all were refused. Alone, a rider crosses the east line in 46% and the north line in 35% of the tries this way, against 22% and 6% at 3 to 7 m/s |
| When a rider near such a wish plans it | Before it looks for a lined-up line, as long as 2 s or more remain before its hand-over | Otherwise the lined-up look takes the turn and the wish dies on its 5 tries: 94 of 143 wishes for the bowl did |
| When a part counts as ridden | Only from the moment the pilot is in its crossing stage and the rider is over the part (`Pilot::crossing()`) | The reviewer's finding: a plan in one go has its line from the start, so a rider that rolled over the part on its way to the run-up counted as having ridden it: 11 of 140 counted bowl rides over seeds 1 to 40. Such a plan now goes the way of a failed plan |
| How long a rider yet to ride goes first | 5 s for each rider from the start of the run (8 riders: 40 s); then the old order of thinking holds | The tester's finding: a rider whose only part nobody can ride kept going first for ever and the others lost most of their turns (kicker crossings in seconds 40 to 80: 17 against 95 without the hopeless part; now 83). A flat 30 s left 0 / 1 / 1 riders without a part, a flat 40 s broke the sixteen-rider soak case, and a limit on refused plans does not tell a hopeless rider from an unlucky one |

**Tried and dropped** (seeds 101 to 115): starting a try only inside the turning circle, at most 2 tries per line from one place, stops off the lanes, and a try only when the landing looks free. Each gave as many or more riders without a part.

### Measured with the prototype

These are the prototype's figures, kept as the basis of the decisions. The final code's are in *Verification* and in points 9 to 14 of *Resume here*; points 3, 4 and 6 of *Resume here* are from b8d600bb, the column "Final code" in point 6 included.

120 s, 8 riders. Nobody fell, touched another rider or rolled onto the grass in the development runs.

| Runs | Riders without a part, before → after | Crossings, before → after | Latest first crossing |
| --- | --- | --- | --- |
| Ten built parks, seeds 1 to 15 | 14 → 0 of 1050 | Up in every park; Yard 573 → 954, Quarters 585 → 633, Bowl 349 → 636 | 49.7 s |
| Yard / Quarters / Bowl, seeds 16 to 60 | 6 / 6 / 30 → 0 / 0 / 0 of 360 each | 1739 / 1789 / 1113 → 2844 / 2030 / 2033 | 56 s |
| The same on the stack's physics, seeds 1 to 15 | 1 / 4 / 12 → 0 / 0 / 0 of 120 each | 678 / 566 / 410 → 995 / 640 / 688 | 50.5 s |
| With "only on level ground" added, seeds 146 to 190 | 2 / 6 / 28 → 0 / 0 / 0 of 360 each | 1859 / 1736 / 1080 → 2713 / 1918 / 2029 | 47.7 s |

The rules were chosen on seeds 101 to 145. The first three rows ran **without** the level-ground condition, which came after them; the build repeats them with it. Processor time per run was 11.05 s before and 11.29 s after.

### What is still weak

- **Not proven by construction.** Every rider crosses a part in every run above, but the rules raise the chance and do not guarantee it. In seeds 16 to 60, 18 of 1080 riders crossed only one part (100 before).
- **Stays over 5 s move to other runs.** Seeds 16 to 60: 4 (longest 6.34 s) where there were none. The stack: 1 (6.25 s) where there was none. Seeds 146 to 190: 0 where there were 2. That is the subject of #1712.
- **Single ticks over 5 ms got more.** The mean tick is level with the train, but more single ticks go over 5 ms, most in Crowded square (the table in *Verification*). The reviewer traced them to one rider's rehearsal in the air over a speed bump, at up to about 1 ms a step: the step price of #1575, of which this change brings more tries. Nothing is tuned here; the figures are on #1619.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A ride whose resting place is taken still happens, with another stop | New test, red without the rule | Unit |
| A rider without a crossing thinks before one that has crossed | New test, red without the rule | Unit |
| No pop is drawn too late, at any speed | New test, red without the rule | Unit |
| A rider stays within half of `spare_room` of what it booked | New test, red without the rule | Unit |
| Every rider crosses a part in Yard, Quarters and Bowl | `ride_five_times`: limits 1, 2 and 3 go **down** to 0, seeds unchanged | Soak |
| Seed 1 in all ten parks, on the train | The existing "Nobody falls or touches in the built parks" cases, unchanged. On the stack they run when the stack is rebuilt on the train (step 4), which merges only while the soak check is green | Soak |
| Riders without a part in Yard, Quarters and Bowl with the final code | Measuring program, seeds 1 to 60 on 3d4a2eac: 0 / 0 / 0; the reviewer measured the seven other built parks, seeds 6 to 15, on 38214cf9: 0 of 560. On the stack's physics it was measured on b8d600bb only (point 3 of *Resume here*: 0 / 0 / 0 over seeds 1 to 60) and not on the final code: that waits for the rebuild of the stack | Measurement |
| The mean tick stays level with the train | Tick times against the train, the table in *Verification*: the mean holds (0.51 to 0.59 ms), single ticks over 5 ms do **not** hold in Crowded square (3 to 5 on the train, 14 to 17 here) | Measurement |
| Riders ride the bowl of the reference park | The existing ten-minute case with seed 1, unchanged, and the count of runs without a bowl ride over seeds 1 to 40 and 41 to 80 | Soak, measurement |
| A line knows its run-up climbs | New test, red without the mark: the bowl's four lines are uphill, kickers, ledges and speed bumps are not | Unit |
| A plan with a route and a line rides the route first; one without a route crosses at once | Two new tests, each red without its rule | Unit |
| Over a part at the top of a climb the pilot is done after 2.5 s, else after 7 s | New test, red both ways | Unit |
| One rider's hopeless part does not cost the others their turns | The tester's soak case, unchanged (22 crossings against 36, needs 18), and a new test of the rule, red without it | Soak, unit |
| Bookings at every tick, controls a player could give, `uphill` in all 8 turns, a plan in one go out of time | The tester's four other cases | Unit |
| Rolling over a part on the way to its run-up is no ride of it | New test, red on 38214cf9 (`3 <= 2` at tick 2821), green with the fix | Unit |
| A rider alone rides a part whose only run-up is a slope where nobody can stand, within 40 s | New test in suite `long`, 10 seeds; red 10 of 10 without the plan in one go, without the 2.5 s and without the route first | Unit |

## Steps

1. One commit per rule with its test: the pop, the bookings, the other stop on level ground, who thinks first. Then the lower soak limits. About 90 lines in `riders.cpp` and `riders.h`, plus tests.
2. The measurements, then the `lab` block, soak, one web and one Windows compile.
3. Tester, then reviewer.
4. After the merge into the train: rebuild #1673, #1689 and #1690 on it.

**Order with #1712** (decided by orchestrator 28): this pull request lands on the train first, then #1712 takes the train in. The rider stack is rebuilt after the merge, and merges only while the soak check "every computer rider crosses a part within 120 s" is green.

## What and why

Closes #1691

Computer riders in WATCH cross more parts, and in every run measured each of them crosses one within a minute. All 8 riders stay.

## Verification

Risk level: Full (raised by the worker: it changes how every computer rider plans)

Train step: the local run is the build evidence. On head 3d4a2eac, 26 December, in the worker's container (4 cores); the table ran on f6ea3ec3, again on 38214cf9 after the tester's finding and again on 3d4a2eac after the reviewer's, each time every row but the web and Windows compiles:

| Command | Result |
| --- | --- |
| `python3 tools/verify/verify_impact.py --base origin/integration/262-skatepark-riders` | Level: Targeted; the commands below are the ones it prints |
| `check_docs.py`, `check_copies.py`, `check_comments.py --root .`, `tools/logic_io/check_logic_io.py`, `check_test_input.py` | Passed (`check_docs.py` skipped its wiki part: no `origin/wiki` in the container) |
| `python3 tools/math_check/check_math.py --base origin/main` and with the train as base | Passed, nothing new |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files of the branch | Passed |
| `cmake --preset dev`, the printed targets | Built, 0 warnings |
| `ctest --preset dev -j4 -R '<the printed expression>'`, soak and slow included | 755 of 755 passed, 41 minutes |
| The same with `--preset release` | 755 of 755 passed, 4 m 45 s |
| "Eight riders ride the reference park for ten minutes and use every kind of part", seed 1, unchanged | Passed in debug and release; 4 bowl rides, each made in the crossing stage |
| "The cameras never enter concrete on a short random flight" and the three camera soak cases, unchanged | Passed in debug and release |
| `ctest --preset graphics -j4 -R skatepark` | 820 of 820 passed |
| `cmake --preset tidy`, `python3 tools/tidy/tidy_changed.py --base origin/integration/262-skatepark-riders` | 6 runs, clean |
| Clang syntax check with the shared warnings on the 5 changed `.cpp` files | Clean |
| Kicker crossings in seconds 40 to 80, two floors, seeds 1 to 6, with / without a rail nobody can ride | Train: 70 / 85 · f6ea3ec3: 17 / 95 · 38214cf9: 83 / 95 · 3d4a2eac: 78 / 91 |
| Tick times, 8 riders, 60 s, seeds 1 to 8, release, each run twice and the lower time per tick, 57,600 ticks per park, idle machine; the whole method twice (a / b). Ticks over 5 ms · slowest · mean | Reference: train 1 / 1 · 7.3 / 8.1 ms · 0.51 / 0.53 ms; 38214cf9 (once) 7 · 7.7 ms · 0.53 ms; 3d4a2eac 3 / 3 · 7.6 / 7.3 ms · 0.55 / 0.53 ms. Crowded square: train 3 / 5 · 7.3 / 6.5 ms · 0.59 / 0.56 ms; 38214cf9 (once) 17 · 8.6 ms · 0.56 ms; 3d4a2eac 17 / 14 · 11.0 / 9.0 ms · 0.55 / 0.52 ms. On the reviewer's slower machine, 38214cf9 against the train: Reference 14 against 2 over 5 ms, 10.9 against 6.8 ms, 0.59 against 0.51 ms; Crowded square 38 against 17, 13.0 against 10.2 ms, 0.64 against 0.58 ms |
| Riders without a part after 120 s, seeds 1 to 60, Yard / Quarters all around / Bowl | 0 / 0 / 0, nobody falls |
| Runs without a bowl ride, reference park, 8 riders, 600 s, seeds 1 to 40 | Train a7f3fa19: 22 · b8d600bb: 9 · f6ea3ec3 and 38214cf9: 1 (seed 21; 140 rides, of which 11 were counted on the way to the run-up) · 3d4a2eac: 1 (seed 23; 132 rides, all in the crossing stage) |
| The same over seeds 41 to 80, which no choice was made on | b8d600bb: 9 · f6ea3ec3: 0 (not counted again on later heads) |
| `cmake --preset web` (emsdk 7.0.3, as CI), targets `kinetra_skatepark_logic kinetra_skatepark_saves kinetra_skatepark_presentation kinetra_skatepark` | On f6ea3ec3: built, no warnings from Kinetra or Lab code, 3 m 4 s; not run |
| `cmake --preset windows` (MinGW-w64 cross build), the same four targets and the 8 `kinetra_skatepark_*tests` targets | On f6ea3ec3: all compile and link without warnings, 6 m; the app was not run and the test programs could not be discovered or run (no Wine in the container) |

## Review notes

### Resume here

State on 26 December, 12:20 UTC, by the successor worker. **Everything is green on the pushed head 3d4a2eac** (the table under *Verification*; points 11 to 13). The tester's finding is fixed (c856499b, 38214cf9). The reviewer's first round on 38214cf9 said "fix first" ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#pullrequestreview-6513929624)): its blocking code point is fixed in 37f90d9c with a test in 3d4a2eac, the tick figures are here and on #1619, and the description is brought up to date. **The reviewer approved 3d4a2eac in its second round** ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#pullrequestreview-6514339206), 12:20 UTC); `CI green on 3d4a2eac, approved` went to orchestrator 32 (session_01PNJvEkoBAbUA2RNAX5XemX), which merges. Open after the merge: the writer, and the rebuild of #1673, #1689 and #1690 on the train. The reviewer's proposed check (a flag that can be set in a phase added before its own) still has to go into Kinetra's checklist in a docs-only Kinetra pull request; that is the orchestrator's. Points 1 to 8 are the state on b8d600bb, kept as the record; its sentence on the slowest tick in point 6 holds for b8d600bb only.

1. **Built and pushed:** six commits, head b8d600bb. The four rules with a test each and the limits of `ride_five_times` at 0 (from 1, 2 and 3): [five patches](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#issuecomment-8074894463). Then b8d600bb, [the sixth patch](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#issuecomment-8076925499): the order "who has no part yet thinks first" holds only while some rider has no part; after that the old order is back. First crossings fall at the same tick as before it, 360 of 360.
2. **The camera test is green again,** in debug and release, and was not changed. Its frames under 0.5 m: 27 on the train, 38 with the final code (0 with five commits; an earlier version of this text had 27 and 38 the wrong way round).
3. **Measured with b8d600bb against the train a7f3fa19,** 120 s per run, riders without a part:

| Runs | Yard | Quarters all around | Bowl |
| --- | --- | --- | --- |
| Seeds 1 to 15, of 120 | 2 → 0 | 3 → 0 | 9 → 0 |
| Seeds 16 to 60, of 360 | 6 → 0 | 6 → 0 | 30 → 0 |
| On the stack's physics, seeds 1 to 60, of 480 | 4 → 0 | 9 → 0 | 32 → 0 |

   The latest first crossing is at 56.2 s. The other seven parks, seeds 1 to 15, had 0 and keep 0; crossings go up in all ten parks.
4. **Stays over 5 s, the subject of #1712:** seeds 1 to 60 on the train: 0 → 1 in the three parks (Bowl, seed 59, 5.58 s); Two yards, seeds 1 to 15: 1 → 0 (seed 9, 5.65 s). On the stack: 2 → 3 (Yard 5.88 and 6.98 s → 5.47 and 6.83 s; new is Bowl, seed 20, 7.09 s).
5. **Green on b8d600bb:** docs, copies, comments, logic, test input, math check, clang-format, both builds, 707 Skatepark tests in release and 94 in debug.
6. **Red on b8d600bb, release and debug:** `kinetra_skatepark_riders: Eight riders ride the reference park for ten minutes and use every kind of part`, 0 rides on the bowl in 600 s with seed 1. The new rules do not keep riders out of the bowl; it is ridden about twice as often as on the train. But it is ridden so rarely that a run without it is common, on the train too:

| Reference park, 8 riders, 600 s, seeds 1 to 40 | Train | Final code |
| --- | --- | --- |
| Rides on the bowl per run | 0.57 | 1.15 |
| Runs without a ride on the bowl | 22 | 9 |
| Rides on the bowl with seed 1 | 2 | 0 |

   **Cause, traced on seeds 1 to 8:** most tries over the bowl use one line from the south deck (163 of 228), and 141 of those 163 never reach the edge, 118 of them from beside the 3.6 m wide bank. `Lines::find_lines` checks the climb only in the middle but gives the line the bowl's whole width. Giving a line only the width that can be climbed was tried: 10 runs without a bowl ride instead of 9, so it is not kept. [The numbers, that patch, the next lead (no rider reaches the run-up in the north) and the two ways on](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#issuecomment-8080007041). The test, its seed and its limit stay.

   **Everything else that finished is green:** 773 of 773 in release without soak, the other 30 of 31 in the release soak, `dev-fast` 707 of 707, tidy and all checks. 19 tests of the full debug run did not finish.

   **Processor time, final against train:** 0.94 to 1.10 per run, highest in Quarters. The slowest tick gets no worse: Quarters 14.8 → 13.1 ms, Crowded square 10.9 → 6.8 ms. An extra stop costs 0.07 to 0.4 ms, at most 0.7% of a run.
7. **Not run on b8d600bb:** web, Windows, the tester, the reviewer.
8. **Then** (done but for the last four): the fix of point 9, the whole verification again with the full debug run, one push, web and Windows, mark ready, tester, fixes, reviewer.
9. **Cause of point 6, traced on seeds 1 to 12** (reference park, 8 riders, 600 s; 10 bowl rides in 12 runs: east line 8, west 1, south 1, north 0):
   - **No rider may stop on the north run-up.** It lies on the grass hill north of the bowl, a slope of 15° (normal.z 0.966), and a rider stands only on ground above 0.97. Every rehearsal, a leg toward a run-up too, must end at rest on level ground. So all 39 legs that reached the north run-up were refused, the line was offered to a lined-up rider in 0 of 27,996 looks, and it was never tried. The west and south lines have such run-ups too (0.93 to 0.96); only the east line (0.975) can be reached.
   - **Most wishes die on the way.** 94 of the 143 wishes for the east and north lines end on the budget of 5 tries, which failed escapes and wriggles also use up (214 legs, 207 escapes, 141 wriggles) and which a good leg does not reset. The way is 28 to 47 m at about 10 m per good leg, and rides on other parts carry the rider off again: net gain -2.0 m (east) and +3.9 m (north) per wish.
   - **Arriving is not enough either:** tries over the east line succeed 8 of 139 (41 never get over the rim, 40 fall); elsewhere 27% succeed.
   - **Fix, measured, being verified (not pushed yet; the patch is point 10):** a run-up that climbs is ridden in one go. Reference park, 8 riders, 600 s:

     | Seeds | | Train a7f3fa19 | b8d600bb | With the fix |
     | --- | --- | --- | --- | --- |
     | 1 to 40 | Runs without a ride on the bowl | 22 | 9 | 1 (seed 21) |
     | 1 to 40 | Rides on the bowl per run | 0.57 | 1.15 | 3.48 |
     | 1 to 40 | Rides on the bowl with seed 1 | 2 | 0 | 2 |
     | 1 to 40 | Rides on all parts | not measured | 20142 | 19476 (-3.3%) |
     | 41 to 80, used for no choice | Runs without a ride on the bowl | not measured | 9 | 0 |
     | 41 to 80 | Rides on all parts | not measured | 19541 | 20255 (+3.7%) |

     Release soak 8 of 8 with the ten-minute test, riders without a part in Yard / Quarters / Bowl over seeds 1 to 60: 0 / 0 / 0, processor time 41.9 s against 43.4 s per 600 s run. No test, seed or limit changed.
   - Working files of this session (lost with the container): notes in `.git/kinetra-notes/Kinetra-Lab-1691.md`, programs `bowl_count` and `trace_run` in the scratchpad's `trace` folder, worktrees `../wt-1691-trace` and `../wt-1691-fix`.

10. **What the fix does** (6 source files, about 90 lines, commits 3165bd56 and a4f936e7; five new test cases in f6ea3ec3):
   - `Line::uphill`: set in `find_lines` when the first run-up climbs more than 0.2 m per m. In the reference park: the four bowl lines, one platform, one pad and one funbox line.
   - Within 20 m of its run-up, a wish for such a line becomes one plan: the route, then straight into the crossing, so no stop on the run-up is needed. A failed plan of this kind counts as a try of the wish and a miss of the line.
   - Such a crossing runs at 1.5 to 3 m/s, pops only for a hop, and hands over 2.5 s after it began; it is never planned from rest. Alone on the park, a rider one leg away crosses the east line in 46% and the north line in 35% of the tries this way, against 22% and 6% at 3 to 7 m/s with 7 s.
   - With 2 s or more before its hand-over, a rider near such a wish plans it before looking for a lined-up line.
   - A wish whose run-up start is not level takes the middle of the line.
   - **Tried and not kept:** a good leg resets the tries (13 runs of 40 without a bowl ride), the plan in one go alone at 3 to 7 m/s (11), run-ups marked by the ground normal instead of the climb (14, and 5% fewer rides), thinking priority and keeping a wish across regions (0 runs without, left out to keep the change small).
   - **Weak:** at 3.4 rides per run chance still leaves about 1 run in 30 without a bowl ride, so a later change to the planner can turn seed 1 red again by bad luck. Many bowl rides are a drop-in that ends on the bowl's floor; restarts inside the bowl rose from 43 to 60 over seeds 41 to 80 (all restarts 601 to 584). The west line is practically never ridden.

   - **Seen, not changed:** besides the bowl's four lines, three more lines of the reference park are marked uphill: the platform from the west (line 4), a pad on the deck (line 38) and a 0.54 m piece of the funbox on the flat street (line 63). The last looks like a false mark: its edge height seems to come from the neighbouring piece, so riders cross that piece slowly and in one go. No test pins it.
11. **Green on f6ea3ec3** (pushed 06:38 UTC): the table under *Verification*. The patch as measured is in [this comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1737#issuecomment-8084878382); the committed sources equal it line for line. The measuring programs (`bowl_count`, `no_part_count`, `trace_run`) live in the worker's scratchpad and die with its container; their commands are in the notes file.
12. **The tester's finding, fixed on 38214cf9:** `head_start_for_each = 5 * second`; in `think`, the order by `yet_to_ride` holds only while `tick_ < riders * head_start_for_each` and a rider is yet to ride. On f6ea3ec3 the latest first ride over seeds 1 to 60 is 44.9 s (Yard), 48.9 s (Quarters), 56.2 s (Bowl), so the head start does not cover every rider, yet all ride within 120 s: 0 / 0 / 0. **Weak:** with 16 riders in the reference park (120 s, seeds 1 to 32) 30 of 512 riders end without a part, against 11 on f6ea3ec3 and 63 with the old order throughout; no test covers it. The tester's soak case passes at 22 against 36 where it needs 18, a small margin. The funbox lines marked `uphill` (the tester's second point: also in Long line, Two yards, Crowded square and one platform line in Plaza) are unchanged: their run-up does climb the neighbouring ramp, and no harm was measured.
13. **The reviewer's findings, fixed on 3d4a2eac:** `Pilot::crossing()` is true in the cross stage only; in `goes_well`, `used` begins only while it is true, so the approach and the backing off before a crossing count for nothing. A plan in one go without a real crossing is refused by `hand_over` and goes to `miss` (117 of 117 such plans in the new test's park). Seed 1 of the ten-minute case now has 4 bowl rides (was 2); over seeds 1 to 40, 1 run has none (seed 23), 132 rides. Yard / Quarters / Bowl, seeds 1 to 60: 0 / 0 / 0. **Seen, not changed:** in a park whose single line is hard, one rider now thinks at nearly the full budget (about 0.3 to 0.5 ms a tick), because failed plans no longer pass as rides.
14. **Not measured on the final code:** the stack's physics (#1673, #1689, #1690); the 16-rider count of point 12 and seeds 41 to 80 of the bowl count were not repeated after 38214cf9 and f6ea3ec3.

### For the next worker

- A plan must end at rest on level ground (wheel normals over 0.97), so a run-up on a slope can never be the end of a leg. Look at the ground under a run-up before tuning anything else: the trace that found this counted, per line, the legs that reached the run-up and how each was refused.
- The 40-seed count of runs without a bowl ride is the measure for the bowl, not seed 1 alone: at 3.4 bowl rides per run about 1 run in 30 has none by chance, so a later planner change can turn seed 1 red by bad luck. Count before and after such a change.
- When a plan gains a stage before the one a flag was written for (here: a route before the crossing), check that the flag cannot be set in the new stage. The count of rides was wrong for that reason until the reviewer traced each counted ride to its stage.
- The order of thinking is a budget: whoever goes first takes turns from the rest, so any rule that puts some riders first needs an end. Measure the riders it is not about (the tester's two-floor park) beside the ones it is about.
- A release run of the ten-minute case takes 41 s, a debug run 12 minutes; the dev expression with the soak takes 57 minutes on 4 cores. Measure in release and run debug once at the end.
- `Plan::in_one_go()` relies on the route never becoming empty before the crossing (the approach ends with one point left), and in `plan_line` the drawn speed and seconds are overwritten for a plan in one go; reordering those draws changes every seed.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmT9Rk2BcR9WAkTbyc) · [worker, successor](https://claude.ai/code/session_01PNJvEnEuFf7ALs1oWXdFzH) · [tester](https://claude.ai/code/session_01PNJvEpazniJZ1kwg3beBu9) · [reviewer](https://claude.ai/code/session_01PNJvEpRVoEcahoFcpgfsL6) · [orchestrator](https://claude.ai/code/session_01PNJvEnaMYGPFRfeQDATsGB) · [orchestrator, successor](https://claude.ai/code/session_01PNJvEmrKgzebcqbdzcmJXV)

Effort: 311.1k tokens written (≈ 479 pages) · 41.8M read · $73.40 at 2026-12 prices, 12:21 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnEuFf7ALs1oWXdFzH","role":"worker","written":311103,"read":41808936,"usd":73.4,"model":"fable","at":"2026-12-26T12:21:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
