# feat(i4sim): change the floor of a run that goes on

*Pull request [SMB-M87/Kinetra-Lab#1578](https://github.com/SMB-M87/Kinetra-Lab/pull/1578), merged 2026-12-23 from `feat/492-floor-change`.*

## Problem

A run of i4sim lives on one fixed floor: to change a wall the player has to start over. Step 6 of the plan in #1472 lets a paused run go on after an edit. This is step 6.1, the headless part: carry a run over to a floor with more or fewer walls, more room, and added stations and movers.

## Decisions

The plan's way (ii): build the wanted floor as a new `Simulation` and carry the run over by piece name, so every cache is made by the constructor and none is patched.

| Decision | Choice | Why |
| --- | --- | --- |
| Order of the pieces | The pieces that were there first, in the run's order; new ones after them, sorted by position | A carried piece keeps its number, so orders and queues need no translation, and the order of the edits does not matter |
| Unfinished trips | Planned again from standstill, from the same place | Passing plans, steering memory and speeds belong to the old floor |
| A mover that makes way | Keeps its bay as its goal, and goes home afterwards | Sent home at once, it drove back into the mover it made way for |
| No route from between two cells | The route starts at the centre of the mover's own cell | Without it, a mover halfway a bend of a one-lane way became unreachable |
| A goal that a new wall touches | Moves inside its own cell and stays the player's; home when the mover does not fit there, or when the wall takes the cell | Kept as it was, no route fits and the mover stays unreachable |
| A mover that a closed aisle cuts off | Planned again when the aisle opens, also when it has failed or stands halfway a bend. This holds without a floor change too | It was left unreachable for good |
| What a change cuts off | Its ended event is logged just before `floor_changed`, at the same tick: stalls, passings (`goal_changed`), make-ways (`cancelled`), rights of way, each by mover (a make-way by the mover that yields). Passing plans keep counting on | A reader that pairs starts and ends finds none open |
| What goes on through a change | A contact and a safety stop that go on stay one: the pairs that touch are carried, a wall pair to the wall's number on the new floor. A contact ends with its wall, and a new touch counts once | Started anew, each CONTINUE raised CONTACTS without a new contact |
| A stall that goes on | Ends at the change and is found again after it, so it counts as a second stall | The trip is planned again from standstill, and the log shows the end and the new start |
| No net change | The same run, no event and the same generation | A wall drawn and erased is no change |
| Refused for good | Other cell size, scale, queue length or time cap; a wall or a new mover where a mover is or parks; a wall on a station's stop, also where a mover at the stop would only overhang it; a wall, or taking one away, that changes any cell of a closed aisle or of one that is still to be closed or opened | The run would touch, or lose its goal |
| Refused until 6.2 | Moving, turning or deleting a piece, and a smaller floor | The plan's split |
| Fingerprint | Extra fields only after a change | An unchanged run stays identical |
| Snapshot | A changed run is written as snapshot version 6 (state 7) with its list of changes; an unchanged run stays at version 5 (state 6). Both are read | The plan has the version in 6.2, but "store just after the change, restore, equal at every tick" needs the list |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every rule holds after a far wall; nothing lost, no overlap, no jump, no new contact at that tick | `floor_change_tests.cpp` | Targeted |
| Same seed, floor and tick twice, and another order of the edits: equal fingerprints | The same | Targeted |
| Store just after the change, restore, run both: equal at every tick, also for a mover standing still against a border | The same | Targeted |
| A mover in a bend, in a passing or making way | The same | Targeted |
| Random valid edits at random ticks | Short in the same file; 304 seeds and 4,893 changes on the shipped floors in `floor_change_soak.cpp` (label `soak`) | Targeted |
| Starts and ends pair up in the event log, nothing is open at `floor_changed`, and recording changes nothing | The same, and at every change of the random edits | Targeted |
| Each counter again 1, 5 and 205 ticks after a change, against the run that was kept, for a pair of movers and a wall, with walls added and removed and a mover added; the restored snapshot at the same ticks | `floor_change_tests.cpp` | Targeted |
| The same on two shipped floors with every mover halted, up to 3,021 ticks later | The same | Targeted |
| Contract tests by the tester | `floor_change_contract_tests.cpp` | Targeted |
| A mover cut off by an aisle goes on when it opens, without a floor change | `disruption_tests.cpp` | Targeted |
| An unchanged run stays identical | Golden and fingerprint tests, no file changed | Full |

## What and why

`changed_floor(const Simulation &, Blueprint)` returns the run on the wanted floor and leaves the old run as it was. It carries movers, orders, queues, counters, clock, random generator, closed aisles, failures and records; starts every cache and passing plan empty; plans unfinished trips again; and records a `floor_changed` event with its counts. `BlueprintSession::change_floor` calls it, raises the generation after a real change, and shows the reason of a refusal. No screen uses it yet: that is 6.3 and later.

Part of #492

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`)

On 992747df, the head after the review, with Kinetra 4c277a62, unless a row says otherwise.

| Check | Result |
| --- | --- |
| dev, all fast i4sim and bench tests and `kinetra_verify_impact`, without pressure | Passed, 720 tests |
| dev, pressure, run from its build folder | Passed, 21 cases (under `ctest` they fail on this machine only, on a relative `__FILE__`) |
| dev, i4sim's and the bench's 10 soak tests, the random edits among them | Passed |
| graphics: i4sim's presentation, explain and feedback tests and its smoke tests | Passed, 184 tests |
| The new tests on the code before the fixes | After the review (992747df): 4 of the 5 new tests fail when neither the touching pairs nor the stop's tick is carried, and 1 fails when only the walls are left out; the fifth guards the counters that were right already. After the tester (129d9a8c): the tester's 3 and 7 of the 8 new floor change tests fail, and so do the random edits. The other new one guards against a second end of a make-way. The new test in `disruption_tests.cpp` fails with the old `disruptions.cpp` |
| Broken by hand: the route over the own cell left out when an aisle opens; plan numbers not carried | One test fails each time, on 129d9a8c |
| clang-format, `tidy_changed.py`, `check_math.py`, `check_comments.py`, `check_docs.py`, `check_copies.py`, `check_logic_io.py`, `check_test_input.py` | Passed |
| An unchanged run against a build of the base: 11 floors and showcases, each with two motion settings, 6,000 ticks | Same fingerprint at every tick, same snapshot, same summary, on d5e3f7ac against a10395bb. Not repeated on this head; the golden and fingerprint tests pass, with no file changed |
| The new tests in a release build | Passed on d5e3f7ac; not repeated on this head |
| Windows and web builds | Not run; the train's CI does not build |

The times and the counts of stuck movers below were measured on d5e3f7ac.

### Time of one change

Release build, this 4-core machine, one wall added:

| Floor | Mean | Worst |
| --- | --- | --- |
| 1680x960+ | 0.14 ms | 0.17 ms |
| 3840x2400 | 0.66 ms | 0.86 ms |
| 4320x2400 | 1.5 ms | 1.8 ms |
| 8640x4800 (106 movers, 64 stations) | 141 ms | 170 ms |

On the largest floor nearly all of it is the constructor, which takes 139 ms by itself. It is one hitch at CONTINUE, not a cost per tick.

### Do movers get stuck?

On the shipped production floors, hardly. One wall at a random moment, then 24,000 ticks, against the same run without the wall; 40 runs per floor and motion setting:

| Floor | Orders done, kept / changed, default motion | The same, every switch on | Movers standing still at the end, kept / changed |
| --- | --- | --- | --- |
| 1680x960+ | 356 / 337 | 357 / 343 | 0 / 1 |
| 3840x2400 | 1269 / 1276 | 1254 / 1270 | 0 / 0 |
| 4320x2400 | 1080 / 1056 | 1054 / 1060 | 1 / 0 |

No mover became unreachable. The largest floor ran only 4 runs of 1,000 ticks per setting: too short to say.

In a narrow place, **yes, sometimes**. In the showcase scenes, changed at 80 moments each, some movers never arrive, where the run without a change always does:

| Scene | Stuck after a change | Stuck after halting every mover and sending it again, without a change |
| --- | --- | --- |
| corridor-passing, its own switches | 9 of 80 | 9 of 80 |
| make-way, its own switches | 9 of 80 | 8 of 80 |
| make-way, every switch | 36 of 80 | 26 of 80 |
| h-crossing, every switch | 2 of 80 | 3 of 80 |
| The other scenes and settings | 0 | 0, but 1 of 80 in corridor-recovery |

So most of it comes from losing speed there, not from the carried data: two movers that stand head-on do not always get out. These scenes carry a scenario, and a run with a scenario refuses a floor change (choice 7), so no player reaches these cases today. A floor of one's own with a one-lane way can. The tests cover the scenes that always arrive; the stuck ones are not pinned as a test.

## Review notes

- Start with `changed_floor` at the end of `floor_change.cpp`; the refusals come before anything is built.
- A stall under way ends in the report and in the event log at the tick of the change, and is found again if it goes on.
- `Goals::resume` plans a trip again and falls back on the route over the mover's own cell. The change and an opened aisle use it.
- An unchanged run differs in one case only: a cut-off mover that used to be lost when its aisle opened now goes on.
- A past aisle closure may name a cell that is a wall now. Only a changed run may restore that.

### Follow-ups

- #1593: movers that stand head-on in a one-lane way after a halt stay stuck. It is a matter of recovery from standstill, not of this step; step 6.4 looks at it again.

### For the next worker

- `put_after` puts the pieces in the run's order, so match a draft's pieces by name, never by number.
- Deleting shifts numbers: `production`, `shuttle_`, `waiting_`, the stall records and the disruptions' targets are copied whole here and need a translation then.
- `FloorChange` already has `moved`, and it is in the fingerprint, the event and the snapshot, so 6.2 may need no new version.
- Refusals are `std::invalid_argument` with a sentence for the player; the first reason wins. 6.3 can show them as they are.
- `floor_changes.h` in the tests has the rules (`faults_of_change`) and the random edits (`run_random_edits`): add the new edits there.
- `waiting_share` counts an added mover as if it had been there from 0:00: in a run of 60 s with two movers it fell from 0.16 to 0.03 at the tick that added eight. The report of 6.2 needs the tick at which a mover came.
- A wall's number in a `contact` or `safety_stop` event is the one of the floor at that tick. A total whose tracker names movers or walls needs both carried; `check_same_counts` in the tests compares every counter with the run that was kept.
- Walls around every stop make a floor slow (1.5 ms per tick against 0.005 on 3840x2400, also in a fresh run), so long random runs need few ticks.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEnJ5jzMGd6ryT461uY) · [manager 4, the fix round by its subagent](https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x) · [tester](https://claude.ai/code/session_01PNJvEnSz2xbQMCzPGY7kxk) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
