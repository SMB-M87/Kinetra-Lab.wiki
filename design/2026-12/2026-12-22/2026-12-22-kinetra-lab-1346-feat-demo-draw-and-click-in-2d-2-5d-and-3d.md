# feat(demo): draw and click in 2D, 2.5D and 3D

*Pull request [SMB-M87/Kinetra-Lab#1346](https://github.com/SMB-M87/Kinetra-Lab/pull/1346), merged 2026-12-22 from `feat/481-demo`.*

## Decisions

The plan and its decisions are in #1335, *Step 2: Demo in every view*. This stacks on #1341 (step 1). These are the choices the plan left open.

| Decision | Choice | Why |
| --- | --- | --- |
| An unchanged 2D | 2D keeps its order of calls. The tilted views draw floor, solids and marks one after the other | In 2D the order of the calls decides what covers what |
| Heights | Walls 0.9, crates 1, agents 1.05, the player 1.1. The plan had 1 for agents too | A crate and an agent that touch would speckle where their tops meet |
| What a click means in 2.5D and 3D | The first body that the line of sight meets, else the floor. In 2D the old rule | Boxes on the screen overlap in a crowd: a click on one agent selected its neighbour |
| Where a click on a wall or a crate goes | The point that is seen on it, as in 2D | The floor behind it is hidden, so nobody means that |
| Beside an agent | Within one unit of its centre on the floor still selects it, as in 2D | Small bodies stay easy to hit with a finger |
| Terrain beyond the loaded area | The existing preview, for the floor that the window shows, at most 1000 units from the camera | In 3D the top of a very large window sees thousands of units far |

## What and why

Part of #481

Demo can now draw its twelve scenarios in 2D, 2.5D and 3D, and clicking, tapping and teleporting work in all three. **A player sees nothing new yet:** the view is one value in the session, 2D by default, and the switch comes in step 4.

- **Drawing** (`renderer.cpp`): walls, crates, agents and the player are solids. Routes, rings, arrows and the other debug layers stay flat; the time to an encounter is drawn after the scene.
- **Pointing** (`input/picking.h`, new): the heights, the floor that a window shows, and what a click points at. Drawing and pointing read the same heights.
- **Streaming** (`simulation.cpp`): a tilted view also fills the preview while the player walks. Which chunks and agents are simulated still depends on the window size alone.

**Until step 4**, as the plan says: rings, arrows and dots lie at a body's foot and draw over the solids. Explain mode also still tests flat footprints against the floor under the pointer, so in 2.5D and 3D resting on an agent's drawn top shows no card, or the card of what stands behind it. Step 4 swaps `explain_screen`, `visible_floor` and `draw_solid` for the engine's functions.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

Merged with #1341 at 754c36a6, the head with the fixes of its tester's findings.

**After the tester's finding** (fix in cd0def8a, tests in 341e4848): a click on a wall drawn beyond the loaded terrain went through it to the floor behind. Drawing and pointing in a tilted view now read one list of those walls (`Simulation::unloaded_terrain`), and all bodies compete for the line of sight together. All results in the table marked *fix* are of that commit.

| Check | Result |
| --- | --- |
| 2D against the code before this branch: 984 pictures (all twelve scenarios at 1280x800 and 390x844; each debug layer, zooms, the free camera, walking, a selected agent, a teleport, sessions) | *Fix:* all equal, pixel for pixel |
| `dev` tests that `verify_impact.py` names, with the existing fingerprint and golden tests unedited | 326 of 326 pass; *fix:* Demo's tests, all 278 of its `dev` tests pass, fingerprints included |
| `graphics` tests that it names (Demo, its smoke test, the launcher's cases for Demo) | *Fix:* 39 of 39 pass |
| clang-format, `tidy_changed.py`, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py`, `check_docs.py`, the tests of `verify_impact.py` | Clean; *fix:* clean again, the math allowlist unchanged (the tests of `verify_impact.py` not run again) |
| Looked at eight scenarios in 2.5D and 3D | Walls, crates, agents, the player and the layers read well |

The full `dev` run and `tidy_changed.py` ran before the last merge of #1341, which changes only i4sim files and i4sim's row in the impact table. After it, all `graphics` tests and 156 of the `dev` tests ran again.

New tests:

- `picking_tests.cpp` (no window, all views, desktop and phone): in every scenario a click on open floor walks or teleports the player to that point; a click on an agent's drawn top selects that agent, also in a crowd; a click on a wall means the wall, and open floor beside or behind it is floor; the same commands give the same fingerprint, run and loaded terrain in each view; everything that a view of Terrain shows is loaded or in the preview.
- `scene_view_tests.cpp` (drawn): in every scenario a visit to 2.5D and 3D changes neither the 2D picture nor the run; a new session starts in 2D; one seed and one input give one fingerprint per view; every body's top has its colour at its height; over the whole window a click means what the picture shows there, walls beyond the loaded terrain included (the exception for them is gone); every debug layer draws; Terrain has no empty strip at the top at the widest zoom; the encounter time stands at its agent.
- The tester's six tests, unedited: line of sight in all scenarios and a turned view, walls beyond the loaded terrain, a moved origin, selection, a stored run, and no missing wall in a tilted window. The one that failed (33 walls in 2.5D, 54 in 3D) passes.
- Four faults put in on purpose were each caught: no preview filled while the player walks, no preview drawn while the player walks, the wrong body in front, and the encounter time at a wrong height.

**The three faults that step 1's tester found in i4sim:** the first (a click selects a neighbour) was in Demo too and is fixed here. The second (floor beside a block counts as the block) and the third (a label far below the window jumps to the top) are not in Demo; tests now hold both.

**Not measured or checked, for you to judge:**

- A real phone, a real graphics card and the frame time there: drawing here is in software. Windows and web are only built and tested by CI.
- In 3D the far part of Terrain shows ground without agents. Agents live only in the area that the window size sets, so they appear when the player comes closer.
- At the widest zoom in 3D, a click near the top can answer "no route": the area in which routes are found also follows the window size.
- In a window that shows more than 1000 units, such as 8K at the debug zoom, the far terrain is cut off.
- Found in 2D and left as it is, because 2D must not change: with the free camera, while the player walks, obstacles at the edge of the loaded area can be missing from the picture (#1355).

## Review notes

- Start with `WorldDrawing::draw_in_order` and `draw_by_height` in `renderer.cpp`, then `pointed_at` in `picking.cpp`.
- `pointed_at` uses the engine's `time_of_impact`: the line of sight, seen from above, is a tiny body that moves from the height of a body's top to the floor. The body it meets highest is the one in front.

### For the next worker

- Pick with the line of sight, not with a box on the screen: boxes of neighbours overlap as soon as bodies stand close.
- A session drops ticks when the machine is slow. Call `run_every_due_tick()` in a test that compares two sessions.
- A test click on the edge of a cell or exactly against a wall ends differently per view through rounding. Aim inside a cell.
- Step 4 swaps `pointed_at` for the engine's picking, and the marks in `draw_by_height` for overlays on the tops.

Sessions: [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [tester](https://claude.ai/code/session_01PNJvEkKvKpgjRcpspQHg1D) · [reviewer](https://claude.ai/code/session_01PNJvEobwov9UL71LPUorUA) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: 398.2k tokens written (≈ 613 pages) · 72.8M read · $50.48 at 2026-12 prices, 09:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":398176,"read":72766461,"usd":50.475303,"model":"opus","step_model":"opus","at":"2026-12-22T09:32:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
