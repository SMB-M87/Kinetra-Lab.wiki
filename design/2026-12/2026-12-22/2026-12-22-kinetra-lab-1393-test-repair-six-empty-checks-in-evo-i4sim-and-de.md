# test: repair six empty checks in Evo, i4sim and Demo

*Pull request [SMB-M87/Kinetra-Lab#1393](https://github.com/SMB-M87/Kinetra-Lab/pull/1393), merged 2026-12-22 from `test/1274-empty-checks`.*

## What and why

Six tests in Evo, i4sim and Demo passed even with the behaviour in their name removed. Each now checks that behaviour, and each was seen to fail once with the product code broken. Only test files change.

Closes #1274

| Test | It checked | It checks now | The change to the product code that makes it fail |
| --- | --- | --- | --- |
| Evo, `explain_tests.cpp`: a second finger on the sheet beside a held tool places nothing | `scattered`, which only food raises, while STONE is held | `hand_stones`, with a camp under the finger; with the sheet closed the same finger does give stone | `src/presentation/session.cpp`, `on_chrome`: leave the statistics sheet out |
| i4sim, `presentation_tests.cpp`: a long message wraps onto a taller card inside the room | `hud_place`, which never reads the message | The message card: inside the window, as wide as a short message's card, and taller | `src/presentation/hud.cpp`, `message_card`: cut the message to nine characters (the height check fails); lay it out in twice the window's width (the right-edge check fails) |
| i4sim: a shift-click still sends the mover | One chip, true before the click | Within 10 simulated seconds a mover stands on the clicked aisle, which lies off the corridor | `src/controller.cpp`: a shift-click no longer calls `move_to` |
| i4sim: while comparing, the chip closes the aisle and the comparison goes on | Only that the comparison goes on | Also that the tapped aisle, and no other, is closed, seen in the single view after the comparison | `src/presentation/session.cpp`, `watch_chip`: no `disrupt` while comparing |
| Demo, `world_classes_tests.cpp`: a trip's planner smooths its route | `fallbacks >= 0` | The planner's count equals the sum that `smooth_path` reports for the same routes, and that sum is above zero | `include/demo/world/route.h`: do not add `path.fallbacks` |
| Demo: reciprocal avoidance escapes an overlap within one reference tick | A setting against the constant it was given | Two agents that overlap move apart to exactly touching plus clearance in one reference tick, at 60, 120 and 240 ticks per second | `src/world/tick.cpp`: `overlap_horizon = context.dt` (fails at 60 and 240) |

The tester added five checks, each seen to fail once with the change it names in [its comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1393#issuecomment-7958305888): i4sim sends the selected mover alone, and its chip closes and opens the tapped aisle alone; Evo still places stone on the meadow above the open sheet; Demo counts the fallbacks after a departure, and two overlapping bodies come apart at every tick rate.

i4sim's test of the touch HUD's margins (#1156) looped over a message that `hud_place` ignores. That loop and the word "message" in its name are gone; the wrapped message is checked in the test above.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/scrub-labs`: rows of more than one area, and i4sim's graphics row).

This is a train step, so CI runs only the light checks and the local run is the build evidence, on a07ea3b9:

- `cmake --build --preset dev --target <the targets verify_impact names for evo and demo>` and `cmake --build --preset graphics --target kinetra_i4sim_presentation_tests kinetra_i4sim`: built, no warning in the log.
- `ctest --preset dev-fast -R '<verify_impact's evo and demo expression>'`: all 1098 selected tests passed. The run was split in three for time: 667 one at a time, until I stopped it with test 801 running, then the other 431 with `-j4 -I` (298 and 133). The logs together cover every selected test number. `dev-fast` leaves out the tests labelled `soak` or `slow`; those did not run.
- `ctest --preset graphics -L graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim'`: 69 of 69 passed.
- `clang-format --dry-run --Werror` on the three files, `tools/tidy/tidy_changed.py`, `tools/math_check/check_math.py`, `tools/logic_io/check_logic_io.py`, and Kinetra's `check_docs.py`, `check_copies.py` and `check_comments.py`, each against `origin/integration/scrub-labs` where it takes a base: clean.
- Each change in the table above was made locally, its test failed on the new check, and the code was restored. None is committed.

After the check rounds:

- On cb072712 (the tester's push): `kinetra_demo_tests` 113 of 113 and `kinetra_evo_explain_tests` 147 of 147 (`dev`), run directly.
- On eac9739262594306009dd6221eff09a2bf9672ed (the fixes, in i4sim's test file only): `kinetra_i4sim_presentation_tests` 69 of 69 (`graphics`), run in two halves; clang-format, `tidy_changed.py`, `check_math.py`, `check_docs.py`, `check_copies.py` and `check_comments.py` clean.

## Review notes

- The repaired tests found no bug in the product code.
- The overlap test raises `max_acceleration` to 1000. At Demo's own limit of 12, two agents cannot leave a visible overlap within one tick, so the limit would hide the horizon the test is about.

### For the next worker

- Showcase scenes such as `corridor-passing` give their movers manual goals from the start, so the card `i4sim.object.mover_manual` does not show that a click sent a mover.
- While i4sim compares, no world object is registered for explaining; end the comparison first to see the floor's state.
- `ctest -I` counted positions 133 below the printed test numbers here, so compare the numbers in the log with `ctest -N` after a split run.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY) (this step in its subagent) · [tester](https://claude.ai/code/session_01PNJvEmrXMAnM1CXhxhWchR) · [reviewer](https://claude.ai/code/session_01PNJvEkG4QQDH6fbw82Eaa7) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEnhRCcCBpgQUgguQTY

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
