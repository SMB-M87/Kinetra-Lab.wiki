# feat(i4sim): the start screen uses the engine's panel, long names and pixel canvas

*Pull request [SMB-M87/Kinetra-Lab#1612](https://github.com/SMB-M87/Kinetra-Lab/pull/1612), merged 2026-12-23 from `feat/492-start-screen-lab`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Edges in a floor's picture | Kinetra's `ui::snapped`, at least one pixel | Lab rounded down with a rule of its own, and `check_math.py` keeps rounding in the engine |
| A long name in the editor | Shrinks to the size of the note beside it, then ends in dots | A name that fits a little smaller stays whole; nothing gets smaller than the smallest text beside it |
| A save after a rename that landed unchecked, when the old name is taken by now | The floor keeps the name that landed | The review named only the rename back; a save from the editor gave two floors one name in the same way |
| An error while the panel is open | The panel stays visible under it | The engine draws an error over the panel, so hiding the panel is no longer needed |

## What and why

i4sim's start screen now uses the three parts that Kinetra got for it in SMB-M87/Kinetra#888. This is the Lab half of step 2d of the plan in #1472, from points 3, 5 and 6 of the review of #1548 and its last nit.

- **F9 works with a floor's panel open.** The GIF note shows over the panel, and the panel is in the GIF. Before, the panel took the only place where the launcher can draw its note.
- **A long name ends in dots inside its card**, also on the card that grows when you point at it. In the editor the name does the same beside a long save note.
- **A floor's picture is drawn on Kinetra's `PixelCanvas`**; Lab's own `Canvas` is gone.
- **Two floors no longer get one name** after a rename that was written while its check failed.
- **Pointer:** `external/Kinetra` is at c6b0399e, Kinetra's `main` with SMB-M87/Kinetra#888. It also brings a faster distance field (SMB-M87/Kinetra#873), and SMB-M87/Kinetra#870 (network), SMB-M87/Kinetra#880 (lit scenes, which Skatepark draws with) and SMB-M87/Kinetra#886. No golden test or fingerprint moved.

**What differs in the pictures**, compared pixel by pixel for the 11 shipped floors and scenes and NEW FLOOR: an edge can lie one pixel further, because the engine rounds to the nearest pixel, and a color channel can be one step of 255 higher. By eye they are the same.

Part of #492

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/i4sim-blueprint-editor`)

On 9554d157, with the train at 18ce9fdd merged in, before the tester and the review:

| Check | Result |
| --- | --- |
| `ctest --preset dev`: i4sim, bench, launcher, menu and the impact table, slow and soak tests included | 1008 of 1008 passed |
| `kinetra_i4sim_pressure_tests`, run from `build-dev` | 21 of 21 passed |
| `ctest --preset graphics -L graphics`: i4sim, launcher and the smoke runs | 199 of 199 passed |
| `tidy_changed.py`, `clang-format`, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py` | Passed |
| `make_cards.py --check` for the six labs, `check_test_input.py` with CI's folders | Passed |

On 84e8edc5, before that merge, because the pointer moves:

| Check | Result |
| --- | --- |
| `ctest --preset dev` with the rows the impact table names (capture, control, record, Dotio's agent, i4sim, bench) | 1125 of 1125 passed |
| `ctest --preset dev-quick`, every other lab | 2558 of 2558 passed |
| `ctest --preset graphics -L graphics`, every lab | 559 of 559 passed |

- **The new tests fail on the old code**, tried for the panel with F9, the name on both cards, the name in the editor and the two equal names.
- **Looked at:** the start screen, the grown card and the panel at 1280 × 720 and 390 × 844, and the editor's name line.
- **Pressure tests:** through `ctest` these 21 fail in a build with `CCACHE_BASEDIR`, on a relative `__FILE__`; run directly they pass.

Not run: Windows and the web build. This pull request goes into a train, so its CI is light and builds nothing; the train's pull request into `main` does. Kinetra's own suites were not run here; Kinetra's CI is green on c6b0399e.

## Review notes

- `rename` no longer skips the check for a taken name when the name stays the same. A change of only the case is still allowed, because the floor's own entry is left out. It is now refused when an unsaved floor of yours has that name.

### For the next worker

- `Pen::name` draws a name that ends in dots; `Pen::text` only shrinks. `ends_in_dots` in `floor_editor_view_tests.cpp` checks it.
- What the start screen draws over the menu goes in the function that `BlueprintScreen::draw` gives to `LaunchMenu::draw`, never in `draw_over`: that belongs to the launcher.
- **Open, in Kinetra:** on the phone the page arrow lies over the grown card of the right column and hides the end of its name. It is older than this change and belongs to SMB-M87/Kinetra#893. The floor's panel shows the whole name.

**After the tester** (900a2160, 10 tests, 1 finding): 9b5f8020 keeps a piece on a very large floor's last column or row inside the picture. On it `^kinetra_i4sim_graphics:` passes, 127 of 127, on Linux, and clang-tidy on the changed file is clean. **After the review:** 2a331cf9 lets a floor that cannot be drawn keep its card without a picture; all 170 cases of `kinetra_i4sim_explain_tests` pass on it, on Linux. The builds of this head on Linux, Windows and the web run in the CI of #1613.

Sessions: [manager 4](https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x), this step by its subagent · [manager 5](https://claude.ai/code/session_01PNJvEkcQX2bL5bVd9xrzAB) · [tester](https://claude.ai/code/session_01PNJvEpVGG2qnkTAnNCpK5n) · [reviewer](https://claude.ai/code/session_01PNJvEn3KzKeySd5bBtRSYh) · [orchestrator](https://claude.ai/code/session_01PNJvEmLWpXSYkVM29jGMWY)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
