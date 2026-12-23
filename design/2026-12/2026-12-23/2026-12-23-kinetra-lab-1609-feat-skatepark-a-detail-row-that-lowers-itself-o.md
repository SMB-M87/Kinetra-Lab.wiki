# feat(skatepark): a DETAIL row that lowers itself on a slow device

*Pull request [SMB-M87/Kinetra-Lab#1609](https://github.com/SMB-M87/Kinetra-Lab/pull/1609), merged 2026-12-23 from `ext/1511-picture-detail`.*

## Problem

On a device that draws slowly, Skatepark stays slow: the player can turn the shadows and the fine grain down, but not the number of pixels, which costs most. SMB-M87/Kinetra#863 lets a lit scene be drawn with fewer pixels (`LitScene::resolution`), and the train's engine has it since #1576; Skatepark does not use it yet.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The choices | A row DETAIL in SETTINGS: FULL (scale 1), MID (0.75), LOW (0.5), each with 4 samples | Drawn in software, measured for the plan: 272, 187 and 116 ms a frame, so LOW is 2.3 times as fast with calm edges. FULL is today's picture. Three options as wide as MIDDLE do not fit beside the label |
| What is measured | The `elapsed` that `advance` receives | It is the raw time between two frames: `LauncherLoop::frame` neither clamps nor smooths it (only the first frame of a session gets 0), so the limits and the one-second gap work as written |
| Which frames count | The lit park is on screen (behind the board, building, WATCH), no settings panel, explain mode or parks list, time above 0, and not `runs_every_due_tick()` | The map draws no lit scene, and a capture must not change |
| When it steps down | Two windows in a row (each at least 12 frames and 2 s, after a warm-up of 5 frames and 0.5 s) with a median over 30 ms: one step; over 45 ms at FULL: straight to LOW | One hitch, or a hidden tab (a frame over 1 s after one under 0.5 s), never decides |
| While the park is still shading | Only the clear case steps: a median over 47 ms goes straight to LOW. MID and the limit of 30 ms wait until shading is done, and the windows start again when shading begins or ends | Shading the reference park takes about 750 frames, over 3 minutes at 272 ms a frame. 47 ms is the 45 ms above plus what shading adds to a frame (below) |
| When it goes back | Once: when a window at LOW is not at least 15% faster than before the descent, the level from before it returns and the automatic part rests | A phone capped at 30 frames a second gains nothing from fewer pixels. Frame times during shading are compared only with frame times during shading: when shading ends before the window at LOW is full, LOW stays; when it begins at LOW, the judgement waits until it is done. Going up otherwise means trying, and that is flicker |
| Where a descent starts | At FULL, or at MID once a window at MID was fast enough | Else a park that gets heavier later would be compared with the light park of long ago, and jump back to FULL |
| By hand | Any press on the row fixes that level for the session, with a pointer or a finger also the level already shown; keys and a gamepad only fix it by moving to another level | The player decides |
| How the player is told | A line in the strip that already tells the speed and the hints: "Slow picture: DETAIL is now LOW", and after the undo "Less was no faster: DETAIL is FULL again". It stays 6 s of play, and the time a hidden tab was away does not count; a step taken while building is told once the ride is back. Never after a choice by hand | The strip is the lab's existing place for a passing line; a settings row has no room for one |
| The ride's buttons beside GIF | #1534's row, unchanged: one row from 372 pixels, two below | An earlier version of this branch had a row of its own; it is dropped wholly |
| Kept apart | SHADOWS and FINE GRAIN stay as chosen, `Appearance::suit` does not touch DETAIL, and nothing is stored | A device's kind does not say how fast it is; the other look settings start afresh too |

The limits of 30 and 45 ms are a trial: they rest on the refresh rates of screens, not on a phone. The phone's measurement that #1511 asks for is the moment to look again.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The rules: limits, windows, warm-up, hitch, hidden tab, 2 s a frame, one undo, no flicker, by hand, the notice | `picture_detail_tests.cpp` | dev |
| Slow frames lower the picture in the ride, while building and in WATCH, and the strip tells it | `play_tests.cpp`, `watch_tests.cpp` | dev |
| 272 ms from the first frame reaches LOW within 10 s, still shading; a 60 Hz frame, or 45 ms, plus a full share of shading never steps; 40 ms waits and reaches MID after shading; the end of shading causes no false undo | `picture_detail_tests.cpp`, `play_tests.cpp`, `watch_tests.cpp` | dev |
| Never on the map, behind a panel, in a capture (`run_every_due_tick()`) or at 1/60 s | `play_tests.cpp`, `watch_tests.cpp` | dev |
| The ride is the same, frame by frame, with a detail that goes FULL, MID, LOW, FULL as with FULL held | `play_tests.cpp` | dev |
| A recorded ride is unchanged; `--replay` runs without a session, so without a detail | `kinetra_skatepark_control_replay:first-ride` | dev |
| At FULL, MID and LOW the lab's own oval shows with SHADOWS OFF and where the device refuses shadow maps, not otherwise; it stays when slow frames lower the level. In WATCH each rider has it, by the same rule | `presentation_tests.cpp` | graphics |
| On a screen of 320 to 1280 pixels the ride's five buttons keep off GIF and hold their words | `play_tests.cpp`, `watch_tests.cpp` | dev |
| The longest line of the detail stays on the screen and off the buttons, at 320, 1280 and 2560 pixels, in the ride and in WATCH | `watch_tests.cpp` | dev |
| Each level draws the same park; back at FULL the sampled pixels add up to the same brightness as before | `presentation_tests.cpp` | graphics |

## What and why

Part of #1511

Skatepark gets a DETAIL row and lowers it by itself when frames stay slow, in the ride, while building and in WATCH. The rules are a class of their own without a clock or a runtime (`picture_detail.h`), fed one frame at a time by the two sessions. #1511 stays open for the measurement on a phone.

## Release video

- **Title card**: Less detail, more speed
- **Plain narration**: On a slow device the park is drawn with fewer pixels, and you can choose how many yourself.
- **Programmer narration**: The lab looks at the median frame time of two windows in a row, steps down once or twice, and takes it back when it did not help. Film SETTINGS with DETAIL from FULL to LOW and FRAME TIMES on; the default park, no seed.

## Verification

Risk level: Full (`tools/verify/verify_impact.py --base origin/ext/262-watch`, used only to choose; every suite below was run with `ctest` itself)

On `24b24830dd2a1bcc3af3c42f01bb1aea4a12aa29`, with the train's recorded Kinetra `58122c9a`. The train's tip a1bd7e88 was merged last and changed no file. The runs marked (1) were made on `f81f7249`, before two commits and a merge that change only `play_tests.cpp` (one limit) and `presentation_tests.cpp`; nothing else in the tree differs.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target` and `--preset graphics --target` with the targets of Skatepark, menu, launcher and capture; the graphics preset has warnings as errors | passed, no warnings, `presentation_tests.cpp` included |
| `ctest --preset dev-fast -j2 -R` (1) | 899 of 900 passed: `kinetra_skatepark` 284, `_play` 245, `_watch` 78, `_park_file` 68, `_arguments` 15, `_control_*` 3 with the replay of `first-ride`; `kinetra_menu` 131; `kinetra_launcher` 37; `kinetra_capture*` 38; `kinetra_verify_impact` 1. The one that failed is the tester's check named in Review notes |
| `ctest --preset dev-fast -R '^kinetra_skatepark_play:'`, after that check was changed | 245 of 245 passed |
| `SDL_VIDEODRIVER=offscreen ctest --preset graphics -L graphics -R` | 142 of 142 passed: `kinetra_skatepark_graphics` 47, `kinetra_graphics` 40, `kinetra_smoke` 29, `kinetra_capture_reversi` 12, `_motion` 11, `_flash` 2, `_smoke` 1 |
| clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tools/tidy/tidy_changed.py --base origin/ext/262-watch` | passed, clean |
| `check_math.py`, `check_logic_io.py`, `check_copies.py`, `check_comments.py`, each with `--base origin/ext/262-watch`; `check_docs.py`; `make_cards.py --check` | passed |
| `cmake --preset web`, `cmake --build --preset web` (Emscripten 7.0.3) (1) | every target built and linked, the launcher's page included; the only warning is Emscripten's own about its binaryen version |
| MinGW-w64 (GCC 13), warnings as errors: every object file of Skatepark and `kinetra_skatepark.exe` | compiled and linked, no warnings. The test programs link too, but their build ends in an error, because it starts each program to list its tests and a Windows program does not run here |

**In the browser**, the page of that web build (`kinetra.html?arg=--variant&arg=skatepark`) in headless Chromium, drawn in software at 1280x720, while other work ran on the same four cores. Each level chosen by hand, the median time between two frames over 60 frames, in two rounds:

| Level | Drawn at | Round 1 | Round 2 |
| --- | --- | --- | --- |
| FULL | 1280x720 | 357 ms | 335 ms |
| MID | 960x540 | 248 ms | 220 ms |
| LOW | 640x360 | 171 ms | 142 ms |

LOW is 2.1 and 2.4 times as fast as FULL. Left alone, the lab went from FULL straight to LOW 11.0, 11.1 and 11.3 s after its first frame (three starts), and the strip showed "Slow picture: DETAIL is now LOW". The page logged no error. On `c3564172`, with the older engine and another load on the machine, the levels took 291 and 335, 198 and 204, 132 and 126 ms, and LOW came after 9.2 to 9.9 s. The loads differ, so this does not say whether the engine became slower; the wait is a number of frames, so it grows with the frame time.

Left out: the slow and soak tests (`dev-fast`), the engine's own suites (the pointer is the train's), and the browser's smoke test. No Windows program was run. No phone and no graphics card was measured: every frame time here comes from drawing in software, and the gain on real hardware is unknown.

**An existing test changed:** in "Whatever keys, fingers and window come, watching keeps a rider chosen and its camera in the open" the array that counts the chosen riders has room for eight instead of three. The extra row moves the settings panel, so one of its random clicks now lands on RIDERS and brings more riders. Its checks are the same.


## Review notes

- **The diff against the train is only this step's:** #1534 is in the train (a1bd7e88). 20 files, all in `labs/skatepark`; the same as `git diff a1bd7e881f34d4e5ba0bb59f4c4fc9427ad6cda3 24b24830dd2a1bcc3af3c42f01bb1aea4a12aa29`. Own commits: `git log --no-merges a1bd7e88..24b24830`, twelve, 8c64a8eb to 319667ae.
- **A check of the tester changed**, for the reviewer to judge: in "On every screen from 320 pixels the ride's buttons keep off GIF and each other and hold their words" (`play_tests.cpp`) the width from which the buttons must be in one row is 372 instead of 360 (40eb7464, that line only). The 360 described this branch's own row, which is dropped; #1534's approved row is one row from 372 pixels, so the old value failed at 360 to 371. That code has no named constant for the width. The test's other checks are unchanged and hold from 320 to 1280 pixels.
- **WATCH opens with four riders** since #1534; none of these tests had to change for it.
- **FRAME TIMES under the second row** (the second finding of the tester): below 372 pixels the graph, 28 pixels from the top, still lies under the second row of buttons, now at 39 pixels. That is #1534's layout and is not changed here.
- **The 47 ms rests on a measurement.** The reference park at FULL, 1280x800, Release build, drawn in software, 3 runs of 40 frames each: `advance` takes 1.9 ms while shading and 0.2 ms after it, so shading adds 1.7 ms a frame (its budget `look::shading_each_frame` is 1.5 ms, and it passes it by one step of vertices). The whole frame took 171, 183 and 196 ms while shading and 188, 196 and 166 ms after it: no difference above the noise. New meshes are uploaded once, in the frame after shading ends (45 to 58 ms over the median while shading, measured once per run); that frame begins a new warm-up and never counts. So 45 + 1.7 ms, rounded up to 47. A test holds 45 ms plus the budget from `look.h` below the limit.
- **LOW kept without a judgement.** A device that gains nothing from LOW and whose shading ends within the few seconds of that window keeps LOW, because nothing comparable is left; the player can still choose.
- **WATCH against the ride.** The undo compares frame times across the ride and WATCH, which share one level. Going to a heavier view exactly between two steps can make LOW look useless; the picture then goes back and rests, and the player can still choose.
- `cards.h` is made by `make_cards.py`; solve a conflict by making it again.

### For the next worker

- After the merge the wiki page Skatepark-look needs the new row ("Three rows in the settings").
- A test that wants slow frames first shades the park with `step = 0`: no time passes, so the number of shading frames, which depends on the wall clock, does not reach the ride.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGDHPE1UC4M5HNfbnG) · [tester](https://claude.ai/code/session_01X7aQDDAHy7uvMAgwWEY4f8) · [reviewer](https://claude.ai/code/session_01X7aQDFCPXmjhGzcnVH6Vok) · [orchestrator](https://claude.ai/code/session_01X7aQDGT7atjuRCEqCXawii)

Effort: 406.6k tokens written (≈ 626 pages) · 94.8M read · $67.44 at 2026-12 prices, 14:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGDHPE1UC4M5HNfbnG","role":"manager","written":406650,"read":94815670,"usd":67.44,"model":"opus","at":"2026-12-23T14:57:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
