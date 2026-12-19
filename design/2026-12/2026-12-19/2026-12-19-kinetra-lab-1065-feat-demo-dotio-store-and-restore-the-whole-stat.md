# feat(demo,dotio): store and restore the whole state as a Kinetra snapshot (#426 step 5b)

*Pull request [SMB-M87/Kinetra-Lab#1065](https://github.com/SMB-M87/Kinetra-Lab/pull/1065), merged 2026-12-19 from `feat/426-demo-dotio-snapshot`.*

## Problem

Step 5 of the plan in SMB-M87/Kinetra#422 gives every lab a fingerprint and a snapshot (SMB-M87/Kinetra#426). Evo and i4sim have theirs since #1045; this is the second pair, Demo and Dotio. D5, the user's choice: a full store and restore of the state, no recipe plus replay. Also the follow-up of #1045's review: i4sim's per-mover tables are now checked against the fleet at restore.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Demo's unit | `demo::Simulation`: `store()`, `restored()`, `fingerprint()`; kind `demo` 1 | The Application around it holds only frame and view state |
| Dotio's unit | `dotio::Application`, kind `dotio` 1: seed, ticks, systems, the `Every<3>` decision phase and the `RunClock`, then `Simulation::store()` | The decision phase lives in the Application's tick pipeline; storing only the Simulation would decide on another tick after a restore |
| Demo's terrain | The view the terrain last streamed for is stored and the last `update(view, margin)` replayed at restore | Residency follows from the view; storing the chunks would duplicate the bodies' own store |
| Derived data | Rebuilt, not stored: Demo's navigation (only if the raster revision is not 0), its flow fields' distance fields from the stored raster, Dotio's search window from the current grid at its stored center and revision (so `plan()` rebuilds exactly when the original would), its ranking and search tables | They are caches of what is stored |
| Diagnostics | Not stored: Demo's steering record, refill and passing events, Dotio's pursuit group and enemy debug fields, TimeControl, UPS, pause, Dotio's selection, trails and the explored map (Demo's selection is stored: it decides eviction) | They show a run, they do not decide it ([snapshots](https://github.com/SMB-M87/Kinetra-Lab/blob/feat/426-demo-dotio-snapshot/labs/README.md#snapshots)) |
| Per-mover tables | i4sim passes its fleet size to `MakeWay`, `RightOfWay` and `StallDetector`, which refuse more entries than that | #1045's review |
| Fault dump | Demo's and Dotio's `--ticks N --inspect` runs tick through `guarded_tick()` | Every headless run leaves its state behind on a throw, as Evo's and i4sim's do |
| Random engines | Kinetra's `std::mt19937` store: the words of the engine's next draws, the same under every library; i4sim's production engine moves to it too, and i4sim's snapshot and state become version 2 | The library's own text does not round-trip under newer libc++ (the web build) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Demo: terrain with every aid, the ten built-in scenarios, and terrain at ¾ tick per frame, snapshot every 60 of 720 frames, restored beside the run, same fingerprint and whole state | `labs/demo/tests/snapshot_tests.cpp` | Full |
| Dotio: seeds 42 and 7 with passing, path wander, pursuit search (strengths 0 and 3), snapshot every 300 of 1,800 frames, run on 150 frames beside the original | `labs/dotio/tests/snapshot_tests.cpp` | Full |
| New run restores; fingerprint follows what decides; damaged text, another kind or version refused | both suites | Full |
| The tests can fail | Mutations: Demo without the navigation rebuild, `command_due`, `wander_drift_due`; Dotio without the decision phase, with the spawn credit reset, without the pursuit key: each fails the suite | Full |

## What and why

Closes SMB-M87/Kinetra#426

Demo and Dotio store and restore their whole state as Kinetra snapshots, and their headless runs leave a fault dump. `external/Kinetra` points at SMB-M87/Kinetra#496 (`56caec7`), which adds the engine's part: state text for the physics world, the occupancy raster, a pipeline's switches and `Every` phase, the random engine, and the per-mover checks.

## Verification

- Risk level: Full (`tools/verify/verify_impact.py`: the `external/Kinetra` pointer).
- After merging `main` (with #1059): `cmake --build --preset dev`, `ctest --preset dev-fast`: 1757/1757.
- `ctest --preset graphics -R 'kinetra_demo_graphics|kinetra_smoke:(demo|dotio)|kinetra_dotio_graphics'`: 77/77 (before the merge; the merge changed no presentation).
- clang-format clean; `tidy_changed.py --base origin/main`: 25 runs clean; `check_math.py --base origin/main`: nothing new; `check_docs.py`: all links resolve.
- Tester: 9 tests in 630b9b6, each shown to fail under a mutation; no defect found, two gaps in my tests now covered ([comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1065#issuecomment-7856077547)).

## Review notes

- Large but mechanical: one `store_state`/`restore_state` per part, all in `labs/demo/src/snapshot.cpp` and `labs/dotio/src/snapshot.cpp`; headers gain only declarations and a few const accessors.
- Look at: the Dotio `Application` as the unit, and `SearchWindow`'s new constructor `(grid, center, revision)`.

### For the next worker

- Kinetra's web build (newer libc++) showed that `std::mt19937`'s library text does not round-trip; store engines only through `kinetra::store_state`.
- Lab#1002 will strip comments from Lab's source; this pull request adds no new ones in Kinetra, and its Lab comments go with that strip.
- `std::optional<Nested>::emplace()` fails under Clang for a nested struct with default member initializers (tidy build); build a local and assign.
- Dotio's `trace_count_` is a running total, not bounded by the ring.
- The channel's `snapshot` command is not done yet.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkGxj8QUs6bjhKmPeL) · [tester](https://claude.ai/code/session_01PNJvEpWZtjtnzKQSUVDMLZ) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 263.7k tokens written (≈ 406 pages) · 104.2M read · $31.98 at 2026-12 prices, 01:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkGxj8QUs6bjhKmPeL","role":"worker","written":263704,"read":104177379,"usd":31.98495314,"model":"opus","at":"2026-12-19T01:18:30Z"} -->

https://claude.ai/code/session_01PNJvEkGxj8QUs6bjhKmPeL

---
_Generated by [Claude Code](https://claude.ai/code)_
