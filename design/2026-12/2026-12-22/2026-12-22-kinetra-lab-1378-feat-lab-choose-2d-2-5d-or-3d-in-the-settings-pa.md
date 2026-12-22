# feat(lab): choose 2D, 2.5D or 3D in the settings panel, with overlays on top of the bodies

*Pull request [SMB-M87/Kinetra-Lab#1378](https://github.com/SMB-M87/Kinetra-Lab/pull/1378), merged 2026-12-22 from `feat/481-switch`.*

## Problem

i4sim, Demo and Dotio can draw their world in 2D, 2.5D and 3D since steps 1 to 3, but nobody could choose a view. The engine lacked functions for overlays on tops, for pointing and for fitting, so each lab carried its own stand-ins. This step adds the switch and puts the engine's functions in their place.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the switch is | VIEW is the first row of the settings panel, with 2D, 2.5D and 3D beside each other; TAB goes to the next one | Option A of the sketches |
| Which labs have it | A lab passes the row to `settings_rows`. i4sim, Demo and Dotio do; Reversi and Evo pass nothing | A lab without views keeps its panel exactly |
| What is saved | `"views": {"<lab>": "3D"}` in `settings.json`, by the name the row shows | Per lab. A missing, unknown or damaged entry reads as 2D and leaves the other settings alone |
| Panel keys in i4sim | With the settings panel open, the arrow keys go to the panel | i4sim kept them for its camera, so its panel never worked by arrow keys |
| Dotio's aim | Over open floor at the height of the bodies, over a body at the place the pointer meets it; teleport stays on the floor | What is under the pointer is what is hit |
| Overlays | Marks, arrows, rings and shapes of a body lie on its top; routes, trails, zones and grids stay on the floor; i4sim's wall lines run along the tops of its blocks | The plan's table of heights |
| i4sim's fit | F, FRAME SCENE, the first picture and COMPARE fit the floor and its tallest solid in the view that is chosen. While the view tips over, that is the view it ends in. Changing the view alone does not fit again | The place you look at stays |
| TAB on Dotio's end screen | Changes the view there too, as in play and in WATCH. Only the view switch gets the key, so no other key starts to act there | The killcam plays there in the lab's view |
| Zoom in REPLAYS while the view tips over | FRAME SCENE fits the view that the switch ends in. The lower limit of the zoom is the lower of that fit and the fit in the view that is on | A target may jump ahead, a limit may not: a framed picture zooms along in small steps |
| Barriers in explain mode | Each standing barrier has the card of its closed aisle, in 2.5D and 3D. 2D keeps its one card per aisle | A click on a barrier selects that aisle too |
| Edge smoothing | On, as the engine sets it | Exact-pixel tests in a tilted view must allow for it, see *Verification* |

Seen by the user: https://claude.ai/artifact/LfYWseLmUxo51YCqBbExCL on 2026-12-22

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| VIEW by mouse, finger and arrow keys, on a desktop and on a phone both ways | `kinetra_menu`: *VIEW is the first row of a lab with views…* | dev |
| TAB during play keeps the fingerprint, the tick count and the camera's place | `kinetra_menu`: *TAB during play…* | dev |
| Saved per lab, older or damaged file is 2D | `kinetra_lab_saved_settings`, `kinetra_lab_guide` | dev |
| The run is the same in each view and when the view is switched during play | *one seed and one input give one run…* of each lab, `kinetra_menu`: *TAB during play…* | graphics, dev |
| Tips over in 0.4 s without a jump; calm mode jumps | `kinetra_lab_guide` | dev |
| A framed replay zooms in small steps, between every two views and on five windows | `kinetra_dotio_replay_studio`: *a framed replay zooms in small steps…* | dev |
| Demo shows every body from the first frame of a new view, in calm mode too | `kinetra_demo_graphics`: *while the view tips over…* | graphics |
| Both barriers of a closed aisle have their card, and the aisle's chip keeps clear of them | `kinetra_i4sim_explain`: *explain mode explains both standing barriers…*; `kinetra_i4sim_controller`: *the box beside which…* | dev |
| The pointer above the horizon keeps pointing ahead | `kinetra_i4sim_controller`, `kinetra_demo_graphics` | dev, graphics |
| A fit pressed right after TAB: F, the first picture, start and end of COMPARE; FRAME SCENE in REPLAYS | `kinetra_i4sim_explain`, `kinetra_lab_guide`; the graphics tests of i4sim and Dotio | dev, graphics |
| TAB on Dotio's end screen goes one view on and is saved; the ended run, the card's keys, WATCH and the seed entry work as before | `kinetra_dotio_graphics`: *TAB on Dotio's end screen…*, *TAB while a seed is typed…* | graphics |
| Eye inside a producer; barrier as a solid; fit in every view | `kinetra_i4sim_controller` | dev |
| Marks on tops, wall lines on tops, a shot at an enemy's drawn top | the three labs' presentation tests | graphics |

## What and why

Part of #481, step 4 of the plan in #1335; base `integration/481-views`.

- **Engine:** records Kinetra e02f8fe1 (on Kinetra `main`, the commit that Evo's train records too) in a commit of its own. It contains 795686ed, which this step recorded first. Of what changed between the two, Lab uses only the end screen, which gained a table that no lab shows yet.
- **Switch:** VIEW in the settings panel and TAB, saved per lab, first start 2D. In Dotio, TAB also works on the end screen and in WATCH.
- **From stand-ins to the engine:** pointing (`SolidPicker`), `floor_in_view`, i4sim's fit (`fitted`), overlays (`raised`), barriers (`solids().line`), explain mode on solids.
- **Kept from step 3:** `scene_zoom` of REPLAYS still repeats `screen_bounds`. `fitted` also moves the camera off the center, and REPLAYS keeps the player there.

## Release video

- **Title card:** One world, three views
- **Plain narration:** Dotio, seed 42, LEGENDARY: press TAB twice during a fight. The world tips over to 2.5D and then to 3D while the fight goes on. Then the settings panel with VIEW.
- **Programmer narration:** The same run in each view: the view is only the camera, so one seed and one input give one fingerprint. i4sim, blueprint 3840x2400: close an aisle and press TAB; the barriers stand up.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

The train at 2e639045 (steps 1 to 3) with Kinetra e02f8fe1. A step's CI builds nothing, so this local run on Linux is the build evidence.

**On the pushed head 5ca2ff8e**, after the review round. It changes i4sim, Demo and Dotio only: no shared file, no other lab and no pointer.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, then `ctest --preset dev-fast -j2 -R '^kinetra_(i4sim\|dotio\|demo\|lab\|launcher\|menu\|skatepark\|capture)'` | 1733 of 1733 pass, no warnings. No fingerprint or golden test was edited |
| `cmake --build --preset graphics`, then `ctest --preset graphics -L graphics -j2` | 410 of 410 pass |
| `ctest --preset dev -L "soak\|slow" -j2 -R '^kinetra_(i4sim\|dotio\|demo\|lab\|launcher\|menu)'` | 17 of 17 pass |
| The same 2D pictures, picks and fingerprints of i4sim, Demo and Dotio against the old code as below | All equal, pixel for pixel |
| `python3 tools/tidy/tidy_changed.py --base origin/integration/481-views --jobs 2`; clang-format on the changed files | 44 runs clean; clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py --root .`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` for the five labs | Clean; the mathematics allowlist did not grow (71 lines) |

**On b2dece19**, the head before it. Evo, Reversi, the benchmarks, the engine's suites and the launcher's pictures were not run again.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` (everything, Evo and Reversi included), then `ctest --preset dev-fast -j4` | 2619 of 2619 pass, no warnings. No fingerprint or golden test was edited |
| `cmake --build --preset graphics`, then `ctest --preset graphics -L graphics -j4` | 409 of 409 pass |
| `ctest --preset dev -L "soak\|slow" -j4` | 23 of 23 pass |
| The engine's suites that `verify_impact.py` names for the moved pointer, in `external/Kinetra`: preset `dev`, and `ctest --preset graphics -L graphics -R '^kinetra_(engine\|scene)_graphics:'` | 1430 of 1430 and 248 of 248 pass |
| 2D against the old code (6dbdda3c: step 3 before its review round, Kinetra e5a28db), at 1280x800 and 390x844, Dotio also at 1000x420: i4sim 748 pictures of every blueprint, Demo 984, Dotio 1305 (play, every layer, zooms, drags, COMPARE, killcam, REPLAYS); with i4sim's picks and the fingerprints | All equal, pixel for pixel. The newer engine changes no 2D pixel either |
| Every lab through the launcher in 2D at 1280, 390 and 844 wide, with the settings panel closed and open, against the same old code | Only the open panels of i4sim, Demo and Dotio differ: the VIEW row. Reversi's and Evo's panels are identical. Demo at 1280 drops ticks while it loads, so its pictures there are equal only for the same ticks |
| `python3 tools/tidy/tidy_changed.py --base origin/integration/481-views --jobs 4`; clang-format on the changed files | 38 runs clean; clean |
| `check_docs.py`, `check_copies.py`, `check_comments.py --root .`, `check_logic_io.py`, `check_math.py`, `make_cards.py --check` for the five labs | Clean; the mathematics allowlist did not grow (71 lines, unchanged) |
| Looked at: the panel on a desktop and on a phone both ways; barriers, wall lines and the fit in i4sim | They read well, and the panel fits |

**Edge smoothing and exact pixels.** Of the existing tests, one failed because of it: *Dotio's walls fill the window* (below).

**Frame time.** Measured on 2167c582 with Kinetra 795686ed. Not measured again: what came after touches no drawing in play. Release build, 1280x800, old (6dbdda3c) and new alternating, the best of five medians, nothing else running. Dotio: 666 enemies at 25 pixels per unit, the widest zoom of play. i4sim: 8640x4800, 106 movers, default layers, old and new with the same camera. Demo: `terrain` with 300 agents, 748 bodies, at 17 pixels per unit.

| Milliseconds, old → new | 2D | 2.5D | 3D | 3D, new, smoothing off |
| --- | --- | --- | --- | --- |
| Dotio, processor time without the drawing commands | 5.4 → 5.2 | 3.3 → 3.8 | 2.2 → 2.6 | 2.1 |
| i4sim, same | 0.51 → 0.49 | 0.33 → 0.59 | 0.34 → 0.60 | 0.34 |
| Demo, same | 0.23 → 0.25 | 0.16 → 0.59 | 0.16 → 0.63 | 0.17 |
| Dotio, whole frame drawn in software | 27.5 → 27.7 | 28.7 → 59.9 | 32.0 → 63.4 | 33.7 |
| i4sim, same | 12.1 → 12.1 | 12.1 → 25.0 | 12.9 → 25.8 | 13.5 |
| Demo, same | 2.2 → 2.4 | 3.2 → 18.9 | 3.9 → 20.8 | 3.8 |

- **Budget met:** on the processor a 3D frame of Dotio costs 2.6 ms less than 2D (2 ms more is allowed); i4sim costs 0.1 ms more and Demo 0.4 ms more. The solids take 2 draw calls in each lab (budget 16).
- **Smooth edges are the difference.** They cost 0.2 to 0.6 ms on the processor, and 12 to 30 ms per frame when the processor also does the drawing. With `smooth_edges(false)` a whole frame is within 10 % of the old code. That cost is the engine's, and so is the choice to keep it.
- With every debug layer on, i4sim takes 40.1 ms in 3D (was 16.6) and 15.4 ms in 2D.
- **What each lab draws as solids:** Dotio boxes, circles and lines; i4sim boxes, circles and lines; Demo circles, boxes, lines and polygons (184 of the 307 bodies at the start of `terrain`; none in `fleet`). No lab uses `solids().mesh`.
- **What these numbers do not show:** this container has no graphics card. The whole-frame times hold work that a card does, so they say nothing about frames per second on a real one.

**Not measured or checked, for you to judge**

- Frame time in 2.5D and 3D on a real graphics card, on a phone and in the browser, above all with smooth edges: Dotio in a full fight, Demo's `terrain`, i4sim's 8640x4800.
- Changing the view does not fit the floor again: in i4sim, press F after TAB to fit. This keeps the place you look at.
- How the barriers, the wall lines and the selection marks on tops look in play. I saw still frames only.
- Outside the window the engine finds no solid, so a drag that leaves the window points at the floor.
- A controller cannot open the settings panel yet; that is SMB-M87/Kinetra#750.
- Windows and the web build: the train's CI builds them on its way to `main`.

## Review notes

### Seven tests of steps 1 to 3 with a new premise

Each one guards what it guarded. Only the premise changed, each in a commit of its own, and each was seen to fail with the code it guards broken once.

| Test | Old premise | New premise | Why | Seen to fail with |
| --- | --- | --- | --- | --- |
| Dotio: *a Dotio shot over open floor goes to the point at body height…* (was *…to the floor point…*) | Aims at the pixel of a floor point | Aims at the pixel of that place at body height; the same angle of 0.02 | The plan, step 4: "Dotio's aim to that height" | The aim put back on the floor: 84 checks fail |
| Dotio: *Dotio's walls fill the window to its edges…* | A wall's pixel has its exact colour, looked at in the middle half of each wall | Smoothing off in this test; looks at 95 % of each wall's width | The engine now blends pixels at an edge in 2.5D and 3D (132 and 86 of them at 2.5 pixels per unit). The old test missed a gap at a wall's rim; this one finds it | Walls a tenth narrower: 22 checks; the last columns not drawn: 22 checks |
| Dotio: *Dotio points at the walls and enemies it shows after the maze moved…* | Every place is pointed at, also 32 pixels left of the window | Outside the window it expects no enemy and the floor point; at most two places may lie there | The engine's `SolidPicker::nearest` finds nothing outside the window | Walls looked up one column off: 26 checks |
| Dotio: *Dotio's explain mode explains what stands under the pointer, and no floor it covers…* (was *…the floor under the pointer…*) | Free floor has no card, also where a wall is drawn in front of it | Free floor is taken where nothing stands in front; new: a pixel on a side that covers free floor shows a card | The plan: explain mode on solids | Walls explained without their height: 4 checks |
| Dotio: *Dotio's rings of a moment lie at the tops of the bodies…* (was *…on the floor…*) | A ring lies at height 0 | A ring lies at the height of an enemy or the player | The plan: overlays to the tops of the bodies; step 3's note asked for it | Rings put back on the floor: 12 checks |
| i4sim: *in COMPARE a click on a mover's drawn top selects it…* | The half starts from the flat fit | The half starts from the engine's fit in the view that is on; the limit stays 3 pixels | The plan: "i4sim's fit to the engine's functions" | Drags always in half A, and clicks not moved into a half |
| i4sim: *a drag in COMPARE follows its own half…* | As above | As above | As above | As above |

### Other existing tests that changed

- The mirrors of the settings panel in the labs' and the launcher's tests pass the VIEW row, because the rows below it moved down.
- Three limits on the height of a panel grew by the new row: Dotio's from 420 to 440, and the launcher's from 333/333/430 to 333/343/443 and from 300/361/461 to 315/379/479. Each still lies inside its window.
- The list of saved settings names the views.
- `tools/capture` finds the panel's rows by the same mirror, so `stage.cpp` and `tour.cpp` count the VIEW row. No capture is registered or taken anew.

### The tester's findings

| Finding | What was done |
| --- | --- |
| 1. F pressed while the view tips over fits a view on the way | Fixed in 6fdca5cf. The first picture, FRAME SCENE and the start and end of COMPARE had the same fault and are fixed with it. So had FRAME SCENE in Dotio's REPLAYS: 467bb84b. The tester's test passes unchanged; with the old call back, it and the three new tests fail |
| 2. TAB does nothing on Dotio's end screen | It changes the view there now: b2dece19. Without the call, both new tests fail |

Seen on the way and left as it is: M on Dotio's end screen opens the large map behind the card. It does so on `main` too: #1384.

### The review's findings

| Finding | What was done |
| --- | --- |
| 1. TAB from a framed 3D replay makes the zoom jump | Fixed in fa321962. Between every two views the zoom now changes by at most 3 % per frame; the new test fails 13 times on the old code |
| 2. A standing barrier has no card | Fixed in 35605b3c. On the old code 194 of the test's pixels on a barrier show another card or none. The same rule found one more place: a closed aisle's chip could cover the top of the far barrier, fixed in 5ca2ff8e |
| Nit: Demo draws with the view of the frame before | Fixed in c5971db8, not with a margin: at 17 pixels per unit the strip needs 6 to 8 units, and in calm mode the whole new floor was missing for one frame |
| Nit: the margin of 1.1 units that hid a screen shake | Left out. In 3D it would take about 3 units at the zoom of play, and 2D shows the same strip of at most 8 pixels while the picture shakes |
| Nit: "not Evo" counts Reversi in `tools/capture` | Left as it is. `Stage::settings_point` answers for Reversi before that line. `Tour` cannot mirror Reversi's panel at all, which has rows of its own, so another flag would not make it right |
| Nit: issues | #1384 for M on the end screen, SMB-M87/Kinetra#750 for the controller |

One case is left: TAB to 3D, FRAME SCENE while the view still tips over, and TAB again within the same 0.4 s. That can change the zoom by about 25 % in one frame, in any window (19 % when the window has the size of the replay). The reviewer agreed to leave it.

### Where to start

`GuideMemory::follow_chosen_view` in `labs/shared/include/kinetra_lab/guide.h` for the switch, then `picking.cpp` of each lab.

### For the next worker

- Evo needs `follow_chosen_view`, a `view_row` passed to `settings_rows`, a card `evo.settings.view` and its TAB key freed.
- `settings.h` must not call `view_row`: `kinetra_lab_tests` links no runtime library.
- `runtime.raised` throws outside a scene, in 2D too: open a flat scene around marks.
- Gather solids for `SolidPicker` only for a pixel inside the window. Far beside it one pick took 114 ms.
- An exact-pixel test in a tilted view needs `runtime.renderer().smooth_edges(false)`.
- When a value starts to come from the end of a transition, check every use of it: a target may jump ahead, a limit may not.
- When something flat becomes a solid, give it its height everywhere it is pointed at: clicking, explain mode and the box of its chip.

Sessions: https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq, tester https://claude.ai/code/session_01PNJvEku2PRAFYiiGgyksKY

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq

Effort: 943.4k tokens written (≈ 1451 pages) · 184.4M read · $139.43 at 2026-12 prices, 17:14 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":943353,"read":184439178,"usd":139.42736266,"model":"opus","step_model":"opus","at":"2026-12-22T17:14:26Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
