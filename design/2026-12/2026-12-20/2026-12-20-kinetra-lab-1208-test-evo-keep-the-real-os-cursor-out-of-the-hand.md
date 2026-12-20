# test(evo): keep the real OS cursor out of the hand-ring tests' race

*Pull request [SMB-M87/Kinetra-Lab#1208](https://github.com/SMB-M87/Kinetra-Lab/pull/1208), merged 2026-12-20 from `fix/1186-evo-mouse-test-flaky`.*

## Problem

The Evo graphics test "the hand's ring follows a mouse that has moved, and stays away once a finger has touched the screen" failed once on Windows (UCRT64) with `REQUIRE( 128 == Approx( 640 ) )` after the synthetic finger was polled.

**Cause.** The two hand-ring tests warp the **real OS cursor**, which every process on the desktop shares, and `Window::poll` reads it back each frame through `SDL_GetMouseState`. That breaks in two ways:

1. **Across processes.** `doctest_discover_tests` makes every test case its own ctest process, and the `windows-native` test preset runs 4 at once (`jobs: 4`). While this test runs, its sibling "the hand's ring waits for a pointer" can warp the shared cursor in another window. Windows then sends this window a `WM_MOUSEMOVE` or `WM_MOUSELEAVE`. SDL 2.32.10 drops only the `WM_MOUSEMOVE` messages timed up to 1 ms after *its own* warp (`SDL_last_warp_time`), and `WM_MOUSELEAVE` reads `GetCursorPos`. So the other process's cursor position becomes this test's mouse.
2. **Off the desktop.** The sibling test warps to client (0,0) of a 1280×800 window. A GitHub Windows runner's desktop is 1024×768, so the centred window starts at screen x = −128. `SetCursorPos` clamps the cursor to screen (0,0), while SDL reports the unclamped (0,0). In this test's identically placed window, screen x 0 is **client x 128**: the value in the failure. The sibling test can fail the same way on its own (`128 == 0`) once the OS reports the clamped position.

Linux CI never sees this: its graphics presets use SDL's `offscreen` driver, whose mouse is private to each process.

The suggested fix (push a synthetic `SDL_MOUSEMOTION` instead of warping) does not work: `SDL_PushEvent` never changes the state that `SDL_GetMouseState` returns, so `Window::poll` would still read the real cursor. A later OS message would still overwrite it too.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Concurrency | `RESOURCE_LOCK os_cursor` on every test of `kinetra_evo_presentation_tests` (`labs/evo/CMakeLists.txt`) | The OS cursor is a desktop-wide resource; the lock is ctest's way to say so. It covers the whole executable, so a future Evo test that moves the cursor is covered too; a filter by test name would drop it silently. Cost: the 51 Evo graphics tests no longer run alongside each other (about 6 s sequential on Linux); they still run alongside the other executables. |
| Off-desktop warp | The corner test's window is 960×600 instead of 1280×800 | Its client (0,0) is then on a 1024×768 desktop, so the OS cursor ends where SDL says. What it checks (no green ring at the corner before the mouse moves) is unchanged. |
| Guards (tester, 34e59d0) | `warp_on_desktop` in both hand-ring tests requires the warp target on the window's display; ctest case `kinetra_evo_graphics_cursor_lock` (`labs/evo/tests/cursor_lock.cmake`) fails when an Evo graphics test lacks `RESOURCE_LOCK os_cursor` | The off-desktop half now also fails on Linux CI (the offscreen driver reports the same 1024×768 display), and a new Evo graphics test cannot escape the lock unnoticed |
| Nothing in `labs/evo/src` or `labs/evo/include` | Unchanged | Evo reads the shared cursor correctly; the fault is in the tests' setup. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Cause reproduced | Linux, SDL `x11` driver on a 1024×768 Xvfb shared by both tests, before the fix | Manual |
| The two tests pass many times in a row under parallel ctest | `ctest -R "hand's ring" -j8 --repeat until-fail:100` on that Xvfb | Manual |
| The lock is needed even with the corner fix | The same concurrency without the lock | Manual |
| A warp target off the display fails at once | `warp_on_desktop` (corner window back to 1280×800 fails) | Full |
| Every Evo graphics test holds the lock | `kinetra_evo_graphics_cursor_lock` (lock renamed or include removed fails) | Full |
| Evo still passes | The branch verification | Full |

## What and why

Closes #1186

Test-only: both hand-ring tests keep every assertion; the corner test's window is 960×600, and both gain a `warp_on_desktop` precondition. A new ctest case guards the lock. Nothing is skipped, disabled or loosened.

## Verification

Risk level: Full (`verify_impact.py`: `labs/evo/CMakeLists.txt` and `labs/evo/tests/presentation_tests.cpp`, rows of more than one area).

- **Reproduced on Linux** with SDL's `x11` driver on one 1024×768 Xvfb display. This stands in for the Windows desktop: the window is likewise centred and larger than the screen, with no window manager. Before the fix, the failing test looped 40 times while the sibling looped beside it: **2/40 failed with exactly `128 == Approx(640)`**. Run once through ctest, the sibling test also failed on its own with `128 == 0`.
- **Lock needed:** with only the 960×600 change and no lock, the same concurrent loop failed **6/40** with `160 == Approx(640)`. 160 = (1280 − 960) / 2, the sibling window's (0,0) seen from this window.
- **After the fix:** `ctest -R "hand's ring" -j8 --repeat until-fail:100` passed: 100 runs of each test, with the lock serialising them.
- `verify_impact.py --run --graphics`: check_docs, check_copies, check_comments, the dev and graphics builds, and `ctest --preset graphics -L graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'` (55/55 on debe53e; 56/56 on 34e59d0 with the lock guard, tester's run) passed. `ctest --preset dev -R '^kinetra_evo'` first failed only on `kinetra_evo_explain_tests_NOT_BUILT`, because the command list does not build that target. After `cmake --build --preset dev --target kinetra_evo_explain_tests`, it passed 565/565.
- clang-format `--dry-run --Werror`, `tidy_changed.py --base origin/main` (clean), `check_math.py --base origin/main` (nothing new).
- **Not reproduced:** on Windows itself. The runner's 1024×768 desktop, the SDL 2.32.10 Win32 paths (`WIN_SetCursorPos`, the `SDL_last_warp_time` filter, `WM_MOUSELEAVE`) and the `jobs: 4` preset are reasoned from code; the Windows CI jobs on this pull request are the check there.

## Review notes

### For the next worker

- A graphics test that warps the cursor with `SDL_WarpMouseInWindow` touches a desktop-wide resource on Windows. Give it `RESOURCE_LOCK os_cursor`, and keep its warp target on a 1024×768 desktop; `warp_on_desktop` and `labs/evo/tests/cursor_lock.cmake` fail if it does not.
- To reproduce Windows cursor races on Linux, run the test with `SDL_VIDEODRIVER=x11` on one shared `Xvfb :N -screen 0 1024x768x24`; the presets' `offscreen` driver hides them.
- `verify_impact.py`'s Evo dev command list misses `kinetra_evo_explain_tests`, so `ctest --preset dev -R '^kinetra_evo'` reports it as NOT_BUILT in a fresh tree.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnAv8rST2WrGztddd5) · [tester](https://claude.ai/code/session_01PNJvEpSoAkeXUs6jREr9uN) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: 35.5k tokens written (≈ 55 pages) · 11.2M read · $3.82 at 2026-12 prices, 21:17 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnAv8rST2WrGztddd5","role":"worker","written":35512,"read":11204699,"usd":3.82017992,"model":"opus","at":"2026-12-20T21:17:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
