# fix(skatepark): keep the buttons of RIDE off FRAME TIMES on a narrow phone

*Pull request [SMB-M87/Kinetra-Lab#1720](https://github.com/SMB-M87/Kinetra-Lab/pull/1720), merged 2026-12-25 from `ext/1630-buttons-off-graph`.*

## Problem

In Skatepark's RIDE on a phone 320 or 360 wide the buttons take two rows. With FRAME TIMES on, BUILD and WATCH in the second row lay over the right part of its graph.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What moves | The graph, below the lowest row of buttons | The buttons keep their place and touch size, and with FRAME TIMES off nothing changes |
| Where it is decided | `frame_times_origin` in Skatepark's `screen_parts.cpp` | Skatepark places the graph itself, in `session.cpp` and `watch_session.cpp`; `labs/shared` stays unchanged |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No button lies over the graph at 320 and 360 wide, nor at any width from 320 to 480 and six other sizes; in RIDE the sticks and the strip keep off it too | "On every phone the buttons, the sticks and the strip of the ride keep off FRAME TIMES" | `dev` |
| FRAME TIMES on moves nothing in RIDE, WATCH and BUILD, through a real session at eight sizes | "Turning FRAME TIMES on moves nothing …" | `dev` |
| The graph moves only where there is a second row | "FRAME TIMES makes room for a second row of buttons only …" | `dev` |
| The graph is drawn at that place, and nothing else in the picture changes | "FRAME TIMES is drawn below the second row of buttons on a narrow phone …" | `graphics` |

## What and why

Closes #1630

Below 372 wide, where RIDE has two rows of buttons, the graph starts 36 pixels lower. With one row it stays where it was: in WATCH from 320 up, and in BUILD, whose buttons are at the bottom. `button_rects` is unchanged.

## Verification

Risk level: Full (verify_impact.py)

The tester added two tests in 7a4e4b54 and found no fault: on that head `dev-fast` 853 of 853 and `graphics` 60 of 60 ([its comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1720#issuecomment-8074501090)). `ctest --preset graphics -j2 -L 'soak\|slow' -R kinetra_skatepark` on that head: 25 of 25.

On e8a6de0b, with the train `integration/262-skatepark-parks` merged in, and that train as `--base` of the checks:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target <the table's targets>`, then `ctest --preset dev-fast -R <the table's Skatepark and menu rows>` | 852 of 852 |
| `ctest --preset graphics -L graphics -R 'kinetra_skatepark_graphics\|kinetra_smoke:skatepark\|^kinetra_graphics:.*GIF'` | 59 of 59 |
| `tidy_changed.py`, clang-format, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_test_input`, `check_math` | Clean |

- **Without the fix** (`frame_times_origin` ignores the buttons) all four new tests fail.
- **An earlier failure explained:** "The first key ever pressed in a session answers the question with the marked answer" ended with SIGTERM in a run that was stopped by hand. It passes, alone and in the whole run.
- **Time in Release:** the slowest new quick test takes 0.24 s of processor time. On this machine, busy with other builds, the clock showed 0.26 to 0.39 s, under the limit of 0.4 s. The graphics test takes 0.66 s; the quick budget leaves graphics tests out.

**Looked at,** drawn headless after a tap with a finger, FRAME TIMES on, at 320 x 568 and 360 x 640:

- RIDE: CAMERA, RESTART and PAUSE in the first row, BUILD and WATCH in the second, and the whole graph with its two lines of text below them. The stick, TRICK, POP and the strip are at the bottom, far from the graph and clear of each other.
- WATCH: one row of four buttons with the graph right under it. WATCH draws no sticks; its strip at the bottom is clear of everything.

CI: the full run is green on 7a4e4b54 with the base still `main`: Linux with the quick budget, both Windows builds, web, clang-tidy. Not run: a real phone.

## Review notes

- Nothing outside `labs/skatepark` changes.
- The pictures came from a temporary test that is not in the branch. They had no GIF button; the layout tests do cover it.

### For the next worker

- #1704 changes neighbouring lines in `watch_screen.h`, `ride_screen.cpp`, `screen_parts.cpp` and `watch_screen.cpp`. Keep the `*_frame_times_origin` functions and the include of `frame_time_graph.h` from here, and the `ScreenWords &words` arguments from there.
- Building a session costs a test about 0.15 s in Release, so the test through RIDE, WATCH and BUILD uses one session for all three.

Sessions: [first worker](https://claude.ai/code/session_01X7aQDEsPGbXoERtgVmvRuZ) · [manager, whose step subagent finished it](https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ) · [manager 22](https://claude.ai/code/session_01PNJvEpSCTPv9ANZV2MFdJg) · [tester](https://claude.ai/code/session_01PNJvEoJoRj7N9CRsD3VBSw)

Effort: 194k tokens written (≈ 298 pages) · 36.3M read · $27.15 at 2026-12 prices, 18:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnN5rc5voKPtg7zYwZ","role":"worker","model":"opus","step_model":"opus","written":193811,"read":36288861,"usd":27.1534105,"at":"2026-12-25T18:45:50Z"} -->

https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ


---
_Generated by [Claude Code](https://claude.ai/code)_
