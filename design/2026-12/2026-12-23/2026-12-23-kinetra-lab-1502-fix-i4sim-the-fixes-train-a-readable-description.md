# fix(i4sim): the fixes train: a readable description, reasons for stalls, routes that turn with the floor

*Pull request [SMB-M87/Kinetra-Lab#1502](https://github.com/SMB-M87/Kinetra-Lab/pull/1502), merged 2026-12-23 from `integration/i4sim-fixes`.*

## What and why

Closes #380
Closes #1150
Closes #1292

This brings the train of i4sim's three fixes to `main` in one merge. Each was tested and reviewed in its own pull request.

- **#1292** (#1435): a showcase's description wraps to the window's width instead of running off the right edge of a narrow window.
- **#1150** (#1443): a stall line in the end report says why the mover stood still and who blocked it, for example `still on · first blocked by M4`. The wording was chosen by the orchestrator; the user has not seen it yet.
- **#380** (#1461): the switch `numerics.route_ties_by_travel` makes routes, the heatmap and waiting places turn with the floor. It is **off by default**, so no recording changes; turning it on belongs to #245. `snapshot_version` goes from 4 to 5, so a snapshot saved by an older build is refused.

**What no step reviewed: two merges of `main`**

f009487c merges `main` at f8096b68, with the 2D, 2.5D and 3D views (#1447) and the toolbar above an end screen (#1469). 06e4d5a3 merges it at 9638b62d, with the GIF button (#1388). `external/Kinetra` is the same on both sides, 5ca6725a, so this pull request does not move it.

| File | Train | `main` | Settled |
| --- | --- | --- | --- |
| `session.cpp`: the frame, input and toolbar | Removed the member `report_screen_`; `report_` alone says whether the report is open | New lines that ask `report_screen_`, one of them without a conflict marker (`settings_.update_debug`) | `main`'s lines, asking `report_`, which is set and cleared at the same moments |
| `session.cpp`: `report_frame` | `fitted_report_screen` picks the report with or without reasons | `ui::end_screen` also gets the toolbar's targets, GIF among them | Both. The targets only take presses; `end_screen_layout` does not use them, so the fitting needs no change |
| `end_report.h`, `end_report.cpp` | `fitted_report_screen` and a second argument for `end_report_screen` | The REPORT button moves aside for GIF | Both |

Against `main`, `session.cpp` now differs by #1443's change only.

**Read for faults without a conflict.** In `hud.cpp`, `main` takes the room between the touch controls from Kinetra's `free_span`, and the train's wrapping uses the width that follows from it. `main` changed nothing in `simulation/`, where #380 works.

## Release video

- **Title card** Why did it stop?
- **Plain narration** Film `4320x2400.json` with seed 42, press P after two minutes: the report lists the longest stalls, with the reason where the detector knows one, and the mover in the way where it names one.
- **Programmer narration** The stall detector's diagnosis (reason and blocker) was already recorded per stall; the report now shows it.

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/main`: i4sim's presentation)

Run locally on 06e4d5a3, on Linux without a graphics card:

| Command | Result |
| --- | --- |
| `cmake --build --preset dev`, `--preset graphics`, `--preset asan`, every target | built; `dev` and `asan` do not compile the graphics tests, and `graphics` compiles them without the warning flags, so this missed the error below |
| `ctest --preset graphics -j4` | 3699 of 3699 pass, on software OpenGL |
| `ctest --preset dev-fast -j4` | 3159 of 3159 pass |
| `ctest --preset dev -L '^(soak\|slow)$' -R 'kinetra_(i4sim\|bench\|dotio_bench)' -j4` | 11 of 11 pass |
| `ctest --preset asan -R i4sim -j4` | 495 of 495 pass, the metamorphic, golden and pressure suites among them |
| `tidy_changed.py`, clang-format, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py`, `check_comments.py`, against `main` | clean |

**CI was red on 06e4d5a3, repaired in ce2dfbe9.** Three compilers refused `presentation_tests.cpp`: #1443's test names only the fields it needs of `ReportStall`, and the field `near` had no default. It has one now; nothing else changes. Run on ce2dfbe9:

| Command | Result |
| --- | --- |
| `cmake --build --preset ci --target kinetra_i4sim_presentation_tests kinetra_i4sim` | no warnings, with CI's flags |
| `ctest --preset graphics -R i4sim -j4` | 657 of 657 pass |
| `ctest --preset dev-fast -R 'i4sim\|kinetra_bench' -j4` | 583 of 583 pass |
| Clang 18 with the warning flags over the train's changed `.cpp` files, syntax only | the missing field gone; one `-Wshadow` message is left in `presentation_tests.cpp`, in code of #1469 that CI's Clang accepts |

Not run: Kinetra's own suites, the other labs' `soak` and `slow` tests in `dev`, the rest of the `ci` preset, and the web and Windows presets. CI runs its own on this pull request. `main` has since moved to 1525eb18 (#1492); that is not merged here, and a trial merge has no conflict.

## Review notes

- Outside `labs/i4sim` only `tools/bench/tests/bench_tests.cpp` changes.
- New to review are f009487c, 06e4d5a3 and ce2dfbe9; the rest was reviewed in the three steps.
- The pages for the wiki come after the merge: the switch and the snapshot version (#1461), the report's stall lines (#1443) and the wrapped description (#1435).

### For the next worker

- A test that only the graphics build compiles gets its warnings from the `ci` preset alone: build its target there once before the push.

Sessions: [manager](https://claude.ai/code/session_01PNJvEp5UXQtMfa3UdsXhkr) · [first manager](https://claude.ai/code/session_01PNJvEoPEak4MfEbHdtvxLq) · [reviewer](https://claude.ai/code/session_01PNJvEmg9GkxjkRVJEhgR5y) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM), then [its successor](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: 64.2k tokens written (≈ 99 pages) · 22.9M read · $10.71 at 2026-12 prices, 01:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp5UXQtMfa3UdsXhkr","role":"manager","written":64152,"read":22884141,"usd":10.71,"model":"opus","at":"2026-12-23T01:44:19Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
