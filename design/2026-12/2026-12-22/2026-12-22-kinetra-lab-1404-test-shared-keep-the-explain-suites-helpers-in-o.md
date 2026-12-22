# test(shared): keep the explain suites' helpers in one header

*Pull request [SMB-M87/Kinetra-Lab#1404](https://github.com/SMB-M87/Kinetra-Lab/pull/1404), merged 2026-12-22 from `test/1282-explain-helpers`.*

## What and why

Closes #1282

The helpers of the four explain suites exist once, in `labs/shared/tests/include/kinetra_lab/testing/explain_session.h` beside `touch_session.h`: `run`, `rect_of`, `overlap`, `shows`, `count_shown`, `unexplained`, `toolbar`, `check_toolbar`, `click_card` and `toggle_debug_mode`. The suites of Demo, Dotio, i4sim and Evo use it, and so does Dotio's `map_tests.cpp`. The step itself takes out 180 lines (181 in, 361 out); the tester then added a suite of 14 tests for the helpers, `kinetra_lab_explain_session_tests`. No test case changed what it checks.

This branch was built on #1393, which is in the train now, so the diff shows this step alone.

The copies were not all equal. Where they differed:

| Helper | Difference | Now |
| --- | --- | --- |
| `toolbar`, `check_toolbar` | Evo's toolbar is wider by its STATS button | The right edge is an argument; it defaults to the DEBUG button's edge, and Evo passes its own |
| `click_card` | Each lab moved the pointer to its own resting place; Evo's had no `nth` | The resting place is an argument, and `nth` defaults to the first |
| `rect_of` | Demo's returned the last entry with a card, the others the first | The first. A temporary check in Demo's suite found exactly one entry at each of its `rect_of` calls, so its result is the same |
| `shows` | Evo's looks only at the screen, or with an argument only at the world; the others look at both | Shared for the other three. Evo keeps its own, because the shared one would make its 94 lines that use it check less |

## Verification

Risk level: Full (`verify_impact.py --base eac97392`: rows of more than one area)

All on 8aed96ad17935512993743110e3cabb9f547988d.

**The same cases and assertions.** Each changed test program was built from the base (eac97392) and from this branch and run whole, the `long` suite included; every case passes in both.

| Program | Cases before | Cases after | Assertions before | Assertions after |
| --- | --- | --- | --- | --- |
| `kinetra_demo_explain_tests` | 10 | 10 | 299 | 299 |
| `kinetra_dotio_explain_tests` (with `map_tests.cpp`) | 44 | 44 | 1688 | 1688 |
| `kinetra_i4sim_explain_tests` | 16 | 16 | 3947 | 3947 |
| `kinetra_evo_explain_tests` | 147 | 147 | 79026 | 79026 |

**Build and tests.** `cmake --build --preset dev --target <targets>` with every target that `verify_impact.py --base eac97392` names, without warnings; then `ctest --preset dev-fast -j3 -R '<its expression>'`: 2132 of 2153 passed. The 21 that failed are all of `kinetra_i4sim_pressure`, which this change does not touch: they could not find their blueprint, because that test locates it with `__FILE__` and the build ran with `CCACHE_BASEDIR` set, which makes that path relative. With that one file compiled again without the variable, `ctest --preset dev-fast -j4 -R '^kinetra_i4sim_pressure:'` passes 21 of 21. `dev-fast` leaves out the tests labelled `soak` or `slow`; those did not run. The `graphics` preset was not built, because no row for these paths names it.

**Checks**, clean: clang-format 23.1.5 on the six files, `tidy_changed.py` (5 runs), `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py` and the tests in `tools/verify/tests`.

**After the tester's push**, on a5070ded4ad3cb6513835fd0fef4aabbe192b8b9 (its 14 tests, and the include it found missing from `explain_session.h`): `cmake --build --preset dev --target kinetra_lab_explain_session_tests kinetra_demo_explain_tests kinetra_dotio_explain_tests kinetra_i4sim_explain_tests kinetra_evo_explain_tests`, then `ctest --preset dev -j3 -R '^kinetra_lab_(explain_session|guide):|^kinetra_(demo|dotio|i4sim|evo)_explain'`: 231 of 231, the `long` ones included; the checks above clean again.

**CI.** The first attempt failed in `changes`, step *Documentation links*, with exit code 1 and no message. The same commands pass locally on the same commit, and the failed jobs passed on their second attempt; the cause was not found.

## Review notes

- `overlap` is also defined in tests outside the issue's scope (Dotio's `presentation_tests.cpp` and `replay_studio_tests.cpp`); they are left as they are.

### For the next worker

- A test that uses `__FILE__` fails in a build with `CCACHE_BASEDIR` set. Today that is only `labs/i4sim/tests/pressure_tests.cpp`: touch it and rebuild its target with the variable unset.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY) (this step in its subagent) · [tester](https://claude.ai/code/session_01PNJvEnMztr4G7fhBm9f76u) · [reviewer](https://claude.ai/code/session_01PNJvEmvtnd8Ao9cTYfVh1C) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
