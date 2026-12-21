# refactor(lab): logic writes no files, and a check keeps it so (#475 step 1)

*Pull request [SMB-M87/Kinetra-Lab#1226](https://github.com/SMB-M87/Kinetra-Lab/pull/1226), merged 2026-12-21 from `feat/475-step-1-logic-io`.*

## Problem

Step 1 of the plan in #1225 (#475's second plan). The rule says saved data goes through `kinetra_lab_storage`, never from logic, but two logic targets on main (c45da60) still wrote files: `evo::Observatory` (`kinetra_evo_logic`) opened seven `std::ofstream`s and made its folder for `kinetra_evo --observe DIR`, and `i4sim::Simulation::dump` (`kinetra_i4sim_logic`) made a folder and wrote `summary.json` for `kinetra_i4sim --output DIR`. Nothing checked the rule, so both slipped in.

**Goals.** No logic target opens, writes or changes a file; Evo's observatory keeps its files, its messages and its command line exactly; a check keeps new file access out of logic, with an allowlist that only shrinks.

**Non-goals.** i4sim's blueprint and scenario readers (`load_blueprint(path)`, `scenario.cpp`), which read bundled files or a file named on the command line: they are the allowlist's two entries, for #492 to turn into text. Command-line outputs of the executables (O2 in #1225).

```mermaid
flowchart LR
    subgraph logic["kinetra_evo_logic, kinetra_i4sim_logic: no files"]
        O["evo::Observatory"] -->|"open, line, flush, close"| S["evo::ObservationSink"]
        I["i4sim::Simulation::summary()"]
    end
    S -.->|implemented by| F["evo::saves::ObservationFolder<br/>(kinetra_evo_saves)"]
    F --> L["kinetra_lab::LineFiles<br/>(kinetra_lab_storage)"]
    I -->|text| M["kinetra_i4sim main"] --> FS["kinetra_lab::FolderStore"]
    C["check_logic_io.py"] -.->|scans| logic
```

*Takeaway:* logic only hands out text; the executables write it through `kinetra_lab_storage`, and the check scans every `kinetra_*_logic` target.

## Decisions

T1 and T2 of #1225, decided by the orchestrator on 2026-12-21; the rest are this step's choices.

| Decision | Choice | Why |
| --- | --- | --- |
| The observatory's output | `evo::ObservationSink` in the logic (`open(file)`, `line(file, text)`, `flush()`, `close()`); `Observatory` takes a sink instead of a folder. `open` comes first for every file, so an empty `events.jsonl` still exists; `close` reports a failed write | The observatory streams lines for a whole run: a `Store` entry would be rewritten on every line. The four calls are exactly what the streams did, so the files and their order stay byte for byte |
| Where the lines are written | `kinetra_lab::LineFiles` in `kinetra_lab_storage`: a folder of files written line by line, names checked as entry names, a missing parent folder made; `evo::saves::ObservationFolder` adapts it in `kinetra_evo_saves`, which Evo's executable and tests already link | Storage is where Lab writes files (`RunLog` streams there too); the adapter keeps `kinetra_lab_storage` free of Evo |
| Messages | `LineFiles` throws `Cannot make <folder>: <reason>` and `Cannot write <file>` as the observatory did; `ObservationFolder::close` keeps `Cannot write the observatory in <folder>` | `--observe` keeps its messages exactly |
| i4sim's summary | `Simulation::summary()` returns the text that `dump` wrote; `kinetra_i4sim` writes it with a `FolderStore` (an atomic write), and a failure reads `Cannot write simulation summary: <folder> (<the store's reason>)` | The only caller was `main`; tests now parse the text without a temporary folder. A refused folder used to surface the raw `filesystem error: cannot create directories: …`; the message is now i4sim's own, with the reason kept |
| The check | `tools/logic_io/check_logic_io.py`: the sources of every `add_library(kinetra_*_logic …)` in `labs/*/CMakeLists.txt` and the headers they include from `labs/`, without comments and strings (`strip_code` of the math check), against three rules: `stream` (`fstream`, `ifstream`, `ofstream`, their include), `c_file` (`fopen`, `fwrite`, …) and `fs_write` (`create_directories`, `remove`, `rename`, `copy`, …). Its allowlist names a file, a rule, a count and a reason; with `--base` a line may not be added or grow | The same shape as `check_math.py`, so a reader knows it; reading names (`exists`, `directory_iterator`) is no file access and stays allowed |
| Where it runs | CI's `changes` job (a step beside the math check, with the merge base), `verify_impact.py` (after `check_comments.py`), and the ctest `kinetra_logic_io_check` (its unit tests), with the row `logic-io` in `tools/verify/impact.md` | Every pull request, locally as in CI |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The observatory's files are unchanged | The executables built from main and from this branch, run side by side: `kinetra_evo --seed 5 --seconds 150 --observe DIR`, `--open-world --seconds 150 --observe DIR` and `--seed 7 --seconds 130 --ecology flow --observe DIR` (the ledger) write identical files (`diff -r`), and stdout differs only by the folder's name | Manual, before and after |
| `--observe` refuses as before | `--observe <file>/inside`: same message (`Cannot make …: Not a directory`) and exit status 1 from both builds | Manual |
| `--output` is unchanged | `kinetra_i4sim --blueprint 1680x960+.json --ticks 3000 --seed 3 --output DIR`: identical `summary.json` from both builds on Linux; on Windows it now ends its lines in `\n` like every file `kinetra_lab_storage` writes, where the text stream wrote `\r\n` | Manual |
| The sink receives what the folder writes | `observatory_tests.cpp`: one world observed into an `ObservationFolder` and its copy into a sink in memory for 130 s; every file's bytes equal the memory text, the six files open in their order, `close` once | Unit |
| A folder it cannot make | `observatory_tests.cpp` (an `ObservationFolder` under a file) and `storage_tests.cpp` (`LineFiles` under a file, a file that is a folder) throw | Unit |
| Line files | `storage_tests.cpp`: the folder and a nested folder are made, an opened file starts empty, one line per call, an unopened name and `../` are refused, reopening empties | Unit |
| The summary as text | `simulation_tests.cpp` and `disruption_tests.cpp` parse `summary()` instead of a file; it ends in `}\n` | Unit |
| The check | `tools/logic_io/tests`: each rule and what is no access; only logic targets and their included `labs/` headers are scanned; new access fails with its line, a stale count fails, an allowlist line needs a known rule, a count and a reason; `--base` from Git refuses a new line; this repository is clean. On main the check finds the observatory's and `simulation.cpp`'s streams and folders | Unit |

## What and why

Part of #475: step 1 of the plan #1225, which closes #475 when its last step lands.

- `evo::Observatory` writes through an `ObservationSink`; `kinetra_evo --observe DIR` writes through `evo::saves::ObservationFolder` over `kinetra_lab::LineFiles`. Its command line, files and messages are unchanged.
- `i4sim::Simulation::dump(dir)` became `summary()`; `kinetra_i4sim --output DIR` writes it through a `FolderStore`.
- `tools/logic_io/check_logic_io.py` with its allowlist (the two i4sim readers), tests, ctest, CI step, `verify_impact.py` command and impact row.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area).

- `python3 tools/verify/verify_impact.py --run --graphics`: docs, copies, comments and the logic check passed; the dev build and the graphics build and tests passed; `ctest --preset dev` ran 1405 tests, 1404 passed, and `kinetra_i4sim_control_tests` was *Not Run* because the command's target list does not build it (a gap of `verify_impact.py`, also on main). Built and run separately: `ctest --preset dev -R '^kinetra_i4sim_control|^kinetra_lab_storage|^kinetra_logic_io_check$|^kinetra_verify_impact$|observatory|summary|kinetra_evo_arguments|kinetra_i4sim_arguments'`, 294 of 294 passed, after the clang-format commit.
- The before-and-after runs in the test plan: identical files in all three observatory runs and the summary.
- clang-format 23.1.5 `--dry-run --Werror` on every changed `.h` and `.cpp`; Clang `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on every changed `.cpp`: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `cmake --preset tidy` and `python3 tools/tidy/tidy_changed.py --base origin/main`: one finding, an empty `catch` in `write_summary`, fixed in the last commit; rerun clean. `--output <file>/inside` then exits 1 with `Cannot write simulation summary: …/inside (Cannot make the folder of …/inside/summary.json: Not a directory)`.

## Review notes

- Look first at the sink's four calls (`labs/evo/include/evo/observatory.h`) against the old streams' opens, flushes and final check (`observatory.cpp`'s constructor, `observation` and `close`).
- `LineFiles` takes entry names, so `../x` and absolute names are refused; the observatory's names are fixed.
- The script and the allowlist link [Lab boundaries](https://github.com/SMB-M87/Kinetra-Lab/wiki/Work-agent-guide#lab-boundaries), because a link to a page the wiki does not have yet fails `kinetra_ci_windows_watch`; the writer may add a page `Tools-logic_io` after the merge and repoint both.

### For the next worker

- The i4sim logic row of `tools/verify/impact.md` now also builds `kinetra_i4sim_control_tests` and `kinetra_i4sim_explain_tests`, which its ctest regex `^kinetra_(i4sim|bench)` already selected; before, a fresh build tree reported them *Not Run*.
- Building old binaries for a before-and-after comparison: `git stash`, build in an existing tree, copy the executables (and `i4sim-blueprints/`, which they look for beside themselves), `git stash pop`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEp6otw1nctdDx5GNjo) · [tester](https://claude.ai/code/session_01PNJvEoqNT64pEogcZSYwwY) · [orchestrator](https://claude.ai/code/session_01PNJvEoGToExEumGNmuZGRn)

Effort: 165.9k tokens written (≈ 255 pages) · 65.7M read · $19.69 at 2026-12 prices, 06:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp6otw1nctdDx5GNjo","role":"worker","written":165936,"read":65664505,"usd":19.69308702,"model":"opus","at":"2026-12-21T06:12:04Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
