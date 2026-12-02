# refactor(dotio): entities hold their kinetra::Body

*Pull request [SMB-M87/Kinetra-Lab#288](https://github.com/SMB-M87/Kinetra-Lab/pull/288), merged 2026-12-02 from `refactor/dotio-held-body`.*

## What and why

Refs #237. This is the issue's next step after #287: Dotio's entities against a held `kinetra::Body`, in a pull request of its own, as the [program decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program) asks for a replacement that may change a recorded result. **Result: no recorded result changes.** The order of the floating-point operations does change, but in no measured run does that change a single bit (see *Recording change*). There is therefore no new recording to approve, only this finding.

Until now every entity kept `position`, `velocity`, `direction` and `angular_velocity` itself, and the player and the enemies also kept `radius` and `mass_`. For every call to Kinetra's physics, `physics_adapter.h` copied them into a temporary `kinetra::Body` (`physics_body`) and back (`apply_body`): in integration, impulses, wall collision, the crates' contacts, the passing movers, the neighbor index and separation. With this change:

- **Commit 1, `refactor(dotio): entities hold their kinetra::Body`** (nothing recorded changes). `StaticObject` holds a public `kinetra::Body body`, as each `Crate` already did. Each entity's position, velocity, angle and angular velocity live in it. For `PhysicsObject` (player, enemies) it also holds radius and mass, as a `controlled` circle without contact friction or restitution, exactly what `physics_body` built. Kinetra's `integrate`, `apply_body_impulse`, `collide_grid`, `collide` and `resolve_contact` work on the held body in place. `physics_adapter.h` is gone; every reader (logic, presentation, tests, the capture tool) reads `body.position` and so on. Separation keeps its old arithmetic exactly in this commit. The default `PhysicsObject` (the pool's empty slots) is now a defined inactive body instead of one with an uninitialized radius and mass.
- **Commit 2, `refactor(dotio): separate enemies on their held bodies`** (the step the issue names, with a changed order of operations). Before, separation integrated a copy for the velocity, moved a second copy to `position + velocity` for each contact, and then integrated the enemy once more by the displacement, so it ended at `position + (next - position)`. Now it integrates the held body once with friction and resolves each contact on the held bodies of the enemy and its neighbor, so it ends at `next` itself.
- A new test, *each neighbor an enemy pushes meets it at the velocity of its own move*, pins the rule from the second decision below.
- `main` (with #286 and #287) is merged into the branch; no conflicts.

## Decisions

- **Every entity holds the body, as a public field `body`, including arrows and bolts.** Crates already hold theirs as `Crate::body`, so all of Dotio reads one form (`x.body.position`). Accessor functions or a body only in `PhysicsObject` would have given two forms. A projectile keeps the Body defaults for shape and mass, which nothing reads, as the temporary body in `MovingObject::update` did. Not `kinetra::ValidBody`: separation and the crates give the body to `resolve_contact` as `Body &`, which `ValidBody` does not allow.
- **Every neighbor meets the enemy at the velocity of its own move.** On a held body `resolve_contact` also changes the enemy's own velocity, so with two contacts in one update the second neighbor would get an impulse from an enemy already slowed by the first. Before, that never happened: every contact started from a fresh copy at the steered velocity. Separation now sets the held body's velocity back after every push, and afterwards, as before, the velocity is the displacement per update. That keeps the rule as it was; only the order of operations changes, which is what the issue describes. A velocity that accumulates would be a separate behavior choice, comparable to the "stiffer separation" from #287's review notes. Measured: in 221 of the 268 updates with two or more contacts (72 runs, see below) it would give a neighbor another velocity.
- **After separation the velocity is the displacement divided by `delta`** (`delta` is always 1). Before, the code mixed `position + velocity` (without `delta`) with a final integration by `delta`, so it was correct only at 1. With `delta = 1` it gives the same bits; with `delta = 0` the enemy does not move along its velocity, only the pushes move it, and it keeps its velocity.

## Recording change

| Recording | Before (#287, `f917683`) | After (`d310e5c`) | Cause |
| --- | --- | --- | --- |
| Fingerprint seed 42, Medium, 30 s | `0x9d126f5dc5068339` | unchanged | See below |
| Characterization seed 5, Hard, PASSING + path wander | `0x0894aab2f03cb12a` | unchanged | See below |
| Characterization seed 11, Hard, PASSING + path wander | `0x4f2c48684a77ed97` | unchanged | See below |
| Inspector traces, behavior smoke | – | unchanged | Pass as recorded in Debug and Release |
| Dotio media (7 captures) | – | unchanged | Byte-identical after a re-render, nothing to commit |
| Behavior benchmark, 20 seeds × 120 s, steering and path wander | fingerprints `f580d69de24bae21 416b7735c3fd7a13 d67b3315ea660909` / `db929a5229d559c3 69836b1b9891864d bf50abe631a84324` | unchanged | Every statistic identical; only the timing lines differ |

**Why the changed order changes nothing.** The only arithmetic that changes is the enemy's final position: before `p + (n − p)`, now `n`. By Sterbenz's lemma `n − p` is exact when `p` and `n` lie within a factor two of each other, and then `p + (n − p)` is exactly `n`. In Dotio that holds everywhere except within a few pixels of the resident window's origin (a move is at most a few px per update, the window is 15,500 px). Streaming retires enemies near the window's edge, so no simulated enemy stands there.

**Measured, not assumed.** The fingerprint rounds to 1/64 px, so it could hide a 1-ulp difference. The comparison was therefore bitwise:

- A harness hashed the raw bits of every float (player, every active enemy's position, velocity and fear, arrows, bolts, crates with velocity) after **every update** in 72 runs: seeds 1 to 12 × Easy/Medium/Hard × steering/path wander (path with PASSING), 60 s each, the scripted commands of the fingerprint. Before vs after: **0 of 72 runs differ**, in no update. Commit 1 on its own against before: also 0 of 72.
- Temporary instrumentation (not committed) in the same 72 runs: **1,701,459** enemy updates, of which 14,140 with a contact and 268 with two or more. `start + (final − start)` differed from `final` **0 times**.

**Effect on the game:** none measurable, since every recorded run and the benchmark are bitwise or statistically identical. Examples from the benchmark, Medium steering, before = after: pursuits that find the player 92.8 %, deaths 14.50 per 10 min, stuck 0.002 per enemy-minute.

**Performance:** release benchmark, 5 seeds × 60 s, three alternating runs. Before: 12.1k / 12.4k / 12.2k UPS. After: 12.7k / 12.9k / 12.3k UPS. No measurable difference; if anything slightly faster, since the copies are gone.

## Verification

- `cmake --build --preset dev` (whole tree, Dotio and capture under `-Werror`): passed.
- `ctest --preset dev -R '(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))|(^kinetra_capture)|(^kinetra_math_check$)'`: 110/110 passed. Dotio set alone 73/73 before (on #287) and 74/74 after (one new case). `ctest --preset dev -LE soak -E 'i4sim|demo'` after commit 1: 137/137.
- Release: `ctest --preset release -R '(^kinetra_dotio(:|_behavior_smoke$|_inspector_trace))'` 73/73 passed (incl. the new case), on #287 72/72.
- After merging `main` (coordinating session, headless Release, whole tree): `cmake --build --preset headless` passed; `ctest --test-dir build-headless -LE soak`: **454/454 passed** (Dotio, i4sim, Demo, capture, math check). `clang-format` 23.1.5 (CI's pinned version) `--dry-run --Werror` on every tracked C++ file: clean.
- `cmake --build --preset graphics` and `xvfb-run ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|(kinetra_capture_smoke)'`: 17/17 passed (software Mesa).
- `xvfb-run tools/capture/capture_media.sh build-graphics dotio dotio-preview dotio-debug dotio-settings dotio-aids dotio-clip dotio-debug-clip`: all files byte-identical, nothing to commit.
- The bitwise sweep and the instrumentation above (harness in the worker session's scratchpad, not committed).
- `kinetra_dotio_behavior_benchmark --seeds 20 --seconds 120 --wander steering|path` before and after: identical apart from the timing lines.
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new, 69 allowlisted lines (unchanged).
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `check_copies.py --term physics_adapter --term physics_body --term apply_body`: one hit, `apply_body_impulse` in Kinetra's `math-physics.md`, which is Kinetra's own function and correct. `git grep --recurse-submodules -i 'physics_adapter\|physics_body\|dotio::apply_body'`: nothing.
- New test: *each neighbor an enemy pushes meets it at the velocity of its own move*. It checks the neighbors' velocities against a replay of the pushes and that the enemy's velocity is its displacement, and requires that a velocity that accumulates gives something else. Mutation check: without resetting the velocity it fails, while the fingerprint and characterization still pass.
- Not run locally: the soak run (`-L soak`) and the Windows builds; CI covers Ubuntu and Windows GCC/Clang.

## Review notes

- The diff is large but mechanical: commit 1 is mostly `x.position` → `x.body.position` (also `velocity`, `radius`, `direction` → `body.angle`), done by compiler errors. No recorded result changes, bitwise checked. The substance is in `static_object.h`, `moving_object.*`, `physics_object.*`, `crates.cpp`, `grid.cpp` and `enemy.cpp`.
- **The issue's expectation does not hold:** "the order of floating-point operations changes" is true, but in Dotio's value range it changes no bit. The issue text is updated accordingly after the merge.
- The recordings do not pin the velocity rule (decision 2). The mutation that lets the velocity accumulate keeps the fingerprint and the characterization; only the new case catches it.
- `Enemy` and `Player` grow by a few bytes per object (the Body's unused `half_extents`, `acceleration` and an empty `vertices` vector). Copying an empty vector allocates nothing; the benchmark shows no cost.
- Dotio's README has been updated: the file table (`physics_adapter.h` gone, `neighbors.h` added to the layout, the base classes described), the architecture diagram, the new invariant **Held bodies** with the separation contract, and the test table (58 cases). `///` contracts in `static_object.h`, `moving_object.h`, `physics_object.h` and `enemy.h` (`separate_from_neighbors`).

---
_Generated by [Claude Code](https://claude.ai/code)_
