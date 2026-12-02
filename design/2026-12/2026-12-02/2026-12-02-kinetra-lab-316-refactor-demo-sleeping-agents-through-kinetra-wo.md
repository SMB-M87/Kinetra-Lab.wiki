# refactor(demo): sleeping agents through kinetra::World's sleep

*Pull request [SMB-M87/Kinetra-Lab#316](https://github.com/SMB-M87/Kinetra-Lab/pull/316), merged 2026-12-02 from `refactor/demo-sleeping-bodies`.*

## What and why

Refs #237. Demo's second replacement after its split (#239): its sleeping agents through [`kinetra::World`'s sleeping bodies](https://github.com/SMB-M87/Kinetra/pull/144) (SMB-M87/Kinetra#144, [contract](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/math-physics.md#sleeping-bodies)), in place of the fix and restore Demo kept by hand. Until now `NavigateAgents` copied every dormant agent's body into `TickContext::sleeping`, made it fixed with zero velocity and angular velocity, and `StepWorld` copied the bodies back after `World::step`. Now the world holds the flag and keeps the sleeper's state itself. Kinetra#144 built `World::sleep` to step bit for bit as that hand-kept pattern (its `kinetra_world_sleep` suite checks it against exactly this fix: fixed, velocity and angular velocity zeroed, restored), so **no recorded result changes**; verified below.

- **`refactor(demo): sleeping agents through kinetra::World's sleep`** (`e5a7336`).
  - `BodyStore::sleep` and `wake` over `World::sleep`/`wake`; whether a body sleeps is read through `world().asleep()`.
  - `NavigateAgents` sets the flag from the agent's activity for every agent before every step: `sleep` for a dormant agent, `wake` for an awake one. `StepWorld` only steps. `TickContext::sleeping` goes.
  - The tick-systems case of `world_classes_tests.cpp` now checks the world's flag after `NavigateAgents` (the sleeper's own body untouched, still dynamic), every field of the sleeper after the step (position, velocity, acceleration, angle, a nonzero angular velocity, motion), a woken agent's body awake at the next tick and falling on from its kept velocity, and the body asleep again holding still.
- **`docs(demo): sleep is the world's in Demo's README`** (`1e3649f`). The tick's steps 2 and 4, a new invariant *Sleep is the world's*, the glossary's dormant agent, the body store's row and the test map. `///` contracts were updated with the code (`BodyStore`, `TickContext`, `NavigateAgents`, `StepWorld`).

Nothing in Kinetra changed; Lab's `main` already records Kinetra `ad56f9e`, the merge of #144.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the world's flag is set | In `NavigateAgents`, for every agent at every tick, from `Agent::active()` | Activity changes between ticks in several places (`Population::wake` on every stream, `place`, new agents from `populate_chunks`, which the world inserts awake). Setting the flag where the tick reads the activity keeps one source of truth and cannot fall out of step; `sleep`/`wake` are an index lookup and a bit, O(agents) per tick. Setting it at every activity change would spread `BodyStore` into `Agent`/`Population` and leave a window for a desynced flag |
| The snapshot's still sleepers (`PrepareTick`) | Kept | That is steering's view of a sleeper (fixed, still, not cooperative), not physics'; it does not fix the world's body |
| Zeroing a sleeper's velocity for the step | Dropped | `World::step` does not read a sleeping body's velocity or angular velocity (Kinetra#144's contract and its bit-for-bit test against the zeroing pattern) |

## Recording change

None expected and none found: the world keeps a sleeper exactly as Demo's fix and restore did.

- **Characterization.** All 23 scene lines and 4 crowd lines pass unchanged (Debug and Release).
- **A wider sweep.** A harness (scratchpad, not committed) hashes after every frame the whole state the scene characterization hashes (every body of the world in the world's order with every field, mass, restitution, friction and vertices added; every agent with its route; the player's route; selection; passing plans and events; showcase; recorded forces and aids; camera; ticks run), on the base `fe53b51` and on the head, Release. Runs: the ten authored scenarios × {default, legacy steering with forces and aids}; Terrain × seeds {42, 7, 2026, 123, 456} × {40, 240} agents × {steering, route wander} × {idle, east then north, a square loop, the loop under legacy steering with forces and aids, the loop with passing}, an agents command every 300 frames; 2400 frames each, **120 runs, 288,000 frames**. Every per-frame hash file is **byte-identical** between base and head. Sleep is exercised: every one of the 240,000 Terrain frames holds sleeping agents (up to 346 at once, 20.8 million sleeping agent-frames), and the number of sleepers changes in 11,577 frames, so agents fall asleep and wake throughout, across streams that evict and insert bodies.
- **Captures.** `xvfb-run -a kinetra_capture <dir>` (all scenes, `graphics` preset), base and head: `diff -r` finds **no difference** (5005 files, 4978 PNG frames). `docs/media` is not re-rendered.

## Verification

Ubuntu 24.04, GCC 13. Level: Full (Demo logic; the pull request's CI covers Ubuntu and Windows with GCC and Clang).

- `cmake --preset dev && cmake --build --preset dev --target kinetra_demo_tests kinetra_demo_terrain_tests kinetra_demo_crowd_tests kinetra_demo_crowd_characterization_tests kinetra_demo_characterization_tests kinetra_demo_passing_tests kinetra_demo`: no warnings. `ctest --test-dir build-dev -R '^kinetra_demo(:|_terrain|_crowd|_characterization|_passing|_inspector_trace)' -LE soak -j4`: **156/156 passed**.
- Release (`headless` preset): `ctest -R '^kinetra_demo_(crowd|characterization)'`, soak included: **32/32 passed**.
- `kinetra_capture` built with the `graphics` preset for base and head, no warnings; captures above.
- `clang-format --dry-run --Werror` on the changed sources: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new (67 allowlisted lines). `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places. `git diff --check origin/main HEAD`: clean.
- CI on `1e3649f`: `changes`, `linux`, `windows (UCRT64)`, `windows (CLANG64)`, `checks`: all passed.

## Review notes

- A system between `NavigateAgents` and `StepWorld` that read a sleeper from the store used to see it fixed with zero velocity; now it sees the body as it is. None does: `PassingAdapter`, `SteerAgents` and `SteerPlayer` read movers only from the tick's snapshot (`PrepareTick` still shows sleepers fixed and still there), `SteerAgents` skips dormant agents.
- The renderer reads `body.motion` (a fixed body's colour); it draws between ticks, when both the old restore and the world leave a sleeper's motion as it was.
- A copy of `Simulation` copies the world with its flags; `arrange` clears the world (all awake) and the next tick sets the flags again.

https://claude.ai/code/session_01PNJvEn2GET8DQbyHi2DaU4

---
_Generated by [Claude Code](https://claude.ai/code)_
