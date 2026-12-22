# feat(i4sim): draw, click and drag the factory in 2D, 2.5D and 3D

*Pull request [SMB-M87/Kinetra-Lab#1341](https://github.com/SMB-M87/Kinetra-Lab/pull/1341), merged 2026-12-22 from `feat/481-i4sim`.*

## Decisions

The plan and its decisions are in #1335, *Step 1: i4sim in every view*. These are the choices the plan left open.

| Decision | Choice | Why |
| --- | --- | --- |
| Three runs and an unchanged 2D | One set of drawing functions, told which runs to draw: floor, solids, over. The tilted views draw the runs one after the other; 2D draws all three in one pass, in the old order | In 2D the order of the calls decides what covers what, so three passes there change pixels where movers touch |
| A producer's place | It stands on its blocked cell: from 0.2 to 0.4 of a cell | Its sides lie exactly on the cell's sides. From the floor up, the two flickered through each other in 3D |
| A mover that is held or touching another | The smallest height more that the engine can tell apart | A red and a grey top at one height would speckle |
| Which one a click means | The first solid that the line of sight through the pointer meets. A producer's own block counts as the producer. In 2D the old order | You point at what you see |
| A click just beside a small body | Still that body, if it is drawn smaller than a finger (or 12 pixels for the mouse). Larger bodies must be hit | As in 2D; a large body's surroundings are open floor |
| How the line of sight is followed | With functions the engine has: `ray`, `ground`, `sweep_circle` over the floor, `lerp` for the height. The highest meeting point is the nearest one | No formula of its own in Lab. Kinetra's "nearest solid under a pixel" replaces it in step 4 |
| The chip of a body behind the eye | It waits at the bottom edge, at the side where 2D would show the body | In 3D such a body has no place on the screen |
| A click on a blocked cell or a producer meant for the floor | That cell, not the floor hidden behind it. So a shift-click there is refused, as in 2D | The floor point under the pointer lies behind the block |
| Drag | The floor point under the pointer stays under it. 2D keeps the old formula | Rounding in the new one would move a line by a pixel |
| A drag in COMPARE that leaves its half (3D) | It is measured in the half where it began, and the pointer counts no higher than that half's top. A drag that began between the halves is measured in the half under the pointer. 2D and 2.5D did this right already | Above the top the floor runs off to the horizon: 120 pixels too far would throw the factory out of sight |

## What and why

Part of #481

i4sim can now draw its factory in 2D, 2.5D and 3D, and clicking, tapping, dragging and COMPARE work in all three. **A player sees nothing new yet:** the view is one value in the session, 2D by default, and the switch comes in step 4.

- **Drawing** (`world_view.cpp`): movers, producers, products and blocked cells are solids with the heights of the plan. Floor, grid, heat map, routes, zones and closed aisles stay flat. Names, the encounter time and the chips are drawn outside the scene, at the tops of the bodies.
- **Pointing** (`control/picking.h`, new): the heights, the box of a body on the screen, which solid is seen under a pixel, what a click picks and which floor a pointer means. Drawing and pointing read the same heights.
- **Shared** (`guide.h`): `GuideMemory` holds the view and `Guide::frame` takes a `SceneCamera`. The form with a `Camera2D` stays for the labs that follow.

**Until step 4**, as the plan says: overlays on a body (selection dot, rings, arrows, rush frame) lie at its foot instead of on its top; walls and overlays are drawn over the solids, so a wall line crosses a producer in front of it; the barriers of a closed aisle are flat; explain mode answers for the floor under the pointer; the fit is i4sim's own, so in 3D the two nearest corners of a wide floor fall just outside the window.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`)

On 9346c87b (Kinetra 6725dc6b), unless the row says otherwise.

| Check | Result |
| --- | --- |
| The tester's three failing tests | Failed before the fix with the tester's numbers, pass after it |
| 2D after the review rounds against 754c36a6: 1292 pictures made the same way, and the 2D picking of every third pixel | All equal |
| 2D after the fix (754c36a6) against b640170f: 748 pictures (every blueprint and showcase, 2 window sizes, 3 zooms, 3 sets of layers; sessions with clicks, taps, shift-clicks, right clicks, a drag, COMPARE) | All equal |
| 2D picking after the fix (754c36a6) against b640170f: what every third pixel picks, the floor it means and the place of every chip | All equal |
| 2D against the code before this branch, on the first version of this pull request: 2122 stills | All equal, byte for byte. The drawing code has not changed since |
| One seed and one input in 2D, 2.5D and 3D | One fingerprint |
| `graphics` tests that `verify_impact.py` names (i4sim, its smoke test, the shared guide) | 82 of 82 pass |
| `dev` tests that `verify_impact.py` names | 767 of 767 pass |
| clang-format, `tidy_changed.py`, `check_math.py` (allowlist unchanged), `check_logic_io.py`, `check_comments.py`, `check_copies.py` | Clean |
| `check_docs.py` | Clean for this checkout; it skipped the wiki links |
| The whole `graphics` preset builds, on the first version | No warnings |
| Looked at a running floor in 2D, 2.5D and 3D at 1280x800 and 390x844, on the first version | Heights and colours read well. On the phone the names cover much of the floor, in 2D as well |

New tests:

- `picking_tests.cpp` (no window, all three views): a click and a tap on the top of every mover and producer selects it; a producer wins over what it hides; a click on the floor, on a blocked cell and a shift-click mean the right floor; a drag keeps the floor under the pointer; one seed and one input give one fingerprint in every view. Taking out the nearest-first rule of the line of sight, the blocked-cell rule or the new drag formula each makes a test fail.
- `scene_view_tests.cpp` (drawn, 2.5D and 3D, and 2D where it applies): the pixel at the top of every body has its colour and a click there picks it; a producer hides what stands behind it; every debug layer draws; a visit to 2.5D and 3D changes neither the 2D picture nor the run; COMPARE stays inside its halves and both halves show the same picture.

- From the tester: five tests on clicks over the whole window, shift-clicks, the chip far below the window, drawn heights and COMPARE.
- With the fix: a click on open floor beside a body picks nothing, and a producer's own block picks the producer. It fails on the code before the fix.
- From the review: a tap 15 pixels below the drawn top of every mover, on open floor, on a phone at the normal fit, selects it in every view; without the code it covers, all 25 movers fail in 2.5D and in 3D. And a drag in COMPARE, with the mouse and a finger, from either half over the other one, and from between the halves into each; without the fixes it fails in 3D and passes in 2D and 2.5D.

Not tested: a real phone or another graphics card (software drawing here), and Windows and web, which CI builds.

## Review notes

- Start with `Run` and `drawing_runs` in `world_view.cpp`, then `picking.cpp`.
- 3D goes further than the plan asked for this step: the engine on Lab's `main` already draws and picks in `perspective_view`, so every test here covers three views.
- Lab `main` moved once more after the verification (#1338 records Kinetra e1c7757). It is not merged here, because `integration/481-views` does not have it yet and the pointer would show up in this diff.
- `target_screen_box` moved from `controller.cpp` to `picking.cpp`.
- In the tilted views a product is a little taller than the mover under it (0.15 against 0.1), so it stays visible there; in 2D the mover covers it.

### For the next worker

- `labs/shared/tests/include/kinetra_lab/testing/scene_views.h` has the three views and `pixel_at(camera, view, world, height)` for a click on a drawn top.
- A shape as wide as the one it stands in needs its own base, not only its own height: coinciding sides speckle too.
- To keep 2D equal, keep its call order. Text between shapes: close the scene, draw the text, open a new one. A scene in 2D costs nothing.
- In a drag, `actions.point.position` is the pointer for the mouse and for a finger.
- Step 4 swaps: the `over` run in `world_view.cpp` (overlays), `picking.cpp` (picking), `ViewControl::update_camera` (fit), `draw_barrier` (barriers), `explain_world` (explain mode).

Sessions: [first manager](https://claude.ai/code/session_01PNJvEni8rDVyNnKBZtzKm8) · [manager](https://claude.ai/code/session_01PNJvEovY1KyG8aHDqjvZwq) · [tester](https://claude.ai/code/session_01PNJvEnHNps5bD4zWMYXwUg) · [reviewer](https://claude.ai/code/session_01PNJvEkshmBMogAn46ZugEs) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: 398.2k tokens written (≈ 613 pages) · 72.8M read · $50.48 at 2026-12 prices, 09:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEovY1KyG8aHDqjvZwq","role":"manager","written":398176,"read":72766461,"usd":50.475303,"model":"opus","step_model":"opus","at":"2026-12-22T09:32:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
