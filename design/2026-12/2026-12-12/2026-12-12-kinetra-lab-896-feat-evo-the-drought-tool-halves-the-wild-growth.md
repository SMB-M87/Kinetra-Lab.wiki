# feat(evo): the DROUGHT tool halves the wild growth for a minute (#694 step 2)

*Pull request [SMB-M87/Kinetra-Lab#896](https://github.com/SMB-M87/Kinetra-Lab/pull/896), merged 2026-12-12 from `feat/694-hand-drought`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| T5 as decided | `WorldSettings::drought_seconds{60}`, `drought_factor{0.5f}` (validated: seconds above zero, factor in [0, 1]); `World::start_drought()` false while one runs; `Tally::droughts`; available in every world | The plan's T5 |
| The world keeps **ticks**, not seconds | `World::drought_ticks()`, the seconds in whole ticks once at the start (`kinetra::ticks_in`, which also caps an endless one); `drought_left()` derives seconds | A whole number restores exactly and counts down the same on all three compilers; a float of seconds would drift |
| Pieces: only the rate during a drought changes | `grow_food()` uses `food_per_second * drought_factor` while one runs, and the old expression otherwise | Outside a drought the sum is bit for bit the one it was, so every recording and fingerprint stays |
| Flow: `Plants::set_wild_growth(factor)` | Scales the gross growth of cells not sown; the world sets it each tick before `update()`; not stored (the world's ticks are) | A sown field's seeds ripen as before, as T5 asks; one factor in the cell's existing `tended` term |
| Store: no new version | Key `droughts` on the version 9 line `hand`, and while one runs `drought_ticks n` on the same line (the world's state, not a count); a running drought without a count is refused | Step 1's keyed line allows it |
| U2, advised and built provisionally | (1) **frame**: a band of the drought's straw color along the window's edges, 2 px as the preview, 4 px while it runs. All looks: no ring (no target), the hint RIGHT CLICK: DROUGHT / A DROUGHT RUNS, a countdown `DROUGHT 42 S` at the top right whatever tool is picked (under FIRE's feedback when that shows), and a bar draining along button 4's foot | Says "everywhere" without dulling the plants a viewer watches dry out; (2) wash tints the whole view, (3) quiet marks nothing. Mockups: https://claude.ai/artifact/NVv1zSTEHXvgh36W7TG7Ry. Switch point: `evo::drought_look` in `evo/presentation/presentation.h` |

## What and why

Part of #694, step 2 of the plan in #884: the hand's fourth tool, DROUGHT (key 4, touch button `4`). A right click anywhere halves the wild growth for a minute, the whole world over; a field's seeds ripen as before, so a drought shows what a camp's fields are worth.

A finding for the issue: under `flow` the meadow makes up part of the loss. The first second grows exactly half, but thinner plants are less crowded (logistic growth), so over the minute they grow about four fifths of an undisturbed meadow's; the minute after, nearly all.

## Release video

- **Title card** DROUGHT: half the growth for a minute
- **Plain narration** `kinetra_evo --open-world` (a settling world with camps): press 4, right-click the meadow. The window's edge turns straw and the countdown runs at the top right; the wild food thins, while a sown field, where a camp has one, keeps ripening. Hold on the countdown's last seconds and the food coming back.
- **Programmer narration** The world keeps the drought as whole ticks, so a stored world in the middle of one restores exactly; outside a drought the growth is the same sum as before, so no recording changes.

## Verification

- Lab verification block: `verify_impact.py` targets built (`dev`: `kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests`; `graphics`: `kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests`); `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'` 445/445 passed; `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|…'` 45/45 passed.
- New tests: pieces grow half over a drought and as before after it, one drought at a time, settings refused (`world_tests.cpp`); wild plants halved and a sown field not, a flow meadow's first second half with the books balanced every tick (`plants_tests.cpp`); a world in a drought stored as `hand droughts 1 drought_ticks 3000`, restored and compared for 70 s through its end, refusals (`world_state_tests.cpp`); picking by key 4, button and touch flags, the preview, the counter, the status and the countdown (`application_tests.cpp`); the toolbar row with the fourth cell and the touch button's card (`explain_tests.cpp`); a drawn countdown, draining button and band (`presentation_tests.cpp`, graphics).
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main` clean; `check_math.py` (one `raster` exception added: the countdown's rounding up, no position to a cell; seconds to ticks is `kinetra::ticks_in`); `make_cards.py --check`; `check_docs.py`. `check_copies.py --base origin/main` reports `2 FIRE` in `labs/evo/docs/ui-study.md`, from step 1 (a dated study), not this step.
- Fingerprints: every Evo test passed unchanged.

## Review notes

- The look is provisional until the user's pick (U2); the train merges to `main` only after it.
- `application_tests.cpp`'s `bounds.max.x < 640 - 250` no longer held with four tools (396); the brain panel starts at y 150, so the real bound is the title's room, which `explain_tests.cpp` holds. The check is now "five tools at most end at x 428".
- For the next worker: a tool without a target returns a `HandPreview` with radius 0 (no ring is drawn) and its hint; a world-wide mark goes in screen space before the panels (`draw_drought_mark`), a lasting state's HUD text at the top right below FIRE's feedback (`draw_drought_countdown`, with its explain rect). The `hand` line may carry world state beside the counts: a key handled before `each_hand_count()` in `World::restored` (see `drought_key`). A new `HandTool` also needs `tool_keys` to reach it (six keys) and the toolbar bound in `application_tests.cpp` (five tools). Mockups of a preview: a throwaway patch that overrides the mouse from an environment variable in `pointer_on_world` and `draw_hand_preview`, then `kinetra_capture <dir> study-evo` (1920x1080, 90 s, meadow with camps).

Sessions: [worker](https://claude.ai/code/session_01PNJvEnJMsYe3unooKZ2zvb) · [manager](https://claude.ai/code/session_01PNJvEpsu2zystqMFWvoVVr)

Effort: 133.1k tokens written (≈ 205 pages) · 49.8M read · $16.50 at 2026-12 prices, 03:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnJMsYe3unooKZ2zvb","role":"worker","written":133116,"read":49811462,"usd":16.49830886,"at":"2026-12-12T03:16:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
