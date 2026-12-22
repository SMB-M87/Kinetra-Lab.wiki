# feat(dotio): draw, aim and watch replays in 2D, 2.5D and 3D

*Pull request [SMB-M87/Kinetra-Lab#1366](https://github.com/SMB-M87/Kinetra-Lab/pull/1366), merged 2026-12-22 from `feat/481-dotio`.*

## Decisions

The plan and its decisions are in #1335, *Step 3: Dotio in every view*. Steps 1 (#1341) and 2 (#1346) are in the train already, so this pull request stacks on nothing. These are the choices the plan left open.

| Decision | Choice | Why |
| --- | --- | --- |
| An unchanged 2D | 2D keeps its order of calls. The tilted views draw floor, solids and marks one after the other | In 2D the order of the calls decides what covers what |
| Heights | Walls 1, crates 0.9, the player 1.2, enemies 1.1 plus 0.02 per AI state | Enemies overlap a little in play; tops at one height would speckle where two states meet |
| What aiming, teleporting and selecting mean in 2.5D and 3D | The first body that the line of sight meets, else the floor. In 2D the old rule | A shot at an enemy's visible top must go through that enemy, not to the floor behind it |
| The map | It stays flat. Its frame is the box around the floor that the window shows | In 3D the window shows a trapezium; the map can only draw a box |
| Far floor in 3D | At most 1000 units from the camera | A very large window at the widest debug zoom sees thousands of units |
| An enemy that appears in sight | In 2.5D and 3D it grows in within 0.4 s; in 2D it stands at once, as before | The tilted views show more floor than the window in 2D, and the simulation keeps enemies out of the 2D window only. Where and when they appear must be the same in every view |
| A pointer above the horizon in 3D | It means the farthest floor ahead that the engine gives (85 degrees), as if it stood there | The line of sight never reaches the floor there |
| The terrain cache | 512 chunks, was 128 | The cache is emptied when it is full; 3D at the widest debug zoom needs more than 128, and would make the maze again in every frame |

## What and why

Part of #481

Dotio can now draw its play, killcam and REPLAYS in 2D, 2.5D and 3D, and aiming, teleporting, selecting an enemy and dragging a replay work in all three. **A player sees nothing new yet:** the view is one value in the session, 2D by default, and the switch comes in step 4.

- **Drawing** (`presentation.cpp`): walls, crates, enemies and the player are solids; an enemy's glyph lies on its top, so it stays visible behind a wall. Arrows and bolts fly at half height. State names are drawn after the scene.
- **Pointing** (`picking.h`, new): the heights, the floor that a window shows, and what the pointer means. Drawing and pointing read the same heights.
- **Killcam, REPLAYS and the maps** take the lab's view. FRAME SCENE zooms out until the whole scene fits in that view.
- **An enemy that appears** grows in within 0.4 s in 2.5D and 3D, also in the killcam and REPLAYS (`frame/arrivals.h`, new). It is drawing only: nothing of it is saved, and the run and its fingerprint stay as they were.
- **Demo:** its pointing had the same fault above the horizon, and is fixed too.
- **Along the way**, from the review of #1346: a change to the shared test header `scene_views.h` now selects every suite that includes it (`tools/verify/impact.md`).

**Until step 4**, as the plan says: rings, debug shapes, paths and the explain cards of bodies lie at a body's foot and draw over the solids. A body can be pointed at in its full size while it grows in.

**For the user to judge:** enemies that grow in, in plain sight. The review counted, in 3 runs of 120 s without input at 1280x800, 304 enemies that appeared: 0 inside the window in 2D, 31 in 2.5D and 74 in 3D (at 390x844: 0, 28 and 54 of 230). Is growing in enough, or should enemies stay out of sight in the tilted views too? That would change every run, also in 2D.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

All on head 4df6c711, after the review round, on the train at 739cbe70 with Kinetra e5a28db. A step's CI builds nothing, so this local run on Linux is the build evidence. Every row ran again after the last commit, except where it says otherwise.

| Check | Result |
| --- | --- |
| 2D against the train at 41caa059, before this branch: 1305 pictures at 1280x800, 390x844 and 1000x420, at each difficulty (play, large map, zooms 2.5 to 50 with all debug layers, a selected enemy, the free camera, dying, the end screen, a playing killcam, REPLAYS with drag, zoom and debug panel) | All equal, pixel for pixel; 12 fingerprints equal too |
| `cmake --build --preset dev -j2` (everything), then `ctest --preset dev-fast -j2 -R '<regex of verify_impact.py --base origin/integration/481-views>'`, with the existing fingerprint and golden tests unedited | 768 of 768 pass, no warnings. Before the review round all of `dev-fast` passed, 2586 of 2586 (d780bf5e's content) |
| `ctest --preset dev -L 'soak\|slow' -R '^kinetra_(demo_crowd\|dotio_bench\|dotio_strength)'`: the long cases of Demo and Dotio | 8 of 8 pass; the speed floor `kinetra_dotio_strength_speed` skips itself in a debug build |
| `cmake --build --preset graphics -j2`, then `ctest --preset graphics -L graphics -j2`: every lab and the launcher | 397 of 397 pass, no warnings |
| `python3 tools/tidy/tidy_changed.py --jobs 2 --base origin/integration/481-views`, clang-format 23.1.5 on the changed files | Clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py --root .`, `check_logic_io.py`, `check_math.py`, each with `--base origin/integration/481-views` where it takes one | Clean |
| `verify_impact.py --files labs/shared/tests/include/kinetra_lab/testing/scene_views.h` | Now names `kinetra_demo_tests`, `kinetra_i4sim_controller_tests`, `kinetra_dotio_tests`, `kinetra_dotio_replay_studio_tests` and the three presentation suites |
| Looked at 2.5D and 3D before the review round: play, a crowd, the large map, the killcam, REPLAYS; after it: three pictures of an enemy that grows in, in 3D | Walls, enemies, glyphs and names read well; the enemy grows from a dot to its full size |

New tests:

- `picking_tests.cpp` (no window, 2.5D and 3D, desktop and phone): over the whole window, the pointer means the same as a slow walk along the line of sight, so an enemy, a wall or the open floor beside and behind it; the visible top of an enemy selects that enemy in a crowd; 2D points as before.
- `scene_view_tests.cpp` (drawn, each view): a visit to 2.5D and 3D changes neither 2D (play, large map, every layer at three zooms, killcam, REPLAYS) nor the run; one seed and one input give one fingerprint; a shot goes to the floor point or through the enemy under the pointer; teleport; selection in a crowd; the glyph behind a wall; walls fill the window at every zoom; every debug layer draws; a far enemy writes no name; the killcam stays in its frame; a run played in 3D plays back equal in every view; dragging a replay keeps its floor point; the map frames the visible floor.
- `presentation_tests.cpp`: a replay file opened with OPEN A FILE plays the same run in every view, and each view draws its own picture.
- After the review: the pointer at, above and beside the horizon, and the cost of one call (Dotio, and the first also in Demo); FRAME SCENE in every view at five window sizes; an enemy that appears, drawn, in the killcam and after a jump in a replay; and one test for each of the seven faults in the drawing that the reviewer found passing (list below).
- Four faults put in on purpose were each caught: walls only for the 2D rectangle, aiming through bodies at the floor behind them, the farthest body in front, and a far name held inside the window.

**The review's seven faults**, each put in on its own, in 2.5D and 3D; each now fails the test named here and no other of `scene_view_tests.cpp`:

| Fault | Test that catches it |
| --- | --- |
| Paths, trails, sensed cells and encounter lines not drawn | *paths, trails, sensed cells and encounter lines lie on the floor* |
| State names at the 2D place | *the state name of a Dotio enemy stands right above its drawn top* |
| The session draws the killcam in 2D | *end screen plays the killcam in the lab's view* |
| `render` draws the map's frame for 2D | *session frames on both maps the floor that its window shows* |
| The moment text ignores the view (in `render`, and in the function itself) | *a moment's text in Dotio makes room for the player* |
| Explain mode finds walls for the 2D view | *explain mode knows every wall on the floor of the window* |
| Rings of `draw_moments` drawn flat | *rings of a moment lie on the floor around their place* |

`render_world`, `draw_map`, `explain_screen` and the replay's `advance` and `render` now take the view without a default, so a call that forgets it does not compile. `render`, `map_content` and `moment_text_layout` keep theirs for the older 2D tests.

The new tests for the pointer and for FRAME SCENE were run against the old code too: each fails there.

**The three faults that step 1's tester found in i4sim** are not in Dotio, and tests hold each: a neighbour taken in a crowd, open floor beside or behind a wall taken for the wall, and a far label that jumps into the window.

**Frame time**, measured again after the review round: 666 enemies at 25 px per unit, 1280x800, release build, alternating runs, the best of five medians:

| | 2D, train | 2D, here | 2.5D | 3D |
| --- | --- | --- | --- | --- |
| Processor time of a frame, drawing commands left out | 5.5 ms | 5.6 ms | 3.1 ms | 2.2 ms |
| Processor time of the drawing thread, drawing in software | 18.4 ms | 17.9 ms | 16.8 ms | 18.4 ms |
| Whole frame, drawing in software | 29.6 ms | 29.4 ms | 33.1 ms | 34.6 ms |
| Draw calls for the solids (budget 16) | 0 | 0 | 2 | 2 |

The budget is met: a 3D frame may cost the processor 2 ms more than 2D, and it costs 3.4 ms less in Dotio's and Kinetra's own code, or 0.5 ms more when the software drawing on that thread counts too. The machine was quiet (load 0.42 at the start). None of these enemies was growing in. All 666 enemies stood inside the 2D window, far denser than in play. The numbers do **not** show what a graphics card needs: the whole frame holds the work a card would do, done here by the processor.

**Not measured or checked, for you to judge:**

- The frame time on a real graphics card, and 60 frames per second on a phone and in the browser. This machine draws in software. Please look at Dotio's frame time in 3D on your own machine once step 4 adds the switch.
- Windows and the web build are only built and tested by CI.
- In 3D the map's frame is wider than what you see near the bottom of the window, because it is a box around a trapezium.
- The view cannot be chosen in the game yet, so I judged the tilted pictures from still frames: play, a crowd, the maps, the killcam and REPLAYS. Nobody has played in 3D.

## Review notes

- Start with `drawing_runs` and `WorldDrawing` in `presentation.cpp`, then `Sight` in `picking.cpp`.
- `Sight` uses the engine's `time_of_impact`: the line of sight, seen from above, is a tiny body that moves from the height of a body's top to the floor. The body it meets highest is the one in front.
- #1330 met this branch in `replay_studio.cpp` (the includes) and `session.cpp` (`replay_advance` no longer polls for a file, and passes the view on). Both sides are kept.

### For the next worker

- A fingerprint test needs input that does not depend on the view (keys, the FIRE stick). A pointer aims at a point that differs by rounding per view.
- Step 4 swaps `pointed_at` for the engine's picking, `visible_floor` and `farthest_floor` for `floor_in_view`, both here and in Demo (Dotio's are copies of Demo's), and `scene_zoom` in `replay_studio.cpp` for `fitted`. The tests on the horizon and on FRAME SCENE must stay green. It also moves the marks that lie at a body's foot to the tops.
- A killcam in a test plays only when the round ran by itself: lower the player's health in its first frame, or let the player die.

Sessions: [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [tester](https://claude.ai/code/session_01PNJvEpycKjotDr148K1HVU) · [reviewer](https://claude.ai/code/session_01PNJvEnxq9hrcENmMHTHaT9) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq

Effort: 741.6k tokens written (≈ 1141 pages) · 137.4M read · $95.64 at 2026-12 prices, 12:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":741577,"read":137361065,"usd":95.64212884,"model":"opus","step_model":"opus","at":"2026-12-22T12:10:47Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
