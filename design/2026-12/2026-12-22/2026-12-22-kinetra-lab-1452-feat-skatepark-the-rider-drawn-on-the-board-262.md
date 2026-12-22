# feat(skatepark): the rider, drawn on the board (#262, L5b)

*Pull request [SMB-M87/Kinetra-Lab#1452](https://github.com/SMB-M87/Kinetra-Lab/pull/1452), merged 2026-12-22 from `ext/262-rider-drawn`.*

## Problem

Skatepark has a skateboard you ride and a rider who exists only as numbers: `RiderFigure` (#1420) works out where every joint is, and nothing draws it. This is step L5b of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1295): draw that rider on the board, crouching, leaning, reaching and falling, within a budget that still holds when L7 (#1436) draws eight of them.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the model draws from | A `RiderPose` passed as an argument, one model for every rider | L7 draws several riders with the same model |
| Shapes | Eight rigid meshes: hips, chest, head, helmet, sleeve, forearm, trouser leg, shoe | Kinetra draws moving pieces only as rigid meshes of one color. Pieces that share a mesh share a draw call, so eight riders take the same 8 draw calls as one |
| Thigh and shin | One mesh, turned around for the shin | One draw call less, two with cast shadows |
| Detail | One set for every rider, near or far: 1,990 triangles | A second, coarser set would add up to 16 draw calls with cast shadows, and the budget has 4 left |
| The board | Coarser rounding in `skateboard.cpp`: 6,032 → 2,336 triangles | Eight detailed boards took more than the riders. The shape and size stay the same |
| Between two ticks | `RiderMotion` blends the last two poses, and does not blend over a restart or getting up | Otherwise the rider smears across the park for one tick |
| Grabs and flips | `moves_of` turns the trick state into a hand on the board, or feet off it | The rules stay in the logic, where a headless test reaches them |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| What is drawn is where the pose says: standing, crouching, leaning, pushing, reaching, fallen | `rider_model_tests.cpp`: each limb's surface surrounds the line between its joints; soles lie flat on the deck | dev |
| Budget with 8 riders | `rider_model_tests.cpp`: draw calls and triangles with the shadow pass counted | dev |
| No smear at a restart | `rider_model_tests.cpp`, `presentation_tests.cpp` | dev, graphics |
| TRICK with up in the air brings a hand to the board; a flip frees the feet | `rider_pose_tests.cpp`, `presentation_tests.cpp` | dev, graphics |
| Shoes stay out of the ground in a push while steering, and all the way down a fall and up again | `rider_model_tests.cpp`; random rides and falls all over the park in `rider_pose_tests.cpp` guard against jumps | dev |
| The rider is left out while the camera stands in the body | `rider_model_tests.cpp`, `presentation_tests.cpp` | dev, graphics |
| Explain mode names the rider over every drawn piece | `play_tests.cpp` | dev |

## What and why

Part of #262

The rider is now drawn on the board: helmet, shirt, bare forearms, trousers and shoes. The rider crouches before a pop, leans into a turn, grabs the board in the air (TRICK with up), lifts the feet during a flip and tumbles in a fall. Explain mode has a card for the rider.

**Pictures**, desktop and phone, of crouch, lean, reach and fall, and the board before and after at the camera's closest distance: [Skatepark rider, drawn](https://claude.ai/artifact/XaApyds6qxSBzm49Ukrhfi) (a private page of the user's account; not in the repository). The look was not chosen from sketches, by the user's decision.

**Budget for 8 riders on 8 boards in the park**

| | Before | Now | Limit |
| --- | --- | --- | --- |
| Triangles, one rider / one board | 2,662 / 6,032 | 1,990 / 2,336 | |
| Triangles in the frame, without cast shadows | 134,246 | 99,302 | 150,000 |
| Triangles in the frame, riders and boards drawn again for cast shadows | 203,798 | 133,910 | 150,000 |
| Draw calls, without / with cast shadows | 18 / 36 | 18 / 36 | 40 |

"Before" is this branch's first rider with the board as it was. The soft oval under the board is left out of these counts, because L4 replaces it with cast shadows; today it adds 30 draw calls, which puts the frame at 48. **Known peak:** a frame that redraws the park's own shadow map costs about 64,694 triangles more, which takes that frame over the limit.

## Release video

- **Title card:** The rider
- **Plain narration:** There is a rider on the board now, who crouches before a jump, leans into the turns, grabs the board in the air and falls when it goes wrong.
- **Programmer narration:** The rider is eight rigid meshes placed on the joints of a pose worked out headless. Equal meshes are drawn together, so eight riders cost the same eight draw calls as one.
- **To film:** a ride through the bowl with a grab over the edge, then a missed flip.

## Verification

Risk level: Full (`verify_impact.py`, rows of more than one area)

Run here on `c47b763d`, with `integration/262-skatepark` at `897b718` merged in:

- `cmake --build --preset dev` for Skatepark, the menu and the other labs' programs, then `ctest --preset dev` for Skatepark and the menu: 359 tests, all green, the slow ones included.
- `ctest --preset graphics -R 'kinetra_skatepark_graphics|kinetra_smoke:skatepark'` with software rendering: 19 tests, all green.
- `tools/tidy/tidy_changed.py`, clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and the cards check: clean.
- The tester added 9 tests; 3 failed and led to fixes: a falling rider's shoes went into the ground, the pushing shoe sank while steering, and the helmet had no card ([findings](https://github.com/SMB-M87/Kinetra-Lab/pull/1452#issuecomment-7968093680), [fixes](https://github.com/SMB-M87/Kinetra-Lab/pull/1452#issuecomment-7968267703)).
- The review found three points and two nits, all carried out ([review](https://github.com/SMB-M87/Kinetra-Lab/pull/1452#pullrequestreview-6468965809)): a leg under the ground while getting up, too large a push on a falling body, and a camera inside the rider. The new test of falls all over the park fails on the code before the fix: the hips moved 19 cm in one step, now at most 11 cm.
- Not run: the web page (no web compiler in this container), a real phone, and frame times on a real graphics card.

## Review notes

- **Overlap with L4** (`ext/262-look`): four constants in `skateboard.cpp`, the colors in `look.h`, and a few lines in `session.cpp`. The rider's drawing is in files of its own.
- **L5a's pose changed too:** `rider_pose.cpp` works the push out on the ground instead of on the leaning deck, and lifts a body that falls or gets up when a shoe would go under. L7 uses the same figure.
- **An older test changed:** "Behind the board" in `presentation_tests.cpp` looked for the board at a pixel where a shoe now stands. It samples the deck's height instead.
- `rider_model.cpp` repeats a few small helpers of `skateboard.cpp`; the step's brief asks to move no code there while L4 changes it.
- Known: in a deep reach the trousers show slightly through the back of the shirt.
- Known: the drawn board does not turn in a flip yet; that is L6b.
- **The rider disappears when the camera is within 25 cm of the body** (`rider_fills_the_view`). With a wall close behind, the camera otherwise stands inside the rider: the review measured it within 20 cm of a joint in 3.3% of the frames of random rides from random places in the park. Only a camera that keeps out of the rider solves it well; that is a change to `RideCamera`.
- Known: from a little further away a limb can still fill much of the picture. The camera came 0.67 m from the board at its closest in 12 random rides of 60 s from the park's start.
- `src/cards.h` is generated from `docs/cards.md`.

### For the next worker

- **L4, look:** 16,090 triangles and 4 draw calls are left for the surroundings with cast shadows counted, and only when the oval is gone. Every new mesh that casts a shadow costs two draw calls.
- **L6b, tricks:** `moves_of` in `rider_pose.cpp` already frees the feet while a flip turns; the board's own turning belongs in `BoardMotion`.
- **L7, riders:** keep one `RiderFigure` and one `RiderMotion` per rider and one `RiderModel` for all; call `RiderModel::show` once per rider on the same list. Other shirt colors cost draw calls only if the mesh differs, not the color. Call `RiderMotion::put` after a restart and when a rider gets up.
- **What cost time:** testing limbs by casting rays from the bone hits the neighboring limb at a bent joint; check each piece on its own.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGMqpPf5DxcCMD2NB5) · [tester](https://claude.ai/code/session_01X7aQDGGjzdKdVUZ98B3L8H) · [reviewer](https://claude.ai/code/session_01X7aQDCbkswKNY3hH28Kbg9) · [orchestrator](https://claude.ai/code/session_01X7aQDGcm14UiwuoippZTQc)

Effort: 129.9k tokens written (≈ 200 pages) · 32.9M read · $13.11 at 2026-12 prices, 22:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGMqpPf5DxcCMD2NB5","role":"worker","written":129870,"read":32875488,"usd":13.11,"model":"opus","at":"2026-12-22T22:10:06Z"} -->

https://claude.ai/code/session_01X7aQDGMqpPf5DxcCMD2NB5

---
_Generated by [Claude Code](https://claude.ai/code)_
