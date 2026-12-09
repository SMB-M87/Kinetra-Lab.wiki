# feat(evo): --movement body, a heading with drag and a turn rate (#652 step 3)

*Pull request [SMB-M87/Kinetra-Lab#681](https://github.com/SMB-M87/Kinetra-Lab/pull/681), merged 2026-12-09 from `evo/652-body`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Limits from size `s` and elongation `e` | Forward drag `k = P / V` (push over top speed, 3/s for every body today), side drag `k * e`, turn time `0.1 s * s * e`, turn rate `6 rad/s / (e * (1 + speed / V))`; `BodyScale` holds them as factors (1 for the round body of size 1) of `max_acceleration / max_speed`, the new `WorldSettings::turn_time` and `turn_rate` | Full thrust ends at today's top speed; a keel makes a long body slip less; a larger, longer body swings round slower; at top speed a round body's rate is exactly what a full left asks (`P / V`), so it can just make the glider's circle, and a long body's is wider |
| The asked turn | `left * P / max(speed, P / rate at rest)`, clamped by Kinetra to the rate at that speed | Above 2 units/s (round body) a left is realized exactly as centripetal acceleration `left * P`; below it a body turns at `left` times its rate at rest, on the spot at rest, continuously, never 0 / 0. Changed from the plan's `max(speed, P / rate(speed))`, which realizes no partial left below top speed for a round body (told the orchestrator) |
| Facing | Under `body`, `Creature::facing` is the heading; `move_body()` writes it, and `travel()` no longer sets it from the velocity; senses read it as before; teachers unchanged | As decided in #677 |
| Storage | Version 7 only under `body`: the `brain` layout line (also for reflex brains) and each creature's angular velocity after its facing; gliders keep their versions and bytes; a file before 7 reads with angular velocity 0 | Lowest version that holds the file |
| A stored world of bodies | Goes on as bodies without `--movement` (`World::restored()` sets it, as with minds); an explicit `--movement glide` for it is refused | Orchestrator's review point: as gliders it would silently drop every turn |
| Decision row "exactly" | Corrected: drag's fixed point is exactly `push / k`, reached within `1 + 1/(k dt)` float steps (Kinetra#251) | |

Rows in `labs/evo/decisions.md`.

## What and why

Refs #652

Step 3 of #652's plan (#677): `--movement glide|body` (`WorldSettings::movement`). Under `body` each creature thrusts along a heading of its own against drag and turns that heading within a turn rate, through `kinetra::step_heading_body` (Kinetra#251). `glide` stays the default and is untouched.

## Release video

- **Title card** Bodies with momentum
- **Plain narration** With `--movement body` the creatures no longer glide: they coast and slow down, a fast one curves wide, a long one swings round slowly, a small one darts.
- **Programmer narration** Each creature now has a heading and an angular velocity. Its forward output is thrust against linear drag, its left output a centripetal acceleration up to a turn rate that falls with length and speed; Kinetra's `step_heading_body` integrates it implicitly with only `+ - * /` and square roots, so the world stays the same on every compiler.

## Verification

- `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow'`: all pass (310), with no fingerprint re-recorded except the new one.
- New `movement_tests.cpp` (11 cases): factors, default, glider never turns, full thrust reaches top speed (size 1 and 2), still body stays still, half left gives `0.5 P` centripetal (measured on the velocity) within the rate and full left gets the rate, mirror, radius grows with elongation, reversal at rest within `pi / rate + 2 T` for four bodies, stored mid-turn goes on tick for tick (reflex and minds, version 7), stays bodies under glide rules, glider file read as bodies.
- New `body` meadow fingerprint in `world_tests.cpp` (recorded on GCC; CI's Clang and MSVC confirm).
- `kinetra_evo_arguments:world`: stores a body world (version 7), loads it on as bodies, refuses `--movement glide`; argument checks for an unknown movement, `--hold-school` and `--tournament`.
- `glide` untouched: Release base (main before this PR) vs this branch, `--open-world --seconds 60 --save-world` and `--graduates --hunters demo --seconds 60 --save-world` give byte-identical files (sha256 equal). Stored open world, duels and all recorded fingerprints pass unchanged.
- Graphics: `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 25 of 25 pass (headless).
- clang-format 23.1.5, tidy_changed (8 clean), check_math (nothing new), check_docs, check_copies, verify_impact: clean. Clang `-fsyntax-only -Werror` on the changed sources.
- Speed table, Release, best of five, glide and body alternated (`--speed-table [--movement body]`, 20 s per row), ticks/s:

  | world | creatures | glide | body | body / glide |
  | --- | --- | --- | --- | --- |
  | meadow | 100 | 26,567 | 24,828 | 0.93 |
  | meadow | 300 | 6,937 | 6,735 | 0.97 |
  | meadow | 1,000 | 1,742 | 1,805 | 1.04 |
  | meadow | 3,000 | 518 | 490 | 0.95 |
  | open | 100 | 30,575 | 25,316 | 0.83 |
  | open | 300 | 8,356 | 7,401 | 0.89 |
  | open | 1,000 | 1,694 | 1,522 | 0.90 |
  | open | 3,000 | 516 | 475 | 0.92 |

  The body worlds also live differently (other densities and paths), so this is not the step's cost alone. Glide against the base build, same method: meadow 1.00–1.02, open 0.85–0.98, within the machine's run-to-run noise (open 100 measured 28 500 base, 25 800 and 30 600 in two rounds of this branch).
- School in a `body` world: the school's exam error does not depend on movement (seeds 1–3, Demo: 0.17→0.10, 0.16→0.10, 0.18→0.11). Duels of a Demo graduate against an unschooled ancestor (seeds 1–3, three duel seeds each, 120 s): glide 6 wins, 3 draws; body 4 wins, 3 losses, 2 draws. The school still helps in a body world, but less: a finding for #644. Eight seeds deferred to the #644 batch.

## Review notes

- Look at `World::move_body()` (`world.cpp`), the turn formula, and `world_state.cpp`'s version choice.
- `--hold-school` and `--tournament` refuse `--movement` (as they refuse `--brain-kind`).

### For the next worker

- Founder codes for duels: `kinetra_evo --school demo --seed N --seconds 1 --code` and `--unschooled`; `--duel A B --movement body`.
- A world-level test of movement needs `decision_ticks = 1` and a mid-life restore must pass `world.settings()` as rules (a helper that changes settings internally hides them otherwise).
- `steady(forward, left)` in `movement_tests.cpp` gives exact outputs (a bias of 1e9 squashes to 1.0f).
- Speed tables vary ±10% between rounds; alternate and report base glide too.

Sessions: https://claude.ai/code/session_01X7aQDC9HAL1fgYkw6VSSC3

---
_Generated by [Claude Code](https://claude.ai/code)_
