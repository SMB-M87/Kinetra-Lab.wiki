# test(i4sim): fuzz the blueprint loaders with libFuzzer

*Pull request [SMB-M87/Kinetra-Lab#391](https://github.com/SMB-M87/Kinetra-Lab/pull/391), merged 2026-12-03 from `test/blueprint-fuzz`.*

## Problem

Blueprints are files a user may write, so i4sim's loaders (`load_blueprint`, `load_scenario`, `parse_motion_settings`) are an input boundary: every invalid input must end in a `std::runtime_error`, never in a crash (#253). Nothing exercised them beyond hand-written invalid cases.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the target builds | Opt-in `KINETRA_LAB_FUZZ` option and a `fuzz` preset (Clang, ASan + UBSan, Debug at `-O1`, headless) | libFuzzer ships only with Clang; the normal builds and the Windows CI stay as they are |
| Without libFuzzer | The option warns and skips the target and its test | A smoke run "where clang with libFuzzer is available, skipped otherwise" |
| What the target calls | The three loaders, on a file per process; only `std::runtime_error` is caught | Their contract; any other exception escapes and libFuzzer reports it. No `Simulation` is built |
| Smoke run | `kinetra_i4sim_blueprint_fuzz:smoke`, 20 s from seed 1, label `fuzz`, the `fuzz` test preset's only test; seeds are the catalog plus a dictionary of the format | Fixed-time, and new inputs go to a scratch corpus in the build tree, never to the sources |
| Verification table | `verify_impact.py` gains a `fuzz` preset whose commands run only with `--fuzz` | Its own test requires every Lab executable to have a row; without Clang the commands must not fail a `--run` |
| Deep nesting fix | `json_fields::normalize` copies with an explicit stack, without a depth limit | A depth limit would reject files that load today (a deep unknown field); this way every file that loaded before loads the same |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No input crashes the loaders | Fuzz run: 3 workers × 15 min (2.7 M inputs up to 9 KB), then 3 × 3 min with inputs up to 1 MiB, ASan + UBSan | Local |
| Deep nesting is an error, never a stack overflow; a deep unknown field still loads | `kinetra_i4sim:deeply nested JSON is an error, or an ignored field, and never overflows the stack` (failed with SIGSEGV/ASan stack overflow before the fix) | Targeted |
| Every valid blueprint loads as before | i4sim suites incl. golden and pressure; the standard experiment against its recording | Targeted |
| Normal builds unaffected | `dev` build with Lab warnings; CI on Linux and Windows | Full |
| Fuzz commands optional in the verify tool | `test_fuzz_rows_run_only_when_asked`, `kinetra_verify_impact` in the dev and fuzz trees | Targeted |

## What and why

- `labs/i4sim/tests/blueprint_fuzz.cpp`: the libFuzzer target; `tests/fuzz/blueprint.dict`: property names, models and values of the format.
- Root `CMakeLists.txt`: `KINETRA_LAB_FUZZ` (off), checks that `-fsanitize=fuzzer` links, then gives everything libFuzzer's coverage instrumentation. `CMakePresets.json`: `fuzz` configure, build (only the fuzz target), test (label `fuzz`) and workflow presets.
- Bug found and fixed (own commit): a blueprint of a million nested arrays (2 MB, within the 8 MiB limit) overflowed the stack in the recursive `json_fields::normalize`. It was found by running a hand-made input through the fuzz target. The fuzzer did not reach it at its default input size.
- Docs: [tests README](labs/i4sim/tests/README.md#blueprint-fuzzing) on running it longer, replaying a finding and what a finding needs; README, architecture page, verify tool README and table.

Closes #253

## Verification

- `cmake --workflow --preset fuzz` (Clang 18 with `libclang-rt-18-dev`): configure, build, `kinetra_i4sim_blueprint_fuzz:smoke` passed (21 s).
- Fuzz runs as in the test plan: no crash, hang, OOM, sanitizer report or other exception after the fix.
- Regression case under ASan before the fix: `FATAL ERROR: test case CRASHED: SIGSEGV`; after it passes, in the fuzz tree and in `dev`.
- `cmake --preset dev` + build of the i4sim, bench and capture targets: no warnings. `ctest --preset dev -R '(^kinetra_capture:)|(^kinetra_(i4sim|bench))|(^kinetra_verify_impact$)' -LE soak`: 359 passed, the unbuilt soak suite listed as not built.
- `./build-release/kinetra_bench run labs/i4sim/experiments/standard.json --output DIR --events --recorded labs/i4sim/experiments/standard.recording.csv`: "Every run equals the recording".
- `KINETRA_VERIFY_BUILD_DIR=build-fuzz python3 -B -m unittest discover -s tools/verify/tests`: OK. `check_docs.py`, `check_math.py --base origin/main`, clang-format: clean.
- Pending: the pull request's CI.

## Review notes

- The duplicate-key error of a file with several duplicates may now name a different one first (another visiting order). Only the message of an invalid file changes.
- No CI job builds the fuzzer, because CI builds with GCC. Whether to add a Clang fuzz job to CI is open, and listed under the tests README's open points.
- `load_scenario` returns "no scenario" for a root that is not an object, by its contract. The fuzzer treats that as fine.

https://claude.ai/code/session_01PNJvEmkSjEtXasUD67suLA

---
_Generated by [Claude Code](https://claude.ai/code)_
