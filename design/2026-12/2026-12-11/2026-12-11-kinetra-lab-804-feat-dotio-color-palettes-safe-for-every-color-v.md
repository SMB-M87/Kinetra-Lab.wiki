# feat(dotio): color palettes safe for every color vision, and the capture filter (#501 L1)

*Pull request [SMB-M87/Kinetra-Lab#804](https://github.com/SMB-M87/Kinetra-Lab/pull/804), merged 2026-12-11 from `feat/501-palettes`.*

## Problem

Step L1 of the [plan of #501](https://github.com/SMB-M87/Kinetra-Lab/issues/501#issuecomment-7606749586). Dotio's enemy states clash: attack and kamikaze sit 0.047 apart for deutans (0.064 even with normal vision), pursue and recover merge for deutans. The check is Kinetra's `find_clash` (K1, threshold 0.07 in OKLab, normal, protan, deutan and tritan).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| D1 (the user, 2026-12-11) | Safe by default: one palette per set, no setting | Nobody has to find a setting; half the colors to keep |
| Dotio's state palette | Okabe-Ito's sky blue (wander), yellow (pursue), vermilion (attack), bluish green (recover), deep violet `{0.55, 0.2, 0.75}` (kamikaze); smallest pair 0.110 (vermilion/bluish green, deutan) | The plan's measured candidate; roles keep their temperature (attack warm, recover green) |
| D2 (the user, 2026-12-11): the second cue | **(b) palette plus a glyph per state**, in the floor's black: wave (wander), chevron (pursue), cross (attack), plus (recover), exclamation mark (kamikaze). The glyph follows the color shown: outside Debug Mode every enemy but a kamikaze shows ATTACK's cross | Picked from the mockups below; readable at any color vision without adding a ring around every enemy in a crowd |
| Glyph size and far zoom | Strokes 0.2 of the radius wide (at least 1.5 screen pixels), glyph within 0.45 of the radius; left out under 6 screen pixels of radius | Readable at Dotio's farthest play zoom (25 px per unit, 20 px radius); at Debug Mode's far zoom (2.5 px per unit) a body is 2 px and no glyph can be read |
| Player and HUD colors | Named values `player_color` and `hud_bar_colors` in `dotio/presentation/presentation.h`, checked too: the player stands among the enemies (min 0.092, protan, against kamikaze) | No color hard-coded in a draw call; every set that carries meaning is tested |

### Mockups for D2 (the pick: b)

Engine screenshots (`kinetra_capture <dir> dotio-enemy-states`), all five states on Dotio's black floor between wall strips, at Dotio's closest zoom.

**Normal vision**

![Dotio enemy states, normal vision](https://github.com/SMB-M87/Kinetra-Lab/blob/ff0ec884838065aca573cbd12f1fabedae52ef6f/docs/media/2026-12-11-dotio-enemy-states.png?raw=true)

**Deutan** (`kinetra_capture --color-vision deutan`)

![Dotio enemy states, deutan](https://github.com/SMB-M87/Kinetra-Lab/blob/ff0ec884838065aca573cbd12f1fabedae52ef6f/docs/media/2026-12-11-dotio-enemy-states-deutan.png?raw=true)

- (a) Palette alone: every pair passes the check (min 0.110), but under deutan attack (olive) and recover (grey-olive) are the closest pair.
- (b) Glyph inside: wave (wander), chevron (pursue), cross (attack), plus (recover), exclamation mark (kamikaze), in the floor's black. Readable at any color vision; small at Dotio's far zoom.
- (c) Outline: none (wander), dashed (pursue), solid (attack), dotted (recover), double (kamikaze), in the theme's text color. Reads at a distance, but adds a ring around every enemy in a crowd.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Dotio's enemy states pass for every vision | `kinetra_lab_palette_tests` | Targeted |
| Demo's motion colors pass (named set, already 0.152) | `kinetra_lab_palette_tests` | Targeted |
| The capture filter maps a known color, leaves normal vision and greys alone | `kinetra_capture_tests` | Targeted |
| Capture still renders | `kinetra_capture_smoke`, the mockup scene | Graphics |
| Each enemy shows its glyph, in Debug Mode its state's own, outside it ATTACK's cross; also at the farthest play zoom | `kinetra_dotio_graphics`: in Debug Mode an enemy's body shows its state's color and glyph | Graphics |
| Dotio's player against the states, and the HUD bars, pass | `kinetra_lab_palette_tests` | Targeted |

## What and why

Part of #501 (step L1).

- `dotio/ai/state.h`: the safe state palette and `state_color::all`.
- `demo/presentation/renderer.h`: Demo's motion colors as the named set `motion_color`; `renderer.cpp` reads it instead of literals.
- `labs/shared/tests/palette_tests.cpp`: one case per lab and set; a failure names the pair, the vision and the distance.
- `kinetra_capture --color-vision <protan|deutan|tritan>`: every picture passes through `kinetra::simulate` before it is saved (`simulate_vision` in `png.h`).
- `dotio-enemy-states`: the D2 mockup scene, rendered only by name; its pictures are in `docs/media` (dated).
- Dotio's README cards name the new colors.

- `StateGlyph` in `dotio/ai/state.h`, one per state in its traits; Dotio's renderer draws it inside each body (`draw_glyph`), in `state_color::floor`, the color the world is cleared to.
- Dotio's player and HUD bar colors become named values, tested with the states.

## Release video

- **Title card** Colors for everyone
- **Plain narration** Dotio's enemies change color with their mood. The new colors stay apart even for the one in twelve men who are color blind: here the same scene as a deutan sees it.
- **Programmer narration** `kinetra_capture --color-vision deutan` passes each frame through the Machado matrices; a unit test checks every palette in OKLab.
- Film: `dotio-debug` at seed 42, once normal and once with `--color-vision deutan`, side by side.

## Verification

Lab block, on the head:
- `verify_impact.py` targets: `cmake --build --preset dev` and `ctest --preset dev-fast -R '(^kinetra_capture:)|(^kinetra_lab:)|(^kinetra_lab_guide:)|(^kinetra_lab_palette:)|(^kinetra_demo_explain:)|(^kinetra_dotio(:|…)…'`: 247 passed.
- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics -R …` (guide, Demo, Dotio, capture smoke): 31 passed.
- clang-format `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: clean.
- `check_math.py --base origin/main`, `check_docs.py`, `check_copies.py --base origin/main`, `make_cards.py --check` for all four labs: clean.

## Review notes

- The mockup scene keeps its own glyph and ring drawing in `tools/capture` as the record of the choice; Dotio's glyph is drawn by Dotio itself (lines and a circle, no trigonometry, so no Kinetra helper).
- Not a set: Dotio's bolt `{1, 0.3, 0}` is close to vermilion (0.009, protan), but a bolt is a small dot that flies, told apart by size and motion; left as it is.
- The gallery screenshots of Dotio show the old colors until the release refreshes `docs/media` (`capture_media.sh`).
- `state_color` keeps its names, so the PATHS swatches and the debug views follow without changes.

For the next worker: `kinetra_capture --color-vision` is the quickest way to see a set through a deficiency; L2's heatmap can use it the same way.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkipyCMD9CRksCu6NK) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 76.0k tokens written (≈ 117 pages) · 38.0M read · $11.12 at 2026-12 prices, 08:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkipyCMD9CRksCu6NK","role":"worker","written":75954,"read":37967819,"usd":11.12,"at":"2026-12-11T08:45:24Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
