# ci: full CI after every train step, and a pull request run under 15 minutes (Kinetra#955)

*Pull request [SMB-M87/Kinetra-Lab#1773](https://github.com/SMB-M87/Kinetra-Lab/pull/1773), merged 2026-12-26 from `ci/955-train-step-full-ci`.*

## Problem

Part B of SMB-M87/Kinetra#955 for Lab: a train's full CI result is known only at its end, and a pull request's run takes a median of 27.2 minutes. Windows sets that length in 18 of the last 20 full runs, `linux (build)` in the other two.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Windows | Each toolchain runs in three jobs, every test in exactly one of them | The tests already run four at a time, and take 14 to 17 minutes after a build of up to 7. The first run here had two jobs each: 8.2 to 13.1 minutes, and 18.0 for one half of CLANG64 |
| `linux (build)` | The headless build and its tests get a job of their own, `linux (headless)`; the rest runs in `linux (build-1)` and `linux (build-2)`, each half of the tests | The headless part is 5.6 of its 18.9 minutes and shares nothing the rest needs. Without it the job still took 15.1, 12.8 of them tests |
| The budget of the quick tests | `quick_budget.py --part 1/2` judges the tests of its own half; a listed name that no half runs fails both | Each half has only its own times |
| `web` | Evo's frame time gets a job of its own; `web (site)` keeps the rest | It is a measurement without a gate and takes 6 of 14 minutes |
| Compiler cache of a pull request | Saved when at least a tenth was compiled anew, by one job per kind of build | The next push then finds what this one compiled |
| Size of the compiler cache | 250 MB instead of 100 MB for the Linux and Windows builds | The cache was full. On the sources of `main` itself CLANG64 missed 172 of 680 compiles, with 108 cleanups during the build |
| The sanitizers' cache | One for the three entries, saved by the first | #1768. They build the same, so two saves of 400 MB per run on `main` go away too |
| Three Windows parts and not two | Three | Two would give two runners back, but a half took 10 minutes of tests alone, and a change of a common header adds about 5 of building |
| The slow Evo test | Split per place, not added to `over_budget.txt` | That list takes a test out of Kinetra's `lab` job |
| The full run of a train | As in SMB-M87/Kinetra#959, with `train_run.py` of Kinetra's `main` | One place for the rule, and a train cannot bring its own copy of it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every test runs once over the Windows parts and over the Linux halves, the slow ones on `main` too | `test_ci_workflow.py` with a sample of real CTest tests | Full |
| A slow, missing or disabled quick test is still found when the run is in halves | `test_quick_budget_in_a_run.py` | Full |
| A push to `integration/**` runs what a pull request runs, and not the sanitizers, coverage, fuzz, bench or slow tests | the same | Full |
| Each part installs its packages and checks its own half's budget | the same | Full |
| The names beside GROUND | `kinetra_evo_explain`, 277 of 277 in the `ci` preset | Targeted |
| Who saves and restores which cache | the same | Full |

## What and why

Part of SMB-M87/Kinetra#955 (decisions 2 and 4). Part of #1768: that issue closes when a run on `main` shows a sanitizer entry restoring the shared cache. SMB-M87/Kinetra#959, which brings `train_run.py`, is merged. No test, suite or platform leaves a run and no time limit changes; one slow test case is split in three.

## Verification

Risk level: Full (`verify_impact.py`: areas `ci`, `ci-watch`, `quick` and `evo`).

On `a0cd6001`, exit 0 each:

- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_logic_io.py --base origin/main`, `check_test_input.py` with the folders `verify_impact.py` names
- `ctest --preset dev -R '^kinetra_verify_impact$|^kinetra_ci_windows_watch$|^kinetra_quick_budget$'`: 3 of 3
- actionlint 1.7.12 on `ci.yml`: no findings
- `ctest --preset ci -R '^kinetra_evo_explain:'` before the merge of `main`, which moved only the pointer: 277 of 277
- Not run here: the other Evo targets in `dev`, as only `explain_tests.cpp` changed; the green CI run on `dc3d3ee1` holds them on Linux and Windows
- `tools/tidy/tidy_changed.py`: not run here; CI's `linux (clang-tidy)` runs it and was green on `dc3d3ee1`
- Test names of the run on `33a6206e` against `main` (tester): Linux 6123 of 6123, Windows 6082 of 6082 on both toolchains

**Not verified yet**, because no pull request runs it. The conditions, the strides and the cache keys have tests; the paths themselves have not run in this form:

| Path | First run that shows it | Who reads it |
| --- | --- | --- |
| The sanitizers' shared cache: which key each entry restores | The first two runs of `main` after the merge (the first restores an old cache by its prefix and saves the shared one) | The worker, with the log lines on #1768 |
| `ci-slow` in halves, `windows-native-slow` in thirds | The first run of `main` | The worker, on this pull request |
| A push to `integration/**` | The first step merged into a Lab train | Whoever merged it |
| A train's pull request that reads that run | The first train into `main` | The orchestrator |
| The goal of 15 minutes on a normal day | The median of 20 runs after the merge | SMB-M87/Kinetra#955, which asks for it; it also decides whether three Windows parts stay |

**CI durations** (minutes, from the Actions API)

| | Before, median of 20 (max) | [`4d149f43`](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51936904326): Windows and web in two, headless apart, 100 MB cache | [`33a6206e`](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51939629679): the split and caches of today | [`dc3d3ee1`](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51941502037): the same, green, on a busy account |
| --- | --- | --- | --- | --- |
| Whole run | 27.2 (37.4) | 18.3 | 14.0 | 19.0 |
| `windows (UCRT64)` | 22.3 (32.7) | 8.2, 13.1 | 9.4, 8.4, 7.7 | 5.2, 9.0, 7.3 |
| `windows (CLANG64)` | 23.7 (32.2) | 18.0, 12.8 | 10.5, 7.1, 10.3 | 6.0, 5.6, 11.1 |
| `linux (build)` | 18.9 (27.0) | 15.1 | 8.7, 8.0 | 7.5, 6.9 |
| `linux (headless)` | in `linux (build)` | 12.2, empty cache | 6.2 | 5.5 |
| `web` | 14.0 (16.1) | site 10.1, frame-time 11.0 | 7.6, 12.7 | 6.3, 12.4 |
| `linux (clang-tidy)` | 6.0 (16.3) | 1.3 | 1.0 | 3.3 |

**The longest job is under 13 minutes; the whole run is under 15 only when runners are free.** The account runs 20 jobs at once, over both repositories. On `dc3d3ee1` all 20 were taken (Kinetra's `main`, two other pull requests and four Bench jobs), three Windows jobs waited 7.3 to 7.5 minutes, and the run took 19.0. On `33a6206e` the longest wait was 3.7. A run now has 13 jobs where it had 5, and builds more often, so it takes more runner time in all; that busy run still ended well before the old median of 27.2.

The [run on the head](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51943843615), `a0cd6001`, is green too, but took 48.5 minutes: `windows (UCRT64, 3 of 3)` ran 39.5, the other jobs at most 12.9. MSYS2 published a new package of the compiler (gcc 16.2.0-9) during the run. That part started after it, missed 675 of 678 compiles and built for 29 minutes; its tests took their usual 7.8. Every UCRT64 job builds like that until a run saves a cache with the new compiler, and splitting cannot shorten it. So the goal of 15 minutes does not hold on the day of a new compiler package.

With 250 MB the cache no longer fills (106 MB used), and CLANG64 misses 10 % instead of 25.

The first two runs were red on one step only, the time budget of the quick tests: the case `with GROUND on, help names everything else ...` took 0.43 and 0.42 s, over 0.4. It came with `main`, where the budget only warns, so the next pull request on that `main` can meet it too. It is three cases now, one per place, with the same 37 assertions: 0.04, 0.11 and 0.14 s in a Release build.

## Review notes

Tester: 190k tokens (Agent total), 14 tests, no failing one; three points: the 19.0 minutes (told above), `web (frame-time)` as the longest job (#1775), and an outdated help text (fixed in `a0cd6001`).

Reviewer, round 1 on `a0cd6001`: fix first, one point (the list *Not verified yet* above). Two optional points wait for the next change there, as each would restart CI: `windows_watch.py` says "both entries" where there are six, and two test files both hold what a push to a train runs (noted on #1775).

### For the next worker

- Runners, not the length of a job, are the next limit: 20 at once for both repositories, and a Bench run holds up to four for a long time.
- `web (frame-time)` is now the longest job. A compiler cache for the web builds is #1775.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn4ontisnWaAyQaYis) · tester: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEkoBAbUA2RNAX5XemX)

Effort: 283.2k tokens written (≈ 436 pages) · 65.2M read · $28.67 at 2026-12 prices, 12:43 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn4ontisnWaAyQaYis","role":"worker","written":283237,"read":65241271,"usd":28.67,"model":"opus","at":"2026-12-26T12:43:00Z"} -->

https://claude.ai/code/session_01PNJvEn4ontisnWaAyQaYis

---
_Generated by [Claude Code](https://claude.ai/code)_
