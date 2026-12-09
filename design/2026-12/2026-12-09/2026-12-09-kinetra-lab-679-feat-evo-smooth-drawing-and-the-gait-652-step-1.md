# feat(evo): smooth drawing and the gait (#652 step 1)

*Pull request [SMB-M87/Kinetra-Lab#679](https://github.com/SMB-M87/Kinetra-Lab/pull/679), merged 2026-12-09 from `evo/652-drawing`.*

## Decisions

The plan's decisions are in #677; this step adds one row to `labs/evo/decisions.md`:

| Decision | Choice | Why |
| --- | --- | --- |
| Gait geometry | The phase turns like a wheel of 0.6 body radii (`gait_radius()`, a stride near four radii), in radians, wrapped by `kinetra::wrapped_angle`; a round body trots on four legs, a long one rows two fins and bends its tail by the sine of the phase, straight at phase zero | No pi literal and no rounding in Lab (math check); about two steps a second at top speed; #650's capsule is unchanged at rest |
| Camera lock | A locked camera follows the drawn position | On the true position it would shake against the drawn body in slow motion |

## What and why

Refs #652 (step 1 of 4; step 4 closes it)

The window draws each creature between its pose a tick before the last and the pose the last tick left, at `RunClock::interpolation()`, so slow motion and a UPS near the frame rate glide instead of step. Legs swing and long bodies sway by a gait phase from the distance travelled. Presentation only: no rule, fingerprint or stored file changes.

- `Application` (`application.h/.cpp`, the window's state, no rule): `remember_poses()` copies (id, position, facing) of the living just before a frame's last tick (and at a resume), kept through frames with no tick, cleared by `restart()`. `drawn(creature)` pairs by id (binary search; the world is ordered by id), lerps the position and turns the facing by `normalized` of a blend; no earlier pose or a share of 1 gives the exact pose. `gait_phase(id)`: a per-id list rebuilt once a frame by one merge walk over the living, the earlier poses and the old gait, so the dead drop out.
- Presentation (`presentation.h/.cpp`): every creature part, its trail end, its load and the selection ring use the drawn pose. `limbs()` (four trotting legs, or two fins) and `body_spine()` (five beads, tail bent by the phase) are public and tested; the long body is beads joined by quads.

## Release video

- **Title card:** Creatures that walk
- **Plain narration:** In slow motion the creatures glide instead of jumping from step to step. Round ones walk on four legs, faster as they speed up and still when they stop; long ones row with fins and swing their tails.
- **Programmer narration:** The window keeps each creature's pose from one tick before the last, paired by id, and draws it at the clock's fraction of the next tick, never ahead. A gait phase is distance over a stride wheel, so it follows speed like a speed-driven central pattern generator, independent of frame rate.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`; `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 286/286 pass, every fingerprint unchanged (no logic file changed).
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 25/25 pass.
- New cases: on-segment at a fraction (against a copy of the world that runs the same ticks), exact at share 1, newborn drawn where it is, pairing across deaths that shift indices, zero-tick frame moves on along the segment, resume and restart start fresh; gait still at rest, double for double distance, larger with size, follows the drawn distance per id, dropped at death; legs trot and the tail bends; a frame shows the legs where the gait swung them. A mutation (pairing off by one) fails the pairing case.
- clang-format 23.1.5, Clang `-fsyntax-only -Werror` on the four changed C++ files, `tidy_changed.py --base origin/main` (4 clean), `check_math.py --base origin/main` (nothing new), `check_docs.py`, `check_copies.py`, `verify_impact.py`.
- Cost on a 3,000-creature world (release, base and branch run alternately, five times): the gait walk costs about 43 µs a frame when every body moved (a square root and a wrap each) and 11–18 µs in a paused frame, where a body at rest skips the wrap; the copy of the poses is a few µs. A one-tick frame (best of five) 1,365 µs against 1,443 µs at base, within the machine's ±20% noise.
- No eight-seed measurement: nothing in the rules changed.

## Review notes

- Shared file: `labs/evo/src/application.cpp` and `application.h` (window state in `kinetra_evo_logic`); no `world.*`, `brain.*` or `world_state.cpp`.
- Inspection overlays (call listeners, attention line, debug layers) still draw at the true position; the selection ring and camera use the drawn one. A one-tick offset is visible only in deep slow motion.
- Hunters' wide ring covers their legs; they show legs only when long (fins).

### For the next worker

- Build dirs: a fresh clone's `origin/main` may be stale; `git fetch` before branching (I branched from an old one first).
- Never benchmark or run graphics tests while another build of the same file is mid-edit: a mutation test I ran was compiled into `build-graphics` and gave a false failure until I touched the file.
- `drawn()` and `gait_phase()` assume the world's creatures are in id order (as `trail_start()` does); `follow_gait()` walks three id-ordered lists at once.
- Step 4 (lean and swing) can reuse `body_spine()`/`limbs()` in `presentation.h`; the bend is zero at phase 0 so #650's capsule test still holds.
- A release build for benchmarks: `cmake --preset release` and link a scratch `main` against `build-release/**/*.a` (`-Wl,--start-group`).

Sessions: https://claude.ai/code/session_01X7aQDCGVzaNA83FHcEx6fx

https://claude.ai/code/session_01X7aQDCGVzaNA83FHcEx6fx

---
_Generated by [Claude Code](https://claude.ai/code)_
