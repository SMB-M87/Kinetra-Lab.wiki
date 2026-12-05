# feat(evo): learn from i4sim movers

*Pull request [SMB-M87/Kinetra-Lab#514](https://github.com/SMB-M87/Kinetra-Lab/pull/514), merged 2026-12-05 from `feat/evo-i4sim-school`.*

## Problem

Evolution has schools for Demo and Dotio. It cannot yet learn from i4sim's movers or compare their descendants in the same habitat. This is one step of [Evolution lab #263](https://github.com/SMB-M87/Kinetra-Lab/issues/263).

## Decisions

- Watch the existing i4sim junction, corridor and predictive passing showcases through the headless simulation. Keep all integration in Evo's private school target and reuse i4sim's bundled catalog.
- Sample the actual velocity change across one Evo decision window. Express it in the mover's initial body frame and in shares of its acceleration limit. Mirror i4sim's axes and use the next waypoint as the attractor. Include stops while a mover has a goal, so the school observes both going and waiting.
- Keep Demo and Dotio's tribe identifiers and add i4sim as tribe 2. Add `--school i4sim` and include it in `all`. Preserve the existing individual schools and the generation format.

## Test plan

- Verify finite, bounded, varied and repeatable lessons. Verify the learned policy reduces error on a separate i4sim showcase.
- Exercise the real CLI with i4sim alone and with all three schools, including the bundled resource path.
- Compare independently trained pupils across the same seed and both habitats with births, deaths and mutation disabled. Record the observed transfer separately from imitation error.

## What and why

Evo now trains a founder on i4sim's movers. `--school i4sim` runs that tribe on its own, and `--school all` starts a mixed population with equal founder counts from Demo, Dotio and i4sim. The census includes i4sim, and the window uses Evo's existing gold color for tribe 2.

## Verification

- Built `kinetra_evo_tests`, `kinetra_evo_presentation_tests` and `kinetra_evo` with the `dev` preset and graphics tests enabled. `ctest --test-dir build-dev -R '(^kinetra_evo|^kinetra_smoke:evo)' --output-on-failure -j 4` passed 72 tests, including five graphics and smoke tests with offscreen SDL and software Mesa.
- Format, changed-file clang-tidy, mathematics, documentation, input and whitespace checks passed locally.
- With seed 1 the i4sim school produced 842 lessons. The independently trained pupil's error over both actions on the held-out H-shaped hall was 0.00881, compared with 0.00927 for zero acceleration and 0.09743 before training.
- In a seed-1 maze with normal evolution, `--school all` started 16 creatures per school. At 60 seconds Demo, Dotio and i4sim had 90, 41 and 45 living creatures, respectively. The Evo README records a separate controlled foraging comparison with 30 exact copies per pupil.

## Review notes

The adapter preserves the timing and units of observed motion, keeps complete windows, retains examples of stopped movers with a goal and uses the bundled blueprints next to the executable. The hold-out regression compares against both the starting brain and a zero-action baseline. The foraging comparison uses one seed, and i4sim training did not improve food collection in that trial.
