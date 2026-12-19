# fix(dotio): the FIRE stick shoots where the thumb points, at once (#1072)

*Pull request [SMB-M87/Kinetra-Lab#1073](https://github.com/SMB-M87/Kinetra-Lab/pull/1073), merged 2026-12-19 from `fix/1072-dotio-touch-aim`.*

## Problem

On a phone, Dotio's FIRE stick often shoots the wrong way and late (#1072). Measured before changing anything:

**Native (Dotio's own frame loop, 412×915 phone viewport, the FIRE stick at radius 49.4 px), one tick per landing, 24 angles each:**

| Thumb lands at (× radius) | Shots of 24 | Largest angle error |
| --- | --- | --- |
| 0.05, 0.10 | 0 | dead zone, no shot |
| 0.15 | 11 | 0.000° |
| 0.2 to 1.2 | 24 | 0.000° |
| 1.3, 1.6, 2.5 | 0 | beyond reach 1.25: the stick never takes the thumb |

| Thumb lands this far off the intended angle (at 0.5 r), then drags to it (0.8 r) | Error of the first shot | Time until a shot within 10° |
| --- | --- | --- |
| 0° | 0° | 17 ms (one tick) |
| 30°, 60°, 90°, 135°, 180° | exactly 30°, 60°, 90°, 135°, 180° | 350 ms (the 20-tick cooldown) |

**Web build (Emscripten 7.0.3, headless Chromium, SwiftShader, CDP touch events, 412×915 at 2.625×, Dotio seed 42), 12 angles:**

| | CPU 1× | CPU 4× slowed |
| --- | --- | --- |
| Dotio frame time, median / p90 | 19.8 / 21.7 ms | 45.9 / 61.4 ms |
| Touch move → the frame that aims there (event to that frame's read) | 0.4 ms median, 0.6 max | 2.0 ms median, 2.8 max |
| Touch down at 0.8 r → the frame with the shot | 0.5 ms median (one outlier 473 ms: cooldown left from the shot before) | 2.1 ms median, 2.6 max |
| Shot angle against the thumb's offset | 1.23° max | 1.23° max |

The 1.23° on the web is the aim point: Dotio aims at a world point 1000 units out, fixed for the frame, while the player moves during the frame's ticks; the native sweep (one tick from rest) shows 0.000°. A touch then waits at most one frame for the game to read it, plus the browser's display; the scratch instrumentation that printed these lines is not part of this pull request.

**Cause, with the numbers:**

1. **The landing fires** (engine, `ui::TouchControls::follow()`, `started = !was_held` on the first frame outside the dead zone, read against the ring's fixed centre). A thumb rarely lands on the centre of a 49 px ring (about 8 mm): from 0.15 r on, 24 of 24 landings fire at once, in the direction of the landing. The first shot is off by exactly the landing's offset, and the shot the player meant waits out the 20-tick cooldown, 350 ms. That is "not the direction I meant" and "late" both.
2. **A thumb just outside the ring does nothing** (engine, `claim()`, reach 1.25 r): 0 of 24 at 1.3 r.
3. **Not the cause:** the stick's angle (0.000° error once the thumb is on it), smoothing (there is none), the input path (a touch is read in the next frame, 0.4 to 2.8 ms after its event), and SMB-M87/Kinetra#485 (on a phone the controls stay shown after the first touch, so every later thumb is claimed). The frame time at a slowed CPU, 46 ms median and 61 ms p90, adds up to one frame to everything above and is Dotio's own cost; it is not this issue's cause, and is named for a later look.

Both causes live in the engine's stick, a mechanism without a game rule: the fix is SMB-M87/Kinetra#526 (issue SMB-M87/Kinetra#518), which merges first; this pull request moves the pointer and makes both of Dotio's sticks floating.

**After** (both sticks floating):

| Native, same sweeps | Before | After |
| --- | --- | --- |
| Landings that fire at once, 0.15 to 1.2 r | 24 of 24 | 0 of 24, at every distance |
| A thumb landing beyond 1.25 r | never taken (0 of 24 at 1.3 r) | taken up to 2.5 r on its half (the sweep at 1.8 r fires along every slide); none fires on landing |
| First shot's error, landing 30° to 180° off (0.5 r and 1.8 r), then a slide of 0.8 r | equal to the landing offset, the shot meant 350 ms later | 0.0°, in the tick the slide arrives (33 ms after touch down: landing tick, slide tick) |

| Web, same harness for both (the player's health and mana pinned in the scratch build so the run outlives the round and the mana rule; 12 landings 0.6 r off at 90°, then a slide of 0.8 r) | Before, CPU 1× / 4× | After, CPU 1× / 4× |
| --- | --- | --- |
| Landings that fire at once | 12 of 12 / 12 of 12 | 0 of 12 / 0 of 12 |
| A shot along the slide (within 10°) | never: the old stick reads the slide against its centre | 12 of 12, error 0.80° max |
| Slide's touch event → the frame with that shot | (none) | 0.5 ms median, 0.7 max / 3.2 ms median, 5.1 max |
| Touch move → the frame that aims there | 0.6 ms / 3.4 ms median | 0.5 ms / 2.9 ms median |
| Dotio frame time, median / p90 | 21.8 / 25.0 ms, 52.5 / 56.8 ms | 20.7 / 23.9 ms, 45.2 / 48.6 ms |

Frame times vary by about 10% between runs on this machine; the change touches no per-frame cost. A shot now waits for the slide past the dead zone (0.15 r, about 7 px), which is the next frame after the thumb starts to move.

## Decisions

Seen by the user: https://claude.ai/artifact/9Fgp86Qaehm8qeRLBeumyF on 2026-12-19, choice A, both sticks. Both of Dotio's sticks become floating; the options below are kept as they were offered.

- The catch area: a thumb within 2.5 radius of a stick's rest centre on its own half (about 124 px on a 412 × 915 phone, the stick's corner), not the sketch's whole lower quarter, which would also take the drags and taps Dotio reads in the lower half (panning, a tap on an enemy). `TouchStyle::floating_reach` tunes it after the user's phone test.

The choice for the user, sketched (with these numbers) at https://claude.ai/artifact/9Fgp86Qaehm8qeRLBeumyF:

- **A, new control (recommended): the ring comes to the thumb.** A stick can be *floating*: it takes a thumb that lands anywhere in a catch area (its corner's lower quarter), the ring is drawn where the thumb landed, nothing fires on landing, and the aim is the drag from the landing point once it passes the dead zone. It removes cause 1 entirely and cause 2 with it, and is the usual phone twin-stick control. Dotio makes its FIRE stick floating; the move stick stays as it is unless the user wants both.
- **B, new control: the ring stays, the aim starts under the thumb.** Same reading as A, ring drawn in place, catch area 2 r. Removes both causes; the knob starts off-centre, which may read as odd.
- **C, fix of today's stick (no sketch needed): the landing waits.** A landing alone does not fire; the stick fires once the thumb has moved past the dead zone. The aim stays from the fixed centre, so a thumb that lands on the wrong side and drags across the centre can still fire wrong for a frame or two: it removes most of cause 1, none of cause 2.

Either way, the engine change is a `TouchControl` option (A or B) or a `TouchStyle` behaviour (C) with its tests in Kinetra's `tests/ui_touch_controls_tests.cpp`; Dotio's `labs/dotio/src/presentation/presentation.cpp` (`touch_controls()`) picks it, and Dotio's FIRE card text (`dotio.hud.fire_stick`) follows if the control changes.

## Test plan

- Kept from this commit: *Dotio's FIRE stick shoots along the thumb, near its middle and at its rim, on a phone* (24 angles at 0.25, 0.5, 1.0 and 1.6 r, within 0.03 rad, the thumb landing on the centre and dragging: true today and under A, B and C).
- Added: *Dotio's sticks come to where the thumb lands: no shot on the landing, the first along the slide* (landings at 0.6 r and 1.8 r at 8 angles, kept on screen, each with slides at 8 angles: no bolt on the landing tick, one bolt in the slide's tick within 0.03 rad of the slide; and a move-stick landing right of the stick that slides left walks left).
- In Kinetra (SMB-M87/Kinetra#526): the floating stick's own cases in `tests/ui_touch_controls_tests.cpp`.
- Before and after: the native and web measurements above.

## What and why

Closes #1072

- `external/Kinetra`: Kinetra `main` c865349, with SMB-M87/Kinetra#526 (a floating touch stick) merged.
- `labs/dotio/src/presentation/presentation.cpp`: `touch_controls()` makes both sticks floating.
- `labs/dotio/docs/cards.md`, `labs/dotio/src/cards.h` (generated by `make_cards.py`): the move and FIRE stick cards say that the stick comes to the thumb and follows the slide.
- Dotio's page (left `main` for the `wiki` branch in #1078): its two touch rows of the controls table say the same; the writer puts them on the `wiki` branch after this merge.
- `labs/dotio/tests/presentation_tests.cpp`: three cases: the FIRE stick shoots along the thumb near its middle and at its rim; the sticks come to the landing, with no shot on it and the first along the slide; the HUD bars stay put while both sticks are held off their rest (the tester's).

## Verification

- Risk level: Full (`tools/verify/verify_impact.py`: dotio presentation, the pointer, a public header).
- `python3 tools/verify/verify_impact.py --run --graphics`: every row passed (Lab dev 205 tests, Lab graphics 66 with Dotio's touch cases, Kinetra dev 357, Kinetra graphics 67; `check_docs`, `check_copies`, `check_comments`).
- clang-format clean; `tools/tidy/tidy_changed.py --base origin/main`: 3 runs clean; `check_math.py --base origin/main`: nothing new.
- The web measurements above: a local Emscripten 7.0.3 build with a scratch log line in `session.cpp`, not part of this pull request.
- The user's phone test is the real proof: the Pages build after the merge, Android, Brave.

## Review notes

### For the next worker

- At the user's phone test, look at a thumb that lands near the bottom edge: the stick reads from the landing, so within one radius of the edge a slide down cannot reach full deflection (review of SMB-M87/Kinetra#526).

- The web build here needs the Emscripten SDK cloned and installed from github (works), and SDL2's port from a git clone: `EMCC_LOCAL_PORTS=sdl2=<SDL release-2.32.10 clone>`, because the port's zip download is refused by the proxy.
- Pages and Actions artifacts are refused by this network; a local `build-web` is the only way to measure on the web.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmQ9bb6dwMBqpsn1w5) · [tester](https://claude.ai/code/session_01PNJvEo17Zw8jirNKmyU823) · [orchestrator](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: 121.3k tokens written (≈ 187 pages) · 63.8M read · $19.68 at 2026-12 prices, 12:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmQ9bb6dwMBqpsn1w5","role":"worker","written":121320,"read":63788437,"usd":19.68,"model":"opus","at":"2026-12-19T12:36:53Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
