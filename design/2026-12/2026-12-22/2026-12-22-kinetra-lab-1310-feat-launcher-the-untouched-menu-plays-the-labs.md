# feat(launcher): the untouched menu plays the labs by itself

*Pull request [SMB-M87/Kinetra-Lab#1310](https://github.com/SMB-M87/Kinetra-Lab/pull/1310), merged 2026-12-22 from `ext/497-attract-mode`.*

## What and why

Closes #497

Whoever opens the link of the web build, or passes a screen at a meeting, now sees the labs play by themselves: after a minute without input in the launcher's menu, Demo, Dotio, i4sim and Evo play in turn, 20 seconds each, until any key, click or tap returns to the menu.

- `launcher/attract.h`: one scene for each of these four labs for `AttractMode`, the engine part in https://github.com/SMB-M87/Kinetra/pull/688, which has merged. Only `kinetra` sets them; a lab started alone has none.
- `dotio/presentation/scripted_player.h`: the player that plays Dotio, moved from the capture tool to Dotio, where the captures and the launcher both use it. `ScriptedPlayer` walks and fires by time instead of by frame.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Demo's scene | CIRCLE | Repeats without input and fits a narrow window |
| Dotio's scene | MEDIUM with `AfterDeath::restart` | A death starts the next round at once; no end screen waits for a key |
| i4sim's scene | `h-crossing` | It repeats within the 20 seconds and explains itself in one line; on the factory floor `1680x960+` most movers stand still |
| Evo's scene | OPEN WORLD, through the launcher's own start | The liveliest card, and it still starts fast: 15 ms, against under 1 ms for ONE LINE and RIVER after the first start (dev build, 2 starts each) |
| Reversi | No scene, and a test names it as the one exception | Its only opponent answers a person's moves, so the board would stand still; a scene fits once two opponents can play each other |
| Silent, and nothing saved | Every scene runs on the lab's preview memory | The menu's previews already work this way |
| How the player fires | It holds the button without a click | In a test over the whole window, map and bars included, every point fires and nothing under it is pressed |
| The captures | The same rhythm of walking and firing as before | Their pictures should not change by this |

## Release video

- **Title card:** The launcher plays by itself
- **Plain narration:** Leave the menu alone for a minute and the labs start to play. Press any key and you are back.
- **Programmer narration:** Each scene is a normal session on a memory that saves nothing, and Dotio is played by the same scripted player that records our clips.
- **What to film:** the untouched menu, then a few seconds of each scene with its caption bar, then a key press back to the menu; `kinetra --seed 42`.

## Verification

Risk level: Full (`verify_impact.py`)

On the final head `463e3340`: CI is green on Linux, Windows and the web, and locally the menu, launcher, scripted player and capture suites passed, 202 of 202; looked at all four scenes at 9 seconds, at 1280x720 and 390x844.

The whole block before that, on `6ed85ce9`, with `main` merged in up to https://github.com/SMB-M87/Kinetra-Lab/pull/1314 and the engine at Kinetra's `main`, `bb34ae5f`:

- `python3 tools/verify/verify_impact.py --run`: exit 0; Lab 580 of 580 and Kinetra 1073 of 1073 tests passed
- `ctest --preset graphics -R 'kinetra_graphics|kinetra_smoke:|kinetra_dotio_graphics|^kinetra_capture_flash:|kinetra_capture_smoke|kinetra_capture_launcher_cards'`: 141 of 141 passed
- `tidy_changed.py --base origin/main`: clean, after two findings it made were fixed
- `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_test_input.py` and clang-format: clean
- The `asan` preset on `6edce261`, before the tester's cases: 266 of 266 menu, Dotio and capture tests passed
- Looked at the scenes: at 1280x720 all four at 9 seconds, and Evo, whose view https://github.com/SMB-M87/Kinetra-Lab/pull/1259 changed, also at 4, 14 and 19; at 390x844 Evo at 4 and 14. Before that, on `f1a65e92`, all four at both sizes, Dotio at 4, 9, 14 and 19 seconds. The HUD is readable and the caption fits

## Review notes

- Dotio's effects from https://github.com/SMB-M87/Kinetra-Lab/pull/1261 play in its scene too, the red flash of a touch among them. A scene shares the visitor's CALM MODE, so calm keeps the steady forms.
- `start_evo` left its anonymous namespace so that the attract scene can use it; `labs/evo` is untouched.
- Found on the way: https://github.com/SMB-M87/Kinetra-Lab/issues/1292, a showcase's description that runs off a narrow window in i4sim. It shows in this scene at 390 wide.
- `external/Kinetra` records the merge of https://github.com/SMB-M87/Kinetra/pull/688 on Kinetra's `main`; its content is the same as the branch commit tested before it.

### For the next worker

- The `graphics` preset does not turn warnings into errors, CI's `ci` preset does: a warning in a graphics test shows only there.
- `verify_impact.py` can run a suite it did not build: https://github.com/SMB-M87/Kinetra-Lab/issues/1321.
- For the writer: `tools/Tools-capture-change.md` (`dotio_player.cpp`) and `tools/Tools-capture-scenes.md` (`dotio_aim`) on the `wiki` branch still name the old player.
- A new lab in the launcher fails the attract tests until it has a scene or is named as an exception. Reversi can get one when two of its opponents can play each other (https://github.com/SMB-M87/Kinetra-Lab/issues/1302).
- Evo's `preview` factory gives nothing on purpose (its cards keep their stills), so a scene of Evo needs `start_evo`.
- A picture of a scene needs a program next to `i4sim-blueprints`; without that folder i4sim's scene is passed over in silence.

Sessions: [worker](https://claude.ai/code/session_01X7aQDC2sx95uye1pdohmzh) · [tester](https://claude.ai/code/session_01X7aQDCAVb7Y9JqmrescqdL) · [reviewer](https://claude.ai/code/session_01X7aQDCCNT6zC6iHE9XN3Sy) · [orchestrator](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 152.8k tokens written (≈ 235 pages) · 58.0M read · $21.78 at 2026-12 prices, 07:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDC2sx95uye1pdohmzh","role":"worker","written":152813,"read":57993735,"usd":21.78,"model":"opus","at":"2026-12-22T07:18:49Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
