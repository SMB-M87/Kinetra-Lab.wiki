# feat(i4sim): say why a mover stalled and who blocked it in the end report

*Pull request [SMB-M87/Kinetra-Lab#1443](https://github.com/SMB-M87/Kinetra-Lab/pull/1443), merged 2026-12-22 from `feat/1150-stall-reason`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Form | The reason follows the length: `0:00:10  M2 near Kuka_1 · 2 s, still on · first blocked by M4` | The form of step 2 in the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/380#issuecomment-7963525045) |
| Words per reason | stationary blocker: *blocked by M4*; opposing mover: *head-on with M4*; pushed back: *pushed back by M4*; oscillating: *back and forth*; unknown: nothing. While the stall is still on, the first three start with *first*: *first blocked by M4*, *first head-on with M4*, *first pushed back by M4* | Each reads as an answer to "why did it stand still", and the names of `summary.json` do not |
| A blocker that is not known | The reason alone: *blocked*, *head-on*, *pushed back*, with *first* before it while the stall is still on | The reason still helps. A blocker index outside the fleet counts as not known, as in `summary.json` |
| *Back and forth* and an unknown reason | Never a blocker | The detector sets no blocker for either |
| A stall that is still on | The cause at the start, worded with *first*: the reason and blocker of the moment the stall was detected, not renewed while it lasts | It answers why the mover came to stand still, and it is the diagnosis that `summary.json` and the inspector hold. The blocker can have left since: [the review](https://github.com/SMB-M87/Kinetra-Lab/pull/1443#discussion_r5023262604) measured 32 of 374 later samples with another blocker and 209 with none. Chosen by the orchestrator on the user's delegation of 2026-12-22, not yet seen by the user |
| Where the reasons do not fit | The report shows its stall lines without reasons as soon as the reasons would push off a section that fits without them | The end screen drops a whole section that does not fit, and a small phone must not lose the stalls to the reasons |

## What and why

Closes #1150

A stall line in i4sim's end report gave the time, the mover, the place and the length. Why the mover stood still and who blocked it went only to `summary.json`. The line now ends with both. `summary.json` is unchanged.

`fitted_report_screen` lays the report out with and without reasons through Kinetra's `end_screen_layout` and picks one. The session calls it in one place, `report_frame`, so drawing, hit-testing and explaining see the same screen; the stored `report_screen_` is gone.

## Release video

- **Title card** Why did it stop?
- **Plain narration** Film `4320x2400.json` with seed 42, press P after two minutes: the report lists the longest stalls, with the reason where the detector knows one, and the mover in the way where it names one. *Back and forth* names no mover, and an unknown reason shows neither.
- **Programmer narration** The stall detector's diagnosis (reason and blocker) was already recorded per stall; the report now shows it.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/i4sim-fixes`)

CI runs only light checks on this base, so these local runs on `dbeab2a0` are the build evidence:

- `cmake --build --preset graphics --target kinetra_i4sim_presentation_tests kinetra_i4sim`, then `ctest --preset graphics -L graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim'`: 88 of 88 pass (ten more than before, from #1435 through the merge of the train).
- `cmake --build --preset dev --target kinetra_i4sim_explain_tests`, then `ctest --preset dev -R '^kinetra_i4sim_explain:'`: 17 of 17 pass.
- `tidy_changed.py`, `clang-format --dry-run --Werror`, `check_math.py`, `check_logic_io.py`, `check_docs.py`, `check_copies.py` and `check_comments.py`: clean.
- Three new cases of the worker in `presentation_tests.cpp`:
  - Every reason, with and without a blocker, each for a stall that has ended and one that is still on; fails when a reason loses its blocker or its words change. With the wording of `bb059821` it fails, and so do the four other cases that show a stall that is still on.
  - At 390x844 and 1280x720, with four long stalls and four disruptions, all five sections stay on the card and the reasons show.
  - At 360x640, with three or four long stalls, the stalls section stays, without reasons; with one long stall the reasons stay. It fails when the report always shows the reasons, which is what `df3b3e9e` did (checked by a mutation, because `fitted_report_screen` does not exist there).
- Four new cases of the tester (`80349dc3`): each line names its own reason and blocker; a real run names a broken mover in the way and both movers of a head-on stall; at every window size the reasons push no section off; the session's own report shows the reasons and leaves them out once the window shrinks.
- Looked at rendered reports (on `803d9e7b`, before the word *first*). At 390x844 and 1280x720: a real run (`4320x2400.json`, seed 42, two minutes), where each line fits on one line, and a made-up report with the longest ids, where a line that is still on wraps at 390 wide and everything stays on the card. At 360x640: that run with reasons and lengths filled in by hand; short stalls show their reasons, long ones show today's lines, and the stalls section is there both times.
- Looked at the new wording at 390x844 on `dbeab2a0`: the same run with three stalls set to still on, and reasons, blockers and one length filled in, by hand, and the made-up report with four long stalls and four disruptions. The lines that are still on wrap onto a second line; no text leaves the card and every section stays.

## Review notes

- On a small phone the reasons go for all stall lines at once, not line by line.
- The wording is the manager's; *first* for a stall that is still on was chosen by the orchestrator on the user's delegation of 2026-12-22, and the user has not seen it yet.
- #1435 also adds cases to `presentation_tests.cpp`; these sit beside the end report's cases and move none.

### For the next worker

- To judge the report's fit, use `i4sim::theme()` and ids such as `APM4230_10`: the default theme and short ids such as `M2` give other heights and hide the wrapping.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoPEak4MfEbHdtvxLq) · [tester](https://claude.ai/code/session_01PNJvEo8KPxxo5YCaD3eQ6U) · [reviewer](https://claude.ai/code/session_01PNJvEmhbpoG3JQvuiRpgY5) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEoPEak4MfEbHdtvxLq


---
_Generated by [Claude Code](https://claude.ai/code)_
