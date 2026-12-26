# feat(demo): RUSH HOUR, with a ring at each entrance, a color per group and doors you can see (#911, step 4)

*Pull request [SMB-M87/Kinetra-Lab#1744](https://github.com/SMB-M87/Kinetra-Lab/pull/1744), merged 2026-12-25 from `feat/911-rush-hour`.*

## Problem

The rules of a scene let groups in and open doors (steps 1 to 3 of #1537), but nothing on the screen says that a group is about to come, which agents belong together, or that a wall is a door. An open door is not drawn at all. And the launcher has no scene that shows it.

## Decisions

The three choices of #911 come from #1537 (1 B, 2 A, 3 A). The rows below were chosen while building; each sits in one place.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the entrance ring lies | In the middle of the places the group will take (`RuleRunner::entrance_center`), radius 1.5, with the number of agents in it; no words and no arrow | The ring already counts down, and the agents appear around it. The middle of the area can lie far from them, because a group fills its area from one corner |
| Two rings on one spot | Only the sooner one shows, when their middles are less than a diameter apart | Two numbers over each other cannot be read |
| A group's color | The whole body, from Kinetra's eight category colors in the order of the `enter` rules (`group_color`) | The clips drew a disc on a cyan body; a whole body also reads in 2.5D, 3D and at a phone's size. The eight are told apart from each other under every color vision; against Demo's own colors that holds for RUSH HOUR's two groups, not for every file (see *Review notes*) |
| A door | An outline in its own shape: red on top of the wall when shut, green on the floor when open | The wall itself also comes and goes, so color is never the only sign |
| RUSH HOUR stands upright | The groups enter at the top and the bottom, and the wall lies across; the clips had them left and right | On a 390 x 844 screen Demo shows 23 units across: entrances left and right would lie outside the picture |
| What RUSH HOUR holds | 6 agents from the north at 4 s and 10 from the south at 2 s, both every 7 s; a gap of 4 units; the door `west`, 4.5 units wide, open at 12 s for 12 s, every 24 s | The timetable of the clips. Shut, both groups share the gap; open, the south group takes the door |
| RUSH HOUR's stops | Each group has one stop, at the far side, and leaves there; nobody settles | The north group first had a stop at the gap's mouth, 3 units from it. At 60 ticks a second both groups jammed there: 97 agents after 4 minutes, 186 within 6. Without that stop no run fills up (see *Verification*) |
| Its name | `rush-hour` on the command line, RUSH HOUR on the card | The same slug as a saved scene file gets |
| The bench adapter | Leaves RUSH HOUR out, as it does Gravity | It measures one fixed crowd per run, and no agent is there at the start |
| Passing | Stays off, as in every scene | So nothing changes in how a leaving agent ends the passing plans |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The twelve scenes stay as they are | Every recorded fingerprint and record, unchanged | Targeted |
| RUSH HOUR flows, and its door keeps its seconds | Three minutes at 120 ticks a second with reciprocal and with legacy avoidance, six minutes at 60: both ways are used, at most 60 agents, nobody inside for 40 s, the door open and shut on its seconds unless somebody stands in it, and never held for 5 s | Targeted |
| Its sizes | Door and gap at least 2.8 units wide; stops and entrances against the plan's numbers | Targeted |
| The scene file can hold it | Written, read and run as the code's world, also over one opening and closing of the door | Targeted |
| The ring counts down | Empty before 5 s, its share and number, the next group's ring, two groups at one entrance | Targeted |
| Every drawn thing has a card | Ring, group and door, open and shut | Targeted |
| Readable at 1280 x 720 and 390 x 844 | The colors of ring, number, door and every agent of a group at their pixels, in 2D, 2.5D and 3D | Full |
| A click in a ring | An agent in its own group's ring is the agent, the ring and its number are the floor, in 2.5D and 3D | Full |
| Drawing changes nothing | One run drawn and one not, the same fingerprint in each view | Full |

## What and why

Part of #911 (step 4 of #1537, on top of #1733 in the train `integration/demo-doors`).

Demo has a thirteenth scene, **RUSH HOUR**, with its own card and still. Two groups enter on a timetable and share one gap in a wall, until a door beside it opens for twelve seconds.

- **Entrance ring:** in the last 5 seconds before a group enters, a ring at its entrance runs out, with the number of agents in it.
- **Groups:** every agent that a rule let in has its group's color.
- **Doors:** red outlined while shut, a green outline on the floor while open.
- Each has an explain card. All of it works for any scene file with `rules`, not only for RUSH HOUR.

The drawing reads `rules().next_group`, `entrance_center`, `travellers` and `doors`. The logic gained only `entrance_center`, a question it answers; what a scene does did not change.

RUSH HOUR holds at most 29 agents at once (36 with legacy avoidance), so the plan asks for no new measurement. For reference, in a release build in this container: an ordinary tick 0.05 ms, one that opens the door 0.40 ms, one that closes it 0.45 ms.

## Release video

- **Title card:** RUSH HOUR: a scene that runs on a timetable
- **What to film:** Demo, scene RUSH HOUR, seed 42, 2D, from the start to 26 s; then the same in 3D from 10 s to 20 s. At 6 s and again at 13 s both groups squeeze past each other in the one gap; the door opens at 12 s and the south group that enters at 16 s takes it; at 24 s it shuts.
- **Plain narration:** A ring counts down and says how many are coming. Two groups want through the same gap, and have to squeeze past each other. Then a second door opens, and the crowd finds it by itself.
- **Programmer narration:** Nothing here is scripted per agent. The scene file says when a group enters and when a wall goes away; the navigation is rebuilt when it does, and every agent plans a new route.

## Verification

Risk level: Full (`python3 -B tools/verify/verify_impact.py --base origin/integration/demo-doors`), on `7041abc6a59b0060b71495e2eb146630f9973c1a`, which holds the tester's tests and the fixes of the test and review rounds

| Check | Result | Note |
| --- | --- | --- |
| dev: the suites `verify_impact.py` names, soak and long included | 1694 of 1694 | On `cc6a5f4f` every dev target ran: 4769 of 4770. The one failure was `kinetra_capture_release_stream`, which runs only `kinetra_evo` and fails the same on `17411034`, from before this step (#1627); CI's presets leave its label out |
| graphics: every target, `ctest --preset graphics -L graphics` | 637 of 637 | Offscreen, software Mesa |
| `ctest --preset ci`, Demo's suites and `kinetra_lab_palette` (Release) | 514 of 514 | |
| `tools/quick/quick_budget.py --preset ci --results build-ci/ctest.xml` | no test of Demo over 0.4 s | Only Demo's suites and the palette's were built, so it ends with 1 for the names of the other suites |
| `tools/tidy/tidy_changed.py --base origin/integration/demo-doors` | passed | 20 of 20 runs clean |
| clang-format, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_test_input`, `check_math`, `make_cards --check` | passed | |
| Pictures in 2D, 2.5D and 3D at 1280 x 720 and 390 x 844 | looked at | Rendered again after the review round; rings whole and on their groups, numbers and doors readable |
| Windows, a touch screen, a real GPU, the other labs in Release | not run | |

RUSH HOUR for 30 simulated minutes, headless, in a release build (a harness outside the repository), measured on `0c481d4a`; no recording has changed since:

| Run | Most agents | Longest inside | Door openings and closings | Latest closing |
| --- | --- | --- | --- | --- |
| 60 ticks a second | 28 | 12.4 s | 75 and 74 | 1.0 s |
| 120 ticks a second | 29 | 13.7 s | 75 and 74 | 2.0 s |
| Legacy avoidance, 60 / 120 | 36 / 35 | 30.8 s | 75 and 74 | 1.7 s |
| The player beside the doorway, 60 / 120 | 30 / 31 | 18.6 s | 75 and 74 | 3.3 s |

- At every tick the door was open when it should be, and open longer only while somebody stood in it. Every wave entered on its second; 4,112 agents came in and all but the last ones left. While the door is open the south group uses it: about 1,250 of its 2,570 agents went that way, the others through the gap.
- Seeds 42, 1, 7 and 2026 give the same run: the scene draws no random number. So 50 more runs, 40 of them an hour long, moved the entrances by up to 0.2 units: at most 37 agents, nobody inside for longer than 30 s, no pile-up.
- Sending every agent to the door by hand once a minute holds it open for up to 12 s and brings the crowd to at most 60; it drains again each time.

## Review notes

- The tests that count the built-in scenes now count thirteen: `scenario_tests`, `picking_tests`, `scene_view_tests` and `menu_tests` (Demo's page has four pages of cards). No recorded fingerprint, limit or seed changed.
- Please look at `clicked_everywhere` in `scene_view_tests`, an existing helper: it held every pixel that is not background for a body. A pixel in a ring's color now counts as floor only on the ring's line or in the box of its number, and only where no body lies under it by a check of its own, apart from the picker. A first version took the whole disc without that check. With a picker that misses agents on purpose, it let 80 of 151 wrong clicks pass in a scene with agents in their own group's ring; the new one counts them all. A new test draws that scene.
- `Rush Hour reproduces its recorded characterization` was recorded again, because the north group's stop changed; it is new here and has never been on `main`. The merge itself did not change it. The recordings of the twelve other scenes are unchanged.
- **Known limit** (found by the tester): in a scene file with four or more groups, group 4 is close to the player's color under deutan vision (0.021, where 0.07 is the limit) and group 8 under tritan (0.044); in a file that also has `agents`, group 2 is close to their cyan under tritan (0.017). RUSH HOUR has two groups and no `agents`, and passes. Not changed here: another choice of colors is a decision of its own: #1751.
- When a wall splits an entrance down the middle, the ring lies between the two halves of its group. South's ten agents in RUSH HOUR stand wider than their ring: six middles inside, four around it.
- `tools/quick/over_budget.txt` gets no line from this step.
- Evo's `demo_scenarios()` is as it was.
- `docs/releases/v0.1.0.md` still says twelve scenarios: true for that release.

### For the next worker

- `entrance_rings(simulation)` and `group_color(rules, rule)` in `renderer.h` need no window; test the look of rules there first.
- A doorway needs at least 2.8 units: navigation plans on a grid of 1 unit, and a narrower one has a way through only at some places. RUSH HOUR's door is 4.5 wide and its gap 4, and a test keeps both.
- Put no stop at the mouth of a gap that two groups share: the waiting group blocks it. Try a new scene at 60 ticks a second too; there it jammed first.
- PASSING can be switched on in RUSH HOUR by hand. Each agent that leaves then ends every running passing plan, as in step 1.
- Demo's narrowest zoom shows 23 units across on a phone: keep what matters in a scene within 11 units of the middle.
- Docs left for the writer: the scene in Demo's guide and in *Making your own scenes for Demo*, with the ring, the colors and the doors.

Sessions: [manager 19](https://claude.ai/code/session_01PNJvEmgowzN32q7hRKJyDW), step 4 in its subagent · [manager 25](https://claude.ai/code/session_01PNJvEn37bK2D1EhCCPSg7N), from the pull request on · [tester](https://claude.ai/code/session_01PNJvEkskVktuNbwygCZspC) · [reviewer](https://claude.ai/code/session_01PNJvEo8q9eNpF9PeVLkFoY) · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW)

Effort: 68.5k tokens written (≈ 105 pages) · 15.6M read · $14.26 at 2026-12 prices, 22:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn37bK2D1EhCCPSg7N","role":"manager","written":68520,"read":15619237,"usd":14.256413,"model":"opus","at":"2026-12-25T22:58:30Z"} -->

https://claude.ai/code/session_01PNJvEn37bK2D1EhCCPSg7N

---
_Generated by [Claude Code](https://claude.ai/code)_
