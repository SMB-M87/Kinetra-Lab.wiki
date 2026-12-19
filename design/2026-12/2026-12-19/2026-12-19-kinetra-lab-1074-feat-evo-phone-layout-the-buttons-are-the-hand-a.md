# feat(evo): phone layout: the buttons are the hand, a half-width map, statistics on a folding panel

*Pull request [SMB-M87/Kinetra-Lab#1074](https://github.com/SMB-M87/Kinetra-Lab/pull/1074), merged 2026-12-19 from `feat/1057-evo-phone-layout`.*

## Problem

On a phone (#1057, from the user's Android test) Evo's overlays read as blurry, overlap and run off the screen. In portrait, the statistics shrink to about 3 px between the stick and the tool names, the map covers about a third of the meadow, the HAND toolbar runs off the screen after tool 4, and OPEN WORLD is cut off. The blur is **not** a missing devicePixelRatio: I measured the canvas on the web build (Playwright, ratios 1, 2.625, 2.75, 3 and 4.5, also after a rotation) and its buffer is always the CSS size times the ratio. What reads as "vaag" is the tiny statistics text and the text drawn without a backdrop ([plan and measurement](https://github.com/SMB-M87/Kinetra-Lab/issues/1057#issuecomment-7856266183)). So there is no Kinetra change.

## Decisions

Seen by the user: https://github.com/SMB-M87/Kinetra-Lab/issues/1057#issuecomment-7856266183 on 2026-12-19 (sketches A, B, C; the form's answers relayed by the orchestrator).

| Decision | Choice | Why |
| --- | --- | --- |
| Top row under touch | 1b: the HAND row hides while the touch controls show; the 1 to 5 buttons with their names are the hand; the picked one gets a ring in its tool's color and a tool the world does not offer gets a dimmed name; the title (or ONE LINE's ladder) moves next to `?` | The user's choice ("Knoppenkolom is de hand"). The column already picks the tool, and the row can't fit at 390 wide |
| Map on a phone | 2a: open, at most half the window's width (`map_scale()`: `DebugMenu::scale` capped so that the panel ends at the middle) | The user's choice. At 390 the panel goes from 278 to 185 wide. At 844x390 and on a desktop it is unchanged |
| Statistics on a phone | 3b: a Statistics panel with a backdrop and a `+`/`-` fold, starting folded to time and generations. It sits between the stick and the tool names when the gap is at least 300 px wide (landscape), across the width above the controls where time and generations fit there (portrait), and otherwise between the controls (a short screen), where a part wider than the panel wraps at its words. Its top stays below the top row and below the open map. On a small phone, where the open panel shows more lines with the map's room, the map folds to its title row and the map's `+` folds the statistics again. Where the lines don't fit, whole lines drop, from the last, never time and generations. Lines wrap at their double spaces instead of shrinking below scale 1 (`statistics_smallest_scale`), at most 1.5 as before | The user's choice for now. The user wants the statistics redrawn later in another form ("niet meer zo in tekst als rij meuk"), which the orchestrator files as its own issue, so this stays simple: a panel and text, no new drawing |
| With a mouse or keys | Nothing changes: the HAND row, the bottom-left statistics, census, graph and chronicle are as before | The issue is about the phone |
| Explain cards | Two new cards, `evo.hud.statistics` and `evo.hud.statistics_fold`. The map's fold card no longer says the map "takes a third of the meadow" | Everything drawn has a card |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| At 390x844 and 844x390 under touch: no HAND row, and the title inside the window right of `?` | explain_tests: "on a phone the top row holds SETTINGS, ? and the title…" | unit |
| Map at most half the width | Same test, `map_layout` | unit |
| Statistics panel apart from the stick, buttons, names, NEXT GROUP and the map, folded and open. Its rows are at least the smallest scale and sit inside the panel. Folded shows no CAMPS line, `+` opens it, `-` folds it again | Same test, through explain entries and taps on the fold | unit |
| A tap where the hidden HAND row was picks no tool | Same test | unit |
| On a small phone the open statistics fold the map to its title row, and the map's `+` gives the room back | explain_tests "on a small phone the open statistics fold the map…" (320x568, 390x844) | unit |
| The panel takes no pointer path from another control: the overlays' legend (ends above the panel and G, at 320x480 and 844x390), a brain panel over the fold, a second finger beside a held tool | explain_tests "on a phone the Statistics panel takes no pointer path…" | unit |
| A short screen (9 sizes from 320x380 to 480x320), folded and open: the panel below the top row and the map, every row inside the panel, lines whole from their label, time and generations always, and at least one size where a line drops | Same test, short-screen subcase; each check was seen to fail with its fix reverted | unit |
| Common phone sizes, a hold or tap on the panel's body, statistics off, the ladder, the map's size | The tester's explain_tests cases | unit |
| The panel replaces the shrinking lines on a real 844x390 window | presentation_tests "…touch controls…", updated to `statistics_band` | graphics |
| Existing phone gestures keep working with the panel in the middle of portrait | explain_tests #1053 cases: their meadow point and creature search now avoid every on-screen element | unit |
| Sharp and apart on a phone | Web build in Playwright touch emulation at ratio 3, looked at: portrait [folded](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/built-390x844-folded.png), [open](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/built-390x844-open.png); landscape [folded](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/built-844x390-folded.png), [open](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/built-844x390-open.png). Before: [portrait](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/now-portrait.png), [landscape](https://github.com/SMB-M87/Kinetra-Lab/blob/sketch/1057-evo-phone-layout/sketches/1057/now-landscape.png) | manual |

## What and why

Closes #1057

Evo's phone layout, in portrait and in landscape. While the touch controls show, the button column is the hand and the HAND row hides. The open world's map stays within half the width. The statistics sit on a folding panel with a backdrop and never shrink below a readable size. The user's phone test is the real proof; emulation in Chromium is the evidence here.

## Release video

- **Title card** Evo on a phone
- **Plain narration** On a phone, Evo now fits the screen. The buttons on the right are your hand, the map takes half the width, and the statistics sit on their own panel that you open with plus.
- **Programmer narration** Under touch the HAND row hides and `draw_tool_column` rings the picked tool. `map_scale` caps the map at half the width. `statistics_band` places a panel between the corners' controls or above them, and wraps the lines instead of shrinking them below scale 1.

Film: the web page in a phone viewport (390x844, then rotated), `--habitat open-world`. Tap the meadow to show the controls, pick 2 FIRE in the column, open and fold the Statistics panel.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests`; `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 533/533 passed on 147854c8
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests`; `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))'`: 53/53 passed
- clang-format `--dry-run --Werror` on the changed files; `tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean
- `check_math.py --base origin/main`: nothing new; `check_comments.py --root . --base origin/main`: clean; `check_docs.py`: all links resolve
- `make_cards.py` regenerated `labs/evo/src/cards.h` (158 cards)
- Web build (`web` preset, emsdk 7.0.3) screenshots, linked above

## Review notes

- The sketches and screenshots are on the branch `sketch/1057-evo-phone-layout`, which is not for merging. I can delete it after the merge.
- The overlays' legend (debug only) ends above G under touch, so in landscape it has about 2 px left below the open map (844x390), and none at 480x320. Round 3's review flags it for after the merge: a minimum height, or folding the map while the legend shows.
- On a screen where time and generations fit neither above nor between the controls, the panel can still rise over the map's title row. None of the tested sizes reaches it; it is a floor case for the statistics' redesign.
- `statistics_place()` no longer takes the controls: under touch the panel (`statistics_band()`) takes its place.

### For the next worker

- The web build needs `EMCC_LOCAL_PORTS=sdl2=<a clone of libsdl-org/SDL at release-2.32.10>` in this container, because the proxy refuses the SDL zip download (`git clone` from github.com works).
- In portrait the panel sits in the middle of the meadow (about y 410–500 folded). Phone tests that hold or tap at a fixed point must avoid it: see how the #1053 cases now pick their points.
- The statistics' redesign is the user's own follow-up; `statistics_band()` is the one place to replace.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm5rG3BoJCdUN2VBDU) · [tester](https://claude.ai/code/session_01PNJvEpTPtU7YnUTq9SXSS7) · [reviewer](https://claude.ai/code/session_01PNJvEpTCysNvGAspN67VKa) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX), [then](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: 194.1k tokens written (≈ 299 pages) · 66.3M read · $22.86 at 2026-12 prices, 11:47 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm5rG3BoJCdUN2VBDU","role":"worker","written":194053,"read":66316894,"usd":22.86,"model":"opus","at":"2026-12-19T11:47:06Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
