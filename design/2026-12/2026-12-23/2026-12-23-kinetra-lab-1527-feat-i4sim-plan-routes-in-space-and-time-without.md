# feat(i4sim): plan routes in space and time without following them

*Pull request [SMB-M87/Kinetra-Lab#1527](https://github.com/SMB-M87/Kinetra-Lab/pull/1527), merged 2026-12-23 from `feat/246-plan-only`.*

## Problem

i4sim's movers find their way one tick at a time. Step 6 of the plan (SMB-M87/Kinetra-Lab#1428) lets them follow routes planned in space and time. This first half, 6a, builds and measures those plans while nothing follows them, so that 6b starts from known costs and known gaps.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Margin between movers, a departure from D1 | D1's margin, clearance (2 mm) plus braking distance (6.7 mm), on every edge. An edge that enters or leaves a place without room for it drops the braking distance and keeps the clearance | Parked movers stand 5 mm apart, so D1's margin cannot hold there. Where even the clearance does not fit, the mover gets no plan and is counted; the clearance itself is never dropped |
| Horizon | A plan claims 4 s (`planning_horizon_seconds`) and is extended once half of them are used. Where a plan goes after that is known but not claimed | D1 asks for a few seconds, and the horizon decides the cost (table below) |
| End of the claimed part | `Planning::check` says for each plan whether its mover can wait there | 6b must know when a mover cannot simply stop at the end |
| When to plan again | On a new goal, a real conflict with a new claim, a mover more than 0.5 s off its plan, or an extension. A mover without a plan tries again only when the claim that held its place is gone | Compared with trying every 0.5 s, this cut the retries on the two largest floors by about a third and a half |
| Closed aisles | A mover may cross the closed aisle it stands in and no other. When an aisle closes or opens, only plans that cross a closed aisle are made again | The rule of the steering's own router; every other plan and goal stays |
| The gate | No two planned trajectories within the clearance, over the parts they claim | Beyond the horizon nothing is promised |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Nothing changes without planning, and planning changes nothing else | Same run with and without planning: every other column equal | `kinetra_i4sim_bench_adapter`, `plan-only.json` |
| Planned trajectories keep the clearance | Positions sampled every 50 ms on three floors, apart from the engine's own check; gate of 0 on 30 seeds | `kinetra_i4sim`, `plan-only.json` |
| A plan is extended in time | Every plan has more than half its horizon left in every tick | `kinetra_i4sim` |
| A plan knows whether its mover can wait at its end | Against sampled positions, both answers occurring | `kinetra_i4sim` |
| A mover without a plan tries again in time | Its place is never free for more than one tick | `kinetra_i4sim` |
| Aisles that close and open | No plan enters a closed aisle, a mover inside one has a plan out, a plan on the way moves around it, also when its mover lags behind, a goal stays the same goal | `kinetra_i4sim` |
| Movers that stop | Two movers that stop in one tick both keep their place reserved, in either order | `kinetra_i4sim` |
| Movers that drive exactly by their plans | On an open floor and two factory floors none leaves its plan and all keep the clearance | `kinetra_i4sim` |
| Every place can be reached | Each mover to each processing goal and back, two floors in the test, all five in a probe | `kinetra_i4sim` |

## What and why

Part of #246

Adds `planning.cpp` to i4sim's logic: a roadmap per floor and mover size, and a route in space and time per mover, by priority, made when something happens. It uses Kinetra's `roadmap.h` and `reservations.h`. **No mover follows a plan.** The bench variant key `{"planning": {"planOnly": true}}` turns it on and fills 20 new columns; without the key nothing is built or planned.

### What the plans show

`plan-only.json`: five floors, 30 seeds, 120 s, 150 planned runs beside 150 without planning. **No planned conflict in any run, and no other column differs** between a run and its twin.

| Floor | Goals, of which without a plan at first | Plans | New goal / left its plan / retry / extended / displaced | Extensions without a plan | No plan: start taken / goal taken / no route |
| --- | --- | --- | --- | --- | --- |
| `test-environment` | 1957, 883 (45 %) | 6208 | 1957 / 1429 / 1342 / 726 / 754 | 0 of 726 | 379 / 534 / 1826 |
| `1680x960+` | 1937, 194 (10 %) | 4376 | 1937 / 735 / 549 / 633 / 522 | 0 of 633 | 238 / 162 / 553 |
| `3840x2400` | 7091, 771 (11 %) | 20841 | 7091 / 3965 / 1999 / 4976 / 2810 | 25 of 4976 (0.5 %) | 1391 / 647 / 1404 |
| `4320x2400` | 9305, 1280 (14 %) | 73476 | 9305 / 20497 / 10350 / 6330 / 26994 | 62 of 6330 (1.0 %) | 8978 / 2060 / 3295 |
| `8640x4800` | 15160, 1967 (13 %) | 191559 | 15160 / 59333 / 26588 / 17373 / 73105 | 176 of 17373 (1.0 %) | 25975 / 3765 / 6997 |

| Floor | Arrivals | Planned / driven, mean s | Mean difference, s | Plans with a tight start / goal | Plans whose mover cannot wait at the end |
| --- | --- | --- | --- | --- | --- |
| `test-environment` | 911 | 1.23 / 2.48 | 1.33 | 674 / 445 | 15 |
| `1680x960+` | 1344 | 1.30 / 2.33 | 1.06 | 1174 / 845 | 59 |
| `3840x2400` | 4769 | 2.17 / 3.47 | 1.41 | 2814 / 1370 | 458 |
| `4320x2400` | 4693 | 4.36 / 6.90 | 2.60 | 9665 / 3449 | 3666 |
| `8640x4800` | 8411 | 7.22 / 10.18 | 3.12 | 21426 / 328 | 9249 |

A plan is shorter than the drive because the movers still steer by plain A*, and because a plan has constant speed without starting and stopping.

Every place is reachable: 7,794 pairs of a mover and a processing goal, there and back, on the five floors.

### What planning costs

Seed 1, 120 s, one process on a quiet machine. The rate is ticks per second with planning, as a share of plain A* without it.

| Floor | Rate | Simulation / planning, s | Slowest tick, ms |
| --- | --- | --- | --- |
| `test-environment` | 93 % | 0.17 / 0.01 | 0.4 |
| `1680x960+` | 91 % | 0.20 / 0.02 | 0.5 |
| `3840x2400` | 84 % | 0.47 / 0.09 | 1.6 |
| `4320x2400` | 62 % | 0.86 / 0.54 | 5.6 |
| `8640x4800` | 60 % (seeds 2 and 3: 62 %, 61 %) | 3.18 / 2.17 | 8.8 (15.1 on seed 3) |

**Step 6a misses its speed gate, D9's 75 % on `8640x4800`, and step 6b takes that gate over.** Planning stays off by default until it holds. By what started it, a chain of displaced plans counted with its first cause, the 2.2 s are: a mover left its plan 1.10 s, retry 0.45 s, new goal 0.30 s, extension 0.26 s. Movers leave their plans because they do not drive by them. Without that part the rate would be about 75 %: an estimate, which 6b has to confirm.

Where the planner's time goes on `8640x4800`, seeds 1 to 3 together (17,159 plans tried, 14,505 searches, 7.0 s; timers in a copy of the code):

| Part | Share |
| --- | --- |
| Search: when an edge is free (`blocked_departures`), 187 edges per search | 53 % |
| Search: when a place is free (`safe_intervals`) | 9 % |
| Search: everything else (queue, records, memory) | 7 % |
| Building the reservation table anew for each plan (`obstacles`) | 19 % |
| Finding the plans a new claim displaces (`invalidate`) | 4 % |
| Linking start and goal to the roadmap (`trip`) | 3 % |
| Checks at the start and goal, `release`, watching the movers | 5 % |

A search expands 20 places and asks for 187 edges, each against 2 reservations on average. So fewer edge checks per search and a table that is kept between plans are the two places to gain; neither was tried.

The horizons were compared on the engine before the merge (Kinetra f8d312b):

| Horizon on `8640x4800` | Planning, s | Rate | Slowest tick, ms | Extensions without a plan |
| --- | --- | --- | --- | --- |
| 2 s | 1.6 | 65 % | 4.5 | 33 |
| **4 s** | 2.1 | 59 % | 6 | 3 |
| 8 s | 3.5 | 46 % | 16 | 1 |
| No end | 5.9 | 34 % | 32 | none needed |

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/optimisation-geometry-planning`: rows of more than one area). A train step, so the local run is the build evidence.

The checks ran on the merge with the train up to #1450 (fd6146f). The merge commit itself also holds Lab `main` a570f10, which changes four Dotio files and one line of `impact.md`; on it (7262f0b) the i4sim and bench suites without `long` and `soak` passed again, 622 of 622. Before the merge, the full run passed on 05dd75a, and the 300 runs gave the same values on 05dd75a, 7352ae0, de5ab19 and 75eefc1.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target <targets of verify_impact.py>` | passed, warnings as errors |
| `ctest --preset dev -R <regex of verify_impact.py>` | 678 of 678, the `long` and `soak` tests included. One bench adapter test failed at first, on a column position that the merge had moved; it passes with the position corrected |
| `kinetra_bench run labs/i4sim/experiments/plan-only.json` | passed: 300 runs, `planned_conflicts` 0; before the merge, the [Bench run](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51228754445) in CI passed its gate too |
| Planning off against the train (fd6146f): plain A*, every traffic policy, Improved; five floors, 2 seeds, 120 s | 30 runs: every old column and all 30 event logs equal; the new columns are 0 |
| Speed with planning off, `8640x4800`, 3 seeds, 6 rounds, in turn with the train | 0.5 % slower on average, within the spread of 10 to 15 % between rounds |
| Reachability on five floors | 0 of 7,794 pairs unreachable (`test-environment` and `1680x960+` in the test, the larger floors in a probe) |
| `tools/tidy/tidy_changed.py` | 11 runs clean |
| `check_math.py`, `check_logic_io.py`, `check_comments.py`, `check_copies.py`, `check_docs.py`, clang-format | clean |

Not run: the Windows and graphics builds.

## Review notes

- `planning.cpp` holds the whole mechanism; the call sites are in the bench only, so the application never plans.
- The gate covers the parts the plans claim, not what lies beyond the horizon.
- The merge with #1450 had six conflicts, resolved by hand: its columns, metrics and values come first, those of this pull request after them. In `bench_adapter_tests.cpp` the test of `products_per_empty_km` now finds its metric by name and its column by position, because both are no longer last. The engine commit is the one the train records, Kinetra `main` 3228e31.

### For the next worker

- **Proposal for 6b, a failed extension** (up to 1.0 % of them here, 5 to 6 % in the tester's probe where movers drive by their plans, so plan for the higher rate; not built or measured): **a failed extension keeps the plan it has, and every plan ends its claim where its mover can wait.**
  - *Keep the plan.* Today a mover whose extension fails drops its claim and stands still from that moment. A mover that drives cannot stop there: it needs its braking distance. The half of the horizon that is left, 2 s, is still claimed and free of conflicts, so it drives on and tries again.
  - *End where it can wait.* A plan claims up to the last point within 4 s where its mover can stand without conflict, and holds that point until the next extension succeeds. Then a failed extension means waiting, never running into unclaimed time. At 4 s about 5 % of the plans on `4320x2400` and `8640x4800` end where their mover cannot wait; those would claim less.
  - *Why not a longer horizon:* 8 s still had 1 failed extension where 4 s had 3, for 1.7 times the cost.
  - *Why not give the stuck mover a higher rank:* it displaces plans that others already drive by, and the order of D3 would change in time. It stays the second step, if movers that wait at their end block each other.
  - *To measure first:* how much sooner claims end, what the waiting claims do to "no route", and whether two movers ever wait for each other.
- A mover that an operator holds and lets go counts as a new goal with new times, so that the planned and driven seconds do not measure the hold.
- `Planning::check` names the plans whose mover cannot wait at the end, and `MoverPlan::awaited` the place a mover without a plan waits for.
- "No route" is real and no effect of the margin: with no margin at all, most of those cases still have no route.
- The slowest tick grows with the horizon much faster than the total cost.
- The Bench workflow stays green when a gate fails: read the job's annotations.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkQ8LQk5YYzHbQj7bs) · [tester](https://claude.ai/code/session_01PNJvEn2h2ua4v78giVTQar) · [reviewer](https://claude.ai/code/session_01PNJvEoz4bBYc9MnfPTgcRx) · [orchestrator](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEkQ8LQk5YYzHbQj7bs

Effort: 339.3k tokens written (≈ 522 pages) · 77.2M read · $32.92 at 2026-12 prices, 07:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkQ8LQk5YYzHbQj7bs","role":"worker","written":339283,"read":77181295,"usd":32.92183394,"model":"opus","at":"2026-12-23T07:30:47Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
