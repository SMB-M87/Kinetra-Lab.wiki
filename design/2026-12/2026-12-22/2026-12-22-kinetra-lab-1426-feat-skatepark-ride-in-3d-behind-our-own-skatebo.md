# feat(skatepark): ride in 3D behind our own skateboard, in the launcher

*Pull request [SMB-M87/Kinetra-Lab#1426](https://github.com/SMB-M87/Kinetra-Lab/pull/1426), merged 2026-12-22 from `ext/262-ride-3d`.*

## Problem

Skatepark had its park, its rules and a map from above, but no ride that looks like one, and it was not in the launcher. The way it looks and handles could not be judged. One rule was wrong as well: leaning back off a ledge also happened on the bowl's rounded edges, and riders fell there (#1380).

## Decisions

The user decided on 2026-12-22 to judge the look afterwards, so every choice of look and operation is listed here.

| Decision | Choice | Why |
| --- | --- | --- |
| When a rider leans back off a ledge (#1380) | Only when one axle has left the ground and the leading end points down steeply: more than `feel::nose_down` (0.5, about 30 degrees), in the direction of travel | On the bowl's rounded edge the board tips only a little, so that is not a ledge |
| Camera | 4.5 m behind and 2.4 m above the board, looking 1.4 m ahead; it cuts after a restart | You see the board and the next obstacle together |
| Where the camera points | Where the board goes above 1.7 m/s; below that it holds its direction | Rolling back down a ramp does not spin the picture |
| Lens | Widens with speed up to 10 m/s, wider on an upright phone; calm mode keeps it still | Speed is felt without shaking the picture |
| Light | One low sun from the north-east, plain sky, haze from 70 m | The ramps in the start view stand in the light |
| Asphalt | Slabs of at most 3 m in two shades | Without marks on the ground you cannot see your speed; a real surface comes in L4 |
| Shadow | One soft oval under the board, in slices that follow a curved ramp | You can read your height in the air; cast shadows can replace it once the engine has them |
| Past the park's edge | The grass around the park is solid ground for 600 m, from the same shapes that are drawn; past that the rider falls and gets up in the park | An invisible edge that brings the rider back would interrupt a ride for no reason you can see; R always leads back to the start |
| Open sky | Worked out in at most about 1.5 ms per frame, so the soft shade under edges appears once, some 20 s into the first ride | All of it at the start would hold the first picture for 2 s here, and longer on a phone |
| Second view | C or CAMERA switches between behind the board and the map; the wheel zooms the map | The map already existed and shows the whole park |
| Camera, restart, pause | Keys C, R and P, and three buttons on the screen; not on the controller | The engine reads only the stick, the d-pad, A and B (SMB-M87/Kinetra#343) |
| Start hint | One line in the strip until you first roll, for touch or for keys; with a controller it names the keys, because the engine reports a controller as a keyboard | No separate tutorial screen |
| Accent color | Orange-red `{0.96, 0.44, 0.30}` | The first choice merged with another lab's accent under a color vision; the launcher's test caught it |
| Launcher | One card, THE PARK; the menu's idle preview leaves Skatepark out | Room for more parks later; a preview needs riders (L8) |
| Map past the edge | The map shifts just enough to keep a rider outside the park 40 pixels inside the screen | Showing both at any distance would make the park too small to read |
| Not there yet | No rider on the board (L5); a trick counts but the drawn board does not turn, and only buttons sound (L6b) | Those are their own steps |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every action by key, arrows, controller, mouse and finger | `play_tests.cpp`, through the session without a window | Targeted |
| The camera stays out of the concrete and behind the board; a restart cuts it | `play_tests.cpp`, a long ride through the real park (`long`) | Targeted |
| What is drawn is where the solids are, for every part and turn | `play_tests.cpp` | Targeted |
| Sky, grass, asphalt and board appear where the camera places them | `presentation_tests.cpp`, desktop and phone sizes | Full, graphics |
| The recorded ride still replays | `kinetra_skatepark_control_` | Targeted |
| The page starts the lab | `web_smoke.mjs` | CI |

## What and why

Closes #1380
Part of #262

Skatepark is now a ride in 3D: our own skateboard, the park in plain light, the camera behind the board, played by key, controller and finger. It is in the launcher, the web page and the Windows zip.

**Try it on a desktop:** `cmake --build --preset dev --target kinetra && ./build-dev/kinetra --variant skatepark`. W pushes, A and D lean, hold SPACE and let go to jump.
**Try it in the web build:** after the merge, open [the page with Skatepark](https://smb-m87.github.io/Kinetra-Lab/?arg=--variant&arg=skatepark). On a phone, touch the screen once and the stick and buttons appear.

Three things to look at:

1. Does the camera sit right: distance, height, and how it turns in a corner?
2. Do you feel your speed over the asphalt slabs?
3. Ride into the bowl: is the view still clear when the camera comes close at the edge?

Pictures of the ride on a desktop, on an upright phone and as a map: [Skatepark first 3D ride](https://claude.ai/artifact/7YW47tLiV6j4f6uMUZ11Q9).

## Release video

- **Title card** Skatepark: the first ride
- **Plain narration** Start on THE PARK, push three times, lean right to the pad and jump over it; then ride into the bowl and press C for the map. The ride has no random seed.
- **Programmer narration** The same solids carry the wheels and make the picture, so what you see is what you ride on. The light that reaches each corner is worked out over the first seconds, a few points per frame.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

- Run here on `b76154d` (the only commit after it removes three pictures from `docs/media`), with `integration/262-skatepark` up to #1420 merged in: 431 `dev` tests (Skatepark, the menu, the launcher and the capture tool, the slow ones included) and 81 `graphics` tests, all green.
- The tester added 9 tests; 3 failed and led to fixes: the camera after a restart near the start, the largest ground, and captured frames that skipped ticks. A fourth finding corrected the POP card ([findings](https://github.com/SMB-M87/Kinetra-Lab/pull/1426#issuecomment-7963878100)).
- The review found one blocking gap and four other points, all carried out ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1426#pullrequestreview-6467068088)). The test of what is drawn now compares the drawn height with the solid's height on a grid over every solid. Broken versions tried: one piece lifted 3 m, one piece left out, no solid under the grass, and no camera cut after getting up; each fails a test.
- The second look found three more points, all carried out: the merge of the tricks (#1419) with its texts, a rider who left the map's view, and a shadow slice on the side of a ledge. The last two have a test that fails without the fix.
- Older tests changed with the grass, the shadow and the map: two put a board just outside the park to make it fall, and now put it past the land; one restart test uses a larger ground; the shadow's test looks at all its pieces together; and the map's drawing tests place the rider beside the park instead of 200 m away, because the map now follows that rider.
- Open sky, measured in a native release build here: 2.1 s of work in all, 1.7 ms per frame on average, 4.2 ms at worst, over 1,245 frames. Not measured in a browser or on a phone; a slower device takes longer in proportion, because the time per frame is fixed.
- CI's first run failed to compile with Clang and with GCC 16 on Windows; both causes are fixed, and both compile on `bae2731`. On that commit, before the review round, every build and test job passed: 3,329 tests in each Windows build, and Skatepark started and drew 120 frames in the web page.
- clang-tidy on the changed files, clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and the cards check: clean. A build without the runtime works.
- #1380: three broken versions of the rule (a threshold of 0.1, and the lean or the nose angle without the direction of travel) each fail a test in `rider_tests.cpp`.
- `first-ride.run` recorded again with the fix gave the same commands and the same state at every tick; only the frame index moved by one, so the file is unchanged. #1380 expected this recording to change. It does not, because the recorded ride never reaches a moment where the old and the new rule decide differently. So the recording says nothing about the fix; the rule is covered by two tests in `rider_tests.cpp`: "Holding up, a rider who crosses the bowl through its corners…" and "A rider who rolls slowly off a low ledge…".
- Not run: the web page with the review's changes (no web compiler in this container; CI on the train runs it), a real controller, a real phone, and frame times on a real graphics card. The park is 64,694 triangles.

## Review notes

- **Outside `labs/skatepark`:** the launcher (Skatepark's entry, still and tests), the capture tool (its still and the counts of labs), `ci.yml`, `release.yml`, `tools/release` and `tools/web` (Skatepark in the web page and the Windows zip), three rows of `tools/verify/impact.md` with their test, `README.md` and `AGENTS.md`.
- **Overlap with `integration/481-views`:** this touches `launcher/tests/` (`menu`, `attract`, `runtime`, `variant_log.cmake`) and three rows of `tools/verify/impact.md` (one new). Nothing in `labs/shared` changes.
- The engine this needs is SMB-M87/Kinetra#777, already on Kinetra `main`.
- `src/cards.h` is generated from `docs/cards.md`; CI checks it.
- Known: the sand on the west side stands 15 cm above the grass. Riding out is fine; riding back in there at 3.5 to 5.5 m/s can make the rider fall.
- Known: explain mode has a card for the grass in the park, but none for the grass around it.
- Known: a missed flip ends in a fall, while the drawn board does not show the flip until L6b.
- Known: when you drop into the bowl, its edge pushes the camera close to the board for a moment.
- Known: on a touch screen the first touch only brings up the stick and buttons, as in the other labs.

### For the next worker

- **L4, look:** every color, light and camera number is in `skatepark/look.h`. `ParkModel` splits `ground` into slabs in `add_slabs`; replace that when a surface texture exists. The sky's share is worked out by `ParkModel::shade`, and all meshes swap at once when it is done.
- **L5, rider:** `SkateboardModel::show` appends to a list of pieces and holds no state, so a rider's model can do the same beside it. `BoardMotion` gives the board between two ticks; keep one per rider.
- **L6b, tricks and sound:** the session drops the `RideEvents` that `Rider::step` returns, and `BoardMotion` does not use `tricks.board_turn()` yet. `kinetra_lab::SoundCues` is in the session and only clicks. The card `skatepark.hud.trick` and the README say that the turn is not shown; correct both.
- **L8, watching:** `RideCamera` takes a `Filmed` (point, velocity, ahead) and knows no player. The launcher's preview for Skatepark returns nothing until there are riders, and `attract_tests.cpp` expects that.
- **L9, building:** `create_session` takes any `Park` and start. `explain_park` already finds the part under the pointer with a ray. A ground of 200 × 200 m becomes several thousand slabs. They are drawn in one call, but working out their open sky grows with them; measure that before you allow it.
- **What cost time:** a new lab is counted by hand in `menu_tests.cpp`, `capture_tests.cpp`, `flash_tests.cpp` and `Stage::settings_point`. A test that builds the whole park is slow in a debug build, so most play tests use a small one.

Sessions: [worker](https://claude.ai/code/session_01X7aQDC3HGBVdyoc8JA41Kr) · [tester](https://claude.ai/code/session_01X7aQDEx2L36grvZRBRbn8R) · [reviewer](https://claude.ai/code/session_01X7aQDERSpRHLpoSsG2ZpSN) · [orchestrator](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 239.2k tokens written (≈ 368 pages) · 52.1M read · $22.56 at 2026-12 prices, 20:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDC3HGBVdyoc8JA41Kr","role":"worker","written":239166,"read":52105549,"usd":22.56,"model":"opus","at":"2026-12-22T20:49:51Z"} -->

https://claude.ai/code/session_01X7aQDC3HGBVdyoc8JA41Kr

---
_Generated by [Claude Code](https://claude.ai/code)_
