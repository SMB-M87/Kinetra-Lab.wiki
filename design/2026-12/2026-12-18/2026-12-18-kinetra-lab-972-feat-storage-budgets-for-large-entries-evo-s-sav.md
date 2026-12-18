# feat(storage): budgets for large entries, Evo's saves in the run's store (#475 step 6)

*Pull request [SMB-M87/Kinetra-Lab#972](https://github.com/SMB-M87/Kinetra-Lab/pull/972), merged 2026-12-18 from `feat/475-step-6-large-entries`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Budget in `Store` | `kinetra_lab::Budget{prefix, bytes, keep, pinned}` with `trim()` and `write_within()` in `storage.h`; the oldest is the first by file name (after the last `/`), then by whole name, so large entries begin their file names with `kinetra_lab::time_stamp()` (`YYYYMMDD-HHMMSS`, UTC) | A `Store` knows no times: name order works the same on a folder, in memory and in `localStorage`, and is deterministic in tests. By file name, not whole name, so Evo's `evo/generations/` and `evo/worlds/` age out together under one budget (the tester's finding) |
| One switch point | `kinetra_lab::budgets`: O4's advised numbers (Evo 200 MB under `evo/`; Dotio's last 10 replays, best per difficulty pinned, 2 MB in a browser) | O4 is settled once #477 measures a replay; then only these constants change |
| Dotio's replays | Left to #477, which is still open and has measured no replay size; `budgets::dotio_replays()` is ready for it | The brief: build the budget now, the replay entries with #477 |
| Evo through the run's store | `--save` without `DIR` and `--save-world` without `FILE` write into the run's store (`--data`) under `evo/generations/` and `evo/worlds/`, within `budgets::evo()`; with a directory or file they write as before. New library `kinetra_evo_saves` (`evo/saves.h`), beside the logic | The logic links no storage (T2); a library keeps the save testable from a `MemoryStore`. A value is "given" when the next argument is no `--option` |
| Evo's observatory | Not moved: it streams lines from `kinetra_evo_logic` into files, and the logic must not link storage | Moving it means a stream sink abstraction in logic; left as a follow-up on #475 |
| Evo's world format | Untouched (`world_state.cpp`) | #892 and the #694 train own it |

## What and why

Part of #475 (step 6 of the plan in #894): large entries get a size budget in `Store`, and Evo's saved generations and worlds go through the run's store when no directory or file is named. What is left on #475: Dotio's replay entries (#477) and the observatory's default directory, named on the issue.

## Verification

Level `lab`, on the current head:

- `cmake --build --preset dev` of the impact targets and `ctest --preset dev-fast` of their regex: 643 tests, green after the two refusal texts were updated (`kinetra_evo_arguments:save-without-seconds`, `:save-world-without-seconds`).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` and `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 47 green.
- New: `kinetra_lab_storage:` budget, write-within, time stamp and budget-numbers cases; `kinetra_evo:` a world saved in a `MemoryStore` reads back as the same world (`restore_and_compare`), a generation reads back as its creatures; `kinetra_evo_arguments:world` stores a run in `--data DIR` with `--save --save-world` and compares that world byte for byte with the file run's.
- clang-format 23 `--dry-run --Werror` on the changed C++; `tidy_changed.py`: 5 clean; Clang `-fsyntax-only -Werror` on the new files; `check_math.py`, `check_docs.py`, `check_copies.py`: clean.

## Review notes

- Look at `trim()` (`labs/shared/src/storage.cpp`): pinned and spared entries count toward the room but stay, so a family of only those may stay over budget.
- `write_within` writes before it trims: on a backend with a hard limit (`localStorage`), a write that trimming would have made room for is refused while older entries of its family fill the storage. The contract allows it; it matters for #477's web replays only when other data fills the page's storage (the tester's point 3).
- `has_value()` in `labs/evo/src/main.cpp` decides whether `--save`/`--save-world` got a value.

### For the next worker

- A file written by `std::ofstream` in text mode has CRLF on Windows, a store entry is bytes: compare them with `cmake -E compare_files --ignore-eol`.

- #477: write replays with `kinetra_lab::write_within(store, kinetra_lab::budgets::dotio_replays(web, best_names), "dotio/replays/" + time_stamp(now) + "...", bytes)`; change only the constants in `budgets` once a replay is measured.
- Refusal texts of `kinetra_evo` are matched by regexes in `labs/evo/CMakeLists.txt`; changing one breaks a `kinetra_evo_arguments:` test.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnTLrXtrac3uVusHky) · [orchestrator](https://claude.ai/code/session_01PNJvEoUjUeC9tvLoxkJnCA) · [orchestrator, from 03:13 UTC](https://claude.ai/code/session_01PNJvEkofghqkiVNxw8cjFr)

Effort: 48.1k tokens written (≈ 74 pages) · 21.1M read · $7.94 at 2026-12 prices, 03:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnTLrXtrac3uVusHky","role":"worker","written":48057,"read":21057287,"usd":7.94491582,"at":"2026-12-18T03:36:08Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
