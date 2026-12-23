# Skatepark: a rider who rolls into an edge stays on the board

*Pull request [SMB-M87/Kinetra-Lab#1518](https://github.com/SMB-M87/Kinetra-Lab/pull/1518), merged 2026-12-23 from `ext/1495-first-minute`.*

## What and why

Closes #1495

Someone who rides the Skatepark for the first time fell more than four times a minute. In 70% of the falls the wheels stopped against a kerb, ledge or grass edge at pushing speed and the rider tipped over its top; in 12% the same happened against a higher wall. Now such a rider rolls back from the edge and stays on the board, and up pushes on away from it. An edge of up to 0.15 m is rolled onto, as before.

### Before and after

Rides of 60 seconds in the reference park from its start place, with simple keys and fixed seeds, release build. Before is the train at bd19b3e8, after is c1df5f59; the head c185937f adds only the train, which does not touch the ride.

| 240 rides (4 mixes, 60 seeds each; `tests/beginner.h`) | Before | After |
| --- | --- | --- |
| Falls a minute | **4.62** | **1.22** |
| Tipped over an edge | 786 | 100 |
| Thrown off by a wall | 140 | 47 |
| Hung up on something | 9 | 0 |
| Other falls | 174 | 145 |
| Standstills (3 s within 0.5 m, up held for at least 1.5 s of it) | 9 | 2 |
| Rides without a fall | 25 (10%) | 92 (38%) |
| Metres ridden a minute | 228 | 254 |

| Falls a minute per mix | Before | After |
| --- | --- | --- |
| Push or steer, one at a time | 5.33 | 1.23 |
| Push while steering | 5.73 | 1.18 |
| Push, steer and pop at once | 3.92 | 1.50 |
| Push, steer, pop or brake, one at a time | 3.50 | 0.95 |

Where and how fast, over the same 240 rides. A fall belongs to the smallest part within 0.5 m of the board; the grass edges count as open ground.

| Part | Before | After |
| --- | --- | --- |
| Ledge | 601 | 50 |
| Open ground and grass edges | 241 | 124 |
| Bank | 61 | 32 |
| Kicker | 57 | 9 |
| Speed bump | 35 | 15 |
| Quarter | 34 | 23 |
| Funbox | 32 | 22 |
| Stairs, pad and platform | 32 | 5 |
| Rails and down ledge | 16 | 12 |

| Speed just before the fall | Before | After |
| --- | --- | --- |
| Under 2 m/s | 124 | 22 |
| 2 to 4 m/s | 800 | 169 |
| 4 to 5.5 m/s | 180 | 96 |
| From 5.5 m/s | 5 | 5 |

The first set, 161 rides (one with only up held, 40 of each mix, other seeds and a script outside the repository): 4.11 falls a minute before, 1.39 after; standstills 3 and 4; rides without a fall 21 and 63. On a36828ff it was 4.11 as well.

### What the rule does

`Rider::roll_back_from_an_edge` looks just ahead of the two leading wheels, for a rider who rolls on four wheels or crouches, forwards or backwards. A crouching rider may have the wheels off the ground for up to 0.15 s, because they lift as the crouch begins.

| Case | What happens |
| --- | --- |
| Into an edge higher than about 0.16 m, below 5.5 m/s | Rolls back at a quarter of the speed, and at 1 m/s or more while up is held. Pushing alone reaches about 5 m/s |
| Into an edge up to 0.15 m (`edge_climbed`), such as a pad | Rolls onto it, as before. Straight ahead the train also climbs 0.16 to 0.2 m, but there a slant of 57° already throws the rider off, so those edges turn the rider back |
| Without input between two edges | Comes to rest: a touch never adds speed |
| Off a lip with the nose far down | As before: a face counts only when it is steep to the world as well as to the board |
| From 5.5 m/s (`edge_catch_speed`) | Falls, as before. Tested from 0.05 m/s below to 0.1 m/s above |
| Up held against an edge | Rolls back once, and up then pushes away from it: 1 turn back in 10 s, no jitter. Before: 5 falls in those 10 s, or standing still against it |
| Touching a ledge at a slant under 30° | Rolls on along it, the same as before |
| Onto a steep bank | Rolls up it, as before: a face steeper than 60° is an edge. Where the wheel first meets a rounded corner, a ray reads the slope of the face behind it |
| In the air, on a grind, popping, or rolling back with down held | Unchanged |

Repaired on the way, each with a test: slants from 20° turned the rider back, some hits at 6 m/s were caught because the hit itself had slowed the board, and from the tester: a rider who begins to crouch just before an edge, and a bank of 48°; from the reviewer: a rider who crouches off a lip hung on it, a rider without input was kicked between two edges for good, and low edges turned the rider back.

Pops are untouched: of 5440 rides that pop at a ledge, the same 23 end hanging on it before and after.

**Cost:** `Rider::step` in the reference park goes from about 45 to 51 µs (best of three, release), for the sweeps. For eight riders at 120 steps a second that is about 0.6% of one core, so the sweep is not skipped anywhere.

**`first-ride.run`** is recorded again: it differs from tick 424, where the ride meets an edge.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark`; the CMake line that adds the new test file raises it from Targeted)

The base is a train, where CI runs only light checks, so this local run on c185937f, with the train at 09e11f87 merged in, is the evidence.

| Command | Result |
| --- | --- |
| `ctest --test-dir build-dev -R '^kinetra_skatepark(_holes\|_park_file\|_play)?:\|^kinetra_skatepark_(arguments:\|control_)'`, the slow and long tests included | 417 of 417 passed |
| `ctest --preset graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark'` | 29 of 29 passed |
| `tidy_changed.py --base origin/integration/262-skatepark` | Clean |
| Web, Emscripten 7.0.3: `cmake --preset web`, then `cmake --build build-web --target kinetra_skatepark_logic kinetra_skatepark_saves kinetra_skatepark_presentation -- -k 0` | Builds without an error |
| Windows, `x86_64-w64-mingw32-g++-posix -fsyntax-only` on the 52 skatepark files of the `dev` build | 52 clean. `presentation_tests.cpp` is not in that build |
| `first_minute_tests.cpp` against the train's ride without the fix | 13 of 19 fail, as they must. The other six guard what had to stay: rolling along a ledge, popping onto one and grinding, a speed bump, a steep bank, a low edge and a lip. The last two, and the one on coming to rest, each fail when only their own part of the rule is taken out |
| `check_math.py`, `check_logic_io.py`, `check_copies.py`, `check_docs.py`, `check_comments.py`, clang-format | Clean |

The test on a late pop has two new starts, because at the old one the rider now rolls back while still crouching; it requires the pop as well. Seven older tests made a rider fall by riding into a wall at pushing speed. Five now roll at 6 to 8 m/s and two roll down a bank first; each still requires the fall. The bowl's coping and the ceilings for low quarters (#1481) pass unchanged.

## Review notes

- The first-minute tests hold 8 rides per mix under a ceiling: 12, 12, 20 and 12 falls. Before the fix they had 46, 34, 33 and 34; now 4, 7, 11 and 7.
- Not fixed: a rider who comes off a bank just before a ledge is on two wheels there and still falls in 16 of 54 rides, 29 before (#1523).
- Not fixed: a rider who lands with the board across the course tips over on flat ground, the largest group that is left (#1515).

### For the next worker

- SMB-M87/Kinetra#827 makes the board itself collide, which changes what happens at an edge: measure these rides again after it. The tests check the outcome (on the board, away from the edge), not the contact.
- A wheel reports one contact, so a wheel on the floor hides the wall it touches. That is why the rule sweeps ahead instead of reading the wheels.

For the wiki (`Skatepark-riding`): a rider rolls onto an edge up to 0.15 m; into a higher one slower than 5.5 m/s they roll back and stay on, faster is a fall; right after a bank it can still be one (#1523); at a slant under 30° the rider scrapes along. The values are the `edge_` ones in `feel.h`. `first_minute_tests.cpp` measures a beginner's first minute.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGnC3g8GoBjZ9PLvtc) · [tester](https://claude.ai/code/session_01X7aQDEujAXshrNnySPRUEq) · [reviewer](https://claude.ai/code/session_01X7aQDC87xqjhVxiHGtr8xp) · [orchestrator](https://claude.ai/code/session_01X7aQDEPxm5JsR1bH6tcYjx)

Effort: 121.8k tokens written (≈ 187 pages) · 30.9M read · $11.97 at 2026-12 prices, 04:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGnC3g8GoBjZ9PLvtc","role":"worker","written":121845,"read":30906692,"usd":11.97,"model":"opus","at":"2026-12-23T04:01:00Z"} -->

https://claude.ai/code/session_01X7aQDGnC3g8GoBjZ9PLvtc

---
_Generated by [Claude Code](https://claude.ai/code)_
