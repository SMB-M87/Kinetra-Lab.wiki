# fix(capture): film v0.3.0's stream where the group stays at its rock

*Pull request [SMB-M87/Kinetra-Lab#1745](https://github.com/SMB-M87/Kinetra-Lab/pull/1745), merged 2026-12-25 from `fix/1627-stream-shot`.*

## What and why

Part of #1627; the train closes it.

v0.3.0's shot `stream` shows a group of creatures that parts around a rock, in slow motion. The issue found 1 moving creature near its rock on an older train. On today's train the old moment passes again with 9, but most of those creatures barely move. A first new moment on this branch (seed 7 from 128 s) was narrow: near its rock the count is 0 within three seconds of the start.

This change films seed 29 from 91 s, around the rock at (−8.39, −2.98). Only the `world` and `take` lines of `tools/capture/releases/v0_3_0/shoot.sh` change. The check made the test stricter: it now asks for five moving creatures at every whole second of the shot, not only at its start, and for creatures on both sides of the rock. The limit of five is untouched.

Moving creatures near the filmed rock, counted as `kinetra_capture_release_stream` counts them, four times a second:

| | On the train now | First choice here | **This pull request** |
| --- | --- | --- | --- |
| Seed, start | 7, 92 s | 7, 128 s | **29, 91 s** |
| At the start | 9 | 12 | **14** |
| Smallest, 3 s before to 3 s after the start | 2 | 0 | **9** |
| Smallest during the shot (4 s of the world) | 2 | 0 | **7** |
| Samples under five, of 29 | 9 | 12 | **0** |
| Strip outside the world in the picture | Bottom | Right, 9 to 18 % | **None** |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to search | Seeds 1 to 120, 480 s each, all seven rocks, ranked by the smallest count from 3 s before the start to the end of the shot | One moment's count says little: 12 at 128 s hid a 0 close by |
| Which moment | Seed 29, 91 s, smallest count 7 | The best of the rocks far enough from the walls to keep the strip outside the world out of the picture; the next has 6 |
| Not the largest smallest count | Seeds 22, 105 and 114 reach 9 | Those rocks lie 5 to 10 m from a side wall. Seed 22 was filmed: nearly half of the creatures near the rock barely move, and a black strip fills 12 to 21 % of the width |

## Release video

- **Title card:** none of its own; it replaces the picture of the existing shot `stream`.
- **Plain narration:** a group parts around a rock, passes on both sides and gathers again below it.
- **Programmer narration:** seed 29, 91 s into the world, at a quarter of the normal speed; `footage.sh <build> <dir> stream` films it.

## Verification

Risk level: Targeted (`python3 -B tools/verify/verify_impact.py --base origin/integration/optimisation-paths-tuning`). A train step gets only light checks in CI, so these local runs are the build evidence.

| Check | Result |
| --- | --- |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_test_input.py`, `check_math.py` | Passed |
| `cmake --build --preset dev --target kinetra_evo kinetra_capture_tests kinetra_capture` | Passed, no warnings |
| `ctest --preset dev -R '^kinetra_capture'` | 40 of 40 |
| `cmake --build --preset graphics --target kinetra_capture kinetra_capture_flash_tests kinetra_capture_motion_tests kinetra_capture_reversi_tests` | Passed, no warnings |
| `ctest --preset graphics -L graphics -R 'kinetra_capture_smoke\|^kinetra_capture_flash:\|^kinetra_capture_motion:\|^kinetra_capture_reversi:'` | 26 of 26 (software Mesa, offscreen) |
| `ctest --test-dir build-dev -L release-shot`, the same for `build-graphics` | 2 of 2 in Debug and in Release |
| The shot, filmed with this `shoot.sh` and the film director's patch in a scratch copy | Frames 0, 240 and 479 looked at: the creatures pass left and right of the rock and gather below it, the rock stays in the middle, and nothing hides it |

Not run: the `energy` shot was not filmed; its check passes and its lines did not change.

## Review notes

- Check: Targeted, 149k tokens (Agent total), 3 findings.
- A later change to what Evo's founders learn can still move this world. A wide moment does not protect against another world; `ctest -L release-shot` tells, and CI leaves it out (#729).
- For the writer: the wiki page Tools-capture-releases-v0_3_0 still says seed 7, 92 seconds and 17 creatures, and that the camera comes closer, while it moves away.

### For the next worker

- Rank a moment by its smallest count around the start, not by the count at the start.
- `kinetra_evo` needs `i4sim-blueprints` beside the program: a copy of it elsewhere stops without that folder.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoFT2DufgGTW4J3sWm) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW)

Effort: 79.3k tokens written (≈ 122 pages) · 15.5M read · $11.58 at 2026-12 prices, 19:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoFT2DufgGTW4J3sWm","role":"manager","written":79336,"read":15491831,"usd":11.5771141,"model":"opus","at":"2026-12-25T19:58:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
