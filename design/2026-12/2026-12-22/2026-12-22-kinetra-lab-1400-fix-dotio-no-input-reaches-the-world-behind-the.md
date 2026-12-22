# fix(dotio): no input reaches the world behind the end screen

*Pull request [SMB-M87/Kinetra-Lab#1400](https://github.com/SMB-M87/Kinetra-Lab/pull/1400), merged 2026-12-22 from `fix/1384-map-end-screen`.*

## What and why

Closes #1384

On the end screen of a Dotio run, M opened the large map behind the end card. Now no input reaches the world behind the card, as in Evo: M, the movement keys, the wheel and a right click do nothing there. A large map that was open when the run ended closes when the end screen appears. The next run starts without it, and M opens it again.

**How.** `DotioSession::advance` keeps the frame's own input in `input` and gives the world an idle one while the end screen shows: `panels` for the settings and debug panels, `played` for the controls, the commands and the wheel. The inspector, the HUD and the small map are skipped behind the card. The `typing()` check is gone, because it has nothing left to do. The end card itself still gets the raw pointer through `ui_frame`, so its keys, its buttons and the seed field work as before. `idle_input` has the same form as Evo's, so that #1382 can share it later; nothing of #1382 is built here.

**The device of the controls.** The idle input alone would hide from the controls whether the player last used a finger or a key. So behind the card they take over the device that the card's own input gives (`guide_.device()`, the same value as `session.device()`). After a tap on PLAY AGAIN the first finger on the move stick moves the player, and after Space the touch sticks are put away.

**A wider effect than M.** With debug mode on, the wheel also zoomed the frozen world behind the card. That stops too. An inspector that was open when the run ended stays visible but takes no clicks while the card is up.

**The VIEW switch of #481.** An earlier version of this text said that there was no conflict with `integration/481-views`; that was wrong for that version, as the tester found. With 59c4404b, `labs/dotio/src/presentation/session.cpp` and `presentation_tests.cpp` do merge without a conflict (tried against 3adb1e98), and #481's `guide_.take_next_view_key(input)` still gets the real input. This pull request's diff on top of that commit passes all 160 cases of `kinetra_dotio_presentation_tests`, #481's TAB cases among them, and all 44 of `kinetra_dotio_explain_tests`.

## Verification

Risk level: Full (`verify_impact.py`, a presentation change).

Nine cases for #1384 in `kinetra_dotio_presentation_tests`.

- The first three **fail on the base's `session.cpp`** and pass with the change: M on the end screen opens nothing, also when held into the next run; a large map open at the end of the run closes, and the card's keys and buttons still work; the wheel, T and a movement key change neither the camera nor the player.
- The tester added five, listed in [the tester's comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1400#issuecomment-7961631591).
- One more covers the reverse of the tester's finding: Space on the card after a run by touch puts the touch sticks away. It and the tester's PLAY AGAIN case **fail on d0f473a5** and pass on 59c4404b.

Run locally on 59c4404b:

| Command | Result |
| --- | --- |
| `cmake --build --preset graphics`, `ctest --preset graphics -L graphics -j4` | 377 of 377 pass |
| `cmake --build --preset dev` | builds without warnings |
| `ctest --preset dev-fast -j4 -R '^kinetra_dotio\|^kinetra_capture:\|^kinetra_launcher\|^kinetra_smoke:dotio'`, which holds all 111 `dev` tests that `verify_impact.py` names | 520 of 520 pass |
| `kinetra_i4sim_pressure_tests`, run from `build-dev` | 21 of 21 pass |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` | clean |

The whole `dev-fast` preset ran on 00dccf9c, before the tester's findings, and not again: 2869 of 2890 passed. The other 21 were the `kinetra_i4sim_pressure` suite, which this change does not touch. The local build sets `CCACHE_BASEDIR`, which makes the source path that the suite finds its scenario files through relative, and `ctest` runs it from another folder. Run from `build-dev`, it passes.

## Review notes

### For the next worker

- **Merging with `integration/481-views`:** this change no longer conflicts there. TAB on the end screen needs `guide_.take_next_view_key(input)`, exactly as #481 has it: `input` is the real input. Do not pass `panels` or `played`; both are idle behind the card.
- That train does conflict with `integration/dotio-fixes` itself, in `external/Kinetra`, `labs/dotio/CMakeLists.txt`, `labs/dotio/tests/replay_studio_tests.cpp`, `labs/i4sim/CMakeLists.txt` and `launcher/tests/menu_tests.cpp`. Those come from the base, not from this pull request.
- New code in `advance` that acts on the world must read `played` or `panels`, or check `end_screen_`; `input` is not idle behind the card.
- The rule belongs with the end screen's keys, on the wiki page `dotio/Dotio-playing.md`; that page is not changed here.
- `end_screen_` is set in `follow_round_end`, which runs twice per frame; closing the map there catches both.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoLaLt446PrxhqiCF9) · [tester](https://claude.ai/code/session_01PNJvEore73eFmTYLwMEb2N) · [reviewer](https://claude.ai/code/session_01PNJvEpEQJB4AdWkZGB37xD) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoLaLt446PrxhqiCF9


---
_Generated by [Claude Code](https://claude.ai/code)_
