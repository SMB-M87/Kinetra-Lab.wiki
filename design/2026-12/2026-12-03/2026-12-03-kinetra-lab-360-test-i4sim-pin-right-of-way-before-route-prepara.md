# test(i4sim): pin RIGHT OF WAY before route preparation in the motion tick

*Pull request [SMB-M87/Kinetra-Lab#360](https://github.com/SMB-M87/Kinetra-Lab/pull/360), merged 2026-12-03 from `test/i4sim-pin-motion-order`.*

## What and why

Closes #303. #301 found three orders of i4sim's motion tick that no recorded result pinned. This pull request pins the first with a new golden scenario, and records why the other two cannot be pinned by a scenario today. **No existing recording changes** and no code outside the tests changes.

1. `bd76c90` **test(i4sim): pin RIGHT OF WAY before route preparation with a golden line.** A new case in `golden_tests.cpp`, *a factory under the relief policies and traffic coordination*: `4320x2400`, seed 7, 12000 ticks, Reciprocal with route recovery, MAKE WAY and RIGHT OF WAY (the existing relief scenario's policies) plus parking, junction and corridor traffic. Junction and corridor traffic on a floor with such zones is what makes `PrepareRoutes` follow every route before the snapshot (`MotionTick::routes_prepared`), so only there does `RightOfWayAdapter` read routes and progress counts that preparation is about to change. The case first requires that the floor has junctions or corridors and that rights of way are granted and ended (at least 5 each), then compares one line: the summary, the trajectory fingerprint, and the event counts and fingerprint of the log. The test guide's golden paragraph says the relief policies now run with and without traffic coordination.
2. `f45515a` **docs(i4sim): say why two motion tick orders stay unpinned.** The README's open point lists the two remaining orders and why no recorded run reaches them (below).

### Why a golden case, not a sweep mode

The golden suite runs in CI on all three platforms for every pull request; the standard sweep's recording is compared by hand (`--recorded`, about 80 to 100 s in Release). A sweep mode would also have pinned the swap (the exploration below found it on 4320x2400), but only for whoever runs the sweep. The case costs about 0.12 s in Release, like the relief case beside it.

### The two orders no scenario reaches

- **Route preparation before the snapshot** is an equivalent order today. `PrepareRoutes` writes only a mover's route, its progress counts and its detour flag; `SnapshotBodies` reads only the body, `operator_held`, the lifecycle and the right of way. The one path in `follow_route` that changes the lifecycle is `goals.set()` for a moving mover without waypoints, and a moving mover always keeps one: `PassWithinReach` never passes the last waypoint, only `Arrive` stops a route and it makes the mover idle at once, and every `follow()` of an empty route makes it unreachable at once. A probe on that branch fired **0 times** over the standard sweep (400 runs), an exploration sweep of 200 runs with RIGHT OF WAY and traffic policies, and every `kinetra_i4sim`, pressure and golden case. To pin the order, `PrepareRoutes` would first have to change something the snapshot reads; until then a test of it would pin nothing.
- **The progress measurement before the arrival** decides only whether a mover that arrives keeps its count of ticks without progress (`RouteProgress::no_progress`): measured first, the count stays; measured after the snap, the route is empty and the count restarts. Until the mover's next goal resets the count, only two things read it: `Simulation::stalled()`, and `plan_route` for that next goal, which reads it only when the goal is no departure and not the mover's parking place, that is a manual goal or a holding place (the stall detector and RIGHT OF WAY do not watch a standing mover). The factory workload sends an arrived mover on a departure or to its parking place, and a probe found an arrival with a count of at least the obstruction time (0.5 s) **once** in each of the two sweeps above, and a plan reading such a count **never**. A scenario that pins it needs a mover that stands within its arrival distance for at least 0.5 s without progress, arrives, and is then sent to a manual goal whose plain grid route passes a standing mover (so the stale count switches the plan to a refined route). Whether an arrival should keep that count at all is a question of its own: today it carries one trip's count into the next plan.

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged (`dc119a0`).

- **Mutations**, each built in Release (`headless` preset), run and restored:

  | Mutation | Result |
  | --- | --- |
  | `PrepareRoutes` before `RightOfWayAdapter` (position constant `motion_system::right_of_way` moved along) | **the new golden line fails** (trajectory `b405a14c19324387` → `dfb0c67a9c7dd962`, 8 → 7 products, 35 → 37 events); the 12 existing lines pass. In an exploration sweep of 200 runs (RIGHT OF WAY with junction traffic, traffic and relief policies, Improved with passing or traffic) 59 runs change: all 10 seeds of the traffic and relief mode on 4320x2400 |
  | `SnapshotBodies` before `PrepareRoutes` | survives: 13/13 golden cases, 20/20 pressure, 152/152 `kinetra_i4sim` cases, 0 of the 200 exploration runs change (equivalent order, see above) |
  | `Arrive` before `TrackProgress` | survives: 13/13 golden, 20/20 pressure, 152/152 `kinetra_i4sim`, 0 of the 200 exploration runs change (not reached, see above) |

- **Recordings unchanged.** `KINETRA_PRINT_GOLDEN=1 ./build-headless/kinetra_i4sim_golden_tests` before and after: the 12 existing lines are identical, the new line is the only addition. `pressure_tests.cpp` is untouched and passes 20/20. Release sweep `./build-headless/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv`: **Every run equals the recording** (wall time 99.8 s of 150 s).
- **Captures.** No file that `kinetra_capture` builds from changes (only `golden_tests.cpp` and two READMEs), and with those three files at `origin/main` the build of `kinetra_capture` relinks nothing. `xvfb-run -a kinetra_capture DIR` with all 12 i4sim scenes from the head and from those `main` sources: `diff -r` finds **no difference** (1778 files).
- **Builds and tests.** `cmake --preset dev && cmake --build --preset dev` (whole tree, Lab and engine warnings on): 201/201, **no warnings**; `ctest --preset dev -j4` (every test, soak included): **585/585 passed**. `cmake --preset graphics && cmake --build --preset graphics` (whole tree): no warnings; `xvfb-run -a ctest --preset graphics -j2`: **645/645 passed**, the 60 `graphics` cases among them.
- **Checks.** `clang-format` 23.1.5 `--dry-run --Werror` on `golden_tests.cpp`: clean. `check_docs.py`: all links resolve. `check_math.py --base origin/main`: nothing new. `check_test_input.py` over the six test trees: clean. `check_copies.py --base origin/main`: 0 places. `git diff --check`: clean.
- Not run locally: the `ci` and Windows presets; this pull request's CI covers them.

## Review notes

- **The scenario's choice.** Seed 7 diverges under the swap at tick 6182, the earliest of the ten seeds on 4320x2400; 12000 ticks give 7 grants and 6 ends, above the case's required 5. The policies are those of the existing relief case plus the three traffic policies, without predictive passing, so the line is about RIGHT OF WAY on prepared routes.
- **Reading the line.** A change to RIGHT OF WAY, traffic coordination or route following on 4320x2400 is likely to change this line as well as the relief line beside it: that is the point of the case. The case's comment says what it is about.
- **Open point.** The two orders above stay in the README's open points with the reason; whether an arrival should restart the progress count is left open (no issue opened).

---
_Generated by [Claude Code](https://claude.ai/code)_
