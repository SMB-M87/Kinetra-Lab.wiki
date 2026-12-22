# feat(evo): move the desktop hand to the bottom right, riding on the STATS sheet

*Pull request [SMB-M87/Kinetra-Lab#1251](https://github.com/SMB-M87/Kinetra-Lab/pull/1251), merged 2026-12-22 from `feat/1229-desktop-hand-bottom-right`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Place | Bottom right of the window; while the STATS sheet is open, on its top edge | The picture the user chose ([seen on 2026-12-21](https://claude.ai/artifact/QyFooiQhsheCepJ2bAb3uk#q3b-move)) |
| Cells | 84 × 54, the digit and the name over three dots, a refill bar at the bottom, on a panel; no `HAND` label. The picked tool keeps its own colour as fill, as built in #1217 | The picture's sizes and content; the issue moves the hand, and the fill tells which tool is held at a glance |
| Debug mode, until LAB (#1202) | The same row with 4 FIRE, 5 DROUGHT and 6 HUNTERS after the three; two rows where six do not fit | One layout, which LAB can reuse |
| A chosen creature's brain panel (with a mind's attention panel under it), the map | The hand moves left of the panels only where they would overlap, and never lies on the map | In the smallest window (640 × 480) with the sheet open they met, and the map took the hand's clicks |
| The overlays' legend (debug mode) | The legend ends above the hand while its title and one row fit there; else it keeps its own height, and the hand lies on top and takes the click | A tool that is drawn must pick, and a title must stay readable |
| The top row | The ladder and the habitat's title may start right after STATS | The hand no longer takes that room |

## What and why

Closes #1229

A step of epic #1198 that corrects #1201 (#1217). The desktop's hand sat on the top row beside STATS; it now sits bottom right, where a phone holds it too, and rides on the STATS sheet. `HandToolbar` is now a value placed in a room (`hand_toolbar()` in `hand.h`, `placed_hand()` in the presentation) instead of fixed positions. The phone is unchanged.

One case remains where the hand covers a few pixels of the brain panel's top, because the window has no free place for it: the open world in debug mode with STATS open and a creature chosen, at 640 × 480, 720 × 480 and 800 × 600. The panel's buttons stay free, which a test holds.

## Release video

- **Title card** The hand, bottom right
- **Plain narration** Your hand of food, wood and stone now sits at the bottom right, on a desktop as on a phone. Film OPEN WORLD at its stored start, 1280x800: use FOOD, open STATS and see the hand ride up on the sheet, then close it.
- **Programmer narration** The toolbar is a value placed in the room that the sheet, the map and the brain panel leave, so drawing, clicks and explain cards share one layout.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`: evo presentation, launcher rows)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_record_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -R '^kinetra_evo'`: all 596 cases passed; after the last two changes the explain cases ran again, 65 of 65.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` and `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:)'`: 85 passed.
- clang-format 23.1.5 `--dry-run --Werror` and `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py` (all `--base origin/main`), `make_cards.py --check`: passed.
- Looked at frames at 1280x800 and 640x480 with STATS closed and open, against the picture: the place and the content match.

## Review notes

The [tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1251#issuecomment-7930122586) added 7 cases and found 2 defects with a failing test (the attention panel, dead cells under the legend) and a sentence to correct here; all three are done. The [reviewer](https://github.com/SMB-M87/Kinetra-Lab/pull/1251#pullrequestreview-6450682397) found 2 more, the legend squeezed to 8 px and the sheet's close button under the hand; both are fixed, and so is a read of a closed sheet's button in a window lower than the hand; each has a case that failed before.

### For the next worker

`placed_hand()` is the one source of the hand's place. A panel added along the bottom or the side must be one of its obstacles.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkpQLUdTTMUvyyZXFh) · [tester](https://claude.ai/code/session_01PNJvEkv3QU7hD6yRpCtYfR) · [reviewer](https://claude.ai/code/session_01PNJvEntZAsyYuvX2NNSpS3) · [orchestrator](https://claude.ai/code/session_01PNJvEmccSdceo7p7Y5CWXV)
Effort: 448.3k tokens written (≈ 690 pages) · 75.7M read · $39.91 at 2026-12 prices, 00:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkpQLUdTTMUvyyZXFh","role":"manager","written":448321,"read":75710466,"usd":39.91,"model":"opus","at":"2026-12-22T00:59:40Z"} -->

https://claude.ai/code/session_01PNJvEkpQLUdTTMUvyyZXFh

---
_Generated by [Claude Code](https://claude.ai/code)_
