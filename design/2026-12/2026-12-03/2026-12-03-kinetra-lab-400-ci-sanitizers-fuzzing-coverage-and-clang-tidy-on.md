# ci: sanitizers, fuzzing, coverage and clang-tidy on every pull request

*Pull request [SMB-M87/Kinetra-Lab#400](https://github.com/SMB-M87/Kinetra-Lab/pull/400), merged 2026-12-03 from `ci/more-checks`.*

## Problem

The `asan` preset (AddressSanitizer and UBSan), the `fuzz` preset with its libFuzzer target on i4sim's blueprint loaders (#391) and `.clang-tidy` existed, but CI ran none of them, and nothing reported which logic the suites leave untested. Memory errors, undefined behavior, a loader that crashes on a blueprint, a clang-tidy finding and untested code reached review, or nobody.

Goals: a sanitizer job, the fuzz preset, clang-tidy on the changed files and a coverage report of the logic suites in CI, each required, without doubling CI's wall time. Non-goals: a coverage minimum; Kinetra's own CI.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the jobs run | Four new entries of the `linux` job, now a matrix (`build`, `sanitizers`, `fuzz`, `coverage`, `clang-tidy`) that shares the package installation; each entry has its own compiler cache, and `checks` requires them all | Parallel jobs keep the wall time at the slowest entry; one install step instead of five copies of the mirror logic |
| Sanitizer speed | The `asan` preset compiles at `-O1` (the `fuzz` preset already did); CI runs its tests with four at once and without the soak runs (`-LE soak`) | At `-O0` the suite ran for more than an hour on four cores. At `-O1`: build 3.5 min, the 619 tests 3.4 min. The 15 soak runs add 7 min more; locally they pass under ASan as well |
| clang-tidy scope | Only the C++ files a pull request changes (`tools/tidy/tidy_changed.py`), any finding fails; a changed header runs through a source file that includes it | A run over all 286 files takes about six minutes; one file about half a minute |
| clang-tidy noise | A curated list: four checks left out, each with its reason in `.clang-tidy`; everything else fixed, so Lab has **no finding** and every finding in CI is the change's own | `bugprone-unchecked-optional-access` gave 254 reports, all on accesses an invariant or a `REQUIRE` guards; `performance-enum-size` contradicts the conventions; the vector-reserve and string-concatenation checks only add lines in tests and error messages |
| `.clang-tidy` | Lab gets its own file instead of the link to Kinetra's | Lab counts findings in its own headers only (`HeaderFilterRegex: /(labs\|launcher\|tools)/`); Kinetra's file keeps checking Kinetra |
| Coverage | GCC `--coverage -fprofile-update=atomic` in a `coverage` preset (headless, Debug, without soak runs; atomic because the experiment harness runs threads, whose racing counts gave gcov a negative count), gcovr 8.9 pinned like clang-format; `tools/coverage/coverage_report.py` writes a table per module into the run's summary and the details as the `coverage-report` artifact; no minimum | A report for the review, not a gate |
| Fuzzing | `cmake --workflow --preset fuzz`: Clang with `libclang-rt-18-dev`, the 20-second smoke run from the catalog | A blueprint-loader regression the smoke run reaches fails CI |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Sanitizers find nothing today and fit the time | `cmake --preset asan`, build, `ctest --preset asan -LE soak -j4`; also `-L soak` | Local + CI entry |
| clang-tidy is clean on all of Lab | `tidy_changed.py --all` (286 files), then `--base HEAD^1` on what `main` brought in | Local |
| clang-tidy selects the right files, headers and generated headers | `kinetra_tidy_changed` unit tests with a stand-in clang-tidy | Unit |
| The coverage table adds up per module | `kinetra_coverage_report` unit tests | Unit |
| The fixes change no behavior | `ctest --preset dev` (750 unit, 63 graphics, 15 soak) | Local |
| Every entry runs on GitHub | This pull request's CI | Full |

## What and why

- `.github/workflows/ci.yml`: the `linux` job as a matrix with the four new entries; `GCOVR_VERSION`.
- `CMakePresets.json`: `asan` at `-O1`; new `coverage` (configure, build, test, workflow) and `tidy` (configure only, Clang, every test) presets.
- `tools/tidy/` (runner, tests, README) and `tools/coverage/` (report, tests, README), registered as CTest cases and in the impact table.
- `.clang-tidy`: Lab's own, with the left-out checks and their reasons.
- Fixes for clang-tidy's findings, none of which changes a result: i4sim's `Model` constants in lower case (blueprints name models by text, so the format is unchanged), multiplications that widen before they multiply, `std::lround` and integer steps for two roundings (`clip_fps` stays 15), `create_session` of i4sim taking references, moves and `emplace_back`, a `typedef` as `using`, `'\n' << std::flush` for two `std::endl`, an unused using-declaration, and two meant empty catches and libFuzzer's entry point with a `NOLINT` that says why.
- Docs: the agent guide (*CI's other checks*), README, i4sim's fuzzing section and its open point, the documentation index.

Closes #252

## Verification

| Check | Result |
| --- | --- |
| `asan` at `-O1`: build 3m32s; `ctest -LE soak -j4` 619/619 passed in 3m23s, no sanitizer report; `-L soak` 15/15 passed in 6m53s | passed |
| `asan` at `-O0` (before): 190 of 617 tests in 25 min | too slow, replaced |
| `tidy_changed.py --all`: 286 files, before the fixes 364 distinct findings in 221 files; after, 0 | passed |
| `tidy_changed.py --base HEAD^1` after merging `main` (27 runs): 1 finding in new code, fixed | passed |
| Unit tests: `kinetra_tidy_changed` (12), `kinetra_coverage_report` (5), `kinetra_verify_impact` | passed |
| `cmake --build --preset dev` (warnings as errors) and `ctest --preset dev`: 750 unit, 63 graphics, 15 soak | passed |
| clang-format, `check_docs.py`, `check_math.py --base origin/main` | passed |
| Recordings: `kinetra_bench run labs/<lab>/experiments/standard.json --events --recorded …` for i4sim, Dotio and Demo (release build) | *Every run equals the recording*, all three |
| After merging `main` (#249): dev build, 134 tests of the touched suites; `tidy_changed.py` on what the merge brought (14 runs) | passed, clean |
| CI on the first heads: `coverage` failed twice in gcovr, not in the tests (627 passed): CMake's compiler-id counters under `CMakeFiles/<version>/`, then a negative count from threads (GCC bug 68080). Fixed with the directory left out (reproduced with a minimal project, unit test on the command) and `-fprofile-update=atomic` | fixed |
| CI on 366be9a: build 12.4 min (cold cache under its new key), sanitizers 8.3, coverage 11.3, fuzz 1.6, clang-tidy 2.5 (23 runs clean), Windows UCRT64 11.3 and CLANG64 8.2 | all passed |
| Coverage in the run's summary: Demo 98.4 % of lines, Dotio 97.1 %, i4sim 95.7 %, labs/shared 93.0 %, bench 95.0 %; in all 96.3 % of lines, 99.3 % of functions, 88.4 % of branches | reported |

## Review notes

- The `build` entry's cache key is now `ccache-linux-build-…`; its first run on `main` fills it, until then pull requests compile it cold once.
- On a push to `main`, the clang-tidy entry checks the files of the push (`github.event.before`).
- No simulation change: the fixes rename and keep every value; the i4sim, Demo and Dotio suites, golden and characterization included, pass unchanged, and the three standard experiments equal their recordings.

https://claude.ai/code/session_01PNJvEoTejaYJJrzyxPMAhT

---
_Generated by [Claude Code](https://claude.ai/code)_
