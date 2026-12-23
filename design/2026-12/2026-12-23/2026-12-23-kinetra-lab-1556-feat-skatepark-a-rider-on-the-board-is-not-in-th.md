# feat(skatepark): a rider on the board is not in the air

*Pull request [SMB-M87/Kinetra-Lab#1556](https://github.com/SMB-M87/Kinetra-Lab/pull/1556), merged 2026-12-23 from `ext/827-board-on-the-edge`.*

## Problem

SMB-M87/Kinetra#860 makes the board of the rolling body collide and reports it as `board_contact`. The Lab's rider read "no wheel down" as "in the air", its lip tests count riders who hold a wall between the wheels, and its record of the first ride pins every state's fingerprint.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A rider whose board lies on an edge with no wheel down | Not in the air: no air time, no trick or turn of the air; it hangs up by name (`rests_on_the_board`) when it rests there | The engine now tells the two apart; before, such a rider counted as airborne |
| Leaning back when the nose drops | Also while the board touches, not only on one axle | Off a ledge the board comes down on the edge before a wheel is down; without the lean 13 of 480 engine rides fell at 0.30 m, with it none (SMB-M87/Kinetra#860) |
| The height of the drawn underside | `skateboard.cpp` reads the engine's `board_height` | One place for the number the board collides at |
| The lip tests | On a quarter's lip they count riders whose board touched it and ask that nobody hangs there; the hang-up rule is exercised on a steep bank, forwards (9 of 24 hang) and backwards (9 of 24) | No rider is held between the wheels on a quarter's lip any more (0 of 24 in each row), so those rows cannot guard the rule (the tester's verdict); on the bank riders still hang, fall after a second and get up |
| The late pop against a ledge | The fall comes within three ticks of the rule's second, with the weight down | At 4 m/s the rider would fall without the rule after two seconds in the air (the tester's verdict) |
| The ceilings between two low quarters | 3, 1 and 0 of 24 (were 6, 12 and 6) | Measured: 5, 11 and 5 before, 3, 1 and 0 now |
| The fall pose's largest move of the hips | Bound 0.13 m a tick (was 0.12) | A fallen body whose board catches an edge tumbles at 14 rad/s, which moves the hips 0.122 m in a tick; the two largest moves are such tumbles |
| `first-ride.run` | Recorded again | The state's new line changes every fingerprint from tick 0 |
| A push stroke under way when the board comes to rest with no wheel down | Broken after the same 0.05 s that the air gives it; a slide keeps it as before | The figure read "not in the air" as "on the wheels"; on the deck the foot would finish its stroke for up to 0.6 s with nothing to push on (the review's point 1) |
| A rider with the board on an edge and one axle down | Outside the hang-up rule; SMB-M87/Kinetra-Lab#1579 takes it up | Counting it as hung makes the slow roll off a low ledge a fall. It leaves one case worse: 24 of 300 starts at a block of 0.4 m with up held stay under 0.1 m/s for over 2 s (before 1), the longest 9.5 s (before 3.2 s). The riding page's "lying on an edge is a fall after a second" has this exception until that issue is done |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A rider on a thin lip lies on it with the board; one who hangs on a steep bank falls after a second and gets up | Three lips, 24 rides each: at least 8 touch with the board, nobody hangs on the two quarters, at least 6 hang on the bank | Unit |
| Backwards | A quarter's lip (at least 8 touch, nobody hangs) and the steep bank (at least 6 hang, fall and get up) | Unit |
| A late pop against a ledge ends in one fall at the hang-up's second | The fall within three ticks of it, the weight down | Unit |
| A rider at rest on the board: not in the air, no trick, stored and going on the same, a changed park, a landing, both feet on the board | The tester's six cases in `on_the_board_tests.cpp`; the flights case now also asks that a flight came down on the board first | Unit |
| A stroke that began on the wheels stops when the board rests with no wheel down | Both feet on the board within an eighth of a second, for the half second after; fails with the fix taken out | Unit |
| Fewer falls between two low quarters | The lowered ceilings | Unit, long |
| The recorded first ride | Replays to tick 1200 | Control replay |

## What and why

Part of SMB-M87/Kinetra#827; the engine half is SMB-M87/Kinetra#860, which lands on Kinetra `main` with the board train, SMB-M87/Kinetra#897; this pull request pairs with that one.

- **`external/Kinetra`** moves to 58122c9, the merge commit of the board train SMB-M87/Kinetra#897 on Kinetra `main`. Against the train's pointer e7d728c it brings the three steps of that train (the board of SMB-M87/Kinetra#860, and SMB-M87/Kinetra#861 and SMB-M87/Kinetra#869, which leave every ride the same bit for bit) and `main`'s distance field repairs and pixel canvas. The branch holds the train's tip 8ba3483 by merge commits.
- **`rider.cpp`:** `notice_ground` (the board down is not the air; resting on it hangs up), `noses_down` (also on the board).
- **`rider_pose.cpp`:** a foot pushes only with a wheel down, and a stroke under way breaks when no wheel carries the board.
- **`presentation/skateboard.cpp`:** `deck_bottom` is the engine's `board_height`.
- **Tests and the record,** as in the tables.

**Measured,** with the programs of SMB-M87/Kinetra-Lab#1518 ([its comment](https://github.com/SMB-M87/Kinetra-Lab/issues/1495#issuecomment-7977796869)) outside both repositories. "Before" is the train at 3228b61 with the engine at ce92027 (the same rides as 06ac6e58); "now" is this branch with the engine at aeccf14; the middle column is the engine at 0e69bb1, before the review of SMB-M87/Kinetra#860 made the bar's rounding wider and its looks finer.

| | Before | Engine 0e69bb1 | Now |
| --- | --- | --- | --- |
| `fm.cpp 60`: a beginner's first minute, 240 rides, falls a minute | 1.22 | 1.14 | 1.19 |
| The same over four blocks of 240 rides (seeds moved by 0, 1000, 2000 and 3000): falls | 292, 307, 342, 324 | 273, 291, 319, 305 | 285, 293, 311, 320 |
| `m.cpp 40`: 161 rides, falls a minute | 1.39 | 1.27 | 1.38 |
| `parts.cpp`: the same 240 rides, falls in all | 292 | 273 | 285 |
| `parts.cpp` on 720 other rides (seeds 61 to 240): falls in all | 973 | 915 | 924 |

The gain is small and said plainly: 1265 falls before against 1209 now over the four blocks (4%), where one block differs from the next by up to 50. What shows it is that every block and the 720 other rides are under the state before; `m.cpp`'s 161 rides show none (224 falls against 222). The gain at a quarter's lip, below, is the large one.

Per part on the 720 other rides, before to now: bank 99 to 79, ledge 177 to 162, quarter 79 to 63, down ledge 23 to 14, funbox 66 to 62, speed bump 39 to 35, down rail 26 to 28, kicker 46 to 49, open ground 406 to 427. The parts with an edge the board can lie on go down. Open ground goes up (it was 396 at 0e69bb1): a ride that passes one edge differently goes on differently, so its later falls move between the parts, and only the sum is one ride's count.

The three known cases, the same grid on both sides (my grids, written down in `cases.cpp` below):

| Case | Before | Now |
| --- | --- | --- |
| SMB-M87/Kinetra-Lab#1485: up held between two quarters of 0.4, 0.5 and 0.6 m (radius 1 and 1.4 m, 4 to 7 m apart, 2.5 to 5 m/s, 84 rides a height, 8 s) | 16, 53, 16 fall | 9, 6, 0 |
| The same on the test's 24 rides a height | 5, 11, 5 | 3, 1, 0 |
| SMB-M87/Kinetra-Lab#1533: onto an edge of 0.05, 0.10 and 0.15 m at 3, 4 and 5 m/s, slants 0 to 1 rad, 18 rides a height, coasting | 7, 13, 13 | 8, 12, 13 |
| The same, crouching | 6, 11, 11 | 6, 11, 11 |
| SMB-M87/Kinetra-Lab#1523: a bank of 15, 20 and 25 degrees, 0.6, 0.95 and 1.3 m of flat, a ledge of 0.4 m; off the bank at 3.3 to 3.9 m/s, 54 rides | 19 | 19 |
| The same without the ledge | 0 | 0 |

SMB-M87/Kinetra-Lab#1533 and SMB-M87/Kinetra-Lab#1523 stay open: this step does not change them, and RIDE 3 takes them up after it. Part of SMB-M87/Kinetra-Lab#1485: its falls go down, not to the 0 it asks for.

<details><summary>cases.cpp, in short</summary>

- #1485: `Ride({ground(), west, east})` with `east.turn = 4`, places at minus and plus the reach; reaches 4 to 7 m in steps of 0.5, speeds 2.5 to 5 m/s in steps of 0.5, `ride.roll(speed)`, `ride.go(8, up)`; a ride counts when `falls > 0`.
- #1533: a platform of 4 by 20 m at `{7, 0}` of the height; the board turned by the slant (0, 0.2, 0.4, 0.6, 0.8, 1 rad), `ride.roll(speed)`, 4 s with no key or with pop held.
- #1523: a bank with a deck of 2 m whose foot is at x = 0, its height `(v * v - 0.25) / (2 * 9.81)` for v = 3.3, 3.42, 3.54, 3.66, 3.78 and 3.9 m/s and its length from the angle; a ledge of 6 by 1.5 by 0.4 m whose face is at the gap; the rider starts 1 m from the back of the deck at 0.5 m/s and coasts for 6 s.

</details>

**What a player sees at a quarter's lip that differs from part 1.** A rider who came down on the lip of a quarter without a deck used to stand still with the wall between the wheels and the board through the concrete, and fell after a second by the hang-up rule (SMB-M87/Kinetra#787). Now the board lies on the lip. With up held the rider rolls off it again: 14 of 500 fall, before 132. With no key most riders still fall there, but at once and not after a second of hanging: 164 of 500, before 194. No rider is held between the wheels on a quarter's lip any more (0 of 1500 for over half a second, before 147). On a steep bank riders still hang and fall after a second, as in part 1.

## Release video

- **Title card:** The board meets the edge
- **Plain narration:** A rider who comes down on the lip of a ramp lies on it with the board and can roll off it again, instead of sinking through the wall and falling.
- **Programmer narration:** The Lab reads the engine's `board_contact`: a rider on the board is on the ground. Film a quarter of radius 2 m and height 1.2 m without a deck, entered at 6 to 7 m/s with up held, before and after.

## Verification

Level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/262-skatepark`: rows of more than one area). On the head 1092ff7 with the engine at 58122c9, on Linux with GCC 13.3 unless a line says otherwise. The commands are the tool's own, run with `--run --graphics`:

| Command | Result |
| --- | --- |
| `check_docs.py`, `check_copies.py --base origin/integration/262-skatepark`, `check_comments.py --root . --base …`, `tools/logic_io/check_logic_io.py --base …` | passed |
| `cmake --build --preset dev --target kinetra_capture_tests kinetra_skatepark_tests kinetra_skatepark_hole_tests kinetra_skatepark_park_file_tests kinetra_skatepark kinetra_skatepark_play_tests` | built, no warning |
| `ctest --preset dev -R '(^kinetra_capture:)\|(^kinetra_skatepark(_holes\|_park_file)?:\|^kinetra_skatepark_arguments:parts$\|^kinetra_skatepark_control_)\|(^kinetra_skatepark_play:)'` | 534 of 534 passed |
| `cmake --build --preset graphics --target kinetra_skatepark_presentation_tests kinetra_skatepark`, `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark'` | 35 of 35 passed |
| `(cd external/Kinetra && …)`: the engine's own dev and graphics suites for the pointer's range e7d728c..58122c9 | running here; CI's full round of SMB-M87/Kinetra#897 passed them on the same tree (`linux`, `windows`, `web`) |

- **The Lab's whole suite on this engine:** CI's `lab` job of SMB-M87/Kinetra#897 built this pull request at 0f5b5f5 with the engine's tree of 58122c9 and passed Lab's 2970 tests; the train's tip taken in since changes nothing of the rider.
- **The round before, on 0f5b5f5 with the engine at aeccf14** (range 06ac6e5..aeccf14, which also held the network and the lit scene): the tool's commands all passed, 713 of 713 Lab tests in `dev` (capture, the Dotio agent and replay, lab control, the control, arguments and record suites of Demo, Dotio, Evo and i4sim, and Skatepark), 35 of 35 in `graphics`, and of the engine 1559 of 1559 in `dev` and 393 of 393 in `graphics`.
- `kinetra_skatepark --replay labs/skatepark/tests/records/first-ride.run`: passes to tick 1200 with the record of 1d03fca on the engine at 58122c9; no fingerprint moved since the engine at 0e69bb1, so it is not recorded again.
- The stroke case fails with the fix taken out (`REQUIRE(both_feet())`, line 162).
- `clang-format` 23.1.5 on the changed files: clean. `python3 tools/tidy/tidy_changed.py --base origin/integration/262-skatepark` on 0f5b5f5: 7 runs clean; no source of this step changed since.
- **Toolchains of the measured constants.** The three ceilings between two low quarters (3, 1 and 0, which stand on the measurement), `held == 0` on the lips and the fall pose's bound of 0.13 m were measured with GCC 13.3 on Linux only. Windows with GCC and with Clang first run them in the train's pull request into `main`; a ceiling that fails there by one ride is this constant, not a fault.
- Web, run by RIDE 4 on 1092ff7 merged with the train at 15e9d17 (tree e1701d1, engine 58122c9; Emscripten 7.0.3, every target): the build passes, the smoke test passes 41 of 41, Skatepark draws 30 frames in 5.9 s.
- Windows, run by RIDE 4 on the same tree: a syntax check with mingw-w64 and warnings as errors of `labs/skatepark` (59 files), Kinetra's `src` (91), `launcher` (14) and `presentation_tests.cpp`: no errors. Not a Windows build: linking and running are not covered.
- RIDE 4's own runs on that tree: `dev` 655 of 655 with the replay of `first-ride.run`, `graphics` 40 of 40.

## Review notes

- The engine pointer is on Kinetra `main` (58122c9). The measurements above were made with the engine at aeccf14, the board alone; the two steps on top change no ride, which `first-ride.run` shows by replaying unchanged on 58122c9.
- `first-ride.run` and the three places in `rider.cpp` have one owner until this is in (agreed with RIDE 3).

- The tester's three findings (a changed park, a flight that ends on the board, a foot that pushes in the air) and what changed for each: [the worker's answer](https://github.com/SMB-M87/Kinetra-Lab/pull/1556#issuecomment-7981707886). Its [verdict on the three changed tests](https://github.com/SMB-M87/Kinetra-Lab/pull/1556#issuecomment-7981392882) and what changed for it: [the second answer](https://github.com/SMB-M87/Kinetra-Lab/pull/1556#issuecomment-7981938750).
- **A limit, from the tester, now a decision with an issue:** a rider who lies on the edge of a block with the board and one axle down is outside the hang-up rule and can creep there with up held; the row in *Decisions* has the figures and SMB-M87/Kinetra-Lab#1579 takes it up. A pop frees the rider.
- **The review's round 1** ([Fix first](https://github.com/SMB-M87/Kinetra-Lab/pull/1556#pullrequestreview-6474625094)): point 1, a stroke under way on a board with no wheel down, is repaired in 0f5b5f5 with its case; point 2 is the issue above. Its nits: the flights case counts flights that came down on the board first, and *Verification* names the toolchain of the measured constants. Its proposed check was carried out by hand here: every reader of `air_seconds` outside `rider.cpp` was read again (`session.cpp` 143 and `tricks.cpp` want a flight, `ride_screen.cpp` 135 a speed, `rider_pose.cpp` 148 the hands of the air; only the two in the push read it as "on the wheels").

### For the next worker

- A rider at rest who touches with nothing the state names can still lie on the weight; the late pop test hangs that way now.
- Riders hang on a quarter's lip far less than before; a test that needs a hung rider should use the steep bank.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEUvumywBPNTtQUHok) · [tester](https://claude.ai/code/session_01X7aQDGjybWYQU6ypxfRaZY) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

Effort: 29.7k tokens written (≈ 46 pages) · 15.8M read · $7.09 at 2026-12 prices, 11:34 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEUvumywBPNTtQUHok","role":"worker","written":29694,"read":15841864,"usd":7.09,"model":"fable","at":"2026-12-23T11:34:38Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
