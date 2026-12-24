# feat(i4sim): move, turn and delete pieces and shrink the floor of a run

*Pull request [SMB-M87/Kinetra-Lab#1639](https://github.com/SMB-M87/Kinetra-Lab/pull/1639), merged 2026-12-24 from `feat/492-orders-move-on`.*

## Problem

A run whose floor changes on CONTINUE could only grow (#1578): walls, new pieces, a larger floor. Moving, turning or deleting a piece and a smaller floor were refused. Those are the changes that touch open orders, so the risk is a lost order or a deadlock: more open orders than movers, and an order without a mover at the front of a station's queue while every mover waits behind it.

## Decisions

The plan's way (ii) as in #1578: the constructor builds the new floor, and the run is carried over by piece. **Three rows are provisional**: the user has not chosen yet.

| Decision | Choice | Why |
| --- | --- | --- |
| **Provisional, choice 4:** a deleted mover that carries an order | A: the order goes on. It leaves its station's queue, keeps its finished steps, and the next free mover takes it | The plan's advice; no work is lost |
| **Provisional, choice 5:** no station left for a step | A: the order waits with its mover until there is one again | The plan's advice; the change is not refused |
| **Provisional, choice 2:** a moved mover | A: it stands in its new cell at once and parks there. Its order, counts and failure go along | The plan's advice |
| Orders without a mover | Differs from the plan. In a changed run an order takes its place in a queue only when it gets a mover. There is no separate list of displaced orders: they stay open orders, and no new order is made while there are as many open orders as movers | A separate list solved only "more orders than movers". A test then showed the same deadlock with a free mover that had failed or was shut in: the order without a mover held the front of the queue |
| Who gets the next free mover | A rushed order, then the oldest | As the queues do |
| Which station, in a changed run | Only one in reach. When no free mover reaches the best station, the order tries the next one. A station found out of reach is skipped for half a second, or until a mover finishes an order | Orders without a mover kept choosing a cut-off station with an empty queue while another was free (the tester's finding) |
| Who holds a place in a queue, in a changed run | Only an order whose mover works, has a way to the stop, and has room there beside any failed mover. Room is judged by the half sizes of the order's own mover and the failed one, plus the 2 mm clearance the planner keeps. With route planning off, a way is the straight line. This holds for every order in the queue, not only the front one. Any other order leaves at once and takes another station its mover reaches; without one, or with a failed mover, it waits with its mover outside the queues. Two exceptions: a step under way keeps its place, and while no mover works at all the queues stay as they are | Failed and shut-in movers in a queue stopped every other mover too (the tester's and the reviewer's findings) |
| Search cost | Failed searches in a tick are limited to one, plus one for every 100 stations and open orders (at 200 steps per second), for orders with and without a mover. For an order without a mover, one search is one station tried by all free movers, so it can cost a route per free mover. An order with a mover plans at most two routes and searches the floor once for all stations in reach, then waits half a second. The places in the queues are checked with one search per order, only after a change, after an aisle closes or opens, and when a mover leaves a closed aisle | With many waiting orders and shut-in movers the route searches made a run many times slower |
| Which piece is which | Same name and same model. Deleted and placed again under its name is a move; in the same place it is no change; another model is one removed and one added | The order of the edits does not matter |
| A moved or turned station | Keeps its queue, counts and stop by the player. The step under way starts over at the new stop; the front order drives there, the others to a holding place | A step cannot be half done at two places |
| A deleted station | Its orders wait again with their finished steps and their movers, and another station can take them. Its own counts go | |
| A smaller floor | Refused where a mover that stays put is or parks, and where an aisle is or will be closed | A mover that is missing from the wanted floor counts as deleted, so the edit in step 6.3 must refuse a resize that would remove one |
| Refusals | Only movers that stay put are in the way, and only the stops of the new floor count | The old place of a moved piece is free |
| Disruptions of a deleted piece | Keep its name, end at the next tick; what was still to come is dropped | The report must not name another piece |
| Report | Distance and waiting of deleted movers stay in the totals; the waiting share divides by the time each mover was there | This also corrects the share after an added mover, which #1578 left |
| Snapshot | Version 6 (state 7) gets the new fields without a new version, among them the stations out of reach and whether the queues must be checked again. Unchanged runs stay at version 5 (state 6) | No release has version 6. `main` has had it since #1578, so a changed run stored there no longer restores. A version 6 snapshot with an open order at a station without a mover is refused as damaged; in version 5 it is valid and restores |
| One pull request | Report and snapshot are in this one | About 450 added lines of logic with 140 removed, near the plan's limit of 400; without the snapshot part the restore test of each change could not run |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each rule above | `floor_change_orders_tests.cpp`; every rule from the plan was first seen failing against the old logic | Headless |
| No deadlock | Three movers behind one stop and the carrier deleted; the same with a failed and with a shut-in free mover; a station, a mover with its order, or every free mover cut off by walls or a closed aisle, and reachable again later | Headless |
| No lost order | Every order open at a change completes: busy pieces moved, turned, deleted; in the soak on every shipped floor but the largest, 8 seeds each, one to all but two movers and a station gone, some with a failed mover | Headless, soak |
| Counters | `faults_of_change` compares orders, movers, stations and totals at the change; the counts per piece again after 1, 4, 20, 200 and 3000 ticks | Headless |
| Random edits | Now also move, turn, delete and shrink, with invariants, and store and restore after each change; the soak requires at least 200 changes of each kind, also with failed movers and with closed aisles | Headless, soak |
| Who holds a place in a queue | `InvariantChecker` checks it after every tick of a changed run, with its own search; each part of the rule has a case in `floor_change_orders_tests.cpp` | Headless, soak |
| Unchanged runs | Golden files and fingerprints untouched | Headless |

## What and why

Part of #492, step 6.2 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1472#issuecomment-7979838954). A run now goes on after any edit of its floor. No screen in this step.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`)

The train is merged in: 15b338cb holds d9a34865 (step 5 and `main`) with its pointer, Kinetra 58122c9a. It merged without a conflict, built without a warning and needed no fix. The checks below on 15b338cb ran on that merge, in a new container; the rows with an older head ran before it, on Kinetra c6b0399e, and were not repeated. 4876ae78 and febe2183 only change tests. f95500bc changes `production.cpp` once more: the fast tests found that a search for a station that had found an available one and chosen none was no longer repeated.

After the tester, b98cede3 changes how a changed run chooses a station and e19bcc2f adds its tests. The release times ran on 15b338cb and were not repeated.

After the reviewer, bc457db3 and d21a033b change who holds a place in a queue, and 5436ba13 checks the length of the safety stops in a damaged snapshot. The other three commits are tests.

After the second review, 3d6d7e90, 8dd09179 and 0d15d474 fix its two points and its nit.

| Check | Ran on | Result |
| --- | --- | --- |
| dev, the targets `verify_impact.py` names | 0d15d474 | Built, no warnings |
| `ctest --preset dev -R '^(kinetra_(i4sim\|bench)\|kinetra_verify_impact)'`, soak (2), contact (9) and golden (13) included | 0d15d474 | 945 of 966 passed; the other 21 are the pressure cases, see the next row |
| `kinetra_i4sim_pressure_tests` from inside `build-dev` and `build-graphics` (under `ctest` they fail on this machine, on a relative `__FILE__`) | 0d15d474 | Passed, 21 and 21 |
| graphics: the i4sim and bench tests and i4sim's smoke tests | 0d15d474 | Built, no warnings; 1074 of 1095 passed, the other 21 are the same pressure cases |
| Unchanged runs against 538a7c79: 11 floors, two motion settings, 12,000 ticks (1,500 on the largest), with a mover and a station stopped and started | 0d15d474 | Same fingerprint at every tick, same snapshot, 22 of 22 |
| The new tests against the logic of 538a7c79 | 0d15d474 | Each fails |
| The new rules broken by hand, 11 ways, one at a time | 0d15d474 | Each makes a test fail |
| Random changed runs with route planning off: an order waits although a station is in reach | 0d15d474 | 0 of 73 runs, was 6 of 73 |
| `tidy_changed.py --base 538a7c79`, clang-format, `check_math.py`, `check_docs.py` (without its wiki checks), `check_copies.py`, `check_comments.py`, `check_logic_io.py` | 0d15d474 | Passed |
| dev, every target | 538a7c79 | Built, no warnings of the compiler |
| `dev-fast`, the i4sim and bench tests and `kinetra_verify_impact`, without pressure | 538a7c79 | Passed, 924 |
| `kinetra_i4sim_pressure_tests` from inside `build-dev`; `kinetra_i4sim_golden_tests`, no golden file changed | 538a7c79 | Passed, 21 and 13 |
| All soak and slow tests of i4sim in `dev` | 538a7c79 | Passed, 11 of 11 |
| graphics: the i4sim and bench tests, the GIF tests and i4sim's smoke tests | 538a7c79 | Built without warnings; 1071 passed, and the 21 pressure cases from inside `build-graphics` |
| Unchanged runs against d9a34865: 5 shipped floors, two motion settings, 12,000 ticks (1,500 on the largest), with a mover and a station stopped and started | 538a7c79 | Same fingerprints and snapshots, 10 of 10 |
| Random edits outside the suite, release: 24,000 runs, 322,000 changes | 538a7c79 | No rule broken. Before d21a033b, 5 of 12,000 runs broke one |
| The new tests and checker against the logic of e19bcc2f | tests of 321073c9 | 7 cases of `floor_change_orders_tests.cpp` fail, and 77 of the 304 random runs |
| The rules broken by hand, 19 ways, one at a time | 538a7c79 | Each makes a test fail |
| One tick on 8640x4800 (106 movers, release, shared machine) with the stations cut off | 538a7c79 | Mean 0.7 to 1.7 ms, worst 9 to 19 ms |
| The same floor with 127 aisles closed at once around every stop, against e19bcc2f | 538a7c79 | First tick 8 to 10 ms, was 44 to 65 ms; worst tick 127 to 233 ms, was 145 to 196 ms; mean 6 to 7 ms, was about 3 ms |
| `tidy_changed.py` on the files changed since e19bcc2f, clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` | 538a7c79 | Passed |
| dev, every target | e19bcc2f | Built, no warnings of the compiler |
| `dev-fast`, the i4sim and bench tests and `kinetra_verify_impact`, without pressure | e19bcc2f | Passed, 920 |
| `kinetra_i4sim_pressure_tests` from inside `build-dev`; `kinetra_i4sim_golden_tests`, no golden file changed | e19bcc2f | Passed, 21 and 13 |
| `kinetra_i4sim_floor_change_soak`: random edits, and open orders after movers and a station go | e19bcc2f | Passed, 2 of 2 |
| Unchanged runs against 4eef7805: the shipped floors, two motion settings, 12,000 ticks (1,500 on the largest), with a mover and a station stopped and started | e19bcc2f | Same fingerprint at every tick, same snapshot, 10 of 10 |
| The new rule broken by hand, 6 ways, one at a time | e19bcc2f | Each makes a test fail |
| One tick on 8640x4800 (106 movers, release) with the stations cut off, against 4eef7805 | e19bcc2f | Mean 0.6 to 1.7 ms, was 6 to 13 ms; worst 6 to 20 ms, was 8 to 18 ms |
| `tidy_changed.py` on the changed files, clang-format and the check scripts | e19bcc2f | Passed |
| The other soak and slow tests of i4sim in `dev`, all `kinetra_i4sim_contact` | e19bcc2f | Passed, 9 of 9 |
| graphics: the i4sim and bench tests, the GIF tests and i4sim's smoke tests | e19bcc2f | Built without warnings; 1067 passed, and the 21 pressure cases from inside `build-graphics` (under `ctest` they fail on this machine, on a relative `__FILE__`) |
| Time of one change, release, shared machine | 15b338cb | 8640x4800 (106 movers, 64 stations): median 143 to 325 ms, worst 341 ms, nearly all of it building a fresh `Simulation` (median 221 ms). 1680x960+: about 0.1 ms |
| dev, the targets `verify_impact.py` names | 15b338cb | Built, no warnings of the compiler |
| `dev-fast`, the i4sim and bench tests and `kinetra_verify_impact`, without pressure | 15b338cb | Passed, 906 |
| `kinetra_i4sim_pressure_tests` from inside `build-dev` (under `ctest` its cases fail on this machine, on a relative `__FILE__`) | 15b338cb | Passed, 21 |
| `kinetra_i4sim_floor_change_tests`, all 74 cases of that moment | d9b83cb6 | Passed, about 100 s |
| Unchanged runs against a build of the base d5df6027: the floors and fixtures of `all_floors`, two motion settings, 4,000 ticks (300 on the largest), with a mover and a station stopped and started | f95500bc | Same fingerprint at every tick, same snapshot and summary, 37 of 37 |
| The four cases that febe2183 adds or changes, run by name | febe2183 | Passed |
| Soak: every open order completes after movers and a station go | f95500bc | Passed |
| Soak: random edits, 304 runs, 3907 changes, 599 finished steps | febe2183 but for the type of one constant | Passed |
| `kinetra_i4sim_golden_tests`, no golden file changed | 15b338cb | Passed, 13 |
| graphics: i4sim's presentation, explain and feedback tests and its smoke tests | d9b83cb6 | 330 of 346 passed. The other 16 belong to programs not built in that tree; in `dev` they are part of the fast tests |
| Broken by hand, 17 ways, one at a time | d9b83cb6, four again on febe2183 | 15 make a test fail. Two do not, see *Review notes* |
| `tidy_changed.py --base origin/integration/i4sim-blueprint-editor`, the whole change in one run | 15b338cb | Passed, 20 files |
| clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py` | 15b338cb | Passed |

**Not run:**

- On 0d15d474: the dev targets outside i4sim and bench, the GIF tests, and the 24,000 random edits outside the suite. They last ran on 538a7c79.
- Windows and web on this branch itself: a train step skips them. CI of #1650 at 50067b26, which holds 0d15d474, is green: `linux (build)` 2862 and 4816 tests, Windows UCRT64 and CLANG64 4777 each, and web.

## Review notes

- Start with `changed_floor` at the end of `floor_change.cpp`, then `Production::carry_over` there and `Production::schedule` and `update` in `production.cpp`.
- Only a changed run (`joins_with_a_mover_`) queues, sorts and searches differently; an unchanged run keeps the old path.
- Two of the ways broken by hand are not caught: a moved mover that keeps its old contact or its safety stop. Both are gone after one tick, so only a new touch or stop in the very next tick would show it.
- Three existing tests changed, because what they expected to be refused is allowed now. One is the tester's in `floor_change_contract_tests.cpp` (a session on a refusal): it used a smaller floor and now uses another queue length. The two in `floor_change_tests.cpp` keep only the refusals that remain.
- `InvariantChecker` now also fails when a station of a changed run queues an order without a mover, with a failed or cut-off mover, or for a stop where a failed mover leaves its own mover no room.
- The rule is in `Production::give_up_places` and `can_be_brought`.
- The random edits soak kept its limits, but a third of its seeds now pause longer between changes: moves and deletes restart steps, so fewer finished.

### For the next worker

Open for this pull request:

- Run what is listed under *Not run*. The findings of the tester and of both reviews are fixed.
- Choices 2, 4 and 5 wait for the user.

For steps 6.3 and 6.4:

- `Production::station_for(product, floor, fleet).station` is the scheduler's own choice of a station, taken out for the card of 6.3.
- A mover missing from the wanted floor counts as deleted, also when `resize_floor` removed it. So 6.3 must refuse the resize when it would take a mover that stands or parks there.
- `Production::join_in_reach` changed after e19bcc2f. The forecast of 6.3 (`Production::prospects`) must follow it, and the rule in `can_be_brought`; the random test in `floor_paused_tests.cpp` compares the two.
- Refusals are sentences for the player: "`<id>` is there now", "`<id>` parks there", "`<id>` has no room there".
- `AppliedDisruption::gone` holds the name of a deleted piece, with `target == no_target`. Ask for the name through the report, never by number.
- Not built: the report line "Floor changed at" (choice 6), left to 6.4.
- An order without a mover stays in `products()` with `mover` and `producer` empty, so `products()` can be longer than the number of movers.

Dead ends and ideas:

- A mover beside a wall that finds no route from its own spot stands still for good, in unchanged runs too: #1660, not solved here.
- Movers can still block each other, or stand still against a failed mover, in a changed run (5 of 76 runs tried on 538a7c79 with up to half the movers failed). There the movers at the front of the queues block each other in the aisles; the rule for the queues is not the cause. See #1497 and #1593.
- With route planning off, `plan_route` accepts a straight line through a wall when a path on the grid exists. Its order can then hold a place in a queue while its mover never arrives. This was so before the last round too (20 of 73 random runs then, 23 of 73 on 0d15d474, by the checker), no suite runs the checker with planning off, and it has no issue yet.
- A separate list of displaced orders was built first and taken out again (see *Decisions*).
- A run without a change still queues an order without a mover, so by the code it could get stuck in the same way when its only free mover has failed. It did not in the runs of 10 simulated minutes tried on `factory`, 6 seeds. A follow-up could give every run the new rule, at the price of new golden files.
- A station at an unlucky place blocks a floor for good, also in a fresh run without any change: on 1680x960+, the Manuel moved to the first free cell. So a test that asks every order to complete must not place stations at random.
- `1680x960-` has a time cap of 50 s. A loop that waits for a tick must also stop when the run has finished.
- With shut-in movers the route searches cost most of a tick. The bound is in *Decisions*; trying every station in one tick gave ticks of 160 ms on 8640x4800.
- In a changed run `station_for` without its last argument may name a station out of reach. The scheduler passes the stations it skips.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEkcQX2bL5bVd9xrzAB), [tester](https://claude.ai/code/session_01PNJvEmkjbjLsvoprPpUtEq), [reviewer](https://claude.ai/code/session_01PNJvEnSo825RcPtJjL8AyX), [manager after the limit, fixes and third review by its subagents](https://claude.ai/code/session_01X7aQDFwdHey8vXbcyLpDdH)

Effort: 165.2k tokens written (≈ 254 pages) · 28.5M read · $17.83 at 2026-12 prices, 01:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFwdHey8vXbcyLpDdH","role":"worker","written":165160,"read":28479275,"usd":17.83,"model":"opus","at":"2026-12-24T01:29:20Z"} -->

https://claude.ai/code/session_01PNJvEkcQX2bL5bVd9xrzAB

---
_Generated by [Claude Code](https://claude.ai/code)_
