# fix(dotio): the death overview's buttons on one centred row

*Pull request [SMB-M87/Kinetra-Lab#1190](https://github.com/SMB-M87/Kinetra-Lab/pull/1190), merged 2026-12-20 from `fix/1185-dotio-end-screen-buttons`.*

## Problem

The user's feedback on #1176 (Dotio's death overview on a phone, web build): on its side, the buttons sat left of a centred PLAY AGAIN instead of centred in the free area. Upright, they took two rows. Kinetra always centred PLAY AGAIN, so Lab could not centre the row itself. At 360x640 that left about 100 px on each side, while REPLAYS, WATCH and LAUNCHER need about 165 px together. SMB-M87/Kinetra#621 added an opt-in centred end-screen row (`EndScreen::row`, `EndScreenLayout::row`). It reached Lab's `main` through #1187.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Order | REPLAYS, WATCH (only after a run with a replay), LAUNCHER, PLAY AGAIN, as one row centred on the card | The same left-to-right order as before; only the placement changes |
| How small | Each button keeps its height (that of PLAY AGAIN) and its whole label in body text. Only the padding beside the label shrinks, from two theme paddings per side to at least half of one, until the row fits within the card's inner edge | "A little smaller" while every button stays a full-height touch target; at 360x640 the padding is 7.1 px per side instead of 16.8 |
| Where it cannot fit | The previous reserved row above PLAY AGAIN (#1176) stays as the fallback. With phone scaling it does not occur at any size tested, 320x568 included; only a forced large scale reaches it | No button is lost at any phone scale. At a forced scale of 2 on a 360 px wide window, REPLAYS and WATCH get no room even in the fallback, as on `main` since #1176 (tester's finding); phone scaling never reaches that |
| What fits again | With one row no blank section is reserved. The not-counted reason and the save note show again at 360x640, 640x360, 412x915 and 915x412. On the heaviest card (four reasons, a new record, a failed save, a refused seed) the reasons show at all four sizes and the save note only at 412x915 | Kinetra drops the sections that no longer fit |
| Touch, Linux, Windows, web | One platform-free path: `fit_end_screen` sets `screen.row`, and `launcher_layout`/`replay_buttons_layout` read `layout.row` | The same rectangles are drawn and hit-tested everywhere |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| One row centred on the card, in order, same top and height as PLAY AGAIN, each at least its label plus one padding wide, within the card's inner edge: 360x640, 640x360, 412x915, 915x412, 320x568, 390x844, 844x340, 1280x800; with and without WATCH; plain and fullest card | `end_screen_tests.cpp`, new test | dev |
| The not-counted reason and the save note show at 360x640, 640x360, 412x915, 915x412 | `end_screen_tests.cpp`, new test | dev |
| On a desktop window (1280x720, 1920x1080) the side buttons keep two paddings per side; only on a phone does it shrink. At forced scale 2 (390x844, 412x915) the fallback shows every button inside the card, apart (tester, 09d9996) | `end_screen_tests.cpp`, two tests | dev |
| Refitting keeps one button row at most: a blank row only when the centred row does not fit (forced scale 2), none once it fits | `end_screen_tests.cpp`, test of #1168 adapted | dev |
| #1168's cases: every button apart, no overlap with the killcam or seed; a touch tap reaches WATCH, REPLAYS, LAUNCHER at phone sizes | existing `end_screen_tests.cpp` and `presentation_tests.cpp` | dev, graphics |

## What and why

Closes #1185

Dotio's death overview now shows REPLAYS, WATCH, LAUNCHER and PLAY AGAIN on one row, centred on the card, upright and on its side. Only `labs/dotio/src/presentation/end_screen.cpp` and its tests change; Evo is untouched. Stills (headless graphics render of seed 42 at these CSS sizes, round lost at 0:03):

| Size | Before | After |
| --- | --- | --- |
| 360x640 | ![before 360x640](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-before-360x640.png) | ![after 360x640](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-after-360x640.png) |
| 640x360 | ![before 640x360](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-before-640x360.png) | ![after 640x360](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-after-640x360.png) |
| 412x915 | ![before 412x915](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-before-412x915.png) | ![after 412x915](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-after-412x915.png) |
| 915x412 | ![before 915x412](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-before-915x412.png) | ![after 915x412](https://github.com/SMB-M87/Kinetra-Lab/raw/be338725ab30ae329663b3b8791602cafa579cc9/docs/media/2026-12-20-dotio-end-row-after-915x412.png) |

## Release video

- **Title card** Dotio's death overview: one row of buttons
- **Plain narration** Lose a round in Dotio on a phone, upright and then on its side. REPLAYS, WATCH, LAUNCHER and PLAY AGAIN sit together on one centred row.
- **Programmer narration** Dotio hands Kinetra's end screen the widths of its own buttons, and Kinetra centres them with PLAY AGAIN as one row. Lab trims only the padding beside each label until the row fits the card.

## Verification

- `python3 tools/verify/verify_impact.py --run --graphics` passed, run on the branch before merging `origin/main`, so with Kinetra d0b3559 and Kinetra's own dev and graphics suites. After the merge, only #1187's pointer came in: the same Kinetra commit.
- `check_math.py --base origin/main` passed; clang-format passed; `tidy_changed.py --base origin/main` passed, both files clean.
- Risk level: Full (verify_impact.py: `end_screen.cpp` is a Dotio Full graphics row; the stills are capture Full rows)

## Review notes

### For the next worker

- Kinetra always centred the end screen's action, so Lab could not centre a row by itself. SMB-M87/Kinetra#621 added `EndScreen::row`; any other Lab card with extra buttons beside PLAY AGAIN can use it.
- The stills come from a scratch doctest appended to `presentation_tests.cpp` (render after death, `runtime.reader().frame()` to PPM, `convert` to PNG). It was not committed.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmq3ZQX36sMh5tm6Kv) · [tester](https://claude.ai/code/session_01PNJvEkEdpvJk4zrjuGpvLS) · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: 36.3k tokens written (≈ 56 pages) · 9.2M read · $3.47 at 2026-12 prices, 18:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmq3ZQX36sMh5tm6Kv","role":"worker","model":"opus","written":36328,"read":9216315,"usd":3.46545968,"at":"2026-12-20T18:50:00Z"} -->

https://claude.ai/code/session_01PNJvEmq3ZQX36sMh5tm6Kv

---
_Generated by [Claude Code](https://claude.ai/code)_
