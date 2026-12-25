# perf(i4sim): work assigned together skips movers and stations with no way between them

*Pull request [SMB-M87/Kinetra-Lab#1734](https://github.com/SMB-M87/Kinetra-Lab/pull/1734), merged 2026-12-25 from `perf/246-assignment-areas`.*

## What and why

Part of #246.

On a floor where movers cannot reach every station, work assigned together (`"assignment": "together"`) took seconds to minutes per tick. `Production::assign_together` planned a way for every pair of a mover and a station before it learned that there is none, and did so again every 0.15 s while a product and a free mover were left over. #1676 repaired the same thing for `nearest` with the floor's areas; this uses those areas for `together`.

A pair whose mover and station lie in different areas (`FloorPlan::area`) is now left out before any way is planned, and a mover with no open work in its own area does not enter the matching. Each station's goal and area are worked out once per matching, and a mover without work in its area is skipped before anything is filled for it.

Release build (`headless`), 4 cores with nothing else running, except the "before" of the three full floors, which ran once, partly beside a build. Ways planned are calls of `plan_route`.

| `together`, seed 42 | Ticks | Before | After | `nearest` |
| --- | --- | --- | --- | --- |
| Wall between 125 movers and 84 stations | 200 | 4.2 s, 97,125 ways | 3.7 ms, 0 ways | 3.0 ms |
| Wall between 500 and 337 | 200 | stopped after 89 ticks: 408 s, 1,997,500 ways, slowest tick 8.8 s | 60 ms, 0 ways, slowest 0.47 ms | 12 ms |
| Wall between 4,000 and 2,700 (#1642's floor) | 200 | stopped after 7 ticks: 207 s, 112,000 ways, slowest tick 52.5 s | 0.27 s, slowest 3.4 ms | 0.25 s |
| The same floor, longer, with more work open | 4,000 | not run | 5.5 s, slowest 2.8 ms | 5.1 s, slowest 2.9 ms |
| Cut in two with room, work in both parts: 60 movers, 24 stations | 20,000 | 448 ms, 2,325 ways, slowest 10.4 ms | 267 ms, 1,312 ways, slowest 2.0 ms | 0.23 s |
| The same without the wall | 20,000 | 272 ms, 1,395 ways | 273 ms, 1,395 ways | 0.24 s |
| Cut in two and packed, work in both parts: 120 movers, 80 stations | 20,000 | 15.0 s, 193,730 ways, slowest 113 ms | 10.2 s, 93,187 ways, slowest 108 ms | 11.0 s |

The two rows of 4,000 movers are of a9658219, the median of three runs beside another build; the other rows are of 3f1897de. In the longer run daadf7c6, before each station's area was worked out once, took 33.2 s with a slowest tick of 29.1 ms: 36.7, 29.1 and 28.9 ms against 3.0, 2.8 and 2.8 ms, run in turn.

**Not repaired: a packed floor within one area.** There a hemmed-in mover has no free way out although its area is right, and `together` still tries many of them. In the first 200 ticks of an open packed floor with 125 movers and 84 stations it plans 12,844 ways in 5.2 s, slowest tick 603 ms; `nearest` plans 67 in 33 ms. That is the same on both sides of this change, and is the reason the last row gains only a third. An area cannot tell those pairs apart.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What rules a pair out | `FloorPlan::area` differs | It is there since #1676, and different areas mean that neither `path` nor `clear` can succeed. `plan_route` needs a grid path in every setting, path planning off included, so no pair that can be served is dropped |
| Closed aisles | Not part of the area, so still planned | A closed aisle blocks the way only until it opens. The area ignores it, so a pair behind one is asked for again as before; an existing test holds that it is matched within 0.15 s of the opening |
| Movers without open work in their area | Left out of the matching | Otherwise the matching still grows with all free movers: 5.4 s instead of 0.9 s for 200 ticks at 4,000 by 2,700, measured on 3f1897de |
| Equal ways on a cut floor | May go to another mover than before | Leaving pairs out changes the order in which ties are met. On connected floors nothing is left out and every result is the same |

## Verification

Risk level: Targeted (verify_impact.py)

On a9658219:

| Check | Result |
| --- | --- |
| `ctest --preset dev` for `^kinetra_(i4sim\|bench)` and the other applications' bench adapters, long, slow and soak included | 1,103 of 1,103 |
| `ctest --preset graphics -L graphics -R '^kinetra_i4sim'` | 134 of 134 |
| `ctest --preset asan -R '^kinetra_i4sim' -LE soak` | 792 of 792 |
| `tidy_changed.py --base origin/integration/optimisation-geometry-planning` | clean, 2 files |
| `clang-format --dry-run --Werror`, `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `check_test_input.py` | nothing new |

**Results on connected floors, before against after:**

- `planning-assignment.json`, its five floors, both variants (`nearest` and `together`), seeds 1 to 3: 30 runs, all 76 columns of `runs.csv` equal except `elapsed_ms` and `ticks_per_second`; event logs and `recording.csv` byte-identical. Run for 3f1897de against the base, and again for a9658219 against daadf7c6 with the same outcome.
- `standard.json`, on 3f1897de only: 400 runs, equal in the same way, and every run equals `standard.recording.csv`.

**Results on cut floors, on 3f1897de:** a scratch build ran the old and the new rule from the same state at every assignment, on 400 `room_floor` seeds with two sets of motion settings, and on the cut and open floors of the table. In over 37,000 assignments both served the same stations with the same total way. In 35 of them, all on the packed floor cut in two, an equally short pairing picked other movers.

**New tests**, both of which fail without the change on their limit of 20 s:

| Test | Without the change | With it |
| --- | --- | --- |
| Work assigned together goes on at once on a full floor whose stations no mover reaches | `headless` 152 s; `dev` stopped at 280 s | 0.02 s; 0.14 s |
| On a floor cut in two the movers of each part get the work of that part | `headless` 29 s with half of its present ticks | 0.07 s with all of them |

## Review notes

- Check: Targeted, 1 finding. Fixed in a9658219: the matching no longer works out goals and areas per mover. The check also added three tests in daadf7c6.
- The tests rest on a time limit, as #1676's does: no counter of planned ways is open to a test, and adding one to the simulation for this alone seemed too much. The second also checks who serves what, which was right before too.
- Neither new test needs a line in `over_budget.txt`: in Release they take less than 0.1 s. That was measured alone, not in a full Release run.
- Not run: CI's presets, the soak suite in `asan`, the 30 seeds of the experiment; on a9658219 also `standard.json` and the comparison on cut floors.

### For the next worker

- `together` on a packed floor is the open cost, see above; #1677 is about the same hemmed-in movers in the constructor.
- `kinetra_i4sim_motion_benchmark --walled` times `nearest` only: it has no option for `together`. The figures here come from a scratch program.

Sessions: [manager](https://claude.ai/code/session_01PNJvEonJej65N1vbajHEwh) · [orchestrator](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 210.7k tokens written (≈ 324 pages) · 32.9M read · $38.30 at 2026-12 prices, 17:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEonJej65N1vbajHEwh","role":"manager","written":210715,"read":32904326,"usd":38.3,"model":"opus","at":"2026-12-25T17:35:00Z"} -->

https://claude.ai/code/session_01PNJvEonJej65N1vbajHEwh

---
_Generated by [Claude Code](https://claude.ai/code)_
