# feat(evo): PLAY and LAB, two views of the same world

*Pull request [SMB-M87/Kinetra-Lab#1259](https://github.com/SMB-M87/Kinetra-Lab/pull/1259), merged 2026-12-22 from `feat/1202-evo-lab-view`.*

## Problem

Evo had one screen for two uses. A follower of the world wants the world, the ladder and the hand; whoever wants to know why a creature does what it does had to open debug mode, a developer's menu, and read a brain panel of 32 inputs. The [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1202#issuecomment-7929630495) splits this into two views, PLAY and LAB, after [option A](https://claude.ai/artifact/QyFooiQhsheCepJ2bAb3uk#q1-a) of the sketches.

## Decisions

From the plan:

| Decision | Choice | Why |
| --- | --- | --- |
| State | `Application` holds the view (PLAY or LAB). The switch changes only that: not the time, the world, the camera, the chosen creature or the hand's charges | *Done when* of the issue |
| The switch's place | Desktop: the top row's middle, the ladder or the habitat's title right of it. Phone: right end of the first row, the ladder on a second row, in both views | The sketch. A window too narrow for chips of a readable width uses the phone's two rows |
| What LAB takes from debug mode | FIRE, DROUGHT and HUNTERS belong to LAB only; SENSES and GOALS are drawn in LAB or in debug mode. Debug mode keeps its menu, overlays and time keys | One rule for where a tool lives; the menu is for developers |
| Inspecting | In LAB a tap on a creature opens its panel; switching to LAB opens it for the creature already followed (a line's founder too); × closes it until the next tap and leaves the creature followed. In PLAY a tap only follows. The whole brain panel stays, in debug mode only | PLAY holds the world, the ladder and the hand |
| The panel | Desktop: right side, name, generation and energy, FOLLOW, RENAME, GOAL in words, SENSES as four bars, BRAIN AT WORK with the inputs in seven rows. Phone, and a window too low for it: the same behind the tabs SENSES, GOAL and BRAIN; on a phone as a sheet from the bottom | The sketch |
| The SEE row | SENSES, GOALS, TRAILS, FAMILY, DENSITY. Desktop: bottom left beside the hand, riding on the STATS sheet. Phone: a strip under the ladder that scrolls sideways | The hand moved after the sketch was drawn (#1229), and stays put when the view switches |
| Phone's hand in LAB | A second thumb column, FIRE, DROUGHT and HUNTERS left of FOOD, WOOD and STONE; both rise above an open sheet | [Sketch 3c](https://claude.ai/artifact/QyFooiQhsheCepJ2bAb3uk#q3c-lab) |
| No key for the switch | A button only | The picture shows no key |

Decided while building:

| Decision | Choice | Why |
| --- | --- | --- |
| Which layers start lit | SENSES and GOALS; so they also show when debug mode opens in PLAY | The sketch opens LAB with these two |
| PLAY's followed creature | Its ring and its name; its reach, goal and listeners wait for LAB or debug mode | A tap in PLAY only follows |
| LAB with debug mode on | The whole brain panel takes the place of LAB's panel, and stands a little lower where LAB's two-row hand would cover its buttons | Two panels on one creature say the same thing twice; #1229 keeps those buttons free |
| Two rows or one | By the window's width and the ladder's number of rungs, not by the device | No platform code: Linux, Windows and a phone count alike |
| STATS and the panel on a phone | STATS takes the room; a tap on a creature in LAB closes it and opens the panel | Only one sheet fits |
| FOLLOW and RENAME on a phone | Behind the GOAL tab | The sheet has no row left above the tabs |
| A phone in landscape | The panel lies between the thumb controls | A full-width sheet leaves the thumbs no room |
| TRAILS, FAMILY, DENSITY | The last 6 seconds; a creature's living parent and children; squares of the overlays' cells, light enough to see the bodies | Readable at the stored open world's density |
| Circles of the others | With a creature inspected, the other creatures' circles and goals are fainter | Its own were lost among them |
| Top-right lines and the frame-time graph | Under the rows that the window has | They lay on the switch |
| `--brain` recordings | Film LAB | The brain at work lives there |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Switching keeps the tick, the camera, the chosen creature and the charges, and the fingerprint equals a run that never switched | `kinetra_evo`, `kinetra_evo_explain` (mouse and finger, five window sizes) | Targeted |
| A tap in LAB opens the panel, × closes it, a tap in PLAY opens none; the tabs switch | `kinetra_evo_explain`, by mouse and by finger | Targeted |
| Each SEE button toggles its layer; the strip scrolls at 390 and 360 px and pans nothing | `kinetra_evo_explain` | Targeted |
| Nothing overlaps and nothing is without a card at 1280×800, 640×480, 390×844, 360×640 and 844×390, STATS and FRAME TIMES open and closed | `kinetra_evo_explain`, with the exceptions in *Review notes* | Targeted |
| Six tools in LAB, three in PLAY, in debug mode too; the phone's second column | `kinetra_evo`, `kinetra_evo_explain` | Targeted |
| Each layer changes pixels, the panel and the sheet are drawn | `kinetra_evo_graphics` | Full |

## What and why

Closes #1202

A step of epic #1198, after #1251. The top row gets PLAY and LAB. LAB adds a panel that says in words and bars what a creature wants, senses and thinks, five layers over the world, and the three strong tools; PLAY loses the brain panel and keeps the world, the ladder and the hand.

- `Application` holds the view, the five layers and whether the panel is open. `inspection.h` says a creature's goal in words, its senses as bars and its brain grouped in seven rows, without a window; `overlays.h` counts density, links families and remembers walks.
- `lab_view.h` lays out, draws, presses and explains the switch, the SEE row and the panel. `HandControls` holds the phone's two thumb columns; a sheet lifts them by handing them a lower window. `placed_hand()` stays the one rule for the desktop's hand and now also counts the rows and the SEE row.
- While a name is typed, a press beside its field cancels it and does nothing else, by mouse and by finger; before, a phone could not leave the draft.
- Tests that asserted the old rule (six tools or the brain panel through debug mode or a click) now ask for the new one, in LAB or in debug mode; none was removed.

## Release video

- **Title card** PLAY and LAB
- **Plain narration** Follow Yara in PLAY, then press LAB: the same moment, now with what she smells, where she is going and which part of her brain is at work. Film ONE LINE with seed 1 at 1280x800 once the first child is born: press LAB, turn on TRAILS and FAMILY, open the panel of the child, press PLAY again.
- **Programmer narration** The switch is one value beside the world. A test runs two worlds side by side, one that switches every seventh frame and one that never does, and compares their fingerprints at each of them.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_record_tests kinetra_evo kinetra_evo_explain_tests` and `ctest --preset dev-fast -j2 -R '^kinetra_evo'`: 630 of 630 passed. The cases labelled `soak` or `slow` did not run here.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests` and `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:)'`: 87 of 87 passed.
- `ctest --preset dev -j2 -R '^kinetra_launcher:'`: 32 of 32 passed.
- clang-format 23.1.5 `--dry-run --Werror` and `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_logic_io.py`, `check_copies.py`, `check_comments.py` (all `--base origin/main`), `check_docs.py`, `make_cards.py --check`: passed.
- Looked at frames of ONE LINE and OPEN WORLD in both views at 1280x800, 640x480, 390x844, 360x640 and 844x390, with each tab, all layers and STATS open, beside the sketch. Fixed from them: circles that hid the inspected one, a hint the world was drawn through, density too strong over the bodies, tool names cut in the thumb buttons. After the merge of main only LAB at 1280x800 and 390x844 was looked at again.
- Not run: Windows, and a real phone; the touch cases run through synthetic fingers.

After the review's fixes (73971c35..2b838070):

- `ctest --preset dev -j2 -R '^kinetra_capture|^kinetra_launcher:|^kinetra_evo'`: 724 of 724 passed, the slow cases among them.
- `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:)|^kinetra_capture'`: 149 of 149 passed. `kinetra_capture_smoke` now also runs the scene `evo-explain-brain`. The recording case changed once more after this run and passed again on its own.
- `./build-graphics/kinetra_capture <directory> evo-explain-brain`: wrote the picture, with the whole brain panel and its card on it.
- `./build-graphics/kinetra_capture --tour /dev/null --transcript <file> evo`: 7612 frames, 126 s, every check on the brain panel passed; looked at two frames.
- clang-format, `tidy_changed.py --base origin/main` (21 runs), `check_math.py`, `check_comments.py`, `check_copies.py`, `check_logic_io.py`, `check_docs.py`, `make_cards.py --check`: clean.
- Each new check failed once without its fix: the name draft, the energy, the graph under the clock, the recording, the family links and the food bar.

## Review notes

Two overlaps with STATS open remain, both named in the overlap test. On a phone in PLAY the sheet covers the thumb buttons, as #1200 decided; in LAB they rise. In the smallest window, 640 × 480, the open world's map lies over the sheet's top, as before, and LAB's six tools reach over it too.

FRAME TIMES starts under the night clock everywhere. On a phone and in a window of 600 px high or lower it has no free place and lies over the map, the hand or LAB's panel; the overlap test names that too. At 1120 × 700 with STATS open, the open world's map still lies over the sheet and, in LAB, over the SEE row; no test runs that size.

The [tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1259#issuecomment-7931987018) added 13 tests and found two defects with a failing test, both fixed: ROCKS did not count the world's border, and a finger held on DROUGHT panned the camera after PLAY was pressed. STATS over the open world's map at 800 × 600 and 1000 × 500 is older than this pull request, by reading the code of both.

In debug mode with the overlays on, three meetings remain, all in the developer's menu:

- With STATS open in the open world the SEE row lies over part of the overlays' legend at 1280 × 800, and over its title at 1366 × 768. The legend keeps its title and a row by its height, as in #1251.
- With STATS open and the map unfolded the legend has less room than a title and a row at 1024 × 768 in LAB, and at 1280 × 720 and in lower windows in both views.
- The whole brain panel covers most of the sheet's ✕ at 1280 × 800; the STATS button closes the sheet.

### For the next worker

- `chrome_bottom()` is where the rows at the top end; anything placed under them starts there, not at the toolbar's height.
- `thumb_floor()` is the height the phone's thumb controls get. A new sheet in LAB, such as the sliders of #1203, belongs in it.
- A test name with a semicolon is split in two by ctest and fails there, while the test program itself passes.

### Questions for the version

- Does the switch get a key?
- SENSES and GOALS start lit, so debug mode in PLAY shows them at once. Keep that?
- FOLLOW and RENAME stand behind the GOAL tab on a phone. Is that where you look for them?
- FAMILY links living parents and children. Do you want the whole line back to its founder?
- FOOD is the lowest thumb button, as before; the sketch has it on top. Which one?
- Should PLAY's thumb buttons also rise above STATS on a phone, as LAB's do?

Sessions: [worker](https://claude.ai/code/session_01PNJvEkpQLUdTTMUvyyZXFh) · [tester](https://claude.ai/code/session_01PNJvEnTqsr1QcagGJigdzF) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)
Effort: 455.5k tokens written (≈ 701 pages) · 83.1M read · $47.92 at 2026-12 prices, 03:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpFexaf4jpHrFb4Na1","role":"manager","written":455460,"read":83125082,"usd":47.91809128,"model":"opus","at":"2026-12-22T03:18:00Z"} -->

https://claude.ai/code/session_01PNJvEkpQLUdTTMUvyyZXFh

---
_Generated by [Claude Code](https://claude.ai/code)_
