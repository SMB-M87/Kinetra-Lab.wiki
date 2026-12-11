# feat(dotio): explain cards, tour and hints (#500, step 3)

*Pull request [SMB-M87/Kinetra-Lab#775](https://github.com/SMB-M87/Kinetra-Lab/pull/775), merged 2026-12-11 from `feat/500-dotio-cards`.*

## Decisions

The plan is step 3 of #766's ("Step 3 — Dotio"); these are the choices made while building it.

| Decision | Choice | Why |
| --- | --- | --- |
| When the tour runs | Only from `?`; the world pauses while a step shows, through the session's `ModalPause` over "settings panel open or touring", and DONE or Skip restores the pause state it had | #766's decision (Dotio is played). The shared `ModalPause` restores a pause the player set before the tour too |
| Enemy cards | An enemy registers with its AI state's card (`dotio.state.*`); there is no separate enemy card | The plan's "one card per enemy AI state"; outside Debug Mode the state card says which color it would show |
| What registers | Walls (one shape per cell in view), crates, enemies, arrows, bolts, the player, the three bars, both statistics rows, the menu, inspector (panel, close, LOCKED), frame-time graph and settings panel | As Demo; debug drawings (routes, arrows, AI labels) are explained by their LAYERS rows, as in Demo and i4sim |
| HUD geometry | `dotio::hud_layout` computes the bars and statistics rows once; `render` draws from it and `explain_screen` registers it; its `top` lifts the hint strip (`Guide::set_hint_lift`) | The bars sit at the bottom left where the strip goes; one layout keeps drawing, cards and the lift in step |
| Hints | `?`; Shift+right-click an enemy; "Turn DEBUG MODE on in SETTINGS, then AI STATES in LAYERS"; "Open SETTINGS and try another DIFFICULTY" (done when the panel opens) | DEBUG shows in the toolbar only in Debug Mode, so the hint names the setting; the difficulty starts a new session, so the panel opening is what the session can see |
| Hint strip and the debug menu | The strip hides while the debug menu shows (the guide's `modal` is "settings panel or menu open") | Above Dotio's bars the strip covered the menu's lowest rows and took their clicks (CI's launcher test at 640×480) |
| Inspector rows | Panel, close and LOCKED have cards; the inspector card names STATE, HITS LEFT and SEARCH | As #771 (`InspectorView::explain` registers only those three) |
| Tour steps | AI STATES, PATHS (with its four parts), STRENGTH, FORCES with AIDS and ALL BODIES, ACTIVE AGENTS, SPAWNING, HIDING HITS, and the enemy nearest the player inspected; four steps carry their own text | The plan's list; ALL BODIES so AIDS shows without a selected enemy |

## What and why

Closes #500. Step 3 of the plan in #766: Dotio gets the UI kit through the shared guide, so a newcomer can read what Dotio shows.

- **95 cards** in labs/dotio/README.md's new "On screen" section, compiled into `labs/dotio/src/cards.h`: player, wall, crate, bolt, arrow, the five AI states, all 21 LAYERS rows and parts, every row and section of SIMULATION, ENEMIES, SPAWNING and SYSTEMS, ZOOM, GHOST CAMERA, RESET PARAMETERS, the settings panel with DIFFICULTY, the bars, the statistics rows, the frame-time graph, the inspector, `?` and the hints.
- `dotio::explain_screen` registers what `render` draws, in its order; the debug menu names its rows' cards per section (`kinetra_lab::name_cards`), the settings rows through `kinetra_lab::with_cards`.
- **Tour** of eight steps from `?`, pausing the world; **hints** for `?`, inspecting, AI STATES and the difficulty.
- The launcher keeps one `kinetra_lab::GuideMemory` for Dotio; `dotio::create_session` takes it as a last, defaulted argument.
- CI's "Explain cards are current" step checks Dotio's header; `kinetra_dotio_explain_tests` has its row in the impact table and in the README's tests.
- Capture: `dotio-explain-clip` (style gallery, by name).

## Release video

- **What to film:** `dotio-explain-clip` (`kinetra_capture <dir> dotio-explain-clip`, capture_seed, 960×540, Medium): the game runs until an enemy is in view, `?` turns explain mode on and the tour pauses the game on its AI STATES step; the pointer rests on an attacking enemy, on the HEALTH bar and on `?`.
- **Title card** Explain mode in Dotio
- **Plain narration** Every enemy, bar and debug row in Dotio now explains itself; the tour pauses the game while it shows how the enemies think.
- **Programmer narration** The cards are blocks in Dotio's README compiled into the program; a test plays each difficulty with every layer and section on and fails on anything drawn without one, and a seeded run must show all five AI states.

## Verification

Lab block on d178ac0, on 8e180a4 after the hint fix, and on de70cee after merging main (Kinetra at 47804c4): the Dotio, explain and menu dev suites (115) and the whole `ctest --preset graphics -L graphics` (99) passed9:

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev-fast` for the targets `verify_impact.py` names (dotio, dotio_metamorphic, dotio_bench_adapter, bench smoke, cornered smoke, inspector traces, dotio_explain, menu, verify_impact) | passed | the `kinetra_launcher:*` argument tests were Not Run: their executable is not among the named targets |
| `kinetra_dotio_explain_tests` | 6/6 passed, 300 assertions | the AI-state run sees all five states on Easy, invulnerable |
| `ctest --preset graphics` for `kinetra_dotio_graphics`, `kinetra_smoke:dotio`, `kinetra_capture_smoke`, `kinetra_capture:*` | passed | software Mesa, offscreen |
| `kinetra_capture <dir> dotio-explain-clip` | passed | 91 frames, checked by eye |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files and `cards.h`; Clang `-fsyntax-only -Werror` with the pitfalls' warnings on the changed sources | passed | |
| `tidy_changed.py --base origin/main` | passed, 10 runs clean | |
| `make_cards.py --check` for Dotio (95) | passed | |
| `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py` | passed | |

## Review notes

- To look at: `DotioSession::advance` (guide input first, the pause over `settings_.visible() || guide_.touring()`, the guide frame last with the drawn camera) and `explain_screen`'s order against `render`'s.
- `render` now draws the HUD from `hud_layout`; the pixels are unchanged (same positions as before).
- Dotio captures now show the first hint at the bottom left, above the bars, as i4sim's do since #771.
- The plan listed "the enemy inspector's rows" among the cards; as in #771, the rows themselves have none, the inspector's card names the deciding rows.

- The reviewer's optional nits, left after the approval: the strip also hides the "states" hint while the menu is open; `hud_layout` measures with `text_width` in explain mode but `drawn_text_width` in `render` (as i4sim); `explain_screen` nests a `PresentedPositions` inside render's, which does nothing.

**For the next worker:**
- Dotio's DEBUG toolbar button exists only in Debug Mode; tests set `application().debug = true` before clicking it.
- `Application::ticks_run()` is the last advance's ticks, not a total.
- Card fields compile to string literals on their own line: keep each `what`/`why`/`try` under about 95 characters, or `cards.h` breaks the 110-column clang-format limit.
- After `?` in a capture, wait a frame before reading `explained()`: the step's `on_enter` opens the menu inside that frame's tour, after the screen registered.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpdTsQXRaZCUSx9Kjq) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 87.1k tokens written (≈ 134 pages) · 31.9M read · $9.92 at 2026-12 prices, 01:34 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpdTsQXRaZCUSx9Kjq","role":"worker","written":87144,"read":31905412,"usd":9.92,"at":"2026-12-11T01:34:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
