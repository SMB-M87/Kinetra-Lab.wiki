# feat(i4sim): observe wait-for cycles, seals and timers in the bench

*Pull request [SMB-M87/Kinetra-Lab#1450](https://github.com/SMB-M87/Kinetra-Lab/pull/1450), merged 2026-12-23 from `feat/246-planning-baseline`.*

## What and why

Part of #246: step 2 of the plan in #1428. Until now the bench said how long movers wait, not what for. It now builds the wait-for graph after each tick's motion and reports what every wait is behind. Nothing acts on the graph: every run, recording and golden test stays equal bit for bit. What does change runs with the guarantee on is the engine this pull request records, Kinetra 3228e312.

**An edge** goes from a mover that stands with a goal (slower than 10 mm/s) to a mover that holds it up:

- every mover whose hard constraint keeps it where it is, also when a wall or another mover holds it as well, and also in its last 10 mm (Kinetra's `AvoidanceResult::bound_by`, SMB-M87/Kinetra#823);
- more than 10 mm from its goal also the nearest one on its route within the look-ahead, the one that holds the traffic zone or exit it waits at, and its partner in a corridor recovery or a passing plan.

`Simulation::wait_graph()` builds it on request, so a run outside the bench pays nothing for it.

**Per run, after the warm-up,** `PlanningMetrics` gives 23 new columns at the end of `runs.csv`, and 13 metrics for gates and reports:

| Columns | Meaning |
| --- | --- |
| `longest_standstill_s` | The longest time one mover with a goal waits by displacement, counted from the warm-up's end |
| `wait_cycles`, `late_wait_cycles`, `longest_wait_cycle_s` | Cycles that closed, those open for more than 1 s, and the longest time from closing to progress (a member moves 10 mm, or its goal changes) |
| `seals`, `late_seals`, `longest_seal_s` | The same for a chain that ends at a standing mover that nothing makes leave: one without a goal and without a product, one the operator holds, or one that cannot reach its goal |
| `cycle_`, `seal_`, `turn_`, `processing_`, `congestion_`, `unnamed_wait_mover_s` | `waiting_mover_s` split by what the wait is behind; together they are exactly that column. A turn is a mover with a product that waits for its turn or for a free producer. Within a tick the worst end of the chain counts, in this order; a waiting window takes its most frequent named cause |
| `*_timers` (8) | How often each timer fired: replanning, route recovery, corridor recovery, RIGHT OF WAY, MAKE WAY, its stranded release, passing, DEPARTURE CHECK |
| `measured_products`, `empty_travel_m` | Products finished after the warm-up, and meters driven without a product, the way to a product's first producer included. The metric is `products_per_empty_km`, higher is better, and 0 for a run without products |

`planning.json` compares plain A*, HEAT A* and plain A* with every policy under the guarantee; `planning-shut-in.json` replays seeds 93 and 107. Their gates are #246's: a standstill of at most 10 s and, in `planning.json`, a cycle of at most 1 s, in every run. A gate judges the candidates only; the baseline (`astar`, `fullest`) is the reference. No candidate of `planning.json` passes them; that is what steps 3 to 6 are for.

## The baseline

[Run 51260835765](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51260835765): `planning.json` on this pull request's files with Kinetra 3228e312, 30 seeds, five floors, 600 s after 60 s of warm-up, 450 runs. Means per run; the longest times are the worst of all runs.

| | Plain A* | HEAT A* | Every policy |
| --- | --- | --- | --- |
| Products per hour | 779 | 909 | 982 |
| Waiting, mover-seconds | 1529 | 400 | 295 |
| – in or behind a cycle | 82 % | 62 % | 20 % |
| – behind a seal | 0 % | 1 % | 5 % |
| – behind a mover that waits for its turn | 4 % | 2 % | 8 % |
| – behind a mover being processed | 1 % | 2 % | 10 % |
| – congestion | 13 % | 32 % | 30 % |
| – behind no other mover | 0 % | 0 % | 27 % |
| Longest standstill, s | 600 | 546 | 332 |
| Runs with every standstill within 10 s | 70 of 150 | 87 of 150 | 128 of 150 |
| Runs with every cycle within 1 s | 22 of 150 | 51 of 150 | 54 of 150 |
| Cycles, and those over 1 s | 247, 15 | 174, 7 | 135, 3 |
| Longest seal, s | 283 | 70 | 28 |
| Replanning timer | 3834 | 1454 | 875 |
| Route recovery, RIGHT OF WAY, passing, MAKE WAY | off | off | 496, 123, 8, 0.7 |
| Empty travel per product, m | 3.83 | 3.91 | 3.87 |

Contacts are 0 in all 450 runs. The shut-in replays (2 seeds, 1,500 s) no longer show the 89 and 150 s of 2026-11-30: the longest standstill on this head is 7.2 and 4.7 s with the guarantee.

**Against the old engine** ([run 51175306483](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51175306483), e32e1974 with Kinetra d8316830) the means are a little better in every variant, but with every policy the runs with a standstill over 10 s went from 20 to 22, and the worst ones moved to other runs. The 209 s of `test-environment` seed 26 is now 2.5 s; in its place that floor has

- seed 1: 332 s in one cycle, 27 products where it was 45. The graph names the cycle for 328 s.
- seed 6: 165 s in a cycle that opens and closes: 228 of its 317 mover-seconds of waiting are in or behind one, and no single cycle lasts over 3.1 s.
- seed 13: 67 s in one cycle.
- seeds 14, 17 and 30: 25.1 s each; the largest share of their waiting is behind no other mover (35, 58 and 63 %).

This comes with the engine, whose guarantee lets movers slide along walls (SMB-M87/Kinetra#833), not with this pull request, which changes no motion.

What it says about the order of steps 3 to 6:

- **Step 3 first, as planned.** With every policy 22 runs stand still for over 10 s. The three longest are cycles, which `waitForGraph` acts on.
- **Step 3's second switch has its own share:** 27 % of the waiting is behind no other mover, most of it on `4320x2400` (238 of 534 mover-seconds). A probe on the old engine (1 seed, 200 s) found 420 of 681 such windows in one state: a mover on a waypoint of its route-recovery detour that does not go on, because `PassWithinReach` finds the next leg not clear for its box. It stands until the timer replans.
- **Step 4 next.** Empty travel hardly differs between the variants, so no waiting remedy touches it, and at 400 mm/s it is 17 to 33 % of the time movers have a goal, by floor, against 3.3 % for all waiting with policies.
- **Step 6 has more to win than step 5:** congestion is 30 % of the waiting, seals 5 %, nearly all on `8640x4800` (74 of 787 mover-seconds there). Step 5 matters for the gate of 10 s, though: in 4 of the 22 runs the longest standstill is as long as the longest seal (12.5 to 27.6 s). Step 3 asks sealing movers to make way too, so its 30 seeds say whether step 5 still has to come before step 6.

The causes with every policy in four runs, in mover-seconds: *before* is e32e1974, *graph* adds the fixes since the review and leaves every other column equal (d7bbc231, Kinetra 69a6189c), *head* adds Kinetra 3228e312.

| Floor, seed | Cycle | Seal | Turn | Processing | Congestion | No other mover |
| --- | --- | --- | --- | --- | --- | --- |
| `test-environment`, 26: before | 21.1 | 2.4 | – | 4.6 | 219.2 | 205.6 |
| graph | 429.9 | 0.1 | 2.3 | 4.7 | 13.6 | 2.3 |
| head | 18.6 | 0.0 | 0.6 | 5.0 | 19.4 | 10.6 |
| `test-environment`, 5: before | 27.6 | 0.5 | – | 9.0 | 34.3 | 5.6 |
| graph | 50.2 | 0.0 | 0.5 | 7.0 | 13.5 | 5.8 |
| head | 17.6 | 0.0 | 0.5 | 9.4 | 15.3 | 4.2 |
| `4320x2400`, 1: before | 98.4 | 33.5 | – | 66.0 | 136.8 | 254.3 |
| graph | 104.5 | 0.0 | 33.5 | 65.5 | 128.6 | 256.9 |
| head | 83.0 | 2.0 | 15.0 | 56.8 | 133.4 | 255.1 |
| `8640x4800`, 1: before | 157.2 | 187.3 | – | 63.8 | 305.7 | 158.1 |
| graph | 163.5 | 90.4 | 94.8 | 61.8 | 300.7 | 160.9 |
| head | 135.3 | 71.4 | 88.8 | 59.6 | 277.6 | 152.4 |

## Since the review

| Finding | What changed |
| --- | --- |
| A mover between a wall and another mover had no holder | 99f73af1: the graph takes every mover whose constraint holds, by SMB-M87/Kinetra#823; 534d468d tests that scene; cf3290d5 does the same for a mover's last 10 mm |
| The walk along the route went on past the look-ahead | 7380285b: it stops at the clipped leg, with a test |
| The gate does not judge `fullest` | 02427972: both experiments say that the baseline is only the reference |
| Half of the seals leave by themselves | 2c211d29: they have the cause `turn` and the column `turn_wait_mover_s` |
| 0 m of empty travel for a run without products | 2c211d29: `measured_products`, `empty_travel_m` and `products_per_empty_km` |

Also in this pull request: the merges of the train with Lab `main` (74495152, d6facde6), and the pointer to Kinetra 3228e312, which is on Kinetra's `main`.

**Demo's mutation smoke gets other seeds** (f3e62a1e, the same commit as in #1529). With Kinetra 3228e312 the fault `drop-hard-constraint` no longer lets agents touch at Bottleneck seeds 24 and 27; at seeds 5 and 36 it does, on Lab `main`'s Demo and on ours, and with Kinetra 52c1443f and 06ac6e58 too. The gate is as strict as it was, and the guarantee itself gives 0 contacts. The catch is thin: that fault shows in 17 of 400 Bottleneck seeds, and in the full experiment in 1 of 270 runs with Lab `main`'s Demo and in none of our 30 with Swarm. The next engine that changes motion can hide it again.

Left as they are, since each needs more than a few lines: a mover that got its goal in this very tick already counts as standing, and one waiter that moves ends a seal for the others behind it, after which a new one opens.

**Known gap, in Kinetra:** `bound_by` does not name a mover that holds another through its soft ORCA plane alone, before its hard constraint is reached.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the figures live | `PlanningMetrics` beside `FlowMetrics`, fed by the bench | An ordinary run does no extra work; step 3 can use `wait_graph()` in the simulation |
| When a cycle counts as resolved | A member moved 10 mm, or its goal changed | A graph edge can flicker for a tick while the pair still stands; the position does not |
| A mover being processed, or waiting for its turn | Classes of their own, no seal | Both leave by themselves; waiting for a producer is no deadlock |
| The counters and the bound pairs | Not in a snapshot | They only observe, and the saved state stays the same; a restored run counts from zero |
| `ticks_per_second` | Leaves out the time the graph takes in the bench | The column keeps measuring the simulation |

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-geometry-planning`: rows of more than one area, and the pointer).

A step of a merge train, so this local run is the build evidence:

On the head e1895352 (its files; the two last commits were made after the run):

- `cmake --build --preset dev`, every target: no warnings. `ctest --preset dev -R 'guarantee|^kinetra_(i4sim|demo|bench|dotio|capture)'`: 1486 of 1486, with `slow`, `long` and `soak`, the golden, snapshot, contact and metamorphic tests, and both mutation smokes.
- `kinetra_bench run labs/i4sim/experiments/standard.json --events --recorded standard.recording.csv` (400 runs): "Every run equals the recording".
- `planning-shut-in.json`: passes its gate.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` and clang-format 23.1.5: clean.

Before that, on d7bbc231 (Kinetra 69a6189c): the impact table's whole selection, 810 of 810 Lab tests and Kinetra's own tests it names; `tidy_changed.py`, 21 runs clean. No C++ file of this pull request changed since.

The columns outside the graph stay equal: 45 planning runs (every variant, five floors, seeds 1, 5 and 26) at cf3290d5 against e32e1974, before the train's i4sim fixes and Kinetra 3228e312 came in.

- The 30-seed baseline: [Bench run 51260835765](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51260835765), on the same files as e1895352. Its gates fail for every candidate, as a baseline without remedies should.

Not run: Kinetra's own tests at 3228e312, which its `main` gates; the graphics tests, since nothing this pull request draws changes.

## Review notes

The existing files change little: `traffic.cpp` notes who holds a zone or exit when it stops a mover, `mover_steering.cpp` keeps the pairs avoidance named, and four places count a timer.

### For the next worker

- The pages to update after the train: i4sim's tests page (the columns and the two experiments) and i4sim's simulation page (`wait_graph.h`).
- The nested order of causes (cycle, seal, turn, processing, congestion) is `WaitCause`'s order; a new cause takes its place in it.
- `Traffic::waits()` holds edges for movers that are not held too (an exit that is not free); `wait_graph()` keeps only those of a mover the traffic stops.
- A new column goes at the end of `BenchAdapter::columns`, into `write_values`, and into the lists of `bench_adapter_tests.cpp` and `bench_tests.cpp`.

Sessions: worker: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEocTa7cTyY8kMpgA8V) · [reviewer](https://claude.ai/code/session_01PNJvEpiU1TzmBKcjAKvVVi) · [manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c), then [manager 2](https://claude.ai/code/session_01PNJvEon4mhQX5bTPEazWfb)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
