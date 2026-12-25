# test(dotio): time the search over the whole run, not in one short window

*Pull request [SMB-M87/Kinetra-Lab#1739](https://github.com/SMB-M87/Kinetra-Lab/pull/1739), merged 2026-12-25 from `fix/1735-dotio-strength-speed`.*

## Problem

`kinetra_dotio_strength_speed` failed on `main` at `d3c0c345` (UCRT64, [attempt 1](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51804131502/attempts/1)): level 2 at 37.3 % against 35 %. The re-run of the same job on the same commit passed, so the failure was noise. Two things made it possible:

1. **The measure was fragile.** Each seed took its best of three back to back, so one slow second on the runner hit all three. On this machine, with other work running, the old form read 15.4 to 25.6 % for level 2 over twelve runs of one binary.
2. **The margin had shrunk.** #1655 (merged 24 December, 02:23 UTC) made level 2 search more: with the new measure it goes from 19.9 % before the merge to 24.2 % after. Counted in instructions (callgrind, the four games), level 2 adds 1,042 M before and 1,352 M after, +30 %. The pursuit planner's part grows by 28 %. The games hold 34 % more pursuits (178 against 133) and the search itself takes 32 % more, so there is more to search, not a slower search.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to steady it | Twelve repeats in place of three, each going round all four seeds | A seed's best now comes from anywhere in the run, so one slow stretch cannot decide it |
| Count work instead of seconds | No | A count misses a search that gets slower per node |
| Best time per tick | No | It gained little over more repeats, and needs a change to the bench adapter |
| Limits, seeds, reference work, lower bound | Unchanged | 35, 70, 95 and 5 % |
| Figures of a passing run | The `slow` test preset prints them | CTest kept a failed test's output only, so the green runs of `main` held no figure to compare with |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Steady on one binary | Old and new form alternately, 12 runs each | local, Release |
| Not laxer | Same builds, both forms; a search run three times over must fail | local, Release |
| Passes on Windows and Linux | Manual run of `ci.yml` on this branch | CI |

## What and why

Closes #1735

The speed gate measures the same work against the same limits, spread over the whole run. Its line now also says what one repeat alone gave. The test takes about four times as long: 35 to 63 s in this CI run, against 7 to 17 s before.

## Verification

Risk level: Full (`verify_impact.py`: `CMakePresets.json` is a build file).

**The new form is steadier and not laxer.** Same builds, run alternately, other agents' work on the machine (load 3 to 11):

| Build | Form | Runs | Level 2, median (range) | Level 3 | Level 4 | Red |
| --- | --- | --- | --- | --- | --- | --- |
| `d3c0c345` | old | 12 | 23.2 (15.4 to 25.6) | 40.5 | 57.3 | 0 |
| `d3c0c345` | new | 12 | 24.2 (18.9 to 25.2) | 44.5 | 65.0 | 0 |
| search run twice | old | 6 | 22.9 (18.9 to 31.5) | 36.2 | 53.8 | 0 |
| search run twice | new | 6 | 31.4 (26.8 to 34.7) | 52.6 | 77.8 | 0 |
| search run three times | old | 6 | 29.9 (20.9 to 37.6) | 48.0 | 65.1 | 1 |
| search run three times | new | 6 | 36.2 (33.2 to 38.6) | 60.2 | 90.2 | 5 |

With the other work gone (load 1), `d3c0c345` over four runs each: old 23.0 to 26.9 %, new 25.1 to 26.4 %. The search run three times over, three runs each: old red in 1, new red in 3. The new form reads slightly higher than the old and catches the slow-down more often. "Run twice" and "three times" repeat only the alpha-beta search, in a throwaway build.

**CI, manual run on `56dfca2a`**, before the tester's tests and one change to the printed text ([run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51822543754)):

| Job | Level 2 (one repeat alone) | Level 3 | Level 4 | Time |
| --- | --- | --- | --- | --- |
| UCRT64 | 28.0 (26.7 to 31.2) | 50.4 (49.5 to 55.2) | 73.3 (72.0 to 79.7) | 63 s |
| CLANG64 | 24.9 (24.8 to 29.4) | 47.1 (45.7 to 53.2) | 68.7 (66.1 to 70.9) | 35 s |
| Linux | 20.8 (19.7 to 22.5) | 43.5 (42.0 to 47.3) | 64.8 (63.2 to 66.6) | 45 s |

UCRT64 is the highest of the three, as it is the one that went red: its steady level 2 leaves 7 points under the limit.

**CI history.** On `main` since 23 December the test ran on 38 (Linux) and 37 (each Windows) green jobs plus the red one. Their logs hold a time but no figure (the commit message says 44 green runs; these are the right counts). Printed figures from before exist for one manual run of 23 December, on the code before #1655:

| Job | Level 2 | Level 3 | Level 4 |
| --- | --- | --- | --- |
| UCRT64, 23 December | 22.9 | 51.0 | 75.9 |
| CLANG64, 23 December | 26.2 | 57.7 | 83.6 |
| Linux, 23 December | 17.7 | 47.5 | 74.6 |
| UCRT64, 25 December (the red run) | 37.3 | 57.6 | 76.8 |

So the spread over ten and more runs is from this machine, and from the twelve repeats inside each CI job.

**The train (`f2e78cb9`) lowers the figures.** Its test source is the same as on `main`. New form, alternately with `d3c0c345`: level 2 21.9 against 24.2 %, level 3 38.1 against 44.5, level 4 56.0 against 65.0. In instructions level 2 adds 1,174 M against 1,352 M.

| Check | Result |
| --- | --- |
| `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_test_input`, `check_math`, clang-format, `tidy_changed` | passed |
| Dotio targets of `verify_impact.py` in `dev`, `ctest --preset dev` on their suites | passed, 555 of 555 |
| The `slow` preset prints a passing test's output | passed; the slow suite's log on CLANG64 is 944 lines |

## Review notes

### For the next worker

- A slow search shows less, not more, on a busy machine: the reference work slows down more than the game does. Compare figures only between runs made alternately.
- From now on the logs of `main` hold this test's figures, so a step shows without a new measurement.

Sessions: step subagent of [manager](https://claude.ai/code/session_01PNJvEpYCNTNYR7TWfMZmgv) · [tester](https://claude.ai/code/session_01PNJvEnKR7p7zi4Lx1Q7DTM) · [reviewer](https://claude.ai/code/session_01PNJvEpPP3PJQC1VBy8pQAU) · [orchestrator](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 32.3k tokens written (≈ 50 pages) · 6.7M read · $4.17 at 2026-12 prices, 19:11 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoFT2DufgGTW4J3sWm","role":"manager","written":32348,"read":6732917,"usd":4.16787272,"model":"opus","at":"2026-12-25T19:11:30Z"} -->

https://claude.ai/code/session_01PNJvEpYCNTNYR7TWfMZmgv

---
_Generated by [Claude Code](https://claude.ai/code)_
