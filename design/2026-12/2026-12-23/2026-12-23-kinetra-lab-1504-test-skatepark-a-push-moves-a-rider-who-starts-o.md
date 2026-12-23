# test(skatepark): a push moves a rider who starts on a slope

*Pull request [SMB-M87/Kinetra-Lab#1504](https://github.com/SMB-M87/Kinetra-Lab/pull/1504), merged 2026-12-23 from `ext/1434-start-on-slope`.*

## What and why

The frozen start on a slope is cured by the repaired rolling body (#1422), so this changes no code: it adds the tests the issue asks for. They hold that a push moves a rider who starts, or restarts, on the land's slopes in the reference park and on a bank in a built park.

Closes #1434

Measured on the train with Kinetra 1f6b3619, a release build, the reference park:

| Start | Push for | Before (the issue) | Now |
| --- | --- | --- | --- |
| Terrain at 11.6, 2.3, turn 4 | 5 s | 0.00 m, 456 to 458 µs per step | 14.69 m, 55 µs |
| Terrain at 0, 15.2, turn 6 | 5 s | 0.00 m, 498 to 515 µs per step | 21.77 m, 52 µs |
| Asphalt at 0, -38, turn 2 | 5 s | 16.79 m, 54 µs per step | 20.22 m, 78 µs |

The "now" column was measured on b1fc5065, before #1481 and #1486 landed. The counts below were measured again after both.

Of 1432 starts on bare sloping terrain (up to three points per grid cell, eight directions, 3 s):

- **The board fits on the slope (272 starts):** a push moves the rider 0.5 m or more from every one.
- **The board lies across a crease (1160 starts):** 21 pushes stay under 0.5 m within 3 s. This is a known rest, left as it is:
  - 11 never get away within 15 s of pushing. They all start on the strip at y = -47, 0.18 m wide and about 73° steep, narrower than the board: the rider falls, gets up at the same start and falls again.
  - 9 come loose by themselves after 3 to 11 s.
  - 1, on a nearly upright face, throws the rider off at once.

<details><summary>The 21 starts</summary>

| Start | Turn | Normal's z | Furthest in 3 s, before a fall | 0.5 m reached after | Falls by then |
| --- | --- | --- | --- | --- | --- |
| -15.08, -47.03 | 4 | 0.874 | 0.09 m | 6.7 s | 0 |
| -8.42, -47.03 | 6 | 0.651 | 0.22 m | 3.6 s | 0 |
| -3.35, -47.11 | 0 | 0.301 | 0.29 m | not in 15 s | 8 |
| -3.35, -47.11 | 4 | 0.301 | 0.29 m | not in 15 s | 8 |
| -3.35, -47.11 | 7 | 0.301 | 0.31 m | 3.8 s | 0 |
| 3.35, -47.03 | 0 | 0.301 | 0.26 m | not in 15 s | 5 |
| 3.35, -47.03 | 4 | 0.301 | 0.18 m | not in 15 s | 5 |
| 0.00, -47.07 | 0 | 0.301 | 0.23 m | not in 15 s | 6 |
| 0.00, -47.07 | 1 | 0.301 | 0.30 m | not in 15 s | 9 |
| 0.00, -47.07 | 3 | 0.301 | 0.30 m | not in 15 s | 5 |
| 0.00, -47.07 | 4 | 0.301 | 0.23 m | not in 15 s | 5 |
| 0.00, -47.07 | 5 | 0.301 | 0.30 m | not in 15 s | 9 |
| 0.00, -47.07 | 7 | 0.301 | 0.30 m | not in 15 s | 9 |
| 8.42, -47.11 | 1 | 0.296 | 0.27 m | not in 15 s | 7 |
| 8.46, -47.07 | 2 | 0.296 | 0.47 m | 4.0 s | 0 |
| 8.46, -2.52 | 7 | 0.084 | 0.00 m | thrown off at once | 1 |
| 8.66, -47.11 | 4 | 0.963 | 0.20 m | 5.1 s | 1 |
| 8.66, -47.11 | 7 | 0.963 | 0.32 m | 3.1 s | 0 |
| 10.36, -4.18 | 4 | 0.913 | 0.18 m | 11.0 s | 0 |
| 12.28, -3.64 | 4 | 0.913 | 0.18 m | 11.0 s | 0 |
| 11.32, -3.91 | 4 | 0.913 | 0.18 m | 11.0 s | 0 |

</details>

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Tilt the board to the ground in `standing_at` | No | Tried in two ways, on b1fc5065. Along the ground under the middle, pushes under 0.5 m on steep creases rose from 40 to 94 of 396. Along the ground under four wheels they went from 40 to 43, and falls on slopes that carry the whole board from 5 to 13 of 272. |
| Cost per step | In this description, not in a test | A timing in a test depends on the machine |

## Verification

Risk level: Targeted (`verify_impact.py --base origin/integration/262-skatepark`). CI runs only light checks into the train; these ran locally on bba45652e67a4587e4ea391ea926b7b077f39ad0:

- `ctest --preset dev -R '(^kinetra_skatepark(_holes|_park_file)?:|^kinetra_skatepark_arguments:parts$|^kinetra_skatepark_control_)|(^kinetra_skatepark_play:)'`: 327 of 327 pass, `long` and `slow` included.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `tidy_changed.py` and clang-format 23.1.5: clean.
- The new tests catch the fault: with `rolling_body.cpp` of Kinetra d8316830 in today's engine, both fail (88 failed checks). Run on 2d05e3f2, before the merge of the train.

## Review notes

### For the next worker

- On ground steeper than `push_flatness` a push gives no force by design. A rider placed straight across such a slope can stand still until something turns the board.
- For the wiki: a rider may start on a slope. The board is placed level and settles onto the ground in the first steps. A start wants a slope wider than the board; on a narrow steep strip the rider can hop in place for some seconds, or fall there again and again.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFUintq2dgeqUB4Ycz) · check: subagent of the worker · [manager](https://claude.ai/code/session_01X7aQDEPxm5JsR1bH6tcYjx)

Effort: 47.7k tokens written (≈ 73 pages) · 9.3M read · $5.77 at 2026-12 prices, 01:42 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFUintq2dgeqUB4Ycz","role":"worker","written":47662,"read":9301335,"usd":5.77,"model":"opus","at":"2026-12-23T01:42:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
