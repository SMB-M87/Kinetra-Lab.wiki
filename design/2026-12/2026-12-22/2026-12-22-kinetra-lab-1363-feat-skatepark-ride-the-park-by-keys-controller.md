# feat(skatepark): ride the park by keys, controller and touch

*Pull request [SMB-M87/Kinetra-Lab#1363](https://github.com/SMB-M87/Kinetra-Lab/pull/1363), merged 2026-12-22 from `ext/262-riding`.*

## Problem

The skatepark of step L1 is data and a drawing from above. Nothing rides in it, so nobody can judge whether the park's sizes and a ride by a few keys are fun. This is step L2 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1295).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Controls | One direction, POP and TRICK. Up pushes, down brakes, left and right lean; holding POP crouches, releasing it jumps | The plan's few keys, the same on every device. TRICK has its place and does nothing until step L6 |
| Up in a hollow | Up stretches the rider where the ground curves up and crouches on a slope | The key that pushes on flat ground also keeps the height in the bowl |
| Stick | Up and down count from a tilt of 0.35 | A thumb held to the side is never exactly level, and must steer without pushing |
| Nose down off an edge | The rider leans back 0.3 m and bends the knees, only on flat ground and not while backing | Rolling slowly off a 0.3 m ledge tipped the rider over the front in 63 of 168 rides, now in none. It does not keep the bowl out fully: with up held, 22 of 240 rides of 40 s have a fall there, cured by a steeper angle in #1380 |
| Down at a standstill | After half a second the rider rolls slowly back | A rider in front of a wall gets away without a restart |
| Riding backwards | Steering and pushing follow the way the rider goes | Right stays right |
| Help | One number, 1 by default, scales balance, the lifted axle, the landing and how hard a bump may be; 0 is strict | On help 1 a rider climbs the 30° bank at 3 to 6 m/s |
| Lifted axle | New `settle_help` in Kinetra (SMB-M87/Kinetra#749) | Without it, 448 of 450 rides onto the park's ramps from 3 to 6.5 m/s fell; with it 7, all on the funbox |
| Hanging on an edge | Slower than 0.25 m/s for 1 s, with a wheel in the air and the weight on a surface that faces up, is a fall | Without it some riders hang for good, and a player should not have to solve such a state. **The cost:** in a grid of starts beside ledges, 49 rides fell by this rule that did not before, and the right key could have freed 22 of them. In random play it is rare: 5 falls in 2 hours. For the playtest to judge |
| Joints of ground | A ground part's foot is 3 cm wider than its top | Two blocks that only touch leave a hairline |
| Riders and the scene | The scene is passed to each step | Several riders share one park |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No holes | A line down every 5 cm of the reference park (labelled `slow`), every 61 cm in the fast tests; a wheel dropped on the edges of every part | Full |
| Shapes fit their part | Every kind in all 8 turns | Targeted |
| Drop in and come out | Between two quarters of 1.5 m | Targeted |
| Pop onto a ledge | 0.4 m at 4 m/s | Targeted |
| A pumped bowl keeps its height | 26 s with and without up | Targeted |
| A recorded ride replays exactly | In memory, over the socket, and `first-ride.run` in every CI build | Full |
| Keys, controller, touch | Bindings; the session by keys, by fingers and by two fingers at once | Full |
| Random rides | Wheels and weight stay out of the concrete, every fall ends in getting up; stored in every stance and gone on with | Targeted |
| Hanging, getting up after a turn, broken stored numbers, a placed rider | Each fault of the tester has a test that fails without its fix | Targeted |
| Slowly off a 0.3 m ledge, slowly into a wall, backing into a wall | 8 headings, 6 speeds: no fall; the wall gives no speed back beyond what came in | Targeted |
| A stick held almost sideways | The same ride as exactly sideways | Targeted |
| Through the corners of the bowl with up held | 20 s in two diagonals without a fall (labelled `long`) | Targeted |
| A fallen rider | Drawn in another color | Full |

## What and why

Part of #262

The skatepark can be ridden, as a marker on the map with speed, height and height above the ground in the shared status strip. A reader must learn: the parts become solids in `pieces.cpp`, the rider in `rider.cpp` only decides what a person does, and Kinetra's `RollingBody` moves the board. Every value of the feel is in `feel.h`, every key in `controls.h`.

- W A S D, arrows or the controller's direction ride; Space or A pops; F or B is TRICK; C shows the whole park; R goes to the start; P pauses; the wheel or a pinch zooms. On a touch screen a floating stick is left and POP and TRICK are right.
- `--control-port`, `--record` and `--replay` work as in the other labs: `go <x> <y>`, `hold` and `release` with `pop` or `trick`, `restart` and `observe`.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area)

| Command | Result |
| --- | --- |
| `ctest --preset dev`, the rows that `verify_impact.py` names for Lab | 190 of 190 passed on 0d30b0c0, the 5 cm lines and the new record of the ride included |
| `ctest --preset graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark'` | 12 of 12 passed on 0d30b0c0 |
| `tools/tidy/tidy_changed.py`, clang-format 23.1.5 | Clean |
| `clang++ -fsyntax-only` with the warnings as errors on the logic and its tests | Clean |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` | Clean, no allowlist grew |
| Nine broken versions of `rider.cpp`, one for each condition that the review or the tester asked about | Each fails a test |
| Kinetra's own suites for the moved pointer | Run on SMB-M87/Kinetra#749, not again here |

Measured in the reference park on 0d30b0c0, `g++ -O2`:

| What | Number |
| --- | --- |
| One push | about 4.2 m/s, 15 km/h |
| Holding up | about 5 m/s, 18 km/h |
| A pop | about 0.7 m |
| Up held in the bowl, 12 rides of 40 s | highest point on average 1.85 m above the bowl's floor (its edge is at 1.8 m), 3 falls |
| Random keys, 60 rides of a minute | 1 fall a minute; 3 when mostly up is held; no broken state |
| Slowly off a ledge without a pop, 0.3 to 3 m/s | up to 0.3 m no falls; from 0.45 m 79 of 168 |

How it feels by hand is not tested: that is for the user's playtest.

## Review notes

- **Shared files:** only `tools/verify/impact.md`, the two skatepark rows. The lab stays out of the launcher and of `release.yml` until step L3.
- **Browser:** the lab has no web page yet, so its recorded ride does not run there. Kinetra's rolling body fingerprint does.
- **Tests:** three cases take more than 2 seconds on a runner and carry the `long` label of #1367.
- **Known limits:** leaning back can make a rider fall in the bowl, and no test rolls backwards off a ledge (#1380, the first thing to do in step L3; its patch is ready). a rider who gets up on uneven ground can stand with a wheel up to 1.8 cm in it for one tick, 7 times in 1,500 rides. Rolling slowly off a 0.3 m ledge with down held can still tip the rider over, 14 of 192 rides. The bowl's highest point is lower than on the first version of the engine, which added energy by mistake; whether the pump feels right is for the playtest. Interpolation, a quarter turn and the rounded profile of the speed bump belong in Kinetra (SMB-M87/Kinetra#767). The engine can freeze a rider with a wheel inside a block, seen once in 643 random rides of 40 s; a restart helps (SMB-M87/Kinetra#764). Leaning on the grass at more than 7 m/s can give height (SMB-M87/Kinetra#760), and so can the landing help in the air (SMB-M87/Kinetra#763). Beyond the grass there is no ground; a rider who leaves the park gets up in it after 2 s. A line exactly on the joint of two solids passes between them, a wheel does not.
- **Speed bump:** its round crest is 12 thin blocks, because Kinetra's `Tube` has round ends that would stick out of the part.

### For the next worker

- `Rider::state()` holds what a drawing needs: `board.pose()`, `board.weight`, `board.axle_lean`, `stance`, `travel`. `ParkScene::parts` gives the solids of each part, with its surface in `solids(part)`.
- A step costs about 35 µs per rider in this park, so 8 riders take about 0.6 ms of a 60 Hz frame (2 steps). All riders can share one `SolidScene`.
- A trick that lifts an axle on purpose must set `settle_help` to 0 while it lasts.
- `first-ride.run` must be recorded again whenever a value in `feel.h` changes.

Sessions: [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT) · [outside session](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 1060.8k tokens written (≈ 1632 pages) · 196.2M read · $120.36 at 2026-12 prices, 13:09 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCCJj5vJ3R7ycSZxPT","role":"manager","written":1060766,"read":196194393,"usd":120.36,"model":"opus","at":"2026-12-22T13:09:16Z"} -->

https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT

---
_Generated by [Claude Code](https://claude.ai/code)_
