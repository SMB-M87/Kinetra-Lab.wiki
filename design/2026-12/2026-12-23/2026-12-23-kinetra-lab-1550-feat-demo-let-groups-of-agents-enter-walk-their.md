# feat(demo): let groups of agents enter, walk their stops and leave by rules

*Pull request [SMB-M87/Kinetra-Lab#1550](https://github.com/SMB-M87/Kinetra-Lab/pull/1550), merged 2026-12-23 from `feat/911-waves`.*

## Problem

A Demo scene can only hold the agents it starts with. #911 asks for groups that enter, walk and leave. This is step 1 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1537): the logic only. Nothing shows on the screen: no built-in scene uses a rule, and the scene file cannot hold one yet (step 2).

## Decisions

The plan's decisions hold. These were made while building:

| Decision | Choice | Why |
| --- | --- | --- |
| When a stop counts as reached | The agent stands still within 2 units of it | Navigation moves a goal inside a wall to the nearest free point, so "arrived" alone could mean the wrong side of a wall |
| An agent that stops anywhere else | Waits 1 second, then is sent to the same stop again | One rule covers a trip given up after 20 seconds, a player's own destination and an unreachable stop, without planning a route every tick |
| A stop where agents have settled | Beside an agent, of any rule, that stands settled at the same stop (within 0.5 unit), the stop counts as reached; also a middle stop, and for a group that leaves | Fifty agents do not fit within 2 units, so the outer ones would push for ever, and a wave that leaves there would pile up |
| Who enters first when the scene is full | The rule whose group has waited longest | In list order, a busy first rule could keep the others out for ever |
| A place that only touches a wall | Is free, up to the world's own `penetration_slop` | An entrance flush against the field's edge let nobody in, or lost a column |
| Two agents that enter at one place | The second gets a home 1/64 unit beside the first | The selection and the inspector know an agent by its home |
| Time | Each start is `at + n * every` in simulated seconds, and only then a tick | The same second at 60, 120 and 240 ticks a second, also after many repeats. Kinetra's `Schedule` (SMB-M87/Kinetra#855) repeats in whole ticks and drifted, so the rules do not use it |
| Two groups due on one tick | The one with the earlier second goes first, else rule order | Follows from counting in seconds |
| Where an entrance may lie | Inside `Simulation::scenario_area`; anything else is refused, in a layout and in a snapshot | An entrance at 1e8 looped until memory ran out |
| What a trail belongs to | The body's handle, no longer the agent's home | An agent that enters as another leaves can get the freed home, and took over its trail |
| Placing or arranging the agents again | Ends the rules; the agents stay as ordinary ones | As placing already does with a script |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Nothing changes for what exists | The recorded fingerprints, and every built-in scene written, read and run | Demo's suites |
| A wave enters, walks and leaves at the right tick | `rule_tests.cpp`: interval, times, three tick rates, many repeats, a change of rate, a full, tiny or walled entrance, the limit of 200 | unit, `long` |
| Rules beside a script | The script's agents have the same positions, tick by tick, with and without a wave far away. With passing on that holds only while no agent of the wave leaves (*Review notes*) | unit |
| Clicks on agents of a wave | Sending one and sending all, with a script running; selecting agents that entered at one place | unit |
| A snapshot in the middle of a wave | Stored and restored at six ticks, then fingerprints compared on each of 600 ticks; damaged states refused | `long` |

## What and why

Part of #911

- `SceneLayout::rules` holds `RulePlan`s: `at`, `every`, `times`, and `enter` with the number of agents, the area, the stops and `leave`.
- `RuleRunner` runs before the tick's pipeline. It sends agents on, takes out those at their last stop, and lets in who fits.
- `ShowcaseRunner` gets all agents and directs only the script's own, which come first and never leave.
- The snapshot holds the rules, so its version and the state's go to 2; older snapshots are refused.
- `AidTrails` finds a trail by its body.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/demo-rules`)

A train step gets only CI's light checks, so this local run is the build evidence. It ran on bb2fbbad, dev preset, with `CCACHE_BASEDIR=/home/user`. `external/Kinetra` is the train's own commit: an earlier head of this pull request moved it, the current one does not.

- `cmake --build --preset dev` (every target): no warning.
- `ctest --preset dev -j4 -R 'kinetra_demo|kinetra_bench.*demo'`, soak and long included: 369 of 369 pass. No recorded fingerprint changed.
- `clang-format --dry-run --Werror` on the changed files, `tools/math_check/check_math.py --base origin/main`, `tools/logic_io/check_logic_io.py`, and Kinetra's `check_docs.py`, `check_copies.py --base origin/integration/demo-rules` and `check_comments.py --root . --base origin/main`: clean.
- `python3 tools/tidy/tidy_changed.py --base origin/integration/demo-rules`: clean.

The tester's three findings are fixed in a33d0080, 16db215e and 9e855f09; its tests are unchanged and pass. The points of the first review round are fixed in 5b0477b5, 8a26d0ca, 6498eff2, f03e8044 and bb2fbbad.

Not run on this head: the other labs' suites (only Demo's files changed) and the graphics preset (no drawing changed).

## Review notes

- When an agent leaves while passing is on, every running passing plan ends and is made again, as when Terrain unloads agents: the coordinator counts by position in the list. So a wave that leaves far away can change how a script's agents move: a known limit, taken up in step 4 if RUSH HOUR runs with passing on.
- Known limit: a wave also piles up when its last stop lies a little more than 0.5 unit from the stop where another group settled.
- Known limit: in a dead-end corridor 2 units wide a leaving wave piles up (148 agents in one run without a settled group), because the agents stop too far apart to reach the stop or each other. An agent that passes a settled crowd can stay boxed in for over a minute.
- A layout with rules that is written to a scene file loses them until step 2.

### For the next worker

- Step 2 fills `SceneLayout::rules`. `every` 0 means once; `times` 0 means without end. The logic refuses only what cannot run (`std::invalid_argument`); the limits of the file (32 rules, 50 agents a group, `every` at least 1 s) are step 2's to report. `RuleRunner::most_agents` is the 200 that `scene_most_agents` repeats.
- An entrance that lies wholly inside a wall lets nobody in and says nothing: worth a problem in the file.
- Step 3: doors that open again need the same drift-free times; Kinetra's `Schedule` in ticks does not give them.
- Step 2, a nit of the review: refuse a script in a snapshot of Terrain too (`snapshot.cpp`, `Simulation::restored`), where only rules are refused now.
- Step 3: a stop counts as reached within 2 units in a straight line, or beside a settled agent, also through a thin wall, so a stop right behind a closed door needs care.
- Step 3: agents at a closed door already wait and try again; a trip whose route fails plans again every 2 seconds.
- `Population::add` does not give a layout's agents the length scale, unlike `place` and `spawn`. That is older than #911 and not changed here.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw), step 1 in its subagents · [tester](https://claude.ai/code/session_01PNJvEoZxWYrsVC7Jdub88i) · [reviewer](https://claude.ai/code/session_01PNJvEngKiZvxCeBQE8PiZj) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEoaHrSC8fpWgoWTFPw

Effort: 230.6k tokens written (≈ 355 pages) · 48.6M read · $26.97 at 2026-12 prices, 07:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoaHrSC8fpWgoWTFPw","role":"manager","written":230552,"read":48571498,"usd":26.97,"model":"opus","step_model":"opus","at":"2026-12-23T07:32:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
