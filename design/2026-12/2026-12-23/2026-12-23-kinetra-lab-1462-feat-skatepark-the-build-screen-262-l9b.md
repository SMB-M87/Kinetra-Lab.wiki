# feat(skatepark): the BUILD screen (#262, L9b)

*Pull request [SMB-M87/Kinetra-Lab#1462](https://github.com/SMB-M87/Kinetra-Lab/pull/1462), merged 2026-12-23 from `ext/262-build-screen`.*

## Problem

The builder (#1409) can place, move, turn and remove parts and knows every rule, but nothing on the screen reaches it. This is the screen of step L9 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1295): open BUILD, change the park and ride the result at once.

## Decisions

The user judges the look afterwards, so every choice of look and operation is listed here.

| Decision | Choice | Why |
| --- | --- | --- |
| Getting in and out | BUILD beside CAMERA, key B, or on a controller down with A and B, but not in the air; RIDE or B goes back | The engine reads only the stick or d-pad, A and B of a controller |
| Parts on offer | 15, each in one size: kicker, bank, quarter, platform, stairs, ledge, pad, three rails, down ledge, funbox, speed bump, bowl, and a ground of 10 × 10 m | Choosing sizes would need a second panel |
| The part that follows | Blue where it fits, red where it does not; the part in its way turns red too, and the strip gives the builder's reason | Color alone is not enough for everyone |
| Buttons with a mouse | They act on the last place where the pointer rested for 0.1 s, and that place is shown again as soon as the pointer is on the buttons | On its way to a button the pointer passes other parts |
| A key while the mouse rests | The part stays where it is shown until the mouse moves, and a click puts it there; the view looks at the part again after a direction key, C or V | Otherwise a click after R lands meters away |
| Phone | Drag anywhere on the park and the part moves along; PLACE puts it down | Your finger does not cover the part |
| Controller | B moves between the park and the buttons, where the stick chooses and A presses | Two buttons then reach all seven actions |
| Changing a standing part | MOVE, the first tool, picks it up; TURN and REMOVE also work without picking it up | One tool instead of three |
| Direction keys | Follow the view, and always go four different ways along the grid | At a view of 45° two keys could otherwise move the part the same way |
| Messages | Stay up to 2.5 s after you move on, unless the new place is refused | "The start moved" was gone before you could read it |
| The start | An orange flag. When its part goes, or something comes to stand within half a metre, it moves to the nearest level place and the strip says so; undo brings it back | A park without a start cannot be ridden |
| Riding on | The ride goes on where it was, unless something changed within half a metre of the rider, from the wheels to 1.5 m up; then it begins at the start. A rider who crouches when BUILD opens stands up, so nobody pops after RIDE. A rider who lies on the ground gets up at the start of a changed park | Nobody ends up inside concrete |
| Under the grass | The builder refuses a place where the grass stands above the part's foot: "the grass is higher here". `park_problems` still allows it | A part stands at height 0, so on higher grass it could disappear. Eight parts of the reference park are sunk on purpose: they stay, and can be removed or moved to a good place, but only UNDO puts them back in the grass. Moving the grass itself over a part that stood free is refused too |
| Full park | The strip shows how full the park is, by number of parts or by triangles, whichever is higher; a part that does not fit in is refused with the reason | You see it coming |
| Surroundings | Trees and houses are gone while BUILD is open, and come back around the changed park after RIDE | They leave their triangles to the part that follows |
| Changing the picture | Only the changed part gets new meshes, and only parts within 6 m get their open sky worked out again, in the time per frame the ride already uses | A whole new model takes 36 ms |

`Builder::try_move` and `move` got a number of turns, so a part can turn while you hold it. All rules about where a part may stand, the one about the grass included, are in the builder. The limit on triangles is not: `BuildMode::ask` in the screen checks it, because only the drawing knows the number. Snapping to a neighbour (#1427) is not in here.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Keys, controller, mouse and finger each reach every action | `build_screen_tests.cpp`, through the session without a window | Targeted |
| Drawing and collision change in the same frame | 60 random actions; after each, solids and meshes equal those of a park built from nothing (`long`) | Targeted |
| A refused place shows its reason, and pressing changes nothing | `build_screen_tests.cpp` | Targeted |
| The grass | `grass_tests.cpp`: 1,200 random places against rays down on the grass; turning, moving, removing and undoing sunk parts | Targeted |
| The budget on a full park | Bowls until the builder refuses (`long`) | Targeted |
| The start, and riding on in the changed park | `build_screen_tests.cpp`, `park_change_tests.cpp` | Targeted |
| Blue, red and the placed part are really drawn | `presentation_tests.cpp` | Full, graphics |

## What and why

Part of #262

Skatepark gets its BUILD screen: choose a part, see where it fits, place it, and ride the changed park at once.

**Try it:** `cmake --build --preset dev --target kinetra && ./build-dev/kinetra --variant skatepark`, then press B. Click to place, R to turn, B to ride. For the phone, use the web page after the merge.

Three things to look at:

1. Is it clear why a part may not stand somewhere?
2. On a phone: does dragging the part from anywhere feel right?
3. Take away the ground under the flag: do you understand where the start went?

Pictures on a desktop and on a phone: [Skatepark BUILD screen](https://claude.ai/artifact/2pC9627rmRfJDEhThb3QLt).

## Release video

- **Title card** Skatepark: build it, ride it
- **Plain narration** Press B in the middle of a ride, put a kicker in front of the board, press B again and ride over it. There is no random seed.
- **Programmer narration** The part's solids and its meshes change in the same frame, so what you see is what you ride on.

## Verification

Risk level: Full (`verify_impact.py`, presentation)

- Run here on the head, `21fba18`, with the train up to #1468 (tricks and sound) merged in, on engine `1f6b361`: all 537 selected `dev` tests pass (Skatepark with its slow and long ones, the menu, the launcher and the impact table), and all 28 `graphics` tests of Skatepark:
  - `ctest --preset dev -R '(^kinetra_skatepark(_holes|_park_file)?:|^kinetra_skatepark_arguments:|^kinetra_skatepark_control_)|(^kinetra_skatepark_play:)|(^kinetra_menu:)|(^kinetra_launcher)|(^kinetra_verify_impact$)'`
  - `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'`
- **The reviewer's findings:** the seven of round 1 on `6b1cc3e`, with the four nits, are done in `b59d0ee`; the two of round 2 on `b59d0ee`, with the nit, in `8610f98`; the one of round 3 on `5dc60e6` in `2d967b7`: a change that moves the edge now renews the solids of the trees and houses too. The tests compare those solids with a park built from nothing, also in the reference park, where the edge moves without the grass. With that I found that a ride could begin on the roof of a house; it no longer does. For each of the ten a test of mine fails when the fix is taken out. The mouse in the tests now travels to a button instead of jumping, also with a slow start.
- **The merge with #1463:** `ParkModel::change` keeps the paint and uses `Shape.pose` for its bounds. After random changes the park still equals one built from nothing, and after RIDE so do the surroundings that are drawn. #1463 also made the trunks and houses solid, and those stayed where they were when the edge of the park moved, until the reviewer found it in round 3.
- **The merge with #1468:** rolling is silent while BUILD is open. After RIDE the sound knows the solids of the changed park, otherwise ground that came back sounds like concrete. One test covers both and fails without either. When the ride begins at the start, the drawn turn of the board goes back to zero; that has no test of its own.
- **The tester's findings**, on `ae72e48`: the start did not go to the nearest level place, and missed a rail close beside it; a rail put over the rider let the ride go on; opening BUILD with A held gave a pop after RIDE; the builder let the grass move over a part; and one test of 16 s was not labelled `long`. All six are fixed, each of the five faults with a test of mine that fails when its fix is taken out. The test for the rail at first passed without its fix, because a post of the rail stood on the board; `6b1cc3e` corrects that. **The tester's own 8 tests are in the branch** since `f0ab679`, pushed by the tester.
- One test of #1409 changed: "A part off the grid moves in steps of the grid and can be put back where it was" used a quarter that is sunk in the grass, which the new rule does not let back. It now uses the same park without the grass.
- Asking the builder for a place in the reference park, native release build here: 0.03 ms in the middle and 0.74 ms at worst over 2,550 places.
- clang-tidy on the changed files, clang-format, `check_math.py`, `check_docs.py` (without the wiki's links), `check_copies.py`, `check_comments.py`, `check_logic_io.py` and the cards check: clean.
- **Time of a change**, native release build in this container, on a park that is 96% full: 6.7 ms in the middle and 7.5 ms at worst over 7 changes with bowls, the heaviest part. Moving the trees and houses along with the edge is part of it and takes about 0.1 ms, 0.2 ms at worst. This is the work before drawing. The frame of RIDE, which also builds the surroundings again, took at most 4.4 ms.
- **Finding another start**, only when the start is blocked, measured before the merge with #1463: 2.5 ms in the middle and 7.9 ms at worst in the reference park, 4.3 and 8.8 ms with 200 parts. It comes on top of the change, so the two worst cases together take about 15 ms, just under one frame at 60 a second.
- **Triangles** on a park that is 96% full (about 119,000 of the 124,000 a park may have), shadows and screen included: 129,460 a frame in BUILD, and 143,030 in the ride with the surroundings and one rider.
- **Known peak:** when the park or the surroundings change, the fixed shadow map is drawn again in that one frame, so they count twice. On that park: 227,298 triangles for a change, 248,734 for opening BUILD and 276,736 for RIDE, all over the 150,000. In the reference park RIDE takes 167,984.
- **Draws:** 37 for the scene in BUILD and 33 in the ride, of the 40; one more in the frame that draws the fixed shadow map again. The buttons and texts are counted apart: 53 draws in BUILD and 17 in the ride.
- Not run: the web page, a real phone, a real controller, and frame times on a real graphics card. Drawing here is done in software, so it says nothing about those.

## Review notes

- The tester pushed its own 8 tests in `f0ab679`, after the user allowed that push. I changed nothing in them.
- Outside `labs/skatepark` only one row of `tools/verify/impact.md` changes.
- No test here records a ride. `build_screen_tests.cpp` and `park_change_tests.cpp` pin a rider only at a start, never where a ride ends. One test in `park_change_tests.cpp` ("A park that is the same again carries the ride on…") needs a board that still grinds 0.1 s after it reached a rail, so check that one with the new rolling body (SMB-M87/Kinetra#818).
- There are no other riders on this base, so BUILD has none to leave out yet; L7 has to do that (below).
- `src/cards.h` is generated from `docs/cards.md`.

### For the next worker

- **L7 and L8:** leave the other riders out of BUILD. On a full park the ride has room for the surroundings and one rider, so eight riders need a lower limit or fewer triangles.
- **L10b:** a park from a file does not pass the limit on triangles, because only `BuildMode::ask` checks it.
- **L10b:** the start to save is `build().start()`. You cannot choose the start yourself yet.
- **What cost time:** a test that presses and releases a direction key within one frame moves nothing, because the engine reads directions only from held keys. A semicolon in a test name splits it for CTest.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFiFtEwVXEcK5yN19C) · [tester](https://claude.ai/code/session_01X7aQDDtn6LHkzQ3HGyMiaR) · [reviewer](https://claude.ai/code/session_01X7aQDDkBfHjrP6NmPaTLyu) · [manager](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 295.5k tokens written (≈ 455 pages) · 57.7M read · $26.13 at 2026-12 prices, 01:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFiFtEwVXEcK5yN19C","role":"worker","written":295454,"read":57709096,"usd":26.13,"model":"opus","at":"2026-12-23T01:24:00Z"} -->

https://claude.ai/code/session_01X7aQDFiFtEwVXEcK5yN19C

---
_Generated by [Claude Code](https://claude.ai/code)_
