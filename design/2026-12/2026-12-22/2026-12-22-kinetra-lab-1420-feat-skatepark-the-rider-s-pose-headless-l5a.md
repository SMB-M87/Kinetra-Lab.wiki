# feat(skatepark): the rider's pose, headless (L5a)

*Pull request [SMB-M87/Kinetra-Lab#1420](https://github.com/SMB-M87/Kinetra-Lab/pull/1420), merged 2026-12-22 from `ext/262-rider-pose`.*

## Problem

The ride knows a board, a weight and a stance, and nothing about a body. L5b has to draw a jointed rider (step L5a of the plan in #1295), and L6a's tricks need a body that can grab and let its feet go.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the pose lives | A `RiderFigure` beside the ride, stepped once after each step of the ride; it reads `const RiderState &` | The ride, its stored state and its fingerprint do not change. The figure is not stored: one made for a ride under way starts in the pose that fits it |
| How a limb is placed | Hips, trunk, hands and feet are aimed; Kinetra's `two_joint_reach` puts the knees and elbows | Bones keep their length by construction, and the side a joint bends to is an input |
| No jump | Every aim is eased, and a fall or getting up starts from the pose of the step before. While falling, the body comes loose from the board | A blend between "on the board" and "lying" flipped sides when the board tumbled: up to 1.3 m in one step in random rides, now at most 0.15 m |
| A fall | The rider ends on the back; head, hands and ankles are swept against the park, so they lie on it. It turns to a direction in which every joint is clear of the park, or the best of 17; on the way down hips and head are kept out of the ground | Knees then bend up, never into the ground |
| Getting up | Starts lying beside the board at the place the ride puts it back, where there is room and a bed at the board's height, and takes 0.6 s | The ride itself moves the board there in one step |
| What the ride does not know | `RiderMoves` is an input: a `Grab` (nose, tail, toes, heels) and `feet_free` | L6a can feed it without a change here |
| Regular and goofy | `Footing`, chosen when the figure is made | Mirrored riders for WATCH |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Feet stay on the board | Each foot the pose calls planted is at its place on the board, in every named pose and in random rides | Targeted |
| Knees and elbows bend the right way | The hinge of each knee in every step; the elbow is not in front of the arm while the hand is | Targeted |
| No jump between poses | The biggest move of a joint in one step, over falls, getting up, broken-off pushes and random rides with grabs | Targeted, the random rides labelled `long` |
| A fall ends lying on a surface | Distance of pelvis, head, hands and ankles to the park, on the flat, on a bank, beside a wall, at a step and from the air | Targeted |
| Mirrored and backwards | Goofy equals the mirror image; rolling backwards equals the other footing rolling forward | Targeted |

## What and why

Part of #262

The headless half of the rider: from the state of a ride, where each of 18 joints is while standing, crouching, leaning, pushing, popping, in the air, grabbing, grinding, falling, lying and getting up. New files only (`rider_pose.h`, `rider_pose.cpp`, tests), plus two lines in `labs/skatepark/CMakeLists.txt`. Nothing is drawn yet; that is L5b.

## Verification

Risk level: Full (`verify_impact.py`: `CMakeLists.txt` touches a second area)

- On the merge with the train (`integration/262-skatepark` at bd6259f1, L6a and the park file included): `cmake --build --preset dev`, every target.
- `ctest --preset dev -R '^kinetra_skatepark|^kinetra_ci_windows_watch$' -LE graphics`: 186 of 186 passed, `long` and `slow` included; `kinetra_verify_impact` passed. The `graphics` tests were not run here: this step draws nothing.
- `tidy_changed.py --base origin/main`, `check_math.py --base origin/main`, `check_logic_io.py --base origin/main`, `check_comments.py`, `check_copies.py`, `check_docs.py`, `test_impact_table.py` and clang-format 23.1.5: clean.
- Outside the repository: 61 random rides of about 28 s each, biggest move of a joint in one step 0.146 m (on the engine of 86a42b6, before the tester's findings); after the review 24 longer rides, 0.139 m. The poses were also drawn as stick figures and looked at.

## Review notes

- The test's bound for a move in one step is 0.2 m, above the measured 0.146 m, so that the repair of the rolling body does not turn it red. The flips it guards against were 0.29 m to 1.3 m.
- **Cost:** with the engine built for debugging, a step of the pose takes about 1 µs while riding and 0.3 ms while fallen, a step of the ride 1.3 ms; a search for a clear direction took up to 11 ms, at most every 0.15 s.
- **Known limits, #1425 (`later`):** hands and knees pass through a wall while riding close to it; in 4 of 148 falls of random rides the head or pelvis passes through an obstacle on its way to a free place; in 10 of them a limb ends 3 to 10 cm inside.
- During a push the foot at the back leaves the board on purpose, and the pose says so.

### For the next worker

- **Use:** make `RiderFigure(scene, ride.state(), footing)`, call `step(scene, state, moves)` once after each `Rider::step`, read `pose()`. `limbs` lists the 13 bones to draw with a radius at both ends; `pose().at(Joint::…)` is in world metres; `pelvis`, `chest` and `head` are rotations with x to the front, y to the left and z up.
- **Between two steps:** blend the joints of two poses in a straight line, but not over the step in which the stance leaves `fallen` or a restart: there the ride moves the board at once.
- **The deck:** the ankles stand on a deck top at 0.0635 m above the axles, taken from L3's `skateboard.cpp`. If the drawn deck changes, `deck_top` in `rider_pose.cpp` changes with it.
- **With L6a (#1419), in L5b:** the pose needs no new state for it. It reads a grind from `board.sliding()`, which is what `Rider::grinding()` returns. For the tricks, set `RiderMoves` from `state.tricks`: `grab = Grab::toes` (or another grab) while `holds_the_board()`, and `feet_free` while `now.kind` is a kickflip, heelflip or shove-it. Two tests ride real grinds and tricks this way. In a flip only the drawn board turns (`tricks.board_turn()`) and the rolling body does not, so the feet are free of the board then and stand on it again after the catch: the one exception, besides a push, a fall and getting up, to "feet stay on the board", and the pose's `left_foot_on_board` and `right_foot_on_board` say so.
- **Cost time:** a fixed hint for the bend of a joint flips when the limb passes along it. Knees now turn about a hinge of the pelvis, elbows remember their side.

Sessions: [worker](https://claude.ai/code/session_01X7aQDC8t6rrSyzzwAzY5bx) · [tester](https://claude.ai/code/session_01X7aQDGJPi6ZYccpV9StCgn) · [reviewer](https://claude.ai/code/session_01X7aQDE9U8MdUx3bwJQ6ekQ) · [manager](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 136.9k tokens written (≈ 211 pages) · 28.7M read · $11.60 at 2026-12 prices, 20:37 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDC8t6rrSyzzwAzY5bx","role":"worker","written":136901,"read":28672545,"usd":11.6,"model":"opus","at":"2026-12-22T20:37:03Z"} -->

https://claude.ai/code/session_01X7aQDC8t6rrSyzzwAzY5bx

---
_Generated by [Claude Code](https://claude.ai/code)_
