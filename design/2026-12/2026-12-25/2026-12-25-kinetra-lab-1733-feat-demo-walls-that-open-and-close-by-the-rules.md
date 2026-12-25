# feat(demo): walls that open and close by the rules of a scene (#911, step 3)

*Pull request [SMB-M87/Kinetra-Lab#1733](https://github.com/SMB-M87/Kinetra-Lab/pull/1733), merged 2026-12-25 from `feat/911-doors`.*

## Problem

A scene file can let groups in (steps 1 and 2 of #911), but its walls stand still. Step 3 of the plan in #1537 adds doors: a wall that a rule opens for a while.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a rule holds | `RulePlan` keeps `enter` and gains an optional `open` (`OpenPlan`: the wall's name and the seconds); both, or neither, is refused | A variant would say the same, but changes every reader of `rule.enter`; the check sits in one place, `require_runnable` |
| Where a door lives | `Door` (name, place among the walls, body, open) in `RuleRunner`; `TerrainStreamer` only takes a body out, puts one in and rebuilds the navigation | The terrain needs no knowledge of rules, and Terrain's streaming is untouched |
| The order of the walls | A door comes back at its own place among the walls that stand | The order then depends only on which doors are open, not on what opened first; a snapshot stores it |
| When a door closes | At the first tick on which no mover is deeper in it than twice the engine's `penetration_slop` | The solver leaves a body that leans on a wall just over one slop deep in it, and that body must not hold the door open. Beyond that depth a wall never appears inside a body. Somebody who stays in the doorway, a prop too, keeps it open |
| What ends at a change | The navigation is rebuilt, passing plans end, all routes and the player's walk are planned anew, flow fields follow the navigation's revision | As `load_terrain` and `evict_distant` do |
| Reached (only in a scene with doors) | Within 2 units **and** no wall between; or beside a settled agent with no wall between. A wall that holds the stop itself is not "between" | The rule looks at every wall, not only at closed doors: an agent beside a short door would otherwise reach the stop through the wall next to it |
| Who had settled when a door closes | Sent again only if the closing door took its connection to the stop (own line, or neighbour by neighbour from those that see the stop) or, without that connection, its way there | Else it would take in those who wait before the door. Being connected after the closing is not enough as a rule: settled agents drift behind a wall by themselves, and a door elsewhere would then send them off |
| Version of the file | `name`, `open` and `for` belong to version 2 | `git tag --contains 6a80192f` is empty: no release has held version 2 |
| Agents or the player inside a door at the start | A problem at their place in the file | The plan: they start outside it. Other walls are not checked, as before |
| A prop inside a door at the start | A problem at `props`, with the prop's place and the door's name | The same rule: a wall never stands in a body. The place and size come from `scene_props`, which the scene itself starts from |
| Placing the agents by code (`place_agents`) | Ends the rules, so a door stays as it is at that moment | As for waves; only tests and the bench do this |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Nothing changes for what exists | Every recorded fingerprint and record, unchanged; a scene with named walls and no `open` runs bit for bit as one without names | Targeted |
| A door opens and closes on its tick | At 60, 120 and 240 ticks a second, with `every` and `times`; two rules on one door; six walls with four doors in any order | Targeted |
| A door never closes on a body | The player, an agent and a prop in the doorway; it closes on the first free tick | Targeted |
| Agents wait at a closed door | With and without flow fields and passing: no contact with the wall, no drift, all pass once it opens; another way round is taken | Targeted |
| A stop behind a closed door | Four stops close behind it, for a group that leaves and one that stays; beside a settled group | Targeted |
| Same run after a snapshot | Taken with doors open and closed, compared per tick; a snapshot whose doors do not fit is refused, also one whose closed door is marked open | Targeted |
| Who leans on a door does not hold it | The player and a prop against its face; it closes on its tick, and waits for anybody deeper than that | Targeted |
| A door elsewhere changes nothing for who has settled | Agents that see the stop, stand beside others or stand apart, in every order; those that a door does cut off are sent again | Targeted |
| Every mistake is named | One case per mistake, with its place in the file | Targeted |

## What and why

Part of #911 (step 3 of #1537). `external/Kinetra` records `486b1b24`, the merge commit of SMB-M87/Kinetra#945 on Kinetra `main` (merged).

A wall may have a `"name"`, and a rule may hold `"open": "<name>"` with `"for": <seconds>` in place of `enter`. Such a wall is a door: it stands closed at the start, is gone while a rule runs, and comes back after that.

- The runner's own `start_of` is gone: the starts of `enter` and `open` come from `kinetra::Schedule`. Its one difference, a start before half a tick is tick 0 and no longer tick 1, changes no existing rule test; all pass as they were.
- Snapshot and state version 3; an older snapshot is refused as before. It stores the number of the scene's walls with the rules, so a door that is marked open while it stands is refused.
- For step 4: `rules().doors()` gives each door's body and whether it is open; `rules().next_group(rule, ticks_per_second)` gives the seconds to a rule's next group and its number of agents. An open door is not drawn, a closed one looks as a wall does.

**What a door costs** (release build, this container; 10 walls, 2 doors, 45 to 60 agents walking both ways, 120 ticks a second, so 8.3 ms a tick):

| | Median | Highest |
| --- | --- | --- |
| An ordinary tick | 0.36 ms | 5.3 ms (a group enters) |
| The tick a door opens | 2.7 ms | 3.3 ms |
| The tick a door closes | 2.4 ms (4.0 ms with flow fields) | 2.4 ms (4.0 ms) |
| Of which the wall's body in or out | 0.001 ms | 0.003 ms |
| Of which the navigation | 0.24 ms | 0.31 ms |

Finding out whom a closing door cuts off does not change this: with 45 agents under way or 60 settled ones the median tick that closes a door took the same time before and after that change (1.0 and 0.9 ms, in a lighter scene than the table's).

The rest is every agent planning its route in that one tick. It fits in a tick, so nothing spreads the planning.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/demo-doors`: rows of more than one area). A train step's CI runs light checks only, so this local run is the build evidence. GCC, on `20c0726b`:

- `cmake --build --preset dev --target` the 14 Demo targets the tool names, then `ctest --preset dev -R` its Demo expression plus `^kinetra_demo_arguments`: 412 of 412 pass, soak and long included. `17411034` after it adds one test case and its line in `over_budget.txt`: the door tests of the logic suite pass again on it.
- `cmake --build --preset graphics --target kinetra_demo_presentation_tests kinetra_demo_scene_file_tests kinetra_demo_explain_tests kinetra_demo_tests kinetra_demo_snapshot_tests kinetra_demo kinetra_runtime_tests kinetra`, then `ctest --preset graphics` on Demo's graphics, smoke, scene file, logic, snapshot and explain suites and the launcher's two Demo cases: 297 of 297 pass.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `check_math.py`, each with that base where it takes one: clean. clang-format on the changed files: clean. `tools/tidy/tidy_changed.py`: 11 runs clean.
- Clang syntax check for 32 bits with `-Wshorten-64-to-32` of the seven changed source files in `labs/demo/src`: clean.
- A throwaway run of 238 random scenes, 40 seconds each, with one to four doors, waves, props under changing gravity and a player who pushes against doors, each with a snapshot halfway: no divergence after the restore. Of 3,565 closings 83 were behind somebody who leaned (57 times the player, 20 an agent, 6 a prop), and none was on a body deeper than the resting depth. No door stayed open without a body in it.
- `quick_budget.py --preset ci` on a Release build of three Demo suites (logic, snapshot, scene file): no test over 0.4 seconds outside the list; the slowest new one takes 0.30. It exits with 1 there because the suites that were not built are missing from the run, so CI's run is the full check.
- Of Kinetra's own suites, `schedule_tests.cpp` and `navigation_tests.cpp` were compiled by hand with GCC at `486b1b24`: 23 of 23 and 23 of 23 cases pass. The others were not run here; they are SMB-M87/Kinetra#945's CI. Since `92006f44` only that pull request came along (`schedule.h` and its tests), and nothing in Lab had to change for it.

Existing checks that changed: the test of an unknown action uses `close` instead, because `open` is now known, with the same two problems expected. The test of who stands in a doorway compares with the resting depth instead of 0.

## Review notes

| Point of the review | Resolution | Commit |
| --- | --- | --- |
| Whoever leans on a door holds it open | Resting depth from the engine's contact settings | 8c8c8b16 |
| A door far away unsettles agents | Compares before and after the doors move; not the proposed rule, which left 12 of 14 scenes wrong | d04b1b7f |
| False "names no wall"; `times` for both actions; the player's default place (nit) | Fixed, each with a case | b9546586 |
| A closed door marked open in a snapshot (nit) | Refused, by the number of walls | eab29eba |
| Three tests over the quick budget | Split into independent parts; the full 40 seconds of the third at 120 ticks a second also stay as a case of their own, which `over_budget.txt` labels `long` (0.45 s), so it still runs in CI | 20c0726b, 17411034 |

- Known limit, not solved here: in a dead end up to 2 units wide a leaving wave still piles up, because the agents jam before they come within reach of the stop; from 2.2 units on it flows. It comes from the movement, not from the rules, so give such a route a wider end.
- Known limit: a group that settles in the doorway itself keeps the door open.
- A closing door that waits closes late, but the next opening keeps its second.
- An unreachable stop costs each waiting agent one search of its side of the field every 2 seconds. `kinetra::Navigation` knows its regions and could refuse at once; that is a possible Kinetra improvement, not needed for these sizes.

### For the next worker

- For the writer: the wiki page `Demo-scenes-waves` quotes the old text about `times` twice; it is now `needs every: without it the rule runs once`.
- `next_group` counts to the next start; a group that waits outside a full entrance does not hold it back.
- Put the stops behind a door at least 1.2 units from its middle: navigation keeps 0.85 from every wall. Make a door at least 2.8 units wide: navigation plans on a grid of 1 unit, so between 1.7 and 2.8 there is a way through at some places only, and below 1.7 at none.
- Opening or closing plans all routes in one tick (table above); watch it if RUSH HOUR has more than 60 agents.

Sessions: [manager 13](https://claude.ai/code/session_01PNJvEnHuLUgtpMRwP1EXNt), then [manager 19](https://claude.ai/code/session_01PNJvEmgowzN32q7hRKJyDW), step 3 in their subagents · [tester](https://claude.ai/code/session_01PNJvEpSKu6hvQujvh9WqxX) · [reviewer](https://claude.ai/code/session_01PNJvEnYTCNDwHivWcvQhGK) · [orchestrator](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 213.8k tokens written (≈ 329 pages) · 45.6M read · $24.79 at 2026-12 prices, 18:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmgowzN32q7hRKJyDW","role":"manager","written":213793,"read":45621800,"usd":24.79,"model":"opus","at":"2026-12-25T18:44:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
