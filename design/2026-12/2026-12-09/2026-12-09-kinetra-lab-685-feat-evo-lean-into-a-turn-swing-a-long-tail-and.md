# feat(evo): lean into a turn, swing a long tail, and the v0.3.0 stream shot (#652)

*Pull request [SMB-M87/Kinetra-Lab#685](https://github.com/SMB-M87/Kinetra-Lab/pull/685), merged 2026-12-09 from `evo/652-lean`.*

## Decisions

The plan's decisions are in #677. This step adds one row to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Lean and swing | A body leans by its centripetal acceleration as a share of its largest push (`lean_of()`): speed × angular velocity under `body`, and under `glide` the change of velocity across its facing over a tick. The whole body shifts up to 0.3 radii into the turn while the limbs stay. A long body's tail bends up to 0.8 of its half width out of the turn by ω as a share of its turn rate at rest (`swing_of()`); under `glide`, ω is the turn of its facing over a tick. Both are kept with the earlier pose and blended like it, paired by id | The push is what a turn can use, so a full lean is a turn at full push, and a share in [-1, 1] needs no other scale per body. From above, a body shifting over still legs reads as a lean without a third dimension, and the gait stays as it was. A glider has no ω, so its change since the tick before stands in for it |
| Release scene | `tools/capture/releases/v0_3_0/shoot.sh`, in the form of v0.2.0's, filmed with v0.2.0's `director.patch` through `footage.sh`. One shot, `stream`: seed 7 with `--movement body`, stored at 84 s, the camera held on the rock at (0, 1), `speed=0:0.25`, 480 frames | At 84 s, six creatures pass that rock in one direction (alignment 0.98); this was the best of a search over 12 seeds × 10 moments with and without hunters. A quarter of real time gives 15 ticks a second at 30 fps, so every other frame is drawn between ticks |

## What and why

Closes #652 (step 4 of 4)

The window now leans a turning body into its turn and swings a long body's tail out of it, interpolated like the pose. A scene for the version video films a group streaming past a rock in slow motion. Drawing only: no rule, fingerprint or stored file changes.

- **`Application`** (`application.h/.cpp`):
  - `Pose` gains `lean` and `swing`.
  - The pure functions are `lean_of()`, `swing_of()` and `posed(creature, settings, pose_a_tick_before, velocity_a_tick_before)`.
  - `previous_` now also holds each creature's velocity and its lean and swing at that tick.
  - A frame that runs two ticks or more copies the living once more, before the tick before the last (`remember_older()`), so the earlier pose has its own lean under glide. With one tick, the earlier poses of the last frame serve.
  - `blend()` lerps lean and swing as one `kinetra::Vec2` (the math check refuses `std::lerp`).
- **Presentation:** `body_spine()` shifts the spine (and a round body's middle) by the lean, and bends the tail by `-swing` on top of the gait's sway. `limbs()` is unchanged.
- **Capture:**
  - `releases/v0_3_0/` holds a README, `shoot.sh` (the `stream` shot) and `footage.sh`. `footage.sh` applies the director, builds, shoots from the repository root and takes the patch off again.
  - `tests/test_release_shots.py` runs inside `kinetra_capture_tour_tools`, in 0.2 s. It checks every version's takes, v0_2_0's included: the director keys and follow modes, the `kinetra_evo` options, that every loaded world is stored first, and that the stream is slow motion in a world of bodies.
  - The world check grows seed 7 headless and requires a rock at `at` with five or more creatures moving past it. It runs as its own CTest case, `kinetra_capture_release_stream`, labelled `slow` and not in the default run: about 15 s on the dev build, TIMEOUT 300.
    - It follows the founders' schools, which #633 and #651 step 4 still change, so #644 picks the scene again after the schools are held and runs this check then (commented on #644).
    - The stored world was not committed: it is 1 MB, and 313 KB at the smallest scene found.
- **Tests:** `steady()` moved from `movement_tests.cpp` to `test_worlds.h`, so the application tests can use it.

## Release video

- **Title card:** Bodies that lean
- **Plain narration:** Slowed down to a quarter, a group streams past a rock. Each creature leans into its turn the way a runner does, and the long ones swing their tails out of the curve.
- **Programmer narration:** The lean is centripetal acceleration (speed times angular velocity) as a share of the body's largest push. The tail's swing is angular velocity as a share of its turn rate. Both are blended between the last two ticks, paired by id, like the pose. A glider takes them from its change since the tick before.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`, then `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 320/320 pass (with `kinetra_capture_tour_tools`). Every fingerprint is unchanged, and no logic file changed (only `application.*`, the window state).
- `ctest --preset dev -R '^kinetra_capture' -LE 'soak|slow'`: 49/49 pass. `kinetra_capture_release_stream` (slow) passes in 15.7 s.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`, then `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 28/28 pass.
- New cases:
  - lean is zero going straight, grows with the turn and keeps its sign;
  - swing follows ω;
  - a body leans by speed × ω, a glider by Δv over a tick and not without a pose a tick before;
  - two bodies, and two gliders, turning opposite ways are drawn each leaning and swinging its own way, at one and at two ticks a frame (paired by id), and exactly at the last tick's lean when paused;
  - a body going straight has neither;
  - the spine shifts over unmoved limbs, and the tail bends out of the turn on top of the sway;
  - a frame shows a round body shifted into its turn, and a long body's tail where its swing put it, not where the opposite swing would.
- clang-format 23.1.5, Clang `-fsyntax-only -Werror` on the five changed C++ files, `tidy_changed.py --base origin/main` (12 clean), `check_math.py` (nothing new), `check_docs.py`, `check_copies.py`, `verify_impact.py`.
- The director patch still applies and builds. A 120-frame trial of `stream`, rendered into a scratch directory and not committed, shows the group beside the rock.
- No eight-seed measurement: nothing in the rules changed.

## Review notes

- **Base:** branched from step 3 (`evo/652-body`); #681 merged meanwhile, so this targets `main` with main merged in.
- Shared files are `application.*` and `presentation.*`. No `world.*`, `brain.*` or `world_state.cpp`.

### For the next worker

- `kinetra_evo` finds `i4sim-blueprints` next to its own binary. A copied binary fails in school, so shoot from the build directory.
- A stored world is text. Rocks are `r x y radius` lines, and a creature line has its position and velocity in fields 15–18, as hex floats. `test_release_shots.py`'s `stored()` reads them.
- A seed search for a scene needs the release build: the dev build takes over a minute per run of 80 s.
- The math check refuses `std::lerp` and hand-written lerps. To blend two floats, use `kinetra::lerp` on a `Vec2`.

Sessions: https://claude.ai/code/session_01X7aQDEFtqufi2utNx3durj

https://claude.ai/code/session_01X7aQDEFtqufi2utNx3durj

---
_Generated by [Claude Code](https://claude.ai/code)_
