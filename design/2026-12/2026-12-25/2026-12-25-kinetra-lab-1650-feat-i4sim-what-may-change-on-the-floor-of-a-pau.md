# feat(i4sim): what may change on the floor of a paused run

*Pull request [SMB-M87/Kinetra-Lab#1650](https://github.com/SMB-M87/Kinetra-Lab/pull/1650), merged 2026-12-25 from `feat/492-what-may-change`.*

> **Approved on 50067b26** ([review, round 2](https://github.com/SMB-M87/Kinetra-Lab/pull/1650#pullrequestreview-6507412467)). CI is green on it, Windows and web included, and both soak suites passed on it.

## Problem

A run can go on after any change of its floor (#1639), but nothing tells the editor which edits a paused run allows. The editor's own rules look at the places where movers start, and in a paused run movers stand somewhere else. So an edit could be accepted and then refused at CONTINUE, and a smaller floor would silently delete a mover that is standing there.

## Decisions

Step 6.3 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1472#issuecomment-7979838954), sections 3, 4, 6 and 7. **Rows marked provisional** follow the plan's advice; the user has not chosen yet.

| Decision | Choice | Why |
| --- | --- | --- |
| Where a rule lives | `change_refusal(run, wanted)` in `floor_change.cpp` holds the checks `changed_floor` already had. `changed_floor` throws what it returns (`FloorChangeRefused`, still an `invalid_argument` with the text of #1639), and the draft asks it after every edit, UNDO and REDO | An edit and CONTINUE cannot disagree |
| What the player reads | The lines of section 4, in `refusal_message(ChangeRefusal)` next to the editor's other refusals. A refused `BlueprintSession::change_floor` shows the same line | One text per refusal |
| Extra rule for one step | `step_refusal(run, from, wanted)`: a step to a smaller floor is refused when a mover of the run would go with it. It holds for a resize and for UNDO and REDO of one | The run counts a missing mover as deleted, so CONTINUE cannot know |
| A mover of the run that the draft deleted, or one the draft added under a name the run does not have | Not protected by that rule | The player deleted it, or the run does not have it yet |
| **Provisional:** a mover the draft adds under the name of a deleted one (the editor gives out the lowest free name) | It is that mover, moved: it keeps its order and its counts, and a smaller floor that would take it is refused with "A mover is still there." | The rule of #1639: same name and same model is a move. The order and the counts stay with the piece that has the name. The player may notice it, because it looks like a new mover |
| Parking places | A cell that looks empty but is a parking place answers "A mover parks there.", not "Something already stands there." | The player cannot see parking places. The same line answers for a station whose only free side is a parking place, and for a mover dragged back to its own parking place when something now stands where it was |
| Which mover is under the pointer | In a paused run the draft takes a mover where it stands now (`standing()`): the one whose body is under the pointer, also when another one, chosen before, stands half in that cell. Beside every body, any mover in the cell will do. A copy comes beside that place | That is where the player sees it |
| **Provisional, choice 2:** a dragged mover | A: it moves now, with its parking and start place | The plan's advice |
| **Provisional, follows from choice 2:** dragging a mover that is away onto its own parking place | Refused with "A mover parks there."; UNDO of a drag still works. Where the parking place is not the middle of its cell (`h-crossing`), the drop is the middle, so it is a move and is allowed | The floor would be the same as the run's, so the run would leave the mover where it stands and the drag would seem to do nothing. The same holds for a deleted mover that is placed again on that very cell |
| **Provisional, choices 3, 4, 5** | A: problems on the floor, a mover with an order and the last station of a kind do not stop an edit | The plan's advice |
| The forecast | `deletion_forecast(run, floor, piece)`, per order: goes to station X, waits for a station that is full, stopped or has a failed mover on its stop, no station of that kind, none in reach, **its mover has failed, its mover first makes way**, the next free mover, or no mover that works. It makes the change on a copy (`trial_of_change`) and lets that go on until each order has its answer, at most one and a half seconds of the run. "The next free mover" is said only when a station can take the order and a working mover reaches it, from where it is or from where it is going; otherwise the order waits for a station. An order still undecided after one and a half seconds is reported as waiting for a station, also when one is free and its mover is only held up | The scheduler chooses the station. The forecast adds its own test of reach and asks production's `has_room` for a failed mover at a stop, so a change of those two rules must be followed here. The copy leaves out the search for shut-in parking places, which is nearly all the cost of CONTINUE |
| **Provisional:** which orders a forecast is about | Those that are at the piece in the paused run, not those that earlier edits of the draft send there | The card tells what the run loses. After KUKA_1 is deleted, the forecast of KUKA_2 is empty for the orders that would go there; after CONTINUE it counts them |
| A draft and its run | The draft shares ownership of the paused run (`edit_run`, `leave_run`), and takes only a run of its own floor | No dangling run when the session changes |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each refusal and its line, by tap, drag, stroke, resize, UNDO and REDO | `floor_paused_tests.cpp` | Headless |
| Accepted by the edit = accepted at CONTINUE | Random edits, UNDO, REDO and CONTINUE on the shipped floors but the largest, 2 seeds each, with movers sent about and aisles closed: every accepted floor continues, every refused one is refused by `changed_floor`, except the two rules above, which the test computes itself | Headless |
| Forecast = what happens | In the same test, against the run after the deletion and one tick; on the shipped floors but the largest, 6 seeds, with closed aisles, failed and shut-in movers, against 300 ticks of the changed run; and one case per answer. Every answer is checked and counted; `waits_for_station` at the first tick only, because after that a station may come free | Headless |
| A mover under a reused name | Order, counts, place and the refused smaller floor | Headless |
| The run does not change | Its snapshot before and after a forecast | Headless |
| The editor without a run | Its existing tests, and one for movers in one cell | Headless |
| A closed aisle | Refused by name for a tap and a delete; drag, stroke, resize, UNDO and REDO rest on the shared code and the random test | Headless |

## What and why

Part of #492, step 6.3. The editor can now work on the floor of a paused run, headless: what is refused, with which line, and what a deletion does to the orders. Nothing is visible yet; the screen is step 6.4.

`labs/i4sim/blueprints/README.md` and the README named a SHOWCASE row or page that is gone; they now say where the scenes are.

Was stacked on #1639, which merged into the train at 44d9c032.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base feat/492-orders-move-on`)

**On the present head, 50067b26:**

| Check | Ran on | Result |
| --- | --- | --- |
| CI: `linux (build)`, Windows UCRT64 and CLANG64, web, clang-tidy | 50067b26 | Green: 2862 and 4816 tests on Linux, 4777 on each Windows |
| `ctest --preset dev -j2 -R '^kinetra_i4sim_(contact\|floor_change_soak)'`: both soak suites | 50067b26 | Passed, 11 (2 of the floor change, 9 of the contacts) |
| graphics, in CI: `kinetra_i4sim_graphics` and i4sim's smoke tests | 50067b26 | Passed, 128 and 2 |
| The tests of a paused run without the `long` suite, run directly | 50067b26 | 46 of 46 passed, the three new ones included |
| `kinetra_i4sim_floor_change` under `ctest` | 50067b26 | Cut off: 101 of 149 ran and passed |
| clang-format 23.1.5, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` | 50067b26 | Passed |
| `ctest --preset dev -j2 -R '^kinetra_i4sim_floor'`, the soak and the `long` tests included | e2787794, before #1639 was merged in | Passed, 239 |
| graphics: `kinetra_i4sim_presentation_tests` | e2787794 | Passed, 128 |
| `tidy_changed.py --base 3778c86f` | e2787794 | Passed, 5 runs |
| The forecast against the run, release, seeds 7 to 114 per floor, every answer checked | e2787794 | No wrong answer |
| Time of a forecast on `8640x4800`, release, loaded machine: a mover that carries an order is deleted | e2787794 | Median 41 to 47 ms, worst 127 ms (was 0.3 to 0.5 ms): the scheduler's own tick that gives the order to a far mover. Deleting a station costs what it did |
| The new tests against the logic of 3778c86f | e2787794 | 6 of 144 cases of `kinetra_i4sim_floor_change_tests` and 1 of 92 of `kinetra_i4sim_floor_tests` failed |

**Before the review's points were fixed:**

| Check | Ran on | Result |
| --- | --- | --- |
| dev, the targets `verify_impact.py` names | 3778c86f | Built, no warnings of the compiler |
| `ctest --preset dev-fast -j2` with the selection of `verify_impact.py`, without pressure | 3778c86f | Passed, 1006 |
| `kinetra_i4sim_pressure_tests` from inside `build-dev` (under `ctest` its cases do not find their files on this machine); `kinetra_i4sim_golden_tests` | 3778c86f | Passed, 21 and 13 |
| `kinetra_i4sim_floor_change_soak`: random edits, and every open order completes | 3778c86f | Passed, 2 |
| graphics: `kinetra_i4sim_presentation_tests` and i4sim's smoke tests | 3778c86f | Passed, 130 |
| The forecast against 300 ticks of the changed run, release, 300 seeds per floor | 3778c86f | 2 orders wrong, see *Review notes*. This run did not check `next_free_mover` and `makes_way_first` |
| Time of a forecast on `8640x4800`, release | 3778c86f | Median 0.3 to 0.5 ms, worst 2 ms; with a third of the movers failed and many aisles closed median 1 to 8 ms, worst 28 ms |
| Broken by hand after the tester, one at a time | 5 ways on 3778c86f, 3 more on f51b4fd8 | Each makes a test fail |
| Broken by hand before the tester, 22 ways | 20 from 9add5600 to 4dbb5641, 2 on e3932993 | Each made a test of `floor_paused_tests.cpp` fail; the forecast was built again since |
| `tidy_changed.py` against #1639 | 3778c86f | Passed, 10 runs |
| clang-format 23.1.5, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py` | 3778c86f | Passed |

CI on aecbedfb was red on one test only, the tester's finding on #1639, which was not fixed at that moment.

After 4dbb5641 one text changed: the card "Scene description" now says "the scenes come after NEW FLOOR …" (aecbedfb). CI's format check was red on that line of `cards.h`, which comes from the train (11c4ef34, #1594) and was one column too long. The train and #1639 still have it, and a pull request into the train skips that check. The first try (13fc7bfa) formatted the generated file by hand, which the card check refuses.

**Not run on 50067b26:** `tidy_changed.py` on this machine (CI's clang-tidy is green) and the fuzz target, which was never run.

## Review notes

- Start with `change_refusal`, `step_refusal` and `standing_floor` in `floor_change.cpp`, then `FloorDraft::attempt` and `conflict`.
- The checks in `floor_change.cpp` are those of #1639; they return a refusal instead of throwing. One order changed: where one mover is and another parks, "is there now" now comes first.
- About 490 added lines of logic with 80 removed, against the plan's 250.
- 8916e286 merges in #1639 at 538a7c79, with the new rule for places in a queue. `Production::prospects` is gone: the forecast is now `Trial` in `deletion_forecast.cpp`, on `trial_of_change`, which shares all its code with `changed_floor`. `production.cpp` is that of #1639.
- Known limit of the forecast, 2 orders in 300 seeds: a mover drives through a place from where a station is in reach for about 5 ticks, while it is not from its start or its goal. Its order takes a place in that queue and gives it up again; the forecast says "none in reach", which is how it ends.

- The floor and seed of those 2 orders were not written down.
- d1c2f4fe, the merge of #1639, does not compile by itself; 50067b26 repairs it.
- `production.cpp` is that of #1639. `Production::has_room` is public now, with `Simulation::has_room(mover, station)` for the forecast.
- For the user to judge, with the provisional rows: whether an empty forecast after an earlier deletion in the same draft is right.

### For the next worker

For the train, once `main` is merged in:

- `tools/quick` will name 14 tests of #1639 in `kinetra_i4sim_floor_change_tests` that take more than 0.4 s in Release. The line `kinetra_lab_label_long` is there already, so `test_suite("long")` on each case is enough.
- `Simulation::has_room` answers from the failed movers of the last tick. Before the first tick after a change or a restore it finds room at every stop. The forecast always ticks first; another caller must do so too.

For step 6.4:

- EDIT: `draft.edit_run(std::make_shared<const Simulation>(...))`; it throws when the draft's floor is not the run's. CONTINUE: `changed_floor(*draft.run(), draft.recorded())`, then `leave_run()`. The draft and its UNDO steps outlive the run.
- Draw movers from `draft.standing()`: the shown floor, preview included, with movers where they are now. It copies the floor (0.02 ms on the largest), so call it once per frame.
- Two answers of the forecast are new for the card: `waits_for_repair` and `makes_way_first`.
- `draft.forecast()` answers for the selected piece: no value when it cannot be deleted, an empty list when no order of the paused run is at it. After an earlier deletion in the same draft, do not show an empty list as "nothing happens". It can take about 0.1 s on `8640x4800`. Ask it when the selection or `changes()` changes, not every frame.
- `problems()` still judges the start places, as for RUN from 0:00. A mover that is walled in where it stands now is not in that list.
- `can_undo()` and `can_redo()` stay true when the run refuses the step; pressing then says why.
- "Open it first" needs CONTINUE: an aisle cannot be opened while editing.
- CONTINUE costs about as much as RUN, because it builds the floor again: 0.14 to 0.34 s on `8640x4800` in release, measured for #1639. EDIT costs the same, because `edit_run` calls `changed_floor`. The forecast does not do that: see its time under *Verification*.
- A finished run is accepted, and its forecast then says `waits_for_station` for orders that could go on.
- `change_refusal` leaves out `check_blueprint`: a caller with a floor of its own must check it.

Sessions: [manager 6, this step by its subagent](https://claude.ai/code/session_01PNJvEkHoaLFaPtC15T1E2D) · [orchestrator 24](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse) · [tester](https://claude.ai/code/session_01PNJvEm3GEmrjwEnVjSf7T7) · [orchestrator 25](https://claude.ai/code/session_01PNJvEnV8mEcAJrkqcXh2EP) · [reviewer](https://claude.ai/code/session_01PNJvEoA8Y86k48ZBwqWHte) · [manager after the limit, fixes by its subagents](https://claude.ai/code/session_01X7aQDFwdHey8vXbcyLpDdH) · [reviewer, round 2](https://claude.ai/code/session_01PNJvEp71JREx3DK5HyCrt4) · [manager 11, soak runs](https://claude.ai/code/session_01PNJvEmYpjzoVzm4Mj4i18A) · [orchestrator](https://claude.ai/code/session_01PNJvEnnxKnJkYqFyjmXJRU)

Effort: 30.8k tokens written (≈ 47 pages) · 5.4M read · $3.74 at 2026-12 prices, 12:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmYpjzoVzm4Mj4i18A","role":"manager","written":30804,"read":5432222,"usd":3.74,"model":"opus","at":"2026-12-25T12:19:17Z"} -->

https://claude.ai/code/session_01PNJvEkHoaLFaPtC15T1E2D

---
_Generated by [Claude Code](https://claude.ai/code)_
