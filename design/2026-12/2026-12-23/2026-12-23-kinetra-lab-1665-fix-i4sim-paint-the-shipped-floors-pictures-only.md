# fix(i4sim): paint the shipped floors' pictures only when the blueprint screen is drawn

*Pull request [SMB-M87/Kinetra-Lab#1665](https://github.com/SMB-M87/Kinetra-Lab/pull/1665), merged 2026-12-23 from `fix/1638-i4sim-explain-tests-slow`.*

## What and why

Closes #1638

i4sim's explain tests became slow with #1613 because every i4sim session started to paint the pictures of all 11 shipped floors. `FactorySession`'s constructor calls `BlueprintScreen::refresh`, which called `shipped_card`, which loaded and painted a 384x216 picture per floor. That also happened when the session starts on a given floor and the blueprint screen is never drawn, as in most tests. Callgrind on one session: 71M instructions before #1613, 1,166M after it, of which 1,113M in `shipped_card`. Kinetra has no part in it: its pointer is the same on both sides of #1613.

The blueprint screen now paints these pictures at its first draw. Each picture is painted once per `refresh`, as before, and a session whose blueprint screen is never drawn paints none of them.

| The same 55 tests, dev build, `ctest -j1`, one container | Best | Median |
| --- | --- | --- |
| Before #1613 (b22fea61) | 4.74 s | 5.06 s |
| `main` before this change | 12.10 s | 13.47 s |
| This change | 4.55 s | 5.16 s |

The first and last row are seven alternating rounds; the middle row was measured earlier in the same container. #1613 also added 115 tests to the same executable: all 170 took 122 s and take 36.7 s now (one run each).

What a reader must learn: a shipped floor's picture is made when the blueprint screen is first drawn, not when a session starts. So opening a floor directly, or a launcher preview of a floor, no longer pays for pictures nobody sees. A release test process with one session took 11.7 ms after #1613 against 5.8 ms before it.

Ten explain tests leave `tools/quick/over_budget.txt`, so `dev-quick` runs them again, and its budget now guards them against the same slowdown. The other 15 explain names stay: seven were fast enough in Release but took 0.6 to 1.3 s in Debug, against the budget of 1 s, and eight are slow for their own work.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

- `dev`: the 996 tests of the impact table's rows passed, not in one clean run. A time limit stopped the first run after 912 tests, with 21 `kinetra_i4sim_pressure` failures caused by a local `CCACHE_BASEDIR`, which makes `__FILE__` relative so that the fixtures are not found. With that target rebuilt without ccache, those 21 and the 84 tests not yet run passed.
- `graphics`: 143 of 143 passed on the tester's commit; after the last two commits, which only change how the picture tests compare and where their idle input comes from, the 134 `kinetra_i4sim_graphics` tests passed again.
- Three new graphics tests: the first draw shows every shipped floor's own picture on every page, it keeps the page, the open panel, the error and a later grown card, and the first frame after a run shows the pictures. They also pass on the old code, so they guard the behaviour. They fail without the painting, when it is repeated on every draw, when `renew` loses the pictures and when the selection is lost.
- clang-format, `tidy_changed.py`, `check_math.py`, `check_copies.py`, `check_comments.py` and the tests of `tools/quick` passed; `check_docs.py` passed without its wiki part.
- Not run here: `quick_budget.py` on a complete `ci` run; CI does that.

- The tester added four graphics tests. One of them fails when a session paints the pictures at its start again, so it guards this issue without measuring time.

No test is skipped, disabled or weakened.

## Review notes

- `LaunchMenu::replace_choice` closes a card's open overlay. From reading `SessionHost` and `session.cpp`, no overlay can be open at the first draw: a new session's first advance gets an empty input, and the frame that leaves a run or the editor draws without a menu update in between. No test drives the launcher's own loop for this.
- `BlueprintScreen::draw` is no longer `const`, so one existing test drops a `const`.
- Files shared with the blueprint editor's work: only `labs/i4sim/**/presentation/` (`blueprint_screen`, `start_cards`) and two test files; none of them is in #1639 or #1650.
- The pictures of the user's own floors and of NEW FLOOR are still painted when a session starts. That is one picture without own floors.

### For the next worker

- Do not build i4sim's pressure tests with `CCACHE_BASEDIR` set.
- CI's `linux (build)` also runs Kinetra's `check_test_input.py`, which the worker skill's `lab` block does not name: a test takes its `Input` from a `SyntheticInput`. It cost this pull request one red round.
- The whole `kinetra_i4sim_explain:` prefix still takes about 37 s in dev; COMPARE's chooser test is the slowest.

Sessions: [worker](https://claude.ai/code/session_01PNJvEorE4H6aiBc5fvkZ7x) · [tester](https://claude.ai/code/session_01PNJvEq2K49WpJRNBgzfgFm) · [orchestrator](https://claude.ai/code/session_01PNJvEnV8mEcAJrkqcXh2EP)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEorE4H6aiBc5fvkZ7x

Effort: 62k tokens written (≈ 96 pages) · 9.6M read · $10.13 at 2026-12 prices, 18:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEorE4H6aiBc5fvkZ7x","role":"worker","model":"opus","written":62359,"read":9630937,"usd":10.12858434,"at":"2026-12-23T18:01:44Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
