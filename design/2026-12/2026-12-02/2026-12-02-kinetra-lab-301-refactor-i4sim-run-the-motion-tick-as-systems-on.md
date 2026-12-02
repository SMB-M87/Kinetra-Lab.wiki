# refactor(i4sim): run the motion tick as systems on kinetra::Pipeline

*Pull request [SMB-M87/Kinetra-Lab#301](https://github.com/SMB-M87/Kinetra-Lab/pull/301), merged 2026-12-02 from `refactor/i4sim-motion-pipeline`.*

## What and why

Refs #241. Step 2 of i4sim's class split ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim), [lanes](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [the pipeline](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline)): `MotionStep`, one class of 858 lines with every buffer of a tick, becomes the pipeline of a motion tick over classes that each hold their own state and buffers, with contacts through `kinetra::ContactTracker` and events through `kinetra::EventLog`. **No recorded result changes and no capture changes.** `Simulation`'s API and `sim.motion()`'s queries do not change, so no caller outside `simulation/` follows.

```mermaid
flowchart LR
    subgraph T["MotionPipeline = kinetra::Pipeline#lt;MotionTick, ...#gt;, once a tick"]
        direction LR
        R[RightOfWayAdapter] --> P[PrepareRoutes] --> S[SnapshotBodies] --> C[CoordinateTraffic] --> M[MoveMovers] --> X[ContactResolver]
    end
    subgraph V["MoverPipeline = kinetra::Pipeline#lt;MoverStep, ...#gt;, once a moving mover"]
        direction LR
        N[NeighborQuery] --> G[ChooseTarget] --> St[MoverSteering] --> A[Accelerate] --> Ss[SafetyStop] --> Ad[Advance] --> Tp[TrackProgress] --> Ar[Arrive]
    end
    M -- "for each mover that moves, in fleet order" --> V
```

The commits, in order (each refactor commit is one named refactoring):

1. `8185ad0` **record events through kinetra::EventLog.** `detail::EventLog` becomes an alias of `kinetra::EventLog<SimulationEvent>`. Kinetra's log records from the start, so `Simulation` stops its own at construction: recording stays opt-in.
2. `1fb1c8f` **extract RightOfWayAdapter.** RIGHT OF WAY's grants, its movers and the clearing directions, on the new context `MotionTick` (`motion_tick.h`).
3. `e418cec` **move the mover bounds and border candidates out of MotionStep.** `box_of()` becomes `MoverBoxes`; `BorderCandidates`, `candidates()` and `borders_in()` become free (`motion_geometry.{h,cpp}`), because both the neighbor query and the contacts use them.
4. `28ca6f2` **extract ContactResolver.** `resolve_contacts()` with its pair sweep, border lists, buffers and counters; the code moves as it is.
5. `aee16be` **track contacts with kinetra::ContactTracker.** The resolver passes the tick's touching pairs to the tracker; `started()` counts as contacts and is logged through `EventLog::add_from`.
6. `98c6d22` **extract SafetyStop**, on `MoverStep`, the context of one mover's step; `Surroundings` moves beside the contexts.
7. `891bbc0` **extract SnapshotBodies and NeighborQuery.**
8. `91b90ee` **split a mover's move into MoverSteering and named steps.** `choose_acceleration()` with the aids and diagnostics becomes `MoverSteering`; the target choice `ChooseTarget`; `integrate()` becomes `Accelerate`, `Advance`, `TrackProgress` and `Arrive`, in its order, with `SafetyStop` between `Accelerate` and `Advance`.
9. `ed581ad` **run the motion tick as systems on kinetra::Pipeline.** `PrepareRoutes`, `CoordinateTraffic` and `MoveMovers` take what was left of `MotionStep::run()`; `MotionStep` holds `MotionPipeline` and answers its queries from the systems.
10. `31680fe`, `2d0d535` **tests** (4 new cases), `6fa1fb5` **style**, `a638dbc`, `1b97bc6` **docs**: a new README section *A motion tick* (diagram, a table of what each system does and keeps, the contexts, why movers move in turn, the switches), the file table, an invariant **Motion tick order**, a recipe **Add a step to a motion tick**, two open points; the tick order and component table in `docs/factory-simulation-architecture.md`; the function names in `docs/performance.md`'s profile; the test guide's case count (146 → 150). `///` contracts on every new type and member. The mathematics allowlist follows the horizon's rounding from `motion_step.cpp` to `mover_steering.cpp` (67 lines before and after).
11. `1aedbce` **merge of `main`** (Demo #299/#300 only; no conflict, `tools/math_check/allowlist.txt` changed on different lines).

`motion_step.cpp` goes from 858 to 102 lines; fifteen new files (eight headers under `simulation/detail/`, seven sources) hold the contexts and one system or group of steps each.

## Decisions

The design settles the four classes, the pipeline, the named steps and the explicit buffers. It leaves the choices below open; each is the option closest to it.

| Decision | Choice | Why |
| --- | --- | --- |
| How `SafetyStop` and `NeighborQuery` can be systems on a `Pipeline` | **Two pipelines.** `MotionPipeline` runs once a tick over the fleet; one of its systems, `MoveMovers`, runs `MoverPipeline` once for every mover that moves | A mover's steps cannot become passes over the whole fleet without changing results: SAFETY STOP keeps a mover clear of its neighbors *where they stand now*, those earlier in the fleet having moved already, and a mover that follows its route in its own step replans around the fleet as it stands then. So the loop over movers stays, and the per-mover pipeline is the only form in which `SafetyStop` is a switchable system, which the design's pipeline rules assume ("SAFETY STOP ... the setting off and the system off give the same run"). It also makes "`integrate` as named steps in the same order" literal: the steps are the type list. Considered and rejected: one pipeline with a `MoveMovers` class that calls `SafetyStop` and named private functions, where `SafetyStop` is no system |
| `MotionStep` itself | Stays a class: it holds the pipeline and keeps its queries (`collisions()`, `safety_stops()`, `aids()`, ...), which read the system that owns the state | `sim.motion()` is a component view with about 80 call sites in tests, the HUD and the recorder. An alias of the pipeline (as Dotio's `GameTick`) would move every one of them to `system<>()` calls for no gain in this step |
| What goes through the contexts | Only what one system hands another: RIGHT OF WAY's grants and clearing directions, `routes_prepared`, the snapshot with its bounds and index (`MotionTick`); the surroundings, the target and `safety_stopped` (`MoverStep`). Scratch that was shared only for reuse is no longer shared: `ContactResolver` and `NeighborQuery` each have their own query buffer, `ContactResolver` and `SnapshotBodies` each their own `MoverBoxes` | "The shared buffers become explicit parameters" and "each with its own state and buffers". `MoverBoxes` remembers `kinetra::bounds()` by its exact inputs, so two instances return the same bits as one; the query buffer never carried a value from one use to the next |
| SAFETY STOP's switch | `SafetyStop::run` returns at once with the setting off and otherwise sets `MoverStep::safety_stopped`; `Arrive` reads that flag where `integrate()` read the setting | With every step on it is the same condition. With the step switched off under the setting it makes the run equal the setting off, which is the design's rule; a new case shows it |
| RIGHT OF WAY's hand-over | `MotionTick::right_of_way` points at Kinetra's `RightOfWay` while it may hold a grant and is null otherwise; `clearing` is a span | `MotionStep` skipped the per-mover questions while `right_of_way_stepped_` was false; null is that flag. Switched off, the adapter hands nothing, as with the setting off from the start; a new case shows it |
| Contact events | Logged after the pair loop, from `ContactTracker::started()`, not inside it | The tracker reports the started pairs in ascending order, the order the loop finds them in, and resolving a contact moves bodies only, so each event says the same as before: the golden line with contacts and the sweep's event logs are unchanged. One difference on a path no run takes: if `collide()` throws in the middle of the loop, the events of the pairs before it are not logged |
| The event log's default | An alias of Kinetra's log, which records when made; `Simulation`'s constructor calls `stop()` | Dotio uses `kinetra::EventLog` directly too. A wrapper only to flip the default would be a forwarding class |
| Switches | Every system and step is on; nothing in i4sim reaches `disable()`. The pipeline aliases say which switch leaves a tick that runs (`SafetyStop`, `RightOfWayAdapter`); the others hand the next system what it cannot do without | As Dotio (#280) and Demo (#294) decided. Debug-menu rows change captures and are a choice for the user: README open point |
| Predictive passing | Stays a component that `CoordinateTraffic` calls; its setting is its switch | It is not among the four classes of the design, and `Simulation` calls it outside the tick too |
| The steering's name | `MoverSteering` | `kinetra::Steering` is the engine's settings struct, used in the same file |
| Per-tick resets of the steering record | `MoverSteering::begin_tick()` and `NeighborQuery::begin_tick()`, called by `MoveMovers` before the first mover | `MotionStep::run()` cleared the aids and the limited count a few statements earlier, before the snapshot; nothing in between reads them |
| Where the files live | `simulation/detail/`, namespace `i4sim::detail`, as #286 decided for the components | Unchanged rule |

No Kinetra change was needed: `kinetra::Pipeline`, `EventLog` and `ContactTracker` had everything.

## Recording

Nothing recorded changes.

- **Golden lines.** `KINETRA_PRINT_GOLDEN=1 ./build-headless/kinetra_i4sim_golden_tests` (Release): the 12 lines printed on `main` (`ec83128`) and after **every** commit are identical; `golden_tests.cpp` and `pressure_tests.cpp` are untouched.
- **Standard sweep**, Release, after every refactor commit: `./build-headless/kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`** on `main` and on `8185ad0`, `1fb1c8f`, `e418cec`, `28ca6f2`, `aee16be`, `98c6d22`, `891bbc0`, `91b90ee`, `ed581ad` and `2d0d535`. Repeated by the coordinating session on the merged head `1aedbce`: `Every run equals the recording` (wall time 79.9 s of a budget of 150 s).
- **i4sim captures.** `xvfb-run -a kinetra_capture DIR` with all 12 i4sim scenes from a worktree at `ec83128` and from the head: `diff -r` finds **no difference** (1770 PNG files).

## Verification

Ubuntu 24.04, GCC 13; the Kinetra pointer is unchanged.

- After every refactor commit: the goldens and the sweep above; the i4sim targets in `dev` (Lab warnings on, `-Werror`): no warning; `ctest --preset dev -R "^kinetra_i4sim" -j4`: **264/264** (the contact soak included).
- **Full level**, on `a638dbc`: `cmake --build --preset dev` (whole tree): passed, **no warnings**; `ctest --preset dev -j4` (every test, soak included): **558/558 passed**. `cmake --preset graphics && cmake --build --preset graphics` (whole tree): no warnings; `xvfb-run -a ctest --preset graphics -L graphics -j2`: **60/60 passed**.
- On `2d0d535`: goldens identical, sweep equal, `ctest --preset dev -R "^kinetra_i4sim" -j4`: **268/268**.
- Coordinating session, merged head `1aedbce`, headless Release, whole tree: `ctest --test-dir build-headless -LE soak` **491/491 passed**; `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on every tracked C++ file: clean.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 67 allowlisted lines. `check_docs.py`: all links resolve. `check_copies.py --base origin/main`: 0 places. `git diff --check`: clean.
- **Mutations**, each built in Release in a scratch worktree and restored after:

  | Mutation | Result |
  | --- | --- |
  | `SafetyStop` after `Advance` | 5 golden lines fail, 2 cases |
  | `SafetyStop` before `Accelerate` | 5 golden lines fail, 2 cases |
  | `TrackProgress` before `Advance` | 8 golden lines fail |
  | `ContactResolver` before `MoveMovers` | 1 golden line fails |
  | `ContactTracker` cleared every tick | 1 golden line fails, 2 cases |
  | `RightOfWayAdapter` hands no clearing directions | 1 golden line fails, 1 case |
  | `PrepareRoutes` does not set `routes_prepared` | 3 golden lines fail |
  | `SafetyStop` does not set `safety_stopped`; `Arrive` reads it inverted | the goldens pass; the new arrival case fails for both |
  | `ChooseTarget` before `NeighborQuery` | survives: they read nothing of each other |
  | `Arrive` before `TrackProgress` | survives everything (see review notes) |
  | `SnapshotBodies` before `PrepareRoutes` | survives everything |
  | `PrepareRoutes` before `RightOfWayAdapter` | survives everything |

  "Everything" is the 12 golden lines, every `kinetra_i4sim` case, the 20 pressure cases and the standard sweep against its recording.
- Not run locally: the `ci` and Windows presets; this pull request's CI covers them.

## Review notes

- **Read the refactor commits one by one.** Commits 2 to 4 and 6 to 8 are moves: the bodies are cut from `motion_step.cpp` by script and differ only in how they reach their inputs (`goals` → `step.tick.goals`, `snapshot[i]` → `step.tick.snapshot[i]`, …). Commit 5 is the one logic replacement (binary search in last tick's list → `ContactTracker`), about 25 lines. Commit 9 is the wiring.
- **Three orders that no recorded result pins**, found by the mutations: RIGHT OF WAY's decision before route preparation, route preparation before the snapshot, and the progress measurement before the arrival. The same suite guarded the old function, so these were unpinned before too. The type lists keep the old order; the README lists it as an open point. A recorded scenario with RIGHT OF WAY and a traffic policy would pin the first: a follow-up (a new recording, so after the split).
- **One gap closed.** Which neighbors the arrival's snap checks under SAFETY STOP was pinned by nothing; `2d0d535` adds a case that runs `SafetyStop` and `Arrive` by hand.
- **Cost.** Alternating Release runs of a sweep of 18 runs of 500 simulated seconds, `main` against the head, five each: CPU median 68.5 s vs 68.2 s; the 17 result columns of all 18 runs identical. No cost beyond the noise for the two pipelines and the tracker.
- **The new cases** (`simulation_tests.cpp`): a `MotionBench` runs `detail::MotionPipeline` on a scene's components: (1) all systems on, 400 ticks equal `MotionStep::run` bit for bit; (2) SAFETY STOP: setting off equals step off for 3000 ticks; (3) RIGHT OF WAY: setting off equals system off for 5000 ticks; (4) the arrival case above.
- **`MoverStep::around` and `MotionTick::index` are pointers that a switched-off system leaves null.** Nothing can switch those systems off today; debug rows would have to exclude them or guard the readers. Noted on the aliases.

### Remaining slices

None: step 2 is complete in this pull request. Next is the lane's step 3, the rule-free mechanisms to Kinetra.

---
_Generated by [Claude Code](https://claude.ai/code)_
