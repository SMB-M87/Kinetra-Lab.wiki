# fix(launcher): a lab started alone opens its own menu instead of closing

*Pull request [SMB-M87/Kinetra-Lab#778](https://github.com/SMB-M87/Kinetra-Lab/pull/778), merged 2026-12-11 from `fix/777-standalone-crash`.*

## Problem

Started on its own, every lab's executable closed its window as soon as the user opened its menu: SETTINGS, then SCENARIOS (Demo), DIFFICULTY (Dotio) or HABITATS (Evo), or LAUNCHER (or Escape, M) on i4sim's blueprint screen. Reproduced with the Linux build under Xvfb and with the v0.2.1 Windows zip under Wine: no fault, exit code 0, no message. Each `main.cpp` ran its session with `kinetra::run_session`, which has no menu and ends the run on any request ([cause in the issue](https://github.com/SMB-M87/Kinetra-Lab/issues/777#issuecomment-7606595601)). The cause is in Lab, so no Kinetra change.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a lab started alone does on those buttons | Its own pages, as in the launcher: `launcher::run_alone` runs `kinetra::run_launcher` with only the lab's registration and Lab's bindings. LAUNCHER leads to an application list with the lab as its only entry | The issue's first expectation ("the lab's own menu works as in the launcher"); a message that says "use the launcher" would still end the run |
| The first session | The executable builds it from its own command line, as before, and `launcher::alone()` hands it out on the first start; later starts use the registration's factory with the same seed | Every option of the executables (`--blueprint`, `--ups`, Evo's school, habitat and stored world, …) keeps working; no option moves into the launcher |
| One helper memory per run | The executable creates a `GuideMemory`, builds its first session with it and passes it in `Options::guide`, which the registrations of Demo, Dotio and i4sim use when set (null: one per lab, as the launcher has) | Otherwise a skipped tour or a gone hint came back after a start from the lab's own menu (review) |
| Evo alone | HABITATS selects the meadow whatever `--habitat` or a loaded world started; a habitat started there takes `--seed` | Mapping every command line of Evo onto the launcher's rows is more than this fix; written in `main.cpp` and the launcher README |
| Where the link to `kinetra_sessions` goes | One `foreach` in `launcher/CMakeLists.txt` | `labs/` is added before `launcher/`, so `kinetra_sessions` does not exist yet in the labs' CMake files; it also kept this pull request out of #775's files |
| Executable size | Each lab executable now links all four labs through `applications.cpp` (Linux Release: about 7.4 MB each, as `kinetra`) | Splitting `applications.cpp` per lab would let a lab pull only its own registration, but it touched #775's file. A follow-up if the zip's size matters: the Windows lab executables grow from 4–7.6 MB to about `kinetra.exe`'s 10.4 MB |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each lab started alone opens its menu without ending the run | `kinetra_graphics:each lab started alone opens its own menu instead of ending the program`: the lab's real first session, scripted to open SETTINGS and press its first button (i4sim: Escape on its blueprint screen), in `run_alone`; the lab asked for its menu, the run reaches its frame limit, and the window shows the launcher's title. Fails with `run_session` in `run_alone` (2 frames of 12, title "Demo") | graphics |
| The lab is the only entry, and the first start is the executable's own session | `kinetra_graphics:a lab started alone is the only entry of its menu, and starts fresh from it`; a null first session throws | graphics |
| A later start shares the executable's helper memory | `kinetra_graphics:every start of a lab started alone shares the executable's helper memory`: Demo alone on Terrain, then Gravity from its menu uses up the shared memory's tour. Fails when `applications()` ignores `options.guide` | graphics |
| The real executables | By hand under Xvfb with xdotool: Demo SCENARIOS → PLAY, BACK → LEARN/PLAY, LAUNCHER → DEMO alone, DEMO → LEARN → GRAVITY starts; Dotio DIFFICULTY → its page; i4sim LAUNCHER → I4SIM alone | manual |
| Nothing else changed | The smokes of all executables and every graphics suite of the four labs and the launcher | graphics |

## What and why

Closes #777

A lab's direct executable (`kinetra_demo`, `kinetra_dotio`, `kinetra_i4sim`, `kinetra_evo`) now runs in the launcher's loop with only itself registered (`launcher/include/launcher/alone.h`), so the settings panel's first button and i4sim's LAUNCHER open the lab's own pages instead of closing the window. The launcher README, `docs/launcher-overlays.md` (Navigation), `docs/architecture.md` and the agent guide's dependency table say so.

## Verification

- `cmake --build --preset dev` for `kinetra_demo kinetra_dotio kinetra_evo kinetra_i4sim kinetra`, and `ctest --preset dev` on the arguments checks of the five executables and Evo's generations: 108 passed.
- `cmake --build --preset graphics` for the four labs' presentation tests, their executables, `kinetra_runtime_tests` and `kinetra`; `ctest --preset graphics -L graphics` on the five areas' graphics suites and smokes: 100 passed. After merging `origin/main` (#775): the Dotio and launcher suites and all smokes again, 43 passed. After the review round (3dc671a0f0ffa6ba9144dafab89967f55e60e767): dev 122 passed (with `kinetra_menu` and `kinetra_verify_impact`), graphics 101 passed, tidy 7 runs clean, `tools/verify/tests` OK.
- clang-format 23.1.5 `--dry-run --Werror` on the changed `*.h` and `*.cpp`; `cmake --preset tidy` and `tools/tidy/tidy_changed.py --base origin/main`: 6 runs clean.
- `check_math.py`, Kinetra's `check_docs.py`, `check_copies.py` (it lists Kinetra's own docs of `run_session`, which still exists) and `check_test_input.py`: clean.

## Review notes

- Look at `launcher/src/alone.cpp`: the first session sits in a `shared_ptr<unique_ptr<Session>>` because `std::function` copies its target.
- i4sim alone: a start from its one-entry menu opens the bundled blueprints with the default settings, as the launcher's does, not the executable's `--blueprints` directory or `--ups`.
- Evo alone: a habitat picked from HABITATS sends its founders to school as in the launcher (about two seconds in Release).

**For the next worker**

- Wine in this container works only with a clean environment: `env -i HOME=$HOME PATH=/usr/bin:/bin DISPLAY=:99 WINEPREFIX=… wine ./x.exe`; with the session's environment it aborts with `free(): invalid pointer`. `apt-get install wine xdotool` both work; Xvfb is preinstalled.
- The release zip downloads through REST: `gh api -H 'Accept: application/octet-stream' repos/SMB-M87/Kinetra-Lab/releases/assets/<id>` (`gh release download` uses GraphQL and is refused).

Sessions: [worker](https://claude.ai/code/session_01PNJvEogtyVbCb7w36UTzcT) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 68.3k tokens written (≈ 105 pages) · 31.4M read · $9.29 at 2026-12 prices, 02:11 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEogtyVbCb7w36UTzcT","role":"worker","written":68301,"read":31368385,"usd":9.29,"at":"2026-12-11T02:11:15Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
