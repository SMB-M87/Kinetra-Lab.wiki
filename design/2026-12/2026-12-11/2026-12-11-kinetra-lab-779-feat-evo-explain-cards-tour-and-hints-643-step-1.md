# feat(evo): explain cards, tour and hints (#643, step 1)

*Pull request [SMB-M87/Kinetra-Lab#779](https://github.com/SMB-M87/Kinetra-Lab/pull/779), merged 2026-12-11 from `feat/643-evo-explained`.*

## What and why

Part of #643. Step 1 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/643#issuecomment-7607404473): Evo gets #701's kit through the shared `kinetra_lab::Guide`, as #500 did for Demo, i4sim and Dotio (#766, #771, #775), so a newcomer can read what Evo shows. It answers the roast of v0.2.1 (#749) where this step can: the habitats not understood, the hand's toolbar not intuitive, little explained on screen.

- **60 cards** in `labs/evo/README.md`'s new "On screen" section, compiled into `labs/evo/src/cards.h`: a law card for each of the launcher's eight worlds, grazer, hunter, call, trail, food, rock, wall, patch, stone, work site, the rift's gate and what lies beyond it, every statistics line, the population graph, the flows panel, the frame-time graph, the hand (HAND, FOOD, FIRE, the fire feedback), every debug-menu row, the settings panel with HABITATS, `?` and the hints.
- **The habitat's title**: a small panel at the top names the world as the launcher's row does (`evo::configuration_of`, new in `evo/configuration.h`); its card, which the open ground shares, says what that world tests.
- **The hand's toolbar moves right of `?`** and starts with a dim HAND label: the row reads SETTINGS, DEBUG, `?`, HAND, 1 FOOD, 2 FIRE.
- `evo::explain_screen` registers what `evo::render` draws, in its order; the statistics are drawn and registered from one list (`statistics_text`); the debug menu names its rows' cards (`kinetra_lab::name_cards`), the settings rows through `kinetra_lab::with_cards`.
- **Tour** of four steps (the world and its law, the tribes, the hand with FOOD, SETTINGS with HABITATS), pausing the world; **hints** for `?`, the hand and HABITATS.
- The launcher keeps one `kinetra_lab::GuideMemory` for Evo; `evo::create_session` takes it as a last, defaulted argument. The capture stage starts Evo with the tour already seen, as it does i4sim.
- CI's "Explain cards are current" step checks Evo's header; `kinetra_evo_explain_tests` has its row in the impact table and its section in `labs/evo/tests/README.md`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the habitat shows | A title panel at the top, centered, or right of the hand's toolbar in a narrow window; the open ground carries the same card | It stays on screen at every zoom; a new yellow statistics line would go against #629, which replaces those rows |
| A mix of options the launcher does not offer | Named by the nearest configuration (open → open world; rift → with tools when it has tools; a settling meadow → with camps; hunters → with hunters) | `kinetra_evo`'s options combine freely; the window must always name something |
| `?` and the hand's toolbar | The toolbar moves one square cell right (`HandToolbar::left` 112 → 136) and gains a 44-pixel HAND label, which belongs to the toolbar for clicks | The kit's `?` sits right of DEBUG, where FOOD began; the label names what the buttons are |
| When the tour runs | By itself at Evo's first start in a launcher run, and from `?`; only a session with the launcher's memory starts it by itself, so tools and tests never meet a paused world | Evo is watched, like Demo's Learn and i4sim. The world pauses while a step shows (`ModalPause` over settings, naming and touring) |
| The hand's ring in explain mode | Not drawn while explain mode is on, and not registered | The ring follows the pointer, so it would always be what explain mode points at |
| Statistics' cards in this step | Every line, the settling ones included (camps, know-how, latest event, mines) | One list draws and registers them; splitting the settling lines off to step 3 would have meant a second path. Step 3 keeps the camp pieces, crafts and the open world's terrain |
| The hint strip | Lifted above the statistics' highest line, the population graph and the flows panel (`evo::statistics_top`); hidden while the debug menu, the settings panel or the name field shows | In the launcher's smallest window the strip reached under the population graph |
| Overlap | The LAYERS rows' cards (`evo.layer.*`) are for #629's legend to reuse; the law cards (`evo.habitat.*`, `evo::configuration_card`) are for #636's rows; no color is added or changed (#501) | One source per concept |

## Release video

- **What to film:** the launcher's EVO, MAZE WITH HUNTERS, at the first start of a run: the tour shows the title MAZE WITH HUNTERS and its law, then the tribes, then the hand. After DONE, `?` on and the pointer resting on a hunter, on the title and on HAND.
- **Why:** it shows the roast's two complaints answered, the habitats and the hand.

## Verification

Lab block on 78fe81d (Kinetra at the recorded pointer):

| Check | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev` for the targets `verify_impact.py` names, `ctest --preset dev-fast -R '(^kinetra_evo)\|(^kinetra_evo_explain:)\|(^kinetra_menu:)\|(^kinetra_verify_impact$)'` | 412/412 passed | |
| `kinetra_evo_explain_tests` | 8/8 passed, 294 assertions | every one of the eight worlds |
| `cmake --build --preset graphics` and `ctest --preset graphics` for `kinetra_evo_graphics`, `kinetra_smoke:*`, `kinetra_graphics:(Evo starts\|.*alone)` and `kinetra_capture` | 94/94 passed | software Mesa, offscreen |
| `kinetra_capture <dir> study-evo` | passed | checked by eye: the top row reads SETTINGS, `?`, HAND, 1 FOOD, 2 FIRE, with MEADOW WITH CAMPS centered; the hint strip sits above the statistics |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files and `cards.h` | passed | |
| `tidy_changed.py --base origin/main` | passed after 78fe81d | the first run found two `performance-unnecessary-value-param` on the guide memory |
| `make_cards.py --check` for Evo (60) | passed | |
| `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main` | passed | |

**Screenshot of the top row:** `kinetra_capture <dir> study-evo` on this branch (MEADOW WITH CAMPS, seed 42); sent to the orchestrator's session, as an image cannot be attached through the API.

## Review notes

- To look at: `EvoSession::advance` (guide input first, the pause over settings, naming and touring, the guide frame last) and `explain_screen`'s order against `render`'s.
- `render` now draws the statistics from `statistics_text`; the pixels are unchanged.
- The top row changed: a screenshot is below.

**For the next worker:**
- Steps 2 and 3 add their cards to "On screen" and register in `explain_screen` where `render` draws: the brain panel and selection after the creatures' statistics (step 2), `draw_camps`, the loose materials and the open world's tiles in the world part (step 3). The test `every world shows nothing without an explain card` is the place to widen.
- `unexplained` reports only registered elements without a card; something drawn but not registered passes silently, so check `shows(...)` for each new card.
- `application.layers = {true, true, true, true}` turns every layer on; the debug menu's LAYERS opens by clicking its `evo.menu.layers` row.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpePRtrvQRDkG2wvry) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 117.1k tokens written (≈ 180 pages) · 51.9M read · $15.68 at 2026-12 prices, 02:53 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpePRtrvQRDkG2wvry","role":"worker","written":117117,"read":51921870,"usd":15.68,"at":"2026-12-11T02:53:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
