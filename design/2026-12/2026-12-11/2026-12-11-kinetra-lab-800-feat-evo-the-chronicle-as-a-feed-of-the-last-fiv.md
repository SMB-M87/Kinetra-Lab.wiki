# feat(evo): the chronicle as a feed of the last five events

*Pull request [SMB-M87/Kinetra-Lab#800](https://github.com/SMB-M87/Kinetra-Lab/pull/800), merged 2026-12-11 from `claude/629-chronicle-feed`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Place | A kit panel "Chronicle" at the right edge, right above the population graph (`history_box()`), right-aligned with it | Bottom left is the census with the flows panel above it and the statistics lines across the bottom; the left edge from `flows_panel_clear_top` down is the overlays' legend (`overlay_legend_rect()`); top right is the brain panel. Above the graph is the only free corner. |
| With a creature chosen | `feed_layout(..., brain_shown)` gives nothing when the feed would reach up into the brain and attention panels (`attention_panel()`) | The brain is what the player asked for at that moment; at 1280 × 800 the right column is full then. |
| Fade | Whole for 20 simulated seconds, then over 40 s (times `theme.motion.transition_scale`) down to alpha 0.35, where it stays; under calm motion (`transition_scale` 0) no fade at all | Plan: fade off under calm motion. Floor 0.35 keeps the oldest entry readable. |
| Stand-out | Only a discovery (`craft_found`) draws in `theme.colors.accent`; other words in `theme.colors.text`, the time in `theme.colors.dim` | Text effects only at moments. All colors from the runtime theme. |
| Cards | `evo.hud.chronicle` for the panel, one `evo.chronicle.<kind>` per event kind on each row; `evo.hud.event` removed | Each entry names its event kind (plan). No capture scene or tour referenced `evo.hud.event`. |
| Statistics lines | A settling world now has 5 HUD lines, not 6 | The chronicle's line left; the census panel moves down one line. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Last five, newest first, words, times, card per kind, one discovery | `the chronicle feed shows the last five events, newest first, with their times` | unit |
| Fade with age; none under calm motion | `a feed entry fades with age, and not at all under calm motion` | unit |
| Place: above the graph, inside the viewport, clear of the top bar; gives way to the brain at 1280 × 800, shows below it on a taller window | `the chronicle feed sits right above the population graph, clear of the brain` | unit |
| Every feed card (panel and each event kind) is a card of the docs | `every card of the chronicle feed is a card of the docs` (explain_tests) | unit |
| A settling world's feed registers its panel and its entries' cards, nothing unexplained | `a settling world's chronicle feed shows its cards, one per entry` (explain_tests) | integration |

## What and why

Part of #629 (step 3 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/629#issuecomment-7611098715)). The single chronicle line at the bottom left becomes a feed of the last five events: pure functions `chronicle_feed()`, `feed_alpha()`, `event_card()`, `feed_time()` and `feed_layout()` in `presentation.h`, drawn by `draw_chronicle()` in `render()` with a local `kinetra::ui::Frame` and registered the same way in `explain_screen()`. Seven new cards in `labs/evo/README.md`, `cards.h` regenerated (124 cards); README and reference describe the feed.

## Release video

- **Title card** The chronicle: what the tribes did, as it happens.
- **Plain narration** Open world, seed of the release, UPS raised until the first camps: the feed at the bottom right fills, older lines fade, and a found craft lights up in the accent color.
- **Programmer narration** The feed is a pure function of the chronicle and the time; the fade reads the theme's motion, so calm mode keeps every line whole.

## Verification

On the first head d97d85c:

- `cmake --build --preset dev --target kinetra_evo_explain_tests kinetra_evo_tests kinetra_evo`; `ctest --preset dev-fast -R '(^kinetra_evo_explain:)|(^kinetra_evo)'`: 416/416 passed.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo|presentation'`: all Evo tests passed (the three other labs' presentation tests are not built in that target set).
- clang-format `--dry-run --Werror`, Clang `-fsyntax-only` with the strict warnings on `presentation.cpp` and `presentation_tests.cpp`; `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`, `make_cards.py --check`: pass.

On the later heads: 2ca36f9 (time column, brain test) ran the graphics build with `ctest --preset graphics -R 'kinetra_evo_presentation|kinetra_evo_graphics'` (38/38), the strict Clang syntax check, `tidy_changed.py` and the format check over all files; 4dbc34d (explain tests, decisions row) ran `kinetra_evo_explain_tests` for the new cases, `tidy_changed.py`, the format check and `check_docs.py`. CI covers the rest.

## Review notes

- `statistics_top()` does not count the feed: it lifts the hint strip and the legend at the left, and the feed sits at the right.
- `labs/evo/decisions.md` gets a row that supersedes #643's "no card per event word" for the chronicle.
- `chronicle_feed()` takes the events, not the world, so tests build a chronicle by hand; the tribe's name (`tribe_origin()`) is added at drawing.

For the next worker:
- `presentation.cpp`'s public functions live between anonymous namespaces; the draw helpers for `render()` go in the anonymous block right before it, the public ones before `explain_screen()`.
- The dev-fast Evo tests take about 8 minutes here; start them early.
- `make_cards.py` writes long card lines unwrapped, and CI's clang-format check covers `cards.h`: keep a card's `what` short enough, or CI fails on the generated file.

Sessions: [worker](https://claude.ai/code/session_01PNJvEotiNWjYrgbGdfWEER) · [manager](https://claude.ai/code/session_01PNJvEo8RrJ92Lj3fMsmmQJ)

Effort: 58.1k tokens written (≈ 89 pages) · 23.6M read · $7.51 at 2026-12 prices, 07:34 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEotiNWjYrgbGdfWEER","role":"worker","written":58105,"read":23613438,"usd":7.51,"at":"2026-12-11T07:34:56Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
