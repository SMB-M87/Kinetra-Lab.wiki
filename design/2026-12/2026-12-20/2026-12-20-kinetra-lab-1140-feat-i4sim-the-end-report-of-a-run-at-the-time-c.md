# feat(i4sim): the end report of a run, at the time cap and on request

*Pull request [SMB-M87/Kinetra-Lab#1140](https://github.com/SMB-M87/Kinetra-Lab/pull/1140), merged 2026-12-20 from `feat/494-i4sim-end-report`.*

## Problem

A window run of i4sim ended in silence: at the time cap the simulation turned `finished`, the HUD said PAUSED, and nothing else happened. The run's result lived only in batch mode's `summary.json`, and three of the four parts the report needs (the busiest places summed over the run, waiting and contacts per mover, the stalls with their place) were not in it. A blueprint without `timeCap` never ends, so a report only at the cap would never show there.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which sketch | **B, the report on request, also at the cap** ([sketch](https://claude.ai/artifact/NMKzThu8j1bMDD51HsicrD#artboard-OnRequest)) | The user's answer in the orchestrator's form, 2026-12-20 01:58 UTC: eindrapport = "B: rapport op verzoek". A and C were not chosen. |
| When it opens | By itself when the run reaches its time cap (once; P reopens it), and at any moment with P or the REPORT button; the run waits under it | Many blueprints have no cap; the user asked that the report be reachable by touch on a phone, so a button, not only P |
| Where the REPORT button sits | On the toolbar, right of where DEBUG shows, drawn as DEBUG is | A fixed place whether debug mode is on or off; same look and size as the toolbar |
| The action at the cap | CLOSE, not RESTART | The shared end screen counts a click anywhere on its backdrop as its action; a restart there would wipe the result by accident. R restarts once closed |
| One source for screen and file | A headless `run_report(const Simulation&)` in i4sim's logic; `Simulation::dump` writes `summary.json` from it and the window shows it | The screen and the file cannot disagree |
| Busiest places | A presence count per floor cell, one per mover per tick, kept by `FloorPlan` | The live heatmap is rebuilt every period and keeps nothing; a tick count is exact and does not depend on the heatmap setting |
| Stalls | The stall detector keeps a record of each stall (start, end, mover, reason, blocker, place) always, not only while the event log records; at most the 64 longest, and a count of all | Bounded memory over a 5-hour run; the screen shows the four longest |
| Throughput over time | Bins of 10 s to 2 h, the smallest that gives at most 48 bins over the run, from the finished products' times; past 96 h the bin grows in steps of 2 h, so the plot never has more than 48 bins | The plot stays readable for a 50 s and a 5 h run alike |
| The clock under a step change | `Simulation` keeps every step change (tick, time, rate before) and `time_at(tick)` gives any tick its time; the bins, a stall's clock time and its length use it | The tester found that a STEP change mid-run misplaced products and gave stalls the wrong times; one kept change was not enough for older ticks |
| Busiest places under a step change | Still one count per mover per tick | The view shows shares of the run, and a step change is a debug setting; a tick count stays exact and integer |
| State | The new counts are part of the i4sim state, which goes to version 3; the fingerprint is unchanged | A restored run reports the same as the run it came from; recorded runs (`tests/records`) still replay |
| Comparison with an earlier run (#475) | Left out: #1133 | #475 has no store yet (paused); `EndFigure::comparison` is ready for it |
| Save as a picture | Left out: #1134 | No picture writer outside `tools/capture`, and the store is text-only |
| Shared component | Used as it is (`kinetra/runtime/ui/end_screen.h`, #476) | No engine change and no Kinetra pull request |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A stall is kept with its mover, place, reason, blocker and length without the event log, and ends | `the run report keeps each stall with its mover, place and length without the event log` | unit |
| Throughput bins add up to the finished products; presence adds up to movers × ticks; waiting and contacts per mover equal the run's | `the run report adds up to the run: …` | unit |
| The throughput bin grows with the run, also past two days | `the throughput bin grows with the run …`, `the throughput bin is the smallest that fits …` (tester), `past two days the throughput bin grows in steps of two hours …` | unit |
| Bins and stalls follow the run's clock across a step change; the clock survives a restore | `the throughput bins follow the run's clock when the step rate changes mid-run` (tester), `each tick keeps the time of the step rate it ran at, …`, `a stall's clock time and length follow the step rate it ran at` | unit |
| An empty run, the longest waiters, more stalls than kept | the tester's three tests in `simulation_tests.cpp` | unit |
| `summary.json` carries the report's numbers | `a run exports its summary` (extended) | unit |
| A snapshot keeps the report | `an i4sim snapshot keeps the run report: stalls and the busiest places` | unit |
| The screen shows the numbers, throughput beside the busiest places, the movers and stalls | `the end report names the run and shows its numbers, …` | presentation |
| P opens it over a paused run; P closes it after its lock; the run goes on | `P opens the report so far over a paused run, …` | presentation |
| The REPORT button opens it by mouse and by touch; the world does not take the press | `the REPORT button opens the report by mouse and by touch, …` | presentation |
| At the time cap it opens by itself, once, and P reopens it | `a run that reaches its time cap opens RUN COMPLETE by itself, once` | presentation |

## What and why

Closes #494

When an i4sim run reaches its time cap, the window now shows an end report instead of nothing, and the same report opens at any moment with P or the REPORT button on the toolbar (mouse or touch). It is the shared end screen of #476, filled with i4sim's report: finished products, per hour, contacts, safety stops, stalls, the longest stall, waiting and movers; throughput over time beside the busiest places summed over the run; the movers that waited most with their contact ticks; and the longest stalls with their time, mover, the producer they were near and their length. The numbers come from one headless `run_report`, which also writes `summary.json` (new fields: `finished`, `waitingShare`, `throughput`, `presence`, `stallCount`, `stalls`, and `waitingSeconds` and `contactTicks` per mover). The run collects what was missing: a presence count per cell, and a record of each stall that no longer needs the event log. The settings panel lists `P  REPORT`; the guide has cards for the button and the report.

Nothing is saved by the window; batch mode writes `summary.json` as before. The web build runs the same screen (the button is how a phone reaches it).

## Release video

- **Title card** The end report of a run
- **Plain narration** Run `1680x960-` (its time cap is 50 s): when the cap is reached, the report opens by itself and shows how many products were finished, how many per hour, where the movers spent their time, who waited most and where they stalled. On a main blueprint, press REPORT mid-run: the factory pauses under the report and goes on with CONTINUE.
- **Programmer narration** One headless `run_report` builds both the screen and `summary.json`. The floor counts each mover in its cell every tick, and the stall detector keeps each stall with its place, so the report needs no event log.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area, i4sim and build)

- `python3 tools/verify/verify_impact.py --run`: check_docs, check_copies, check_comments passed; dev build of the i4sim and bench targets passed; `ctest --preset dev -R '^kinetra_(i4sim|bench)'` 416 of 417 passed, the one left was `kinetra_i4sim_control_tests`, which the tool's target list does not build: built and run apart, 94 of 94 passed.
- Graphics: `kinetra_i4sim_presentation_tests` 23 of 23 and `kinetra_i4sim_explain_tests` 12 of 12 passed (headless, software GL); `ctest --preset graphics -L graphics -R 'kinetra_i4sim_graphics|kinetra_smoke:i4sim'` 25 of 25 passed.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 15 runs clean (one finding fixed in c3661c3).
- clang-format 23 `--dry-run --Werror` on every changed `*.h` and `*.cpp`: clean; `make_cards.py --check` for i4sim: up to date.
- Batch mode: `kinetra_i4sim --blueprint 4320x2400.json --ticks 24000 --output …` writes the new fields (180 cells, 160 visited; 12 throughput bins of 10 s; 46 stalls with place and blocker).
- After the tester's finding (6308133): `ctest --preset dev -R '^kinetra_(i4sim|bench)'` 427 of 427 passed (control tests built first); `kinetra_i4sim_tests` 193 of 193 with the tester's five; graphics presentation and explain tests passed; check_math nothing new, check_comments, clang-format and `tidy_changed --base origin/main` (15 runs) clean.
- Web build: not built here (no emscripten in this container); CI's `web` job builds it.

## Review notes

Screenshot taken while building (local, not committed): the report so far on `4320x2400` after two simulated minutes; the busiest places show the parking rows and the producer queues.

### For the next worker

- `end_screen_layout().views` is indexed per section, not per view: look the view up at its series' index (`busiest_view`).
- The explain registry a session returns is built during `advance`, before a close at the end of that frame takes effect: check a close one frame later.
- A click anywhere on the end screen's backdrop counts as its action, so keep the action harmless.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmyH9Sn1dp8tCQY8sA) · [tester](https://claude.ai/code/session_01PNJvEoUFCvXqAi2rQkZNsU) · [reviewer](https://claude.ai/code/session_01PNJvEnmorxJD9Yci9AkBEb) · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 176.6k tokens written (≈ 272 pages) · 62.0M read · $19.73 at 2026-12 prices, 03:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmyH9Sn1dp8tCQY8sA","role":"worker","written":176636,"read":62013812,"usd":19.732,"model":"opus","at":"2026-12-20T03:36:39Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
