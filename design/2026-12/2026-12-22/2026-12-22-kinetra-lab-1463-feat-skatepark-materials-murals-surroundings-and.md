# feat(skatepark): materials, murals, surroundings and the hour of the day

*Pull request [SMB-M87/Kinetra-Lab#1463](https://github.com/SMB-M87/Kinetra-Lab/pull/1463), merged 2026-12-22 from `ext/262-look`.*

## Problem

The park could be ridden, but it was plain: one flat color per kind of ground, no paint, nothing around it but grass, and one fixed sun. Kinetra now has materials, cast shadows and murals ([SMB-M87/Kinetra#789](https://github.com/SMB-M87/Kinetra/pull/789)); this step uses them, inside the limits that the plan ([#1295](https://github.com/SMB-M87/Kinetra-Lab/pull/1295)) sets for a phone.

## Decisions

The look was not chosen from sketches. The user decided to judge it afterwards, so every choice of look is listed here and shown in the [pictures](https://claude.ai/artifact/XraFdAzMwM1tN5arHgGzk2).

| Decision | Choice | Why |
| --- | --- | --- |
| Materials | Every part gets the material of its ground: concrete, asphalt, wood, metal, sand or grass | The grain of wood and metal runs along the part itself, so a rail shines along its length in every turn |
| Murals | Nine paintings by our own code in one image of 1024 × 1024: a ribbon, a sunburst, chevrons, one in the bowl, a disc on the asphalt, blocks, wax, worn paint, and one under the board | No borrowed images and no files to load; one image is one texture for the whole scene |
| Wear | Worn paint on the coping of the quarters and on the straight sides of the bowl (its rounded corners stay bare metal), wax on the edges of ledges, pads and the funbox | You see where riders grind |
| Surroundings | Three rings of trees and one ring of houses, placed around any park with a fixed seed | The park lies somewhere instead of on an empty plain, and a park made in the builder gets them too |
| Trunks and houses | Solid: a rider who leaves the park hits them | What you see is what you ride on, as in the park; the map shows them too |
| Sun | A setting HOUR with four times: 08, 12, 17 and 20. The park opens at 17 | A low sun shows the shape of the ramps. In the evening the houses' windows are lit |
| Shadows | The sun casts them. The park's shadow map is kept between frames, that of the board and the rider is drawn every frame | A still park costs nothing extra in nearly every frame; the exceptions are under *Verification* |
| Retreat for a phone | Two settings: SHADOWS (FULL, HALF, OFF) and FINE GRAIN (on, off). The first input decides: a touch sets HALF and turns the fine grain off; the rider may choose otherwise | A phone gets the light version without looking for it, and a later input never overrides a choice. Until that first touch in the park, a phone draws the full version |
| Soft spot under the board | Only with SHADOWS OFF | The cast shadow takes over its work, and the spot remains where there is none |
| Open sky | Its rays stop at 25 m | With trees and houses in the scene the work took about 4.2 s instead of 2.6 s; now about 2.8 s |
| Distance of the surroundings | Each of their meshes is wider than the haze (320 m) | A smaller one would enter the park's shadow map and make the park's own shadows coarse; a test guards it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Draw calls, triangles and memory stay within the plan's limits, whatever is chosen | `presentation_tests.cpp`, counted in one scene with the park, the surroundings, eight riders and eight boards | Full, graphics |
| The settings change what is drawn: evening against afternoon, fine grain off against on, shadows off against full. Morning and noon are only in the pictures | `presentation_tests.cpp`, through the settings panel | Full, graphics |
| The first touch brings the light version, and the rider may choose otherwise | `presentation_tests.cpp` and `look_tests.cpp` | Full, graphics |
| Each kind of part carries its own murals, on the piece they belong to; the grain of a rail runs along it in every turn and down a slope | `look_tests.cpp` | Targeted |
| On the map, trees and houses are drawn where a rider hits them | `presentation_tests.cpp` | Full, graphics |
| Trees and houses stand on the land around any park, turned terrain too, the same ones each time | `look_tests.cpp` | Targeted |

## What and why

Part of #262

Skatepark gets its look: materials, murals, wear on the coping, a neighborhood around the park, a sun you can set, cast shadows, and a light version for a phone.

**Try it on a desktop:** `cmake --build --preset graphics --target kinetra_skatepark`, start it and open the settings for HOUR, SHADOWS and FINE GRAIN.

Pictures of the morning, noon and evening, on a desktop and on an upright phone: [Skatepark hours of the day](https://claude.ai/artifact/XraFdAzMwM1tN5arHgGzk2). They were drawn by a software driver in a container, with the rider of #1452 on the board.

Three things to look at:

1. Do the murals fit the park, or is it too much color?
2. Which hour should the park open with?
3. Do the trees and houses stand at the right distance?

## Release video

- **Title card** Skatepark: a day in the park
- **Plain narration** Start on THE PARK and stand still beside the bowl. Open the settings and go through HOUR: 08, 12, 17, 20. The shadows turn around the ramps and in the evening the windows light up. The trees and houses use the fixed seed 262.
- **Programmer narration** All murals are one image painted by code at the start, and the whole standing park with its surroundings is one draw. The park's shadow map is kept from frame to frame, and only the rider's is drawn again.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

The base is a train, so CI builds nothing here; the runs below are the evidence. They ran on `156ad962`, which holds the train up to `b318c8da` (#1422 included) with the engine at `1f6b3619`.

- 410 `dev` tests (Skatepark and the menu, the slow ones included) and 313 `graphics` tests (Skatepark and its smoke test): all green.
  - `ctest --preset dev -j4 -R 'kinetra_skatepark|^kinetra_menu:'`: 410 of 410
  - `ctest --preset graphics -j4 -R 'kinetra_skatepark|kinetra_smoke:skatepark'`: 313 of 313, on a software driver
  - `tools/tidy/tidy_changed.py --base origin/integration/262-skatepark`: 16 runs clean
- The tester added 11 tests; 2 failed and led to fixes: trees stood up to 0.18 m off the land when the terrain is turned by 45°, and the grain of a down rail ran level instead of along the slope ([findings](https://github.com/SMB-M87/Kinetra-Lab/pull/1463#issuecomment-7969506567)). One of the tests is changed: it could start comparing the park's meshes before the open sky was worked out, and then failed by chance. It now waits for that moment.
- The review found no blocking points, three things to fix and two questions ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1463#pullrequestreview-6469689358)). Fixed: trees and houses on the map, a test that names the murals of each kind of part, the bowl's coping, and the texts about a phone's start. The missing shadow on a device without shadow maps is a known limit. With the kicker's mural, the bowl's wear and the houses on the map taken out by hand, the two new tests fail. The second look found one more point: a crown on the map could hide the trunk of the next tree. All trunks are now drawn above the crowns, with a test that fails on the older code.
- clang-tidy on the changed files (16 runs), clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and the cards check: clean. The links to the wiki were skipped, because its branch is not in this checkout.
- **Budget, counted from the scene, not measured on a device.** One test run with the park, the surroundings, 8 riders and 8 boards, shadows included. Buttons on the screen are not counted:

| What | Shadows FULL | Shadows OFF | Limit |
| --- | --- | --- | --- |
| Draw calls per frame | 34 | 30 | 40 |
| Triangles per frame | 148,478 | 116,430 | 150,000 |
| Memory for shadows and murals, in bytes | 16,078,165 | 5,592,405 | 16,777,216 |

- The 16 MB of the plan is read as 16 × 1024 × 1024 bytes. The look takes 16,078,165 bytes, which is 15.3 MiB; counted as 16,000,000 bytes the limit would be just exceeded.
- **Known peak, measured** by counting the triangles that go to the graphics driver in each frame, on `7f859230` with the engine before #1422; nothing that draws the park has changed since, except the paint on the bowl's coping. A frame that draws the park's shadow map again costs 79,262 triangles more: 227,740 with 8 riders, over the limit, in 35 draw calls. It is one frame each time:
  - at the start, when the hour changes, and when the camera comes back from the map;
  - **once while riding**, when the open sky is worked out and the park's meshes are replaced. That was about 33 s into the ride here (frame 1,987 at 60 per second).
  - A restart and a pause do not cause it.
- **Not measured: any phone.** The plan asks for the frame rate on the user's phone; that is still open, also for the single frames of the peak above: the start, a change of hour, the way back from the map, and the one during a ride. The manager of this work accepted that peak as a known limit. Not run either: the web page, a real graphics card, and Kinetra's own suites (the engine does not change here).

## Review notes

- Everything is inside `labs/skatepark`.
- Older tests changed with the look: the count of solids now includes the trees and houses; the check that nothing invisible stands in the park skips them; the limit on fixed pieces went from 200 to 260, all in one draw; and the test of the view behind the board reads the sky above the treetops.
- `src/cards.h` is generated from `docs/cards.md`.

- Known limit: the frames that draw the park's shadow map again (*Verification*) are filed as SMB-M87/Kinetra#825.
- Known limit: on a device where Kinetra cannot make the shadow maps, the board has no shadow at all. The engine draws on without shadows and has no public way to say so, so the lab cannot bring back the soft spot there. Filed as SMB-M87/Kinetra#826.
- Tests that depend on how a ride goes, for when the engine's rolling body changes: `look_tests.cpp`, "A rider who leaves the park is stopped by a trunk and by a wall, and rolls on beside a tree" (distances rolled in 1.5 s). `play_tests.cpp`, "Hour, shadows and fine grain do not change the ride" compares two rides with each other and pins no number. This branch records no ride.

### For the next worker

- A fixed mesh that is at most 320 m wide in both directions casts a shadow and stretches the park's shadow map. Make far scenery wide, or the shadows in the park become blurred.
- With 8 riders about 1,500 triangles are left. If something must go, take it from the surroundings first (`surroundings.cpp`, the counts per ring).
- The settings panel is narrow: a row's label and its choices fit 208 pixels together. That is why the hours are numbers and the shadows read FULL, HALF and OFF.
- `surroundings(park)` is worked out once, when the session starts. A builder that changes the park's size while you watch must call it again.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDYEKdZqpAcotMRigQ) · [tester](https://claude.ai/code/session_01X7aQDFKyvRT4TqmkhMa3ue) · [reviewer](https://claude.ai/code/session_01X7aQDGBPmzLC6NhTFKQVzx) · [orchestrator](https://claude.ai/code/session_01X7aQDGcm14UiwuoippZTQc)

Effort: 169.8k tokens written (≈ 261 pages) · 54.3M read · $19.02 at 2026-12 prices, 23:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDYEKdZqpAcotMRigQ","role":"worker","written":169770,"read":54273605,"usd":19.02,"model":"opus","at":"2026-12-22T23:24:30Z"} -->

https://claude.ai/code/session_01X7aQDDYEKdZqpAcotMRigQ

---
_Generated by [Claude Code](https://claude.ai/code)_
