# feat(evo): draw Evo's world in 2D, 2.5D and 3D

*Pull request [SMB-M87/Kinetra-Lab#1508](https://github.com/SMB-M87/Kinetra-Lab/pull/1508), merged 2026-12-23 from `feat/481-evo-drawing`.*

## Decisions

The plan and its decisions are in #1335, *Step 5: draw everything of Evo in every view*. These are the choices the plan left open, or that the code changed.

| Decision | Choice | Why |
| --- | --- | --- |
| An unchanged 2D | 2D keeps its order of calls. The tilted views draw floor, solids and marks one after the other (`drawing_runs`) | In 2D the order of the calls decides what covers what |
| Walls, gate and rocks | 0.5, 0.52 and 0.2 of a rock's radius. The plan started at 0.7, 0.72 and 0.3 | Measured in the maze, the rift and the open world: at the plan's numbers up to 0.47 % of the creatures' tops were hidden, and now and then a whole body. At 0.5 the maze hides none, at 0.2 rocks hide at most 0.06 %, and no wall or rock hides a body whole (measured before the last changes of a creature's layers, at most 0.008 of its radius). Buildings can, see *For the user to judge* |
| A creature | Rim to 0.504 of its radius, body 0.848, a hunter's dark core 0.924, its mark 0.97, the fire spark 1, the eye from 0.84 to 1.108. Each creature a little different: 16 steps of 0.004, the lowest at 0.001 | With an eye from the floor up it looked like a white pole; the spark was hidden inside the body |
| Equal tops | No two kinds of things are equally high: at least 0.01 apart. A creature of the first size is in every layer at least 0.001 from every thing and from every other layer of another creature. *Review notes* names the pairs that can still meet | Equal tops that overlap speckle. Measured with the software renderer: at 0.001 apart nothing speckles from 5 pixels per unit up, and at 2.7 at most 24 pixels of a whole window do |
| What 2D moves north on the screen (roof, smoke, beam, carried goods) | Stands straight above its place in the tilted views; the kiln's mouth stays in front | That is what the shift in 2D means |
| Ground nobody revealed | `TerrainLook` generates the same tiles in a cache of its own | `World::explore` keeps today's rectangle, so the run is the same in every view |
| One list for drawing and clicking | `camp_parts`, `ground_solids` and `creature_shape` in `evo/picking.h`, with every size once | Step 6 clicks what is drawn |

## What and why

Part of #481

Evo can now draw everything in 2D, 2.5D and 3D. **A player sees nothing new yet:** the view is one value in the session, 2D by default, there is no VIEW row, and TAB does what it did. The switch and the pointing come in step 6.

- **The world's drawing moved** to `world_drawing.cpp` in a commit that changes nothing else (ec0f89e4).
- **Three lists:** floor, solids, and marks that lie at a creature's top and stay visible over solids. Names are written after the scene, at the projected top.
- **Heights** (`evo/picking.h`, no window needed): rocks, walls, gate, food, loose pieces, huts, kiln, smoke, mine, engine, cart and the layers of a creature.
- **Ground beyond the 2D window** is drawn in the tilted views from the first picture on.
- **Overlays, layers, the brain panel's attention line and the hand's ring** follow the view.

**Until step 6:** clicking, explain mode, the rows and clicks of the overlay legend, and the map's frame still use the 2D rectangle.

**For the user to judge**, on stills in 2D, 2.5D and 3D that come with the report of the whole train:

- Creatures read as low turtles with an eye and a spark, down to the zoom of a whole village. At the widest zoom they are dots with an eye, as in 2D.
- The rings around a creature lie at its top, so they sit a little above its feet. Is that clear enough next to a hut?
- Huts are taller than creatures, so a creature right behind a hut is partly hidden. Walls and rocks hide almost nobody.
- **A creature inside a hut or a kiln can be hidden whole.** Buildings do not block creatures, and one that flees from a hunter goes to the middle of a hut. In a SETTLERS village (seed 7, 700 s, a look every 4 s, 36 points per body) the tester saw nothing of the creature in 32 of 8036 looks in 2.5D and in 40 in 3D. 2D draws it on top of the hut. Is that all right, as a creature that shelters?
- In 3D you see walls, rocks and camps on ground your creatures have not revealed, as the plan accepts. The map does not show them.
- The kiln's smoke can cover the stock behind it.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

Head bd62634b, on `main` 1525eb18 with Kinetra 5ca6725a, all on Linux. Rows marked (final) ran on this head. Rows marked (f2662f47) ran one commit earlier: after it only a variable in `scene_view_tests.cpp` was renamed, and on the final head the `dev` and `asan` builds of these suites rebuilt only the commit stamp of `kinetra_bench`. The others ran before the tester's findings, on e415ea8b or, for the long suites, on 975ad6a7 (`main` 9638b62d), and not again.

| Check | Result |
| --- | --- |
| 2D against `main` 9638b62d (f2662f47): 28 worlds at 1280x800 and 390x844, among them the launcher's four, village, industry, river, maze, rift, hunters, day and night, LAB with each SEE layer, debug layers, overlays; 5112 pictures without and 5112 with the GIF button | All equal, pixel for pixel |
| The tester's comparison, now part of ours (f2662f47): 10 worlds, both windows, with and without smooth edges; 3200 pictures. On 308046d0 picture 680 on the phone differed in 1 pixel | All equal |
| The triangles that touch the window, in order, in 1600 of the tester's and 5112 of our pictures (f2662f47) | The same as on `main` |
| `ctest --preset dev -R '(^kinetra_evo\|^kinetra_bench_standard:evo)'`: Evo's logic, explain, control, record and bench cases, slow ones included (f2662f47) | 923 of 923 pass, no warnings |
| `ctest --preset graphics -L graphics`: Evo's drawn suite, its smoke tests and the launcher's cases that drive a lab (final) | 94 of 94 pass, no warnings |
| `ctest --preset asan -LE 'soak\|release-shot' -R '^kinetra_evo'` (f2662f47) | 746 of 746 pass |
| Clang 18, `ci` preset: Evo with its logic, drawn, explain and control tests (final) | Builds without a warning |
| `tidy_changed.py` (11 runs), clang-format, `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py`, `check_docs.py`, `make_cards.py --check` for Evo, `check_test_input.py` on CI's folders, the tests of `tools/verify` (38, 1 skips itself) (final) | Clean |
| `python3 -B -m unittest discover -s tools/capture/tests` (final): Evo compiles with both film patches | 31 pass, 2 skip themselves (they need a built Evo in `KINETRA_EVO`) |
| `ctest --preset dev-fast`, every lab (975ad6a7) | 3159 of 3159 pass, no warnings |
| `ctest --preset graphics -L graphics`, every lab and the launcher (975ad6a7) | 504 of 504 pass, no warnings |
| `kinetra_evo_explain_tests` with the sanitizers, which no preset builds (975ad6a7) | 174 of 176 pass. The 2 failures are in `main`'s own tests, see *Review notes* |

New tests:

- `scene_view_tests.cpp` (drawn): a visit to the other views changes neither 2D nor the run; one seed and one input give one fingerprint, stored text, number of tiles and camera in every view, also in an open world with `flow`; every layer and overlay that 2D shows is seen in 2.5D and 3D, and every world draws on the way between views; each solid shows its own color at the top that picking gives (not the gate, the tool stones, the metal in a pile, the flame's core, the posts and the engine's wheel and hub: step 6 adds the gate and the tool stones); each layer of a creature; a rock on ground nobody saw is there from the first picture; nothing is missing for one frame while the view changes, also in calm mode; the ring lies at the top and over a wall; names stand above the drawn top; no VIEW row, and TAB leaves the view alone.
- `picking_tests.cpp` and `open_terrain_tests.cpp` (no window): heights, buildings, no equal tops where different things overlap, no equal tops between any two kinds of things or between a creature's layers and anything else, the visible floor, the picker finds what is drawn, ground nobody revealed, the eye stands above the tallest solid at the closest zoom.
- `scene_view_tests.cpp`, after the tester: in 2D a rock or a piece of food that ends just beyond the window's edge still softens the edge's pixels.
- `presentation_tests.cpp`: the hand's ring lies on the floor around the pointer in every view.
- The tester's five, unchanged: see the [tester's comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1508#issuecomment-7975716357).
- Eleven faults put in on purpose were each caught: no ground beyond the revealed, the 2D window in a tilted view, food and rocks at another height, parts without their base, the ring on the floor, no marks, the spark or the eye inside the body, no overlays when tilted, names at the floor, and one empty frame when the view changes. Two of them (overlays, names) slipped through the first version of the tests, which were then made sharper.

**Frame time**, measured on 1f6fa024 (since then heights changed by at most 0.02, and 2D draws the discs within 2 pixels of the window again, as `main` does), release build, no vsync, 2D, 2.5D and 3D in turn, the best of five medians, widest zoom, camera on the middle of the creatures. Processor time of a frame in ms, with the drawing commands left out:

| | 2D | 2.5D | 3D |
| --- | --- | --- | --- |
| ONE LINE after 600 s, 1280x800, smooth edges | 0.81 | 0.70 | 0.67 |
| The same with all layers | 1.22 | 1.16 | 1.27 |
| Stored open world with 320 creatures, 1280x800, smooth edges | 3.58 | 1.20 | 1.36 |
| The same with all layers | 6.03 | 4.19 | 4.81 |
| ONE LINE, 390x844, all layers | 1.22 | 1.27 | 1.41 |
| 320 creatures, 390x844, all layers | 5.81 | 4.86 | 5.55 |
| The same without smooth edges | 5.89 | 3.94 | 4.52 |
| Draw calls for the solids (budget 16) | 0 | 2 | 2 |

The budget holds: at most 0.19 ms more than 2D (allowed: 2 ms), and 2 draw calls, in all 16 cases. The whole frame drawn in software takes longer in the tilted views: 88.5 ms against 33.0 ms in the heaviest case with smooth edges, 45.5 ms against 34.0 ms without. That is work a graphics card would do, so it says nothing certain about one.

**Not run:**

- A real graphics card, a phone and a browser. Smooth edges cost the software drawing most, so look there first once step 6 adds the switch.
- Windows and the web build. CI builds them on the way to `main`.

## Review notes

**The tester's findings, and what was done** ([comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1508#issuecomment-7975716357)):

1. **Food and a pile were equally high.** Fixed in f2662f47, for the whole class. Comparing every pair showed five more: flame and a kiln's mouth, hearth and a cart's wheel, a hut and a mine's posts, a shaft and an engine, a wall and the fire's core. All differ by at least 0.01 now.
2. **Creatures whose number is a multiple of 16.** Fixed in the same commit. Layers of two creatures met as well: the body of number 10 was exactly as high as the dark core of number 16. Now every layer of the 16 steps is at least 0.001 from every thing and from every other layer. A body drifted to the smallest or the largest size, not stretched, stays at least 0.0004 from every thing, which is enough from 8.5 pixels per unit up. A new test holds all of this, and fails on the old heights.
3. **A creature in a hut or a kiln can be hidden whole.** True, and not measured before. The description says so now, under *For the user to judge*. The look is unchanged.
4. **One pixel of 2D.** Fixed in 6c31c68c. A disc's soft edge reaches a little beyond its radius, so `main` draws every disc within 2 pixels of the window. The new list of solids left out food and rocks that ended just beyond the edge. Here that was one piece of food at the left edge. After the fix the triangles that touch the window are the same as on `main`, in the same order, in all compared pictures.

**Tops that can still meet:**

- *The same layer of two creatures of one size whose numbers differ by a multiple of 16.* Creatures push each other apart, so only what sticks out can overlap: a hunter's rim, a tail, a load.
- *A creature with a drifted size (`--body-drift`, off by default).* Its layers are parts of its size, so some sizes come out as high as a thing or another creature's layer. Of 200,000 random bodies of any size and length, 4 % had a layer within 0.0001 of the top of some kind of thing, which is the least that keeps two tops apart at a village's zoom (44). It shows only while the creature stands on just that thing.
- *A rock and anything else.* A rock's height follows its random radius, so an equal top is as rare. Food and camps are not placed on rocks, and rocks stop creatures.
- *The wood, stone and metal of a pile, and two puffs of smoke.* The three rows of a pile do not overlap, and all smoke has one color.


- **A changed test, on purpose:** the case about a creature's layers in `picking_tests.cpp` came with this branch's first part and never reached `main`. It held that every layer starts at the floor and that the spark lies below the body's top. The first made the eye a pole and the second hid the spark, so it now holds that the eye starts between rim and body top, and that the spark lies above the mark and below the eye. No test of `main` was changed.
- `tools/verify/impact.md`: a change to `evo/picking.*`, `test_worlds.h` or the shared `scene_views.h` now also selects Evo's drawn suite.
- **Not changed:** `statistics.cpp:502` still reads `kinetra::lerp({low, 0}, {high, 0}, share).x`. The Kinetra commit that `main` records (5ca6725a) has `lerp` for `Vec2` and `Vec3`, not for a float.
- **Found in `main`, not fixed here (#1509):** two cases of `explain_tests.cpp` read a dead object: *the open world's map sits under the top bar* and *the overlays' legend keeps the height of its title*. They give `ui::Frame` a temporary `default_theme()`, and the frame keeps a reference to it (stack-use-after-scope). The product is not involved. CI does not see it, because its `asan` preset has no explain suite.
- **For Kinetra (SMB-M87/Kinetra#843):** Demo, Dotio and Evo each cap the visible floor at 1000 units with the same lines. One function in the engine would do.

**For the next worker (step 6):**

- `visible_floor(eye, tallest_solid(settings))` is the area of a picture. `press_overlay_legend`, the legend rows in `session.cpp` and in explain mode, and the map's frame still take `camera_view(camera)`; with a coarser cell in a wider view they would disagree with the picture.
- `stand(picker, …)` takes a `GroundSolid`, a `CampPart` and a `CreatureShape`: fill one picker from the three lists. The order of the lists is the index `nearest` returns.
- `line_name_box` and `first_child_text` take a `SceneCamera`; explain mode passes a flat one.
- Keep `explore(camera_view(camera))` and the camera's fit as they are, or runs differ per view.
- `scene_view_tests.cpp` holds that there is no VIEW row and that TAB leaves the view alone. That case goes when the switch comes.

Sessions: [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [tester](https://claude.ai/code/session_01PNJvEnW5orj9C5hj8bdmvf) · [reviewer](https://claude.ai/code/session_01PNJvEmWQsXY1rWYTpsGQdd) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq

Effort: 1559.8k tokens written (≈ 2400 pages) · 311.0M read · $221.72 at 2026-12 prices, 03:17 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":1559816,"read":311004834,"usd":221.7152524,"model":"opus","step_model":"opus","at":"2026-12-23T03:17:59Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
