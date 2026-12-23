# test(launcher): the GIF tests play the same run on a slow machine

*Pull request [SMB-M87/Kinetra-Lab#1652](https://github.com/SMB-M87/Kinetra-Lab/pull/1652), merged 2026-12-23 from `fix/1644-gif-button-test`.*

## What and why

Closes #1644

The GIF button test plays each lab twice, once with the press and once without, and compares the kept frames. Demo, Dotio, Evo and i4sim measure on the wall clock what a tick costs and drop the ticks that do not fit in a frame (`frame_tick_limit()`). On a machine that stalls for a moment, one of the two runs therefore plays fewer ticks, and every frame after that differs. The GIF feature is not at fault.

The switch for this exists: `kinetra_lab::Session::run_every_due_tick()`, which other tests that compare runs already use. `GifRun`, the helper of all GIF window tests, now turns it on. It also takes the time limit off Skatepark's shading, the other wall-clock limit in these labs. The comparison itself is unchanged: every kept frame, pixel for pixel. When a frame differs, the test no longer prints all its pixels (2.6 MB a line in CI's log).

Two tests from the tester guard it: a GIF run plays every tick a long frame owes, in each lab that otherwise drops ticks (it fails without the switch on any machine, stalled or not), and the button leaves a running Demo and i4sim as they were, which the first test plays paused.

What the CI logs show, and how it fits:

- Only Evo (jobs 158615040473, 158590936045) and Dotio (158656880285, and 158681073619 on UCRT64 as reported in the issue) failed, never Reversi, which has no tick limit.
- From the first frame that differs, no later frame matches again: lost ticks are not made up.
- In the two Evo jobs the same picture sequence appears once in the run with the press and once in the run without it, so the press is not what changes the run.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The issue's "passes many times in a row on CLANG64 under load" (orchestrator 25, 23 December) | Replaced by: no run fails under process stalls on Linux with the fix (0 of 42, against 13 of 22 without), and a test that fails without the switch on any machine runs in Windows CI. No temporary repeated run on CLANG64 | The new test checks the cause itself, dropped ticks, on every CI run; a repeated run would only sample its effect |

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py`)

**Reproduced on Linux** by stalling the test's process with `SIGSTOP` and `SIGCONT` at random moments (a fixed seed per run), before and after the change:

| Test binary | Runs for / stalls for, on average | Failed |
| --- | --- | --- |
| Before | 6 ms / 20 ms, one at a time | 3 of 4: Dotio from frame 12 or 13, Evo from frame 6 or 11, each through 18 |
| Before | 6 ms / 20 ms, four at a time | 5 of 10 |
| After | 6 ms / 20 ms, four at a time | 0 of 20 |
| After | 4 ms / 40 ms, four at a time | 0 of 10 |

- `ctest --preset graphics -L graphics -R 'kinetra_graphics|kinetra_smoke:launcher'`: 64 of 64 passed at ac8abc3e, 66 of 66 with the tester's two tests at 04231b81 (run by the tester); 66 of 66 again after `main` was merged in at 57ad48c2.
- `ctest --preset dev -R '^kinetra_launcher:'`: 37 of 37 passed at ac8abc3e.
- `clang-format --dry-run --Werror` on the changed file, `tidy_changed.py`, `check_math.py`, `check_logic_io.py`, `check_docs.py` (its wiki checks were skipped: no `origin/wiki` here), `check_copies.py` and `check_comments.py`: passed.

The tester repeated the stalls independently: 5 of 8 failed without the change, 0 of 12 with it, and 0 of 12 of the two new tests.

**What only Windows CI can prove:** the test has not run on Windows under load here. That a stall is what happened in the failed jobs is inferred from the matching pattern; the logs hold no tick counts. Both Windows jobs were green on 46392a44, the new tick test included. A green run shows that the test passes there, not that it never fails again; that takes the runs that follow on `main`. The issue's second *Done when* was [replaced by the orchestrator](https://github.com/SMB-M87/Kinetra-Lab/issues/1644#issuecomment-7999614999) for this reason.

**One red job that is not from this change:** `windows (UCRT64)` failed on ac8abc3e in Skatepark's `A file dropped in WATCH asks first when your own park is not saved` (`labs/skatepark/tests/parks_sharing_tests.cpp:717`), filed as #1657. The GIF button test passed in that job.

## Review notes

### For the next worker

A test that compares two runs of a lab session needs `run_every_due_tick()`; `fix_frame_times()` fixes only the frame times, not the ticks per frame.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmJhg7sVGyggVbgctR) · [tester](https://claude.ai/code/session_01PNJvEpK7pU96Ey2nEbaWAa) · [reviewer](https://claude.ai/code/session_01PNJvEoUhVjSLVqXoKgav89) · [orchestrator](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse)

Effort: 49.6k tokens written (≈ 76 pages) · 17.2M read · $7.93 at 2026-12 prices, 17:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmJhg7sVGyggVbgctR","role":"worker","written":49616,"read":17176004,"usd":7.93,"model":"opus","at":"2026-12-23T17:44:00Z"} -->

https://claude.ai/code/session_01PNJvEmJhg7sVGyggVbgctR

---
_Generated by [Claude Code](https://claude.ai/code)_
