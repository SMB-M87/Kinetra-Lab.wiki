# feat(i4sim): a calm status strip and a fading message card

*Pull request [SMB-M87/Kinetra-Lab#1236](https://github.com/SMB-M87/Kinetra-Lab/pull/1236), merged 2026-12-21 from `feat/1173-calm-status-strip`.*

## Problem

i4sim's statistics sat in a yellow, all-caps line at the bottom, and its messages (goal rejected, horizon too long, broken blueprint) in a red all-caps line that stayed. The user chose option A, "a calm status strip" (mockups on the issue).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the strip lives | Engine: `kinetra::ui::status_strip_layout`/`draw_status_strip` and `message_card_layout`/`draw_message_card` (SMB-M87/Kinetra#647, merged at f6ff9e66); Lab only fills the rows | A mechanism without a game rule belongs to Kinetra |
| Which labs use it | Only i4sim so far; Demo, Dotio, Evo and the engine's error view keep their colours; follow-up #1237 | Scope of #1173; each can follow the same way |
| Message text | Sentence-cased only when all caps, split at the first `": "` into title and detail; holds 3 s, fades 1 s; `report_error` messages fade too | Matches the mockup's card without rewriting every message |
| UPS meter (#1233) | Kept, under the UPS value inside the strip | Its test still checks it lies between the strip's lines |
| Lines above the strip | Counted by `HudPlace::line_top` against the panel's top, no rounding in Lab | No mathematics in Lab (`check_math`) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Selection and description sit above the strip's lines | "the HUD's selection and description sit above ... (#1173)" | graphics |
| UPS meter stays under its value inside the strip | "i4sim's UPS meter ... (#1172)" | graphics |
| An all-caps message becomes a sentence-case title and detail | "an all-caps message becomes ... (#1173)" | graphics |
| Card under the toolbar, inside the window, until faded | "i4sim's message shows on a card under the toolbar ... (#1173)" | graphics |
| Message hold and fade | `message_opacity` cases in Kinetra's `ui_status_strip_tests.cpp` | dev |
| Engine layout, clamping, elision | `ui_status_strip_tests.cpp` in Kinetra | dev, graphics |

## What and why

Closes #1173

i4sim's statistics now sit in a dark panel at the bottom left in the interface's colours (grey names, bright values, sentence case), wrapping on a phone; a message becomes a small card at the top centre (full width on a phone) with an amber mark, a bold title and a dim detail, fading after a few seconds. The engine part is SMB-M87/Kinetra#647; Lab main already records Kinetra main at f6ff9e66 (#1235), so this pull request changes only i4sim.

## Release video

- **Title card** A calm status strip
- **Plain narration** The factory's numbers now sit in a quiet panel, and a message appears as a small card that fades away instead of a red line that stays.
- **Programmer narration** The strip and the card are Kinetra widgets (`status_strip_layout`, `message_card_layout`); i4sim fills the rows and passes the message's age. Film i4sim's default blueprint, then click a blocked cell to show "Goal not set" fade; once at 1920x1080 and once at phone size.

## Verification

Risk level: Full (`verify_impact.py`: i4sim presentation, `hud.cpp`)

- `python3 tools/verify/verify_impact.py --run --graphics`: all passed except `kinetra_i4sim_pressure` (21) under ctest, the known worktree `__FILE__` path issue; `build-dev/kinetra_i4sim_pressure_tests` directly: 560/560 assertions passed. i4sim graphics 60/60, Kinetra runtime dev 465/465, engine graphics 88/88.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 4 runs clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new (after replacing a `std::ceil` line count).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean.

## Review notes

### For the next worker

- `check_math` flags any `std::ceil`/`llround` line beyond the allowlist in `hud.cpp`; count lines with `HudPlace::line_top` instead.
- Demo, Dotio, Evo and the engine's error view still use `hud::statistics_color` / `hud::error_color`; moving them to the strip is the follow-up #1237.
- CI's first run (ed17199d, before the rebase onto #1235) failed once on windows (CLANG64) in an Evo graphics test (#1200's drought frame, `presentation_tests.cpp:2222`) that this change does not touch; main passes it with the same Kinetra commit, so it looks flaky there.
- The wiki's i4sim pages name the statistics line and the UPS meter (`i4sim/I4sim.md` *On screen*, `i4sim/I4sim-tests.md` graphics suite): the writer updates them after the merge.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpRyKSdibfCLVxJbTs) · [orchestrator](https://claude.ai/code/session_01PNJvEoGToExEumGNmuZGRn)

Effort: 162.6k tokens written (≈ 250 pages) · 48.7M read · $24.92 at 2026-12 prices, 10:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpRyKSdibfCLVxJbTs","role":"worker","model":"opus","step_model":"opus","written":162592,"read":48654885,"usd":24.91643834,"at":"2026-12-21T10:46:08Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
