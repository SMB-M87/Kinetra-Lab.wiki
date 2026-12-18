# feat(dotio): grips and buttons move and fade the HUD in play (#943 step 4)

*Pull request [SMB-M87/Kinetra-Lab#995](https://github.com/SMB-M87/Kinetra-Lab/pull/995), merged 2026-12-18 from `feat/943-step-4-hud-grips`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the grip logic lives | `dotio/presentation/hud_grips.h`: `press_hud()` (input), `draw_hud_grips()`, `explain_hud_grips()`, `shown_places()` | One place for the grips' layout, used by the session's advance, render and explain mode alike |
| How a running drag is drawn | `shown_places()` turns the drag into a temporary placement (`placement_of()`), passed to render and explain | The layouts (`map_layout()`, `hud_layout()`) stay unchanged; saved only on the release |
| A click on a grip | A release whose rectangle equals the element's keeps the automatic place | Step 3's widget releases a mouse click; without this a click would save today's place |
| Minimized map (D5) | Slides against the side edge nearest the map's center, at its top, or its bottom for a map in the lower half; MAP stands on that side (`MapLayout::name_right`) | The bar stays in the corner the map was in; restoring brings it back |
| The map's grip while minimized | Hidden | The folded bar sits against an edge, not at the map's place; a drop there would give the map a place it never had |
| Opacity glyph | `%`, one glyph for both buttons | A figure such as `100` is wider than the title-row square; the element's fade shows the level |
| `next_hud_opacity()` | A ladder on `hud_opacity_step`: 1 → 0.7 → 0.4 → 1; an off-ladder saved value lands on the next | No drift; `std::lround` is refused by `check_math` |
| A press a grip holds | The world gets the input without the pointer's presses and fingers (`without_pointer()`) | No shot and no stick move; keys still move the player |
| Panel mirrors | `dotio::settings_action_rows` (1); the capture stage and the launcher tests' `PanelLayout` add Dotio's RESET HUD row | The panel is centered, so one more row moves every row's point, also those above it |
| The bars' automatic place (shifts D4's today by one grip, the manager's call) | Bottom left one grip (`hud_grip_size()`) right of the margin; between the touch sticks grip and bars centered together, the bars scaled to leave the grip's width | At the old place the kit put the grip inside the bars, over the H of HEALTH, which every player sees |
| The grips' snap margin | `kinetra::hud::margin / scale` (panel pixels) | `GripArea::margin` is in panel pixels; unscaled, a click beside today's map snapped 5 px away and saved a place (the tester's finding) |
| A grip's drop | Only after its pointer left a 3 px dead zone (`grip_dead_zone`) | A still press must save nothing, also where the kit's snap moves the element (the reviewer's finding for the bars between the sticks) |
| A press the HUD took | Stays taken while the mouse button is held (`hud_press_`); only the HUD's own fingers are kept from the sticks | A button takes only its first frame, so a held `%` shot; a second thumb on the move stick must keep moving |
| Order of the presses | Inspector, then the grips, then the map; a running drag goes on over the debug menu | The inspector draws over the grips; only the modal settings panel cancels a drag |
| The capture | `dotio-hud-grips-clip`, `Gallery::style`: rendered by name for the release video, never in a README | A gallery scene needs a committed GIF and a README row |

## What and why

Part of #943 (step 4 of the plan in #979, mockup C). In play, without an edit mode, a small grip beside the small map and one beside the bars moves them; the map's title row gets a `%` opacity button beside `-`, the bars one under their grip (100, 70, 40 percent); a minimized map folds against its nearest side edge with MAP on that side; SETTINGS → RESET HUD returns everything to today's layout. Every change is saved in `dotio/hud.json` and shown by the next session.

- `labs/dotio/src/presentation/hud_grips.cpp` (new), `session.cpp`, `map.cpp`, `presentation.cpp`.
- Explain cards: `dotio.hud.map_grip`, `dotio.hud.bars_grip`, `dotio.hud.map_opacity`, `dotio.hud.bars_opacity`, `dotio.settings.reset_hud`.
- The reviewer's nit of #982: `docs/architecture.md` now says Dotio's session writes `dotio/hud.json`.

## Release video

- **Title card** Move the HUD in play
- **Plain narration** Drag the small grip beside the map or the bars to put them anywhere; the `%` button fades them, `-` folds the map into its corner, and RESET HUD in the settings puts it all back. The game remembers where you left them.
- **Programmer narration** Kinetra's grip widget turns a drag into an anchor and an offset, so a place survives another window; the press never reaches the world, and the places are saved in their own file.
- **Shot** `kinetra_capture <out> dotio-hud-grips-clip` (seed 42): the map dragged to the bottom left and faded twice, the bars dragged to the top middle and faded, the map folded against the left edge.

## Verification

`lab`, with the graphics preset:

- `cmake --build --preset dev` and `ctest --preset dev-fast` on the targets of `verify_impact.py`: 290 tests passed, the tester's included (capture, dotio logic, record, settings, hud file, explain, palette).
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics` on its regex: 63 passed (Dotio's graphics tests, the launcher's settings and configuration tests, capture smoke and flash).
- clang-format 23 `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: 15 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py --check`: clean.
- Ran `dotio-hud-grips-clip` and looked at its frames: drags, fades, the folded map at the left edge.
- Not run here: the web build (CI's web job) for touch; the tests drive a finger's drag window-free.

New tests (T9, T10): `map_tests.cpp` (drag and save, a new session shows the places; a click keeps the automatic place; a finger drags; opacity steps and saves; RESET HUD; the minimized map's side; the grips hide under the large map, the panel and a folded map; Dotio's panel with MY DATA and RESET HUD within 228 × 420 at 1280 × 800 and 1366 × 768), `explain_tests.cpp` (the cards).

## Review notes

- The tester's test "keys move the player while a grip is held, and a click beside the grips still shoots" clicked at `rest` after the drag; with the bars one grip further right, the dragged bars' grip lands exactly under `rest`. I moved that click to a fixed point beside the grips, with a `REQUIRE_FALSE` that no grip or button lies there; the assertion is unchanged.
- Tests whose name holds `;` are split by CMake into ctest entries that match no case and pass: the click test here and step 2's restart test (both renamed). The other labs' five are #997.
- `press_map()` returns early on its opacity button, before the minimize logic, so a press on `%` never also folds or opens anything.

### For the next worker

- Dotio's settings panel has one action row of its own (`dotio::settings_action_rows`): a mirror of the panel that finds rows by label needs it, also for the rows above (the panel is centered).
- A gallery capture scene needs a committed GIF and README row; a release-video scene goes in `Gallery::style` and the list in `capture_tests.cpp`.
- `check_math` refuses `std::lround` in Lab (raster).
- No `;` in a doctest name: CMake splits it and the test silently never runs.
- `make_cards.py` writes card lines unwrapped: a card's `what` longer than about 100 characters breaks clang-format of `cards.h`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnk4wbHGw1iDe7H4RE) · [tester](https://claude.ai/code/session_01PNJvEo81YvFw4UvEFxvZc7) · [manager](https://claude.ai/code/session_01PNJvEkyvKMdyqMaXASX9GL) · [orchestrator](https://claude.ai/code/session_01PNJvEkofghqkiVNxw8cjFr)

Effort: 146.2k tokens written (≈ 225 pages) · 60.2M read · $17.88 at 2026-12 prices, 10:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnk4wbHGw1iDe7H4RE","role":"worker","written":146157,"read":60175717,"usd":17.8814361,"at":"2026-12-18T10:59:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
