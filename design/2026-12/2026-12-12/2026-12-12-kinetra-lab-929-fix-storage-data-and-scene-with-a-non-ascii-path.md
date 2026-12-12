# fix(storage): --data and --scene with a non-ASCII path on Windows

*Pull request [SMB-M87/Kinetra-Lab#929](https://github.com/SMB-M87/Kinetra-Lab/pull/929), merged 2026-12-12 from `fix/925-windows-argv-non-ascii`.*

## What and why

Closes #925

On Windows `--data` and `--scene` failed with a path outside ASCII, such as `--data C:\Users\Zoë Ζωή 東京\data`: the arguments came from the narrow `argv`, which Windows fills in the active code page, where a letter outside it is `?`. #924 fixed the same fault for the data folder from `APPDATA`; this does it for the command line, in one shared place.

- **`kinetra_lab::utf8_arguments(argc, argv)`** (`storage.h`): the command line in UTF-8. On Windows it reads `GetCommandLineW()` and splits it with `CommandLineToArgvW`; elsewhere `argv` is UTF-8 already and is kept as given. Every `main` (launcher, demo, dotio, evo, i4sim) reads its options from it.
- **`kinetra_lab::utf8_path(text)`**, made public (it was #924's file-local helper): every path from the command line is opened through it, so the UTF-8 bytes are not read as the code page. That is `--data` (in `run_store`) and `--scene` in the launcher, `kinetra_demo` and `kinetra_dotio`, and also the file and folder options of `kinetra_evo` (`--load`, `--save`, `--observe`, `--record`, `--save-world`, `--load-world`, `--hold-school`, `--hold-hunter`, `--code FILE`) and `kinetra_i4sim` (`--blueprint`, `--blueprints`, `--output`). These had to change as well: with UTF-8 arguments a narrow `std::ofstream(path)` would break a path like `Zoë`, which worked before because it is in the code page.
- **The launcher's start of a lab** runs in the same process and hands its options (the run's store, the scene's contents) on as they are, so no path crosses a process boundary.
- `kinetra_evo` and `kinetra_i4sim` now link `kinetra_lab_storage` in a headless build too, as composition roots may; `kinetra_lab_storage` links `shell32` on Windows for `CommandLineToArgvW`.
- #924's review nit: the `storage.h` row of `labs/README.md` lists `utf8_text`, with `utf8_path` and `utf8_arguments`; **Saved data** has a paragraph on paths outside ASCII.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the command line is read | `GetCommandLineW` + `CommandLineToArgvW` in a function each `main` calls, not `wmain` | `wmain` needs `-municode` and a second entry point per program on MinGW; one function in `kinetra_lab_storage` beside #924's `utf8_text` serves the five programs alike, and its wide overload is testable on its own |
| Where it lives | `storage.h` / `kinetra_lab_storage` | `kinetra_lab` is header-only and must stay free of `windows.h`; the storage library already holds the UTF-8 path helpers and the Windows-only code of #924 |
| Paths beyond `--data` and `--scene` | Converted in `kinetra_evo` and `kinetra_i4sim` too | Once the arguments are UTF-8, a narrow open would regress an in-code-page path such as `Zoë` |

## Verification

- **Red before the fix, on Windows** (label `windows`): commit f6352d8 adds the tests alone, and its [run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48973253576) failed them on both toolchains:
  - CLANG64: all seven new checks, the six `*-non-ascii` checks and the `kinetra_lab_storage` case (`filesystem error: in __wide_to_char: Illegal byte sequence`, libc++ reading the UTF-8 bytes as the code page);
  - UCRT64: the six `*-non-ascii` checks; the storage case passed there, since libstdc++ already takes a narrow path as UTF-8, so on GCC only the narrow `argv` was at fault.
  - The failures of the script name the folder `Zoë Ζωή 東京`, the one outside the code page; `Zoë` passed first. (The same run's `linux (build)` failed clang-format on an extra blank line at the end of the test file in that commit; the head is clean.)
- To be green on both Windows toolchains with the fix (3697aa3, 41a5b25, 0232059); the last compares paths in the storage case as UTF-8, because doctest prints a path with `string()`, which threw instead of naming the paths.
- New checks, run with a folder named `Zoë` (in code page 1252 of the runners) and one named `Zoë Ζωή 東京` (outside it), by `labs/shared/tests/non_ascii_arguments.cmake`:
  - `--scene`, without a window: `kinetra_launcher:scene-demo-non-ascii`, `kinetra_launcher:scene-dotio-non-ascii`, `kinetra_demo_arguments:scene-non-ascii` (a broken file prints its problems, so it was read) and `kinetra_dotio_arguments:scene-non-ascii` (a good balance file is applied, through the inspector trace).
  - `kinetra_i4sim_arguments:blueprint-non-ascii` (`--blueprint`, a showcase blueprint runs 3 ticks) and `kinetra_evo_arguments:save-non-ascii` (`--save DIR` stores the generation there), both without a window, so every program has its own check (review round 1; 2ecbb7f).
  - `--data`, with a window: `kinetra_smoke:launcher-data-non-ascii` and `kinetra_smoke:dotio-data-non-ascii` leave `dotio/settings.json` in the named folder and nothing beside the two folders (a path read as the code page would land there).
  - `kinetra_lab_storage`: `a --data folder outside ASCII, in UTF-8 as the command line gives it, gets the files (#925)` (portable), `on Windows the command line is read wide and split into UTF-8 arguments (#925)` (a wide command line with both names, and the test's own command line), and `outside Windows the command line is argv as given, already UTF-8`.
- Linux: the impact targets (`verify_impact.py`) built and passed in the `dev` preset; the eight `-non-ascii` checks passed in the `graphics` preset; a mutated run of the script (a missing data file, a wrong expected text) fails as it should; 1404 tests; clang-format 23 and clang-tidy clean on the changed files (clang-tidy asked for the arguments by reference, 41a5b25); Clang `-fsyntax-only` with the strict warnings clean; `check_math`, `check_docs`, `check_copies` clean.
- No cross compiler here, so the Windows-only code (`GetCommandLineW`, `CommandLineToArgvW`) is checked by CI only.

## Review notes

Points of attention:
1. `utf8_arguments` uses `CommandLineToArgvW`'s rules, which differ from the CRT's for argv in rare quoting cases (`""` inside a quoted argument); no option of the labs depends on them.
2. Messages print the UTF-8 path to `std::cerr`; a Windows console not set to UTF-8 shows it as mojibake. Out of scope; the file is still found.
3. Outside `--data` and `--scene`, a few error messages of the logic libraries still turn a path into text with `path::string()` (`labs/evo/src/observatory.cpp`, `labs/i4sim/src/simulation/simulation.cpp`, `labs/i4sim/src/blueprint/*.cpp`, `labs/i4sim/src/presentation/blueprint_screen.cpp`), which throws on libc++ for a letter outside the code page. They only run when the file cannot be written or read, or name bundled blueprints; left for a follow-up.

For the next worker:
- CMake has no `\x` or `\u` escapes; a `.cmake` script spells the non-ASCII names literally in UTF-8, and CMake hands them to Windows as wide text.
- A test that should be red before the fix must compile without it: the first commit uses only `utf8_text` from #924. Pushing the fix cancels the red run (`cancel-in-progress`), so the stop hook's push waits until both Windows jobs have reported.
- doctest prints a `std::filesystem::path` with `string()`, which throws on CLANG64 outside the code page: compare `u8string()` in such a case.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn8qdRTeQ2acyY6XGy) · [orchestrator](https://claude.ai/code/session_01PNJvEp6cEtc9CkT9Z6Utkb)

Effort: 79.8k tokens written (≈ 123 pages) · 30.9M read · $9.31 at 2026-12 prices, 13:03 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn8qdRTeQ2acyY6XGy","role":"worker","written":79791,"read":30885872,"usd":9.3116021,"at":"2026-12-12T13:03:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
