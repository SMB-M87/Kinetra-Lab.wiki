# docs(evo): plan movement that flows (#652)

*Pull request [SMB-M87/Kinetra-Lab#677](https://github.com/SMB-M87/Kinetra-Lab/pull/677), merged 2026-12-09 from `evo/652-movement`.*

## Problem

A creature is a circle that pushes in its own frame up to a hard top speed and turns instantly to its travel (`facing()` in `evo/senses.h`, `World::move()` in `world.cpp`). It stops dead on a clip, turns on the spot at any speed, and a long body (#650's elongation) moves only a little differently from a round one. The window draws the world as the last tick left it, so at a UPS near or below the frame rate, and in slow motion, creatures step from tick to tick; #627 added a trail for many ticks a frame, but nothing between two ticks.

The user asked (2026-12-07) for movement that looks and behaves like that of animals, based on physics and biology: momentum and drag, turning that takes time, a gait that follows speed, and smooth drawing. The constraint: every recorded fingerprint, the stored open world and the school duels hold today's movement, and the schools are held once, by #651's last step.

This pull request holds only the plan and its decision rows in `labs/evo/decisions.md`. Each step below is its own pull request, by a later worker, after this plan is reviewed.

## Decisions

The rows that set rules for later changes are in [decisions.md](../blob/evo/652-movement/labs/evo/decisions.md); in short:

| Decision | Choice | Why |
| --- | --- | --- |
| Determinism | A movement kind per world, `--movement glide\|body` (`WorldSettings::movement`), as `--brain-kind` did; `glide` is today's rule and the default until the version decides | Every fingerprint, the stored open world and the duels stay and prove that `glide` is unchanged; `body` records its own. A one-time re-recording would mix this change with every other of the version and be repeated when #651's last step holds the schools |
| What the outputs mean | Unchanged: forward and left are an acceleration in the body's frame. A body realizes forward as thrust against drag and left as a turn with centripetal acceleration speed × turn rate, up to its turn rate | A lesson already is a teacher's change of velocity in its own frame, so the schools teach a body as a glider and are not held before #651 step 4 |
| Physics | Linear drag, `k = push / top speed` per `BodyScale`, stronger sideways by elongation (a keel); implicit step `v' = (v + a dt) / (1 + k dt)`; angular velocity that follows the asked turn in a time growing with size and elongation, limited by a turn rate falling with elongation and speed; heading turned by `normalized(h + perp(h) w dt)` | Momentum instead of a clip; exact top speed of today at size 1; stable at any tick; a division and a square root only, so no `exp`, `pow` or trigonometry in seeded logic, the same float on three compilers. Mass is #650's (size squared), so the push already falls as mass^(-1/4) |
| Where it lives | The step of a heading body is Kinetra's (`kinetra/simulation/`), in its own PR first; parameters from genes stay Evo's | An integrator holds no game rule ([boundary](../blob/main/external/Kinetra/.agents/README.md#architecture-boundaries)) |
| Facing | Under `body`, facing is a heading state turned by `move()`; senses still read `Creature::facing`; teachers keep `facing()` of their velocity | A teacher's velocity is the heading of a body that does not slip |
| Storage | World version 7 adds only each creature's angular velocity; a writer picks the lowest version that holds the file, so glider worlds, minds included, stay in theirs (minds 6, with #651 step 3's reward state) | Restored mid-turn, a body goes on tick for tick; glider files keep their bytes |
| Drawing | Interpolate between the tick before the last and the last by `RunClock::interpolation()`, never ahead, pairing positions by creature id (a creature with no earlier position is drawn where it is) and keeping the earlier copy through a frame with no tick; gait phase = distance travelled / stride length, per creature id, dropped when it dies | Drawing only: no rule, fingerprint or school changes; a phase from distance follows speed and stops with the body, like a speed-driven central pattern generator, independent of frame rate |
| Boids | Moved to #633 as a course | It is a teacher and changes the curriculum; #651's last step holds the schools once for both |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Drawing changes no rule | Steps 1 and 4 touch no logic file; every `kinetra_evo` fingerprint test passes unchanged | Targeted |
| Interpolation never reads ahead | A presentation test: after a frame with a fraction of a tick left, every drawn position lies on the segment between the last two ticks' positions, and equals the last tick's at fraction 1; a creature born in the last tick is drawn where it is; after a death shifts the indices every creature is still paired with its own earlier position (by id); across frames that run no tick the earlier copy is kept and the drawn position moves on smoothly | Targeted (graphics) |
| The gait follows speed | A presentation test: the phase stands still for a creature at rest and advances twice as fast at twice the speed; it is keyed by id and dropped when the creature dies | Targeted (graphics) |
| Kinetra's heading body | Kinetra tests: full thrust reaches exactly `push / k`; with no thrust the speed decays and never reverses; turn rate stays within its limit; a longer body turns a wider circle at the same speed; the same inputs give the same bits (recorded values) | Targeted (Kinetra) |
| `glide` is untouched | Every recorded fingerprint, the stored open world test (byte for byte) and the duels pass with no re-recording; a world hash before and after step 3 on the release world | Targeted + Full CI on three compilers |
| `body` is deterministic | A new fingerprint of a `body` meadow, recorded on GCC, Clang and MSVC (CI's three builds) | Full |
| `body` realizes the outputs | A world test: at speed, `left = 1` gives a centripetal acceleration of the body's largest push while within the turn rate, and the turn rate when not; `forward = 1` from rest reaches the top speed of today at size 1 | Targeted |
| A long body carves, a slow one turns on the spot | World tests: the turn radius at top speed grows with elongation; at rest a body reverses its heading within a bounded time | Targeted |
| Storage | A `body` world stored mid-turn and restored with the same rules ticks on identically (hash); a version 6 file reads with angular velocity 0; a `glide` world writes the version it wrote before | Targeted |
| The school still teaches | Exam error and a duel against the ancestor in a `body` world, on two or three seeds | Targeted; eight seeds deferred to the #644 batch |
| Cost | `--speed-table --movement body` against `glide`, alternately, best of five | Measured per step |

## The steps, one PR each

1. **Smooth drawing and the gait** (Lab, presentation only). The window keeps each creature's position and facing from the tick before the last, by creature id (copied once a frame, before the frame's last tick, and kept through a frame that runs no tick), draws at the interpolated point and facing, and draws legs or fins that swing by the gait's phase and, for an elongated body, a capsule bent by it. *A viewer sees:* at slow motion and at UPS near the frame rate, creatures glide instead of stepping; walkers swing their legs faster as they speed up and stand still when they stop; long ones sway. Closes what #627 left between two ticks. *Check:* the interpolation and gait tests above; no logic file changes; every fingerprint holds. *Speed table:* no change (no logic); one copy of positions per frame.
2. **Kinetra: the step of a heading body** (Kinetra PR). A `HeadingBody` (velocity, heading, angular velocity) and its step under thrust, asked turn, anisotropic linear drag and a turn limit, with tests and its row in Kinetra's impact table. *A viewer sees:* nothing yet. *Check:* the Kinetra tests above. *Speed table:* none in Lab.
3. **`--movement body`** (Lab; records Kinetra main after step 2 merges). `WorldSettings::movement`, `BodyScale` gains drag, turn time and turn rate from size and elongation, `World::move()` steps a body through Kinetra, facing becomes the heading, world version 7, the option in `main.cpp`, the speed table and the README. *A viewer sees:* with `--movement body`, creatures coast and slow, a fast one curves wide, a long one swings round slowly, a small one darts. *Check:* the `glide`, `body`, outputs, storage and school rows above. *Speed table:* a `body` column; expected a few percent (a square root, a division and some products per creature per tick), measured.
4. **Lean, swing and the release scene** (Lab, presentation only, plus a capture scene). The drawing leans a body into its turn by its centripetal acceleration and swings a long body's tail by its angular velocity; a scene for the release video: a group in slow motion streaming around a rock in a `body` world. *A viewer sees:* the issue's video. *Check:* a presentation test that the lean is zero going straight and grows with the turn; fingerprints unchanged. *Speed table:* no change.

Which kind becomes the default is decided at the version, with the #644 batch's eight-seed comparison of `body` and `glide`, before #651's last step holds the schools.

## What and why

Refs #652

The plan of #652, for review before any code: the problem, the decisions and their rows in `labs/evo/decisions.md`, the test plan and four steps.

## Verification

- `python3 external/Kinetra/tools/check_docs.py`: all links resolve.
- Docs only; no build or test needed. Eight-seed comparisons are deferred to the #644 batch.

## Review notes

- The project-sync dispatch was run by the orchestrator (this session has no access to SMB-M87/Kinetra).
- Boids moved to #633: noted there in a comment.
- Open for review: whether the heading step belongs in Kinetra (decided yes, by the boundary rule) and whether Boids moves to #633 (decided yes).

### For the next worker

- Lessons are built in `labs/evo/src/school/demo_teacher.cpp` and `i4sim_teacher.cpp` as `to_body(delta_v, facing) / largest`, so outputs are body-frame accelerations; keep that meaning.
- `facing` is stored in world files already (`world_state.cpp`); only the angular velocity is new state.
- `RunClock::interpolation()` exists in Kinetra (`clock.h`); `Application::advance` already copies positions for the trail (`trail_starts_`): copy before the last tick of the frame for interpolation instead.
- Step 2 needs push access to SMB-M87/Kinetra: the step-2 worker calls `add_repo` (SMB-M87/Kinetra, push) first, and reports "blocked" to the orchestrator if it is refused (it was refused for this session).
- #651 step 3 appends reward state to world 6's mind list; version 7 holds only the angular velocity.
- `kinetra::lerp` (math.h) is there for positions; turn a facing with `normalized` of a blend, no trigonometry needed.

Sessions: https://claude.ai/code/session_01X7aQDDs2fKkSH3i4HSbkvQ

https://claude.ai/code/session_01X7aQDDs2fKkSH3i4HSbkvQ

---
_Generated by [Claude Code](https://claude.ai/code)_
