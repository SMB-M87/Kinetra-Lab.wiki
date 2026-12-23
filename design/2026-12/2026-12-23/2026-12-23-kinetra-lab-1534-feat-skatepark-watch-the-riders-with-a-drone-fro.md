# feat(skatepark): watch the riders with a drone, from behind or flying free

*Pull request [SMB-M87/Kinetra-Lab#1534](https://github.com/SMB-M87/Kinetra-Lab/pull/1534), merged 2026-12-23 from `ext/262-watch`.*

## Problem

Skatepark has riders who find their own lines (#1436), but you can only see them as dots on the map. Step L8 of the plan (#1295) lets you watch them ride in 3D.

## Decisions

| Question | Decision | Why |
| --- | --- | --- |
| Getting in and out | WATCH beside CAMERA, key V, or up with A and B on a controller. RIDE or V goes back | The same way as BUILD (#1462). Your own ride stands still meanwhile and goes on after |
| Cameras | A drone that follows a rider, a free camera, and one behind the rider; C goes round | The drone comes first, as the plan asks |
| Turning while behind the rider | Hands the picture to the drone | Otherwise a drag would do nothing there |
| Choosing | Click or tap a rider; SPACE or NEXT for the next one | A rider far away is hard to click |
| Number of riders | WATCH opens with 4; RIDERS in the settings offers 8, 4 or 2, and your choice stays after riding yourself | The plan allows the riders 1 ms per frame |
| Known limit of the time | Left open: #1619, and choosing by itself from the frame time in #1572, both `later` | Per frame on the board engine, 4 riders take 0.93 to 0.97 ms on average, with one repeating tick just over 5 ms; 8 riders take 1.09 to 1.20 ms, over the budget |
| A big park | May leave room for fewer riders. The surroundings go first | 150,000 triangles a frame is the limit, and a built park may take 124,000 |
| Shade on the riders | One rider a frame looks up at the sky | All eight each frame cost 1.1 ms, one costs 0.14 ms |
| `--watch` with `--riders` | Refused, with a clear message | WATCH picks its own number of riders |
| Free camera | Stays within 26 m of the park, by invisible walls | The first trees stand about 27 m out |
| Buttons on a narrow phone | Shrink as far as their words allow, then go on in a second row | BUILD, WATCH, CAMERA, RESTART and PAUSE do not fit beside GIF (#1521) at 320 and 360 wide. Two tests of #1531 changed with it, see *Review notes* |
| GIF in WATCH | The same button as in RIDE; a press on it does nothing else | It is in every other screen of Skatepark |
| A second finger | Presses any button while the thumb is on the stick, in RIDE too | The tester found the buttons dead there |
| Keys and fingers already down when WATCH opens | Do nothing until you press them again. The same for a finger that is down when you tap CAMERA | The hand that steered your ride would move the drone (review) |
| A park file dropped in WATCH | Goes back to the ride and opens in the builder, or says why not, as in the ride. While the settings or the explain cards are open it waits | Without this the file was lost without a word |
| Leaving from WATCH with an unsaved park | Goes back to your ride and asks the question of #1516 there | Otherwise the park was lost without a word |

## Test plan

- **Choosing:** a click and a tap pick the rider you see there, also behind another rider or behind concrete, in every camera and on desktop and phone sizes.
- **Cameras:** random drone and free flights never enter concrete, in the reference park and in three parks made by the builder. The long flights carry the label `soak`.
- **Budget:** 8 riders, the most you can choose, in the reference park stay within 40 draws and 150,000 triangles, shadows included. Bigger parks get fewer riders and stay within it too.
- **Getting in and out:** by button, key, controller and finger, and your own ride goes on where it stood. Its rolling sound stops meanwhile. It does not jump after WATCH, in whatever order the controller's three buttons come down, also a frame apart. That last case did not open WATCH at all: rolling over a joint counted as a trick. BUILD had the same fault, and both are solved.
- **A click at the edge of a rider:** close by, every drawn part of a rider can be clicked, seen from six sides. The shape a click met was narrower than the drawn shirt, helmet, shoes and board.
- **With BUILD:** a park changed in BUILD is the park you watch, also after undo, and the two never open inside each other. The unsaved park (#1558) is kept while you watch too, and a start in WATCH offers it once you go back to the ride.
- **GIF in WATCH:** a press by mouse or finger asks for one GIF and moves no camera, chooses nobody and pauses nothing. The second row of buttons leaves a finger's room.
- **The picture:** the riders are drawn, and the choice shows on the right one. Where the device refuses cast shadows, every rider has the oval of #1551 under the board.

## What and why

Part of #262. #1436, where the riders come from, is in the train and in here.

Pictures at desktop and phone size, and of RIDE and WATCH at 320 wide, on a page only its owner can open: https://claude.ai/artifact/JujZQXfAXGq2ZEwJ2q5xoR

**Try it:** `cmake --build --preset dev --target kinetra_skatepark && ./build-dev/kinetra_skatepark --watch`, or start without `--watch` and press V, or the WATCH button at the top right of the ride.

**On your phone** (the web page after the merge): open Skatepark, tap WATCH, open SETTINGS and turn on FRAME TIMES. Read the average with RIDERS at 4 and again at 8, about ten seconds each.

**To look at:**
1. Does the drone follow calmly enough, or is it too close or too far?
2. Is tapping a rider on the phone easy?
3. On a narrow phone (320 or 360 wide) the ride's buttons take two rows. Are they easy to hit there, and is nothing in the way?

## Release video

Start with the drone on a rider in the bowl, click another rider on the far side so the drone glides over, then fly past the stairs with the free camera. It shows that nobody steers these riders.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark`). CI builds nothing for a pull request against a train, so these local runs on `cf998f91` are the evidence. The head `f03332e5` only adds the merge of the train's newest tip `848f66ed` to that and changes no file (the two trees are identical). The head `a5897a82` then only takes the launcher's card out; `launcher/` and `tools/` equal the train again, but for the test rows in `impact.md`. It holds #1436 at `70a0e15c` and the engine Kinetra `58122c9a`.

| Check | Result |
| --- | --- |
| dev: the build and `ctest` line of `verify_impact.py`, `soak` included | 875 of 875 pass |
| graphics: the build and `ctest` line of `verify_impact.py` | 135 of 135 pass, built with the stricter `graphics` preset of #1603 |
| release: long tests and `soak` camera flights of WATCH, and the riders' `soak` | 17 of 17 pass |
| Launcher and capture on `a5897a82`, without the card: the dev and graphics lines of `verify_impact.py` | 209 of 209 and 94 of 94 pass |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, clang-format, `tidy_changed.py` | clean |
| Web: Emscripten 7.0.3, looked at in Chromium at 1280x800, 390x844 and 320x568 | builds, works, no errors in the console. On `a5897a82` the WATCH button of the ride, at 1280 and 390 wide, opens WATCH with 4 riders, and they move |
| Windows: MinGW syntax check of Skatepark | 77 files, no errors |
| `presentation_tests.cpp` and `watch_picture_tests.cpp` with the shared warnings as errors, gcc and MinGW | clean |

**Frame budget**, reference park with 8 riders: 36 draws for the scene and about 149,280 triangles, counted at the GL calls by the tester on `84b7a02b`.

**Time:** see *Known limit of the time* under Decisions. The manager measured it in the web build in Node, on a shared 2.1 GHz machine; the table is in #1436.

**Not run:** a real phone.

## Review notes

- WATCH has no card of its own in the launcher: that was not in the plan and is kept as #1625. The menu's idle preview is left for #1473.
- **New since the approval of `f03332e5`:** only the commit that takes the launcher's card out.
- **New between `0655d771` and `f03332e5`, seen in the third review:** the joins with #1436 and the train, the two changed button tests below, WATCH opening with 4 riders, the oval shadow where a device refuses cast shadows, a park file dropped in WATCH, the unsaved park kept in WATCH, and the wider click shape in `crowd.cpp`.
- **Two tests of #1531 in `play_tests.cpp` changed; please look at exactly these.**
  - *The buttons stay on the screen, off each other and off the GIF button, and hold their words.* It checked that each button lies right of the one before, so in one row. It now checks that no two buttons overlap, GIF included, and WATCH's word too. All on the screen and holding their words stay, at the same five sizes.
  - *A finger between GIF and BUILD presses one of the two, never both.* It checked this at 320 wide, where BUILD lay beside GIF. It now checks GIF and the button that lies beside it: CAMERA at 320 and 360, BUILD at 390. Between GIF and CAMERA is empty space, where a finger may press nothing.
- The card of the unsaved park (#1558) has a shorter line here, in a commit of its own: clang-format would have refused the generated `cards.h` on `main`.
- No test records a ride or pins where a rider is.
- **The 40 draws count the park, riders and shadows.** The tester counted 16 more for the text and panels on the screen, as many as RIDE has. Decided on 2026-12-23: the budget counts the 3D scene only; #1535 looks at the screen.
- A click right at the outline of a rider can still choose a rider standing nearer to the camera. In a long run of 16,800 clicks on riders over five rides, this happened 12 times, as often as before; clicks that missed the rider went from 18 to 0.
- The very first frame draws the shadow map and takes about 228,000 triangles; the plan names that cost.
- Found in the third review and left for later: #1630 (FRAME TIMES under the second row of buttons) and #1631 (GIF and a second finger).
- Riders make no sound in WATCH yet: #1541. The web check opens only the ride: #1540.
- Opening WATCH takes as long as the riders' search for lines (#1436).

### For the next worker

- `screen_parts` draws the rows of buttons for RIDE and WATCH; a new button is one entry in `screen_actions`.
- The riders do no tricks yet, so WATCH does not turn their boards. Once they do, give each rider in `Crowd` a `BoardTurn`, as the ride has, and count its five casts a tick.
- `Riders::scene()` has no trees or houses. Cameras and clicks use the park's own scene.
- `nothing_pressed` and the loop that shades a figure stand in both `session.cpp` and `watch_session.cpp`; a third user is the moment to share them.
- Build `kinetra_evo` too before the capture tests; two of them start it.


Sessions: [worker](https://claude.ai/code/session_01X7aQDDNtzteAupmNZwretJ) · [tester](https://claude.ai/code/session_01X7aQDE32gCgmb4HiepB8r9) · [reviewer, rounds 1 and 2](https://claude.ai/code/session_01X7aQDDrGn7vTxxbAyVLwB9) · [reviewer, round 3](https://claude.ai/code/session_01X7aQDCqz95S52YwGt1cxiW) · [manager](https://claude.ai/code/session_01X7aQDC7uZcQpar3WXNZ6kP)

Effort: 695.2k tokens written (≈ 1070 pages) · 207.0M read · $80.39 at 2026-12 prices, 13:21 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDC7uZcQpar3WXNZ6kP","role":"manager","written":695201,"read":206975793,"usd":80.39,"model":"opus","at":"2026-12-23T13:21:28Z"} -->

https://claude.ai/code/session_01X7aQDDNtzteAupmNZwretJ

---
_Generated by [Claude Code](https://claude.ai/code)_
