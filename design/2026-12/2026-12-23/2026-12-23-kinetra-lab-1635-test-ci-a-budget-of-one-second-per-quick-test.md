# test(ci): a budget of one second per quick test

*Pull request [SMB-M87/Kinetra-Lab#1635](https://github.com/SMB-M87/Kinetra-Lab/pull/1635), merged 2026-12-23 from `test/1621-quick-tests-size`.*

## Problem

`dev-quick`, the selection of Lab's tests that Kinetra's CI job `lab` runs on every change to the engine, was meant to take about two minutes. On 23 December it took 350 s on a fast GitHub runner and 500 s on a slow one, and #1613 has since added about 50 s on a fast one. Nothing reported a test that is too slow for it, so it grew.

**Measured** in the logs of that job (six complete runs, 3242 tests each):

- GitHub gives runners of two speeds: four runs took 1380 to 1386 test-seconds, two took 1975 and 1981 (1.43 times as long). Runs that were stopped at 8 minutes were slower still, up to 1.85 times the fast time.
- The step takes the test-seconds divided by 4, plus 1 to 2%.
- 269 of the tests took over 1 s on a fast runner, and together 1068 of the 1380 s.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Budget or split | A budget of 1 s per test, measured on a fast runner (chosen by the orchestrator) | A slow runner then needs about two minutes. At 1.5 s it would need about half a minute more. Splitting the selection over two jobs builds Lab twice and still lets it grow |
| Where the tests are named | One file, `tools/quick/over_budget.txt`, with a heading per owner. `tools/quick` is the last CMake directory and gives each named test the label `long`, on top of its other labels | No lab's files change, so nothing conflicts with the open trains. It also reaches tests from a plain `add_test`, which `kinetra_lab_label_long` cannot |
| The `long` marks already in the labs | They stay, and both ways work | Moving them would touch every lab |
| Slow tests that stay | `tools/quick/kept_quick.txt` names them: two of Skatepark's rides on a thin lip, 9 and 5 s | They caught a break of the board engine, and Skatepark's orchestrator asked to keep the five that did. The other three are fast |
| The check | On a pull request, after the preset `ci`, the job `linux (build)` fails when a test of `dev-quick` took over 0.4 s, also when it runs alone, or when a listed test did not run. The message gives the names | That job builds Release, where a test takes about a seventh of its Debug time, so 0.4 s there is about 3 s in Kinetra's job. A lower limit flags tests that are within the budget |
| A slow test on `main` | A warning and lines in the step summary, no failure. A name on a list that did not run stays an error (decided by the orchestrator after the review) | A slow runner can put a test over the limit, and a red `main` stops normal merges |
| Tests between 1 and 3 s | Not caught yet: #1636 | Only the logs of Kinetra's job show them, and no token of a workflow crosses the repositories now |
| Tests near the budget | Three are on the list although they take 0.8 to 0.9 s: `kinetra_verify_impact`, one of Reversi and `kinetra_evo_control_observed` | The first two take over 0.4 s in the check. The third is what made CTest run a listed test of 4 s as its fixture |

**What it costs.** Kinetra's pull requests no longer run these 413 tests. A difference that only they see shows one step later, in Lab's pointer pull request.

### Tests that left the quick selection

| Owner | Tests | Suites |
| --- | --- | --- |
| Skatepark | 251 | `play` 158, `watch` 57, `kinetra_skatepark` 26, `park_file` 10 |
| Evo | 66 | `kinetra_evo` 36, `explain` 20, `control_*` 5, `arguments` 2, `bench_adapter` 2, `world_check` 1 |
| i4sim | 46 | 35 of them new with #1613, or slow since |
| Reversi | 18 | `kinetra_reversi` 10, `play` 8 |
| Demo | 17 | `kinetra_demo` 5, `bench_adapter` 5, `scene_file` 4, `terrain`, `effects` and `characterization` 1 each |
| Launcher | 9 | `menu` 8, `gif` 1 |
| Tools | 2 | `capture_video_tools`, `verify_impact` |
| Shared | 2 | `lab_scene_file` |
| Dotio | 2 | `feedback` |

**They all still run in Lab's CI, in the job `linux (build)`, with the preset `ci`,** on every pull request into `main` and on `main` itself. The check proves it on each run: it fails when a name on the list is not in that run's log. No preset but `dev-quick` leaves out `long`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A named test gets `long` and keeps its labels, also one from a plain `add_test` and one with commas, quotes, brackets or a semicolon | `kinetra_quick_budget`, a small CMake project | Unit |
| A slow quick test only warns outside pull requests, and a wrong name still fails there | `kinetra_quick_budget` | Unit |
| A slow quick test fails; one that is fast alone passes; a kept one may be slow but must run; a name that did not run, was disabled or was skipped fails | `kinetra_quick_budget` | Unit |
| Every listed test runs in Lab's CI, and no quick test is over the limit | The new step in `linux (build)` | CI |
| The selection takes about two minutes | The step in the first `lab` job of Kinetra after the merge | Measurement |

## What and why

The quick tests get a budget of one second each. The 413 tests over it, or next to it, leave `dev-quick`, by a list in one file. A check in Lab's CI keeps the clearly slow ones out of a pull request, warns about them on `main`, and proves that the listed ones still run.

A reader must learn: the budget is one second instead of about two; a slow test goes on the list in `tools/quick/over_budget.txt` (a mark in the lab still works); what to do when the check is red, or warns on `main`.

Part of #1621: the issue closes once the time of the step in a run of Kinetra's `lab` job is linked there.

## Verification

- **Before part 4b,** `dev-quick` in a cloud container went from 3407 tests, 1603 test-seconds and 408 s to 3103 tests in 83 and 92 s, all passed.
- **With part 4b (#1648) merged in,** at ed7fb148 in a second container: 3219 tests, 497 test-seconds, 125 s, all passed. The last 41 tests on the list then leave 3178 tests and 410 of those test-seconds. That is a calculation: the selection was counted again, not run again.
- **On a GitHub runner this is an estimate:** about 81 s on a fast one and 116 s on a slow one. The second container takes 1.29 times as long as a fast runner, measured on only two tests (the kept ones).
- **The list for part 4b, compared with my own Debug measurement.** [The list from #1648](https://github.com/SMB-M87/Kinetra-Lab/pull/1648#issuecomment-7998093925) comes from Release times. All 67 tests on it take over 1 s in Debug (1.5 to 47.5 s, scaled to a fast runner), so all stay. It misses 41 more new tests that take 1.0 to 2.7 s in both of my runs (four at a time, and alone). They are under the check's limit in Release, and I added them. Seven others of part 4b lie around 1 s and stay quick.
- Four older quick tests also came out at 1.0 to 1.7 s here. They were within the budget in the logs of real runners, so they stay.
- Every listed name exists and has `long`: all 372 checked at ed7fb148, and the 41 after it are names from that same run.
- `tools/quick/tests` (26) and `tools/ci/tests` (212) pass, and so do `check_comments`, `check_docs`, `check_copies` and `check_math`.
- The step in CI on e17f89d2: "3178 quick tests, none over 0.4 s; every listed test ran". Its warning on `main` is covered by unit tests only; it has not run there yet.
- `kinetra_quick_budget` is registered from CMake 3.25 on, because its small projects use presets of version 6. Not run with an older CMake.

Risk level: Full (`python3 tools/verify/verify_impact.py`)

## Review notes

### For the next worker

- **After the merge:** read the time of the step "Lab's quick tests" in the first `lab` job of Kinetra that has this list, and link that run on #1621. Expected: about 81 s on a fast runner, 116 s on a slow one. Then #1621 can close.
- The Release times of CI find only tests over about 3 s in Debug. New suites need a measurement in Debug to find those between 1 and 3 s: with part 4b that was 41 tests (#1636).
- A pull request that merges first can rename a listed test, as #1648 did. CI on an older merge commit does not see that, so merge `main` in again if a lab's tests changed.
- #1613 made the existing `kinetra_i4sim_explain` tests about three times as slow (55 tests: 4.5 to 13 s in the same container). The cause is not known.
- A listed test that is a CTest fixture still runs when a quick test needs it. List both.
- `ctest --show-only` empties `LastTest.log` of its build tree, and with a preset also that preset's JUnit file. Two tests of Lab call it during the run, so never read that log.
- The GIF button test fails now and then on `windows (CLANG64)`, on `main` too: #1644.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpgXuudtipH9cfuDvq) · [second worker](https://claude.ai/code/session_01PNJvEnyhVKHw9RVDUf5Epd) · [tester](https://claude.ai/code/session_01PNJvEpe4bYarJwft5t28wd) · [reviewer](https://claude.ai/code/session_01PNJvEmvyjmiTRatur56wqp) · [orchestrator](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse)

Effort: 38.4k tokens written (≈ 59 pages) · 8.1M read · $4.39 at 2026-12 prices, 16:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnyhVKHw9RVDUf5Epd","role":"worker","written":38394,"read":8065613,"usd":4.39,"model":"opus","at":"2026-12-23T16:38:00Z"} -->

https://claude.ai/code/session_01PNJvEnyhVKHw9RVDUf5Epd

---
_Generated by [Claude Code](https://claude.ai/code)_
