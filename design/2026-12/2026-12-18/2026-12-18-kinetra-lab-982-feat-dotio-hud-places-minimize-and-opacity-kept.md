# feat(dotio): HUD places, minimize and opacity, kept in dotio/hud.json (#943 step 2)

*Pull request [SMB-M87/Kinetra-Lab#982](https://github.com/SMB-M87/Kinetra-Lab/pull/982), merged 2026-12-18 from `feat/943-step-2-hud-places`.*

## What and why

Part of #943

Step 2 of the plan in #979: Dotio's small map and bars can sit at a saved place and fade, the map minimizes to its title row with a button in play, and the places are kept in their own file `dotio/hud.json`. No edit mode yet (step 4); tests set the places.

- **`dotio::HudPlaces`** in the new [hud_file.h](labs/dotio/include/dotio/presentation/hud_file.h): for the map and the bars a `std::optional<kinetra::ui::Placement>` (none: today's automatic place) and an opacity from 0.3 to 1; the map's `map_minimized`. `saved_hud()` / `save_hud()` keep it as `dotio/hud.json`, format `dotio.hud` v1, after `settings_file.h`'s pattern (broken file set aside, newer build's kept), under the new `kinetra_lab::SavedSetting::dotio_hud` in `saved_settings`.
- **Layouts take the places** as a defaulted last parameter (`{}` = today's layout): `map_layout()`, `hud_layout()`, `press_map()`, `draw_map()`, `render()` and `explain_screen()`. A placed element is `ui::placed()` in the window (`hud_area()`), kept inside it below the settings toolbar (`hud_bounds()`); offsets are in `DebugMenu::scale()` panel pixels for the map and the bars alike. `HudLayout::bars_group` is the rectangle the bars' placement moves. `map_layout()`'s `MapStyle` parameter moved one place back.
- **Minimize (D5):** `MapLayout::minimized` and `MapLayout::minimize` (the button, a title-row square at the right). `press_map()` gives the button its press first (`MapPress::minimize`, `taken`, never `toggle`): no large map, no shot; a press on a minimized map's title restores it. New card `dotio.hud.map_minimize`.
- **Opacity (D6):** one `kinetra::ScopedOpacity` around the small map's drawing in `draw_map()` and around the bars' in `render()`.
- **Session:** reads the places from the run's store when it starts, only for a memory with `GuideMemory::settings` (like the difficulty); a capture's, the tour's or a test's own memory reads and writes nothing. It saves when the minimize button changes the map, never per frame.
- **Kinetra pointer:** recorded at 3e0e201 (step 1); #981 merged the same meanwhile, merged in. Lab's two copies of the settings panel's old 228 x 315 (`launcher/tests/menu_tests.cpp`, `launcher/README.md`) now name #411's 228 x 420.

## Verification

- `lab` block: `verify_impact.py` targets built; `ctest --preset dev-fast` on its regex: 422/422 passed. Graphics preset: `kinetra_dotio_graphics`, smoke and launcher graphics tests, 59/59 after one fix (a moved bar in an 844 x 390 window is clamped below the toolbar; the test now expects that), `kinetra_dotio_graphics` 28/28.
- T4 `hud_file_tests.cpp` (MemoryStore and FolderStore), T5 `map_tests.cpp` and `presentation_tests.cpp` (1920 x 1080, 1280 x 800, 390 x 844, 844 x 390, keys and touch), T6 `map_tests.cpp` (layout and the session's button) and `presentation_tests.cpp` (opacity reaches the pixels), T7 `presentation_tests.cpp` (a FolderStore restart shows the places; a capture's memory over the same store shows today's).
- clang-format 23 `--dry-run --Werror` clean; Clang `-fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on every changed `.cpp`; `tidy_changed.py`: 11 runs clean; `check_math.py`, `check_docs.py`, `check_copies.py` clean; `make_cards.py --check` matches after regenerating `labs/dotio/src/cards.h`.

## Review notes

- The places travel as parameters, not as an `Application` member: `Application` is in `kinetra_dotio_logic`, `hud_file.h` in the presentation library.
- The automatic places need no file: `save_hud({})` on a store without one writes nothing; RESET over moved places writes them.
- The bars' offset uses `DebugMenu::scale()` (D3), not the bars' own `HudLayout::scale`, so a placement means the same for the map and the bars.

### For the next worker

- `HudPlaces` lives in `DotioSession::places_` (session.cpp), read once in the constructor with `saved_of(guide)`; `dotio::save_hud(*store_, places_, saved_)` writes it. Step 4's DONE and RESET call the same.
- Layouts take a place through their last parameter; for a drag, use `MapLayout::corner` and `HudLayout::bars_group` as the element rectangles, and `kinetra::ui::placement_of(rect, dotio::hud_area(viewport), DebugMenu::scale(viewport))` to turn a drop back into a placement.
- A new explain card needs `make_cards.py` (CI's command in `ci.yml`) to regenerate `labs/dotio/src/cards.h`, or the explain tests fail.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkmfsJB7SagZN2MR2f) · [manager](https://claude.ai/code/session_01PNJvEkyvKMdyqMaXASX9GL)

Effort: 57.3k tokens written (≈ 88 pages) · 18.2M read · $6.09 at 2026-12 prices, 06:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkmfsJB7SagZN2MR2f","role":"worker","written":57285,"read":18189717,"usd":6.09119976,"at":"2026-12-18T06:12:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
