# feat(i4sim): deadlocks found as they close, work matched together and routes planned in time, behind switches (train of #245 and #246)

*Pull request [SMB-M87/Kinetra-Lab#1763](https://github.com/SMB-M87/Kinetra-Lab/pull/1763), merged 2026-12-26 from `integration/optimisation-geometry-planning`.*

## Problem

i4sim simulates a factory floor: flat movers carry products between stations and must not touch each other. Today a mover finds its way alone. It takes the shortest route on a grid (A\*), or by default one that avoids busy parts of the floor (HEAT A\*), steers around others when they come near, and SAFETY STOP cuts a move that would end in a contact. This has two weaknesses.

- **Nothing promises that movers never touch** (#245). The engine has such a promise, the *guarantee*: a limit on every step that keeps two bodies apart if they were apart before. It can be switched on in Demo and i4sim, but in Demo one scene still had contacts with it, and in i4sim it costs products.
- **Movers do not plan together** (#246). Under the guarantee they can wait for each other in a ring, a *cycle*, and stand still until a timer happens to fire: 332 s in the worst of 150 runs. A parked mover can also shut others in, a *seal*. Work goes to the nearest free mover, one product at a time, so two movers can each drive past the other's product.

This pull request brings the first part of the [plan for both issues](https://github.com/SMB-M87/Kinetra-Lab/pull/1428) into `main`. Every new behavior is behind a switch that is off by default.

## Decisions

The full tables, with what was tried and rejected, are in the step pull requests.

| Decision | Choice | Why |
| --- | --- | --- |
| Land now or wait for the whole plan | Land these six steps now; steps 6b, 8b and 9 follow as pull requests of their own into `main` | The switches are off, so an ordinary run stays as it is, and later steps no longer wait for one large merge |
| Order | #246's steps first, #245's switch-over last | In a first probe the guarantee without coordination made 1 to 13 % fewer products per floor than today's default |
| Recordings | None is made anew here | An unchanged recording is the evidence that the switches are really off |
| Who removes a deadlock | The graph of who waits for whom, read every tick; the old timers stay as the last resort | It names the movers of a cycle in the tick in which it closes |
| How work is assigned | A named choice, `nearest` or `together`, instead of an on/off switch | #484 adds a third way, `bidding` |
| Routes planned in time | First only computed and measured (6a), later driven (6b) | Planning and driving can each go wrong alone |
| Demo's limit on lost progress | At most 10 % fewer legs per minute under the guarantee; a leg is one trip of an agent to its goal | Set by the user on 2026-12-04 and recorded in #245 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Nothing changes at default settings | `standard.json` against `standard.recording.csv` in i4sim and in Demo; the pinned snapshot | Train |
| No contact under the guarantee | `guarantee.json` in Demo; contacts counted in every planning experiment | Steps 8a, 2, 3, 4 |
| The check can fail | `guarantee-mutation.json`: two deliberate faults must fail it | Step 8a |
| Cycles and seals are found and resolved | `planning-graph.json`; head-on pairs and rings of three in `planning_tests.cpp` | Step 3 |
| Work is served once and never lost | `planning-assignment.json`; `assignment_tests.cpp`, also with floors that change during a run | Step 4 |
| Planned routes never conflict | `plan-only.json`: 0 conflicts in every run | Step 6a |
| A stored run goes on as the unbroken one | Snapshot tests with each switch on | Steps 3, 4 |
| The train as a whole | `main` merged in, CI, a tester and a reviewer | This pull request |

## What and why

Part of #245
Part of #246

Neither issue closes here: i4sim's guarantee stays off, and no mover drives by a plan yet.

### The steps

Unless a row says otherwise, figures are from 30 seeds on five floors (150 runs per variant), 600 s after a warm-up of 60 s, under the guarantee. Brackets are 95 % intervals. *The policies* are i4sim's existing optional traffic rules, such as MAKE WAY and RIGHT OF WAY, all switched on.

| Step | What it does | Switch | Main figures | Pull request |
| --- | --- | --- | --- | --- |
| 2 | Measures what each wait is behind: a cycle, a seal, a turn at a station, processing, congestion or no other mover. It changes no motion | None, bench only | Products per hour: plain A\* 779, HEAT A\* 909, policies 982. With the policies 22 of 150 runs have a standstill over 10 s. 0 contacts in 450 runs | #1450 |
| 3 | When a cycle closes, one mover steps aside, lets the others pass and goes on. When a parked mover seals others in, it makes way | `planning.waitForGraph` | Both switches of step 3 against the policies: waiting -39 % [-41, -37], products per hour +0.6 % [+0.3, +1.0], longest standstill 332.3 to 11.4 s, cycles open for over 1 s 509 to 2, 0 contacts | #1563 |
| 3 | A detour is planned for the mover's box instead of a circle, so a mover no longer stops halfway | `planning.detourClearance` | In the row above | #1563 |
| 4 | Matches all open products with all free movers at the least total travel, again and again until a mover departs | `planning.assignment`: `together` | Against `nearest`, with step 3 on: products per hour +2.8 % [+2.5, +3.1], products per kilometer driven empty +7.5 % [+6.8, +8.2], 0 contacts | #1571 |
| 4, areas | `together` skips movers and stations with no way between them | The same | Seed 42, 500 movers walled off from 337 stations: slowest tick 8.8 s to 0.47 ms | #1734 |
| 6a | Plans each mover's route in space and time around the routes of the others. No mover follows it | `planning.planOnly`, bench only | 30 seeds of 120 s: 0 planned conflicts in 150 runs with plain A\* and in 150 with HEAT A\*. In the HEAT A\* runs of #1527 every other column was equal to the run without planning | #1527 |
| 8a | Demo's Swarm starts with its agents apart under the guarantee | Demo's existing `geometry.guaranteedAvoidance` | 30 seeds of 60 s, 10 scenes: 0 agent contacts in 300 runs (1.88 per run without), legs per minute -8.1 % [-8.7, -7.4] | #1445 |

Step 1, the workflow for long measurements, is already on `main` (#1440).

### The settings and their defaults

The keys are those of a variant in a bench experiment file. The applications offer no menu row for the three new settings, and `planOnly` does not exist outside the bench.

| Key | Default | In the code |
| --- | --- | --- |
| `planning.waitForGraph`; it asks sealing movers to make way also when `makeWay` is off | `false` | `PlanningSettings::wait_for_graph` |
| `planning.detourClearance` | `false` | `PlanningSettings::detour_clearance` |
| `planning.assignment` | `"nearest"`, as before | `PlanningSettings::assignment` |
| `planning.planOnly` | `false` | `BenchVariant::plan_only` |
| `geometry.guaranteedAvoidance`, not new | `false` in Demo and in i4sim | `GeometrySettings::guaranteed_avoidance` |

### What is different with everything at default

| Part | At default settings |
| --- | --- |
| Motion and events | Equal to the recordings, which this pull request does not touch |
| Demo's Swarm | Starts where it did. The new start is used only when the guarantee is on |
| Saved state | Same versions and content: `i4sim-state 6`, or 7 after a floor change. With a planning switch on it is `i4sim-state 8`, which older builds refuse |
| Bench output of i4sim | **Changes:** `runs.csv` has 43 new columns and the report 15 new metrics |
| Experiment files | **Two of Demo change.** `guarantee.json` allows 10 % fewer legs instead of 1 %; `guarantee-mutation.json` now includes Swarm. Five i4sim experiments are new |
| Code without a switch | **A little runs for everyone:** traffic and steering note who holds up whom, timers are counted, and a departure to a place that a standing mover covers is refused before the route search instead of after it |
| MAKE WAY with `numerics.routeTiesByTravel`, both off by default | **Can differ, and no new switch guards it:** places to step aside to are tried in the order of travel (53ec581f, decided in #1563) |
| `dev-quick` | 31 new slow tests are listed in `over_budget.txt`, so the quick run leaves them out |

## Verification

Risk level: Full (`verify_impact.py`). Unless a row says otherwise, this ran on the head ec6ae3fa, which has `main` 8aae19bf merged in.

| Check | Result |
| --- | --- |
| `dev`, i4sim, bench, Demo, Dotio, palette, quick and Evo's bench: `ctest --preset dev-fast -j4 -R '^kinetra_(i4sim\|bench\|demo\|dotio\|lab_palette\|quick\|evo_bench)'` | 2,595 of 2,595 |
| Soak tests of i4sim, bench and Demo: `ctest --preset dev -j4 -L '^(soak\|slow)$' -R '^kinetra_(i4sim\|bench\|demo)'` | 16 of 16 |
| `graphics`, i4sim and Demo with their smoke tests | 185 of 185 |
| `asan`, i4sim, bench and Demo without soak: `ctest --preset asan -j4 -LE '^soak$' -R '^kinetra_(i4sim\|demo\|bench)'` | 1,448 of 1,450. The two red ones are Demo's door tests, a fault of `main` (#1766) that also fails in an `asan` build of 8aae19bf. 38 others needed two applications that were not built yet and passed in a rerun |
| `coverage`, the suites this pull request touches; neither `asan` nor `coverage` runs in a pull request's CI | 2,034 of 2,034 |
| Standard recordings of i4sim (400 runs) and Demo (300 runs), `kinetra_bench run … --recorded` | Every run equals the recording |
| `plan-only.json` with plain A\*, 300 runs | 0 planned conflicts |
| `tidy_changed.py --base origin/main`, clang-format, docs with the wiki, copies, comments, logic_io, test input, math | Clean |
| Speed at default settings against `main` 8aae19bf, i4sim, Release, 8 alternating rounds on an idle machine; time of this pull request divided by time of `main` | `8640x4800`, seeds 1, 2, 3 and 5: 1.003 [0.999, 1.006]. Seed 4: 0.76, a slow case of `main` that is gone. `3840x2400`: 1.015 [1.003, 1.027], on runs of 0.4 s |
| Default settings against `main`, random runs with closed aisles and floor changes | Equal: 174 runs by the reviewer on this head, 512 by the tester on 9c2d35d6 |
| CI, Linux, Windows (UCRT64 and CLANG64) and web | Green |
| Tester | [5 tests, 4 findings](https://github.com/SMB-M87/Kinetra-Lab/pull/1763#issuecomment-8084418963), all handled |
| Reviewer | [2 blocking, 4 should fix](https://github.com/SMB-M87/Kinetra-Lab/pull/1763#pullrequestreview-6512318184), all repaired; approved ec6ae3fa |

What ran earlier on the train. The last four rows ran on parts of it, not on its head:

| Commit | What ran | Result |
| --- | --- | --- |
| 19336655, `main` d65bb27c merged in | `dev` with the slow, long and soak tests | 1,407 of 1,407 |
| | `graphics` | 179 of 179 |
| | `asan` | 1,133 of 1,133, of which 20 in a rerun |
| | Standard recordings of i4sim and Demo | Equal |
| a9658219, the content of the train's head | `dev`, the i4sim and bench suites and the other bench adapters, long, slow and soak included | 1,103 of 1,103 |
| | `graphics`, i4sim | 134 of 134 |
| | `asan`, i4sim without soak | 792 of 792 |
| 3f1897de, one change to `together` before the head | i4sim's `standard.json`, 400 runs | Every run equals the recording |
| f5e273ba, step 4 before its last fixes | [Full CI](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51438601984) on Linux, Windows and web | Green |
| Steps 2, 3 and 4 | Bench runs [51260835765](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51260835765), [51411156091](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51411156091) and [51438596836](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51438596836) | The figures above; the missed gates are below |
| Step 6a, in #1527 | Speed with planning off on `8640x4800`, 3 seeds, against the train of that day | 0.5 % slower, within the spread between rounds |

## Review notes

**Where to look first**

1. The paths that run at default settings: `grid_route` in `routing.cpp`, `traffic.cpp`, `motion_step.cpp`, `mover_steering.cpp`, and the headings in `snapshot.cpp`.
2. `make_way.cpp`, the largest change. `on_graph` separates the old way from the new one.
3. `production.cpp`, from `open_work` to `depart`, which runs only with `together`.
4. `planning.cpp`, which only the bench calls.

**Main risks**

- *A change at default settings that no recording covers.* The standard experiment has no closed aisle and no floor that changes, so those were compared with `main` apart: equal, see *Verification*.
- *The merge with #1719*, which changes the floor of a running simulation. It brought out defects of `together` after such a change, all repaired here. The first four, held by four new tests: an order at a station without a mover, an order never matched again after its mover was deleted halfway, an order that kept a mover that was cut off, and a deletion forecast that read a missing mover. The tester and the reviewer found three more, each with a test that was red before: a rushed order did not take over a waiting mover after a floor change (3bb8cddc), an order whose station was deleted could keep a mover that was cut off at home (3fb268d0), and the deletion forecast was untrue for a second order cut off at once (a375eac3). With `nearest` nothing changes.
- *Two of this train's own tests changed in that merge.* Deleting a busy station no longer throws, because #1719 allows it. The random edits run on `4320x2400` as well, because the small floor alone gave too little work for the unchanged bound.
- *The random edits differed between compilers.* The test helper of #1719 drew two random numbers in one argument list, and C++ leaves their order open, so CLANG64 tested other floors than GCC and was red with 10 steps where the test asks for more than 10. Now each draw has its own statement, in the order GCC used: rows first, then columns. So no run changes on the compilers that passed: over 30 random-edit runs, GCC before, GCC after and Clang after give the same nine counts, while Clang before differs in 25. The bound and the existing seeds stay; two runs with seed 3 are added, and the test now judges each floor by itself and against `nearest`.
- *The engine moves with the merge.* The train was measured on Kinetra 2c171376 and older; `main` records a newer one. The step figures come from older engines still, and were not measured again.
- *Demo's figure is older than its start.* The -8.1 % was measured before 986edbc9, which also keeps the bench's shifted starts at the clearance under the guarantee. Step 8b measures it again.

**Gates that are missed.** They belong to the switch-over in step 9, and a run at default settings does not meet them.

| Gate | Result |
| --- | --- |
| Every standstill at most 10 s | Step 3: missed in 2 of 150 runs, longest 11.4 s. With `together`: 5 of 150, longest 14.5 s; these five are not traced |
| Every cycle resolved within 1 s | Step 3: missed in 2 of 150 runs, longest 1.28 s. With `together`: 2 of 150, longest 1.01 s |
| At least 75 % of plain A\*'s ticks per second on `8640x4800` | Step 6a: 60 to 62 % with plain A\*, seeds 1 to 3. Step 6b takes this gate over |

**What `together` costs.** On `8640x4800` movers wait 5.6 % [+3.5, +7.9] longer per goal-hour, which is one hour in which a mover has a goal, summed over all movers. The simulation runs 6.3 % [1.6, 9.5] fewer ticks per second there. On `4320x2400` products per hour do not rise: -0.4 % [-1.4, +0.7].

**Open points**

- `together` is slow on a packed floor where movers are hemmed in: 5.2 s for 200 ticks against 33 ms with `nearest` (#1677).
- A closed aisle can leave a product unserved, with either choice (#1700).
- A mover that the operator sent to a place away from its parking place never makes way, so it can seal a lane.
- Two movers pressed together at exactly 2 mm stood still for 143 s in one trial version. No pushed version showed it, but it is not ruled out.
- No tick over 16 ms is a goal that is not proven: one tick of 21 to 24 ms was never explained.
- After a floor change an old order can wait without end while newer work is served. `main` has this at default settings too (#1764).
- A mover that has already left for a station and is then cut off keeps its order. The repairs here cover only movers that wait at home.
- The test helper for floor changes sorts some events wrongly, so a new seed can fail without a fault in the engine (#1683).
- Movers can block each other for good on a very tight floor. On a two-lane test floor with four movers, 1 of 5 cases never finishes with `waitForGraph` on, 3 of 5 with it off.

**For the user to decide, not needed for this merge:** whether `together` becomes the default, and whether Demo's guarantee does. New or changed controls are shown as sketches first.

**What follows**

- **6b:** movers drive by their plans, behind a new switch. It must make more products and wait less than plain A\*, and reach the 75 % above.
- **8b:** the guarantee with all planning switches against today's default. Products per hour may be at most 1 % lower; if they are lower than that, i4sim keeps its default and the user decides.
- **9:** the switch-over: old steering profiles and SAFETY STOP go, the good switches turn on for everyone, and the recordings are made anew once.
- **5**, parking by demand: needed, because parking places that are shut in cause the last standstills over 10 s of 6b so far.
- Step 7 (a search for groups that block each other) is built only if the figures of 6b or 8b call for it.

**For #484, bidding**

- Add `bidding` as a third value of `planning.assignment`. It returns its own list of pairs (`Handed`) where `production.cpp` calls `assign_together`.
- When movers are scarce, rushed products go first, then the oldest, as far as a mover can reach them; among those served the total travel is least. `assignment_tests.cpp` holds this on small floors.
- When the floor changes, products keep their mover and station, and the matching starts empty.
- The baseline for `bidding` is #1571's table, with the cost on `8640x4800` above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEoEe9vkFZDX5foAAGh

Sessions: manager [1](https://claude.ai/code/session_01PNJvEoEe9vkFZDX5foAAGh), [2](https://claude.ai/code/session_01PNJvEoKmjCfESWr8HLgRXz) · [tester](https://claude.ai/code/session_01PNJvEmkJ3yFHdVvuiPeyzv) · [reviewer](https://claude.ai/code/session_01PNJvEoXzgf9YwSpHYXbkpD) · [orchestrator](https://claude.ai/code/session_01PNJvEmrKgzebcqbdzcmJXV)

Effort: 132.3k tokens written (≈ 204 pages) · 31.0M read · $19.99 at 2026-12 prices, 09:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoKmjCfESWr8HLgRXz","role":"manager","written":132346,"read":30963221,"usd":19.99,"model":"opus","at":"2026-12-26T09:16:02Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
