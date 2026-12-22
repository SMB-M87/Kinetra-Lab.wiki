# feat(evo): show the statistics on the calm strip with a UPS meter (#1237)

*Pull request [SMB-M87/Kinetra-Lab#1332](https://github.com/SMB-M87/Kinetra-Lab/pull/1332), merged 2026-12-22 from `feat/1237-evo-strip`.*

## Problem

Evo was the last lab that drew its statistics as yellow lines in capitals. The issue asks for the calm strip that i4sim, Demo and Dotio already have, with a UPS meter.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the strip stands | Desktop: at the bottom left of the statistics sheet, left of the population graph and the chronicle. Phone: at the top of the sheet's content | The sheet, its bounds and its close button stay as they are, so the hand, SEE row and legend that read them do not move by rule |
| A window with less than 300 px beside the chronicle (below 720 px wide at scale 1.5) | The strip takes the full width above the graph, and the chronicle is not shown while the statistics are open | Both do not fit there; the counts are what STATS asks for. A wider window is as before |
| A strip too tall for the window | It shrinks to scale 1 first, then drops rows from the last, never time and generations; only then does it shrink below 1 | On a desktop it may take 96 px or 12% of the height, about what the five old lines took, so the census and the panels above keep their room |
| UPS window | One second instead of half a second, in Evo, Demo and Dotio. i4sim keeps half a second | At 1/8 speed the half second held 3 or 4 ticks and the bar fell to 77% while the world kept up (90% in Demo, which runs 120 UPS). i4sim's meter measures against the set rate without the slow motion, so it is not full in slow motion with either window |
| UPS meter | Reached rate against the set rate, the set rate multiplied by the speed: slow motion, and #1203's SPEED rule up to x8; its card is `evo.hud.rate` | The same as in Demo and Dotio: slow motion is no shortfall. i4sim measures without the slow motion |
| One sheet for callers that nest | `see_row`, `placed_hand`, `lab_panel` and `rule_panel` have an overload that takes the sheet | Each laid the strip out again, several times a frame |
| Uses by hand | One item per tool ("Food by hand 12"); `Application::touched()` returns the tools and counts | One long value would be cut off on a phone |
| Colours of the rift, tools, camps and mines rows | Gone: names dim, values bright | It is the calm look the user chose (option A) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Place of the strip | 390x844 by touch, 640x480, 1280x800 and 1920x1080: inside the sheet, clear of the close button, census, graph, flows and hand | explain |
| Names in sentence case | Every item's name has one capital, UPS excepted | explain |
| UPS meter | Empty while paused, full at 60, full in slow motion against 30, half at a capped 600, and by the SPEED rule at x1/2 and x4 | explain |
| Both sides of the 300 px switch | Twelve windows from 480 to 800 px wide, 720 and 719 among them: strip clear of chronicle, census, graph and close button | explain |
| UPS meter in Demo and Dotio | Full in every slow motion; both tests fail with the half-second window | graphics |
| Short windows | The existing sizes down to 480x80: every item inside the sheet, whole rows dropped, never time and generations | explain |

## What and why

Evo's statistics stand on the engine's status strip, with sentence-case names, bright values and a meter under UPS. No lab draws `hud::statistics_color` or `hud::error_color` text any more. The cards name the counts as the strip writes them.

Steps before this one: SMB-M87/Kinetra#686 (the meter and the error view) and #1287 (Demo, Dotio, i4sim).

Closes #1237

## Release video

- **Title card**: Evo's numbers, calm
- **Plain narration**: Open STATS in the open world. The counts stand on a dark strip; the bar under UPS is full while the computer keeps up.
- **Programmer narration**: Raise UPS in the debug menu until the bar no longer fills: the machine has reached its limit.

## Verification

Risk level: Full (`verify_impact.py`)

- `dev` build: passed, no warnings; the four labs' `dev-fast` tests: 1,881 of 1,881 passed
- `graphics` tests: 303 of 304 passed; the one that failed waited less than the new one-second window, and with a longer wait Evo's 56 pass
- After merging `main` with #1203: `dev` build without warnings, Evo's 104 explain tests, 869 other tests of Evo, the shared code and the launcher, and 306 of 306 `graphics` tests passed
- After the review's fixes: `dev` build without warnings; `dev-fast` tests of the four labs passed (21 i4sim pressure tests first failed on a relative `__FILE__` path from the local ccache setting, and passed after a rebuild without it); 309 of 309 `graphics` tests
- Frame time with STATS open (`graphics` build, software Mesa, stored open world, paused, 120 frames, two runs, on a busy 4-core machine):

  | | `main` advance | before the fix | after | `main` render | before | after |
  | --- | --- | --- | --- | --- | --- | --- |
  | PLAY, 1280x800 | 0.23 to 0.33 ms | 2.0 to 2.9 ms | 0.7 ms | 20 to 26 ms | 22 to 28 ms | 25 to 30 ms |
  | LAB, 1280x800 | 0.56 to 0.60 ms | 11.4 to 12.9 ms | 1.0 to 1.1 ms | 27 to 28 ms | 42 ms | 23 to 24 ms |
  | LAB, 1920x1080 | 0.44 to 0.55 ms | 10.3 to 10.9 ms | 1.2 to 1.3 ms | 24 to 29 ms | 40 to 41 ms | 28 to 30 ms |
- clang-tidy on the changed files, `check_math`, `check_logic_io`, `check_comments`, `check_docs`, `check_copies`, cards `--check`: passed
- Looked at the drawn sheet at 1280x800 and 390x844 (software Mesa)

## Review notes

- The strip's width changes with its digits, so a row can wrap while counts grow; SMB-M87/Kinetra#707 is the follow-up.
- #1203 calls `statistics_sheet`; its signature, `bounds` and `close` are unchanged. `rows` and `scale` became `strip`.

### For the next worker

- A taller strip lifts everything on the sheet. The tests that notice are "nothing lies over anything else" at 640x480 and 800x600 and the legend's at 800x800.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpC1vQA2w8mhAj1jph) · [tester](https://claude.ai/code/session_01PNJvEkSWwTrM92YeFVVUEV) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEpC1vQA2w8mhAj1jph


---
_Generated by [Claude Code](https://claude.ai/code)_
