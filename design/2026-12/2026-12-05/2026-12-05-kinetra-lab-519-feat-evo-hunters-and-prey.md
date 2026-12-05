# feat(evo): hunters and prey

*Pull request [SMB-M87/Kinetra-Lab#519](https://github.com/SMB-M87/Kinetra-Lab/pull/519), merged 2026-12-05 from `feat/evo-hunters`.*

## Problem

Evo's creatures only forage. Issue #263 lists predators and prey as the next step. The README also left one question open: do Dotio's pupils fare better as predators?

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a hunter is | A `Role` (grazer or hunter) inherited by a whole line, like the tribe. Same body and brain layout | A role that mutates would need a rule for a child that switches halfway, and a census per tribe would mix both. A fixed role keeps both populations readable, while their brains still evolve |
| How a hunter finds prey | Its attractor is the nearest grazer it smells | It reuses everything school taught. A pupil that learned to walk to its waypoint walks to its prey |
| How prey notices | Eight new senses: the nearness of the nearest hunter per sector (21 → 29 senses, 290 → 386 genes) | A grazer can tell a hunter from a neighbor. That is the least it needs to learn to flee. Teachers never meet hunters, so fleeing has to come from evolution |
| Energy per catch | 0.6 (a child costs 2) | Measured: at 2, hunters outnumbered grazers within a minute and emptied the meadow. At 1, grazers collapsed after 7 minutes. At 0.6, both lived side by side for 20 minutes on seeds 1 to 3 without a rescue |
| Rescue | Per role: below 6 grazers, a grazer founder walks in; below 2 hunters, a hunter founder (only if the run has one) | A hunter line survives a crash without filling the meadow with grazers. Worlds without hunters behave as before |
| CLI | `--hunters demo\|dotio\|i4sim\|random`, `--hunter-count N` (default 8). The hunter pupil uses a stream of its own (`seed + 1`) | Adding hunters changes no grazer founder |
| Look | Hunters are rings in their tribe's color around a dark core; the population graph shows hunters in red at the foot of each bar | Demo's grazers are red, so a red ring alone was unreadable (checked on a filmed frame) |
| Archive | Format version 2, with the role after the tribe | The layout line (29 senses) already refuses older files. The version bump names the line change |
| Rocks | They keep a creature's width from each other and from the walls; a rock that finds no place in 64 draws is left out | The new random brains exposed a latent bug: a creature pushed out of one overlapping rock landed inside the other |

## Test plan

- Senses: a hunter counts as a neighbor and as a hunter in the same sector. Without hunters, the hunter senses stay zero.
- World: a hunter smells, chases and catches a grazer, which feels it coming. The grazer dies, and the hunter gains energy within `prey_energy`. In a mixed meadow, lines keep their role, the account includes the caught, and two runs agree. Hunters are rescued apart. Settings and founders without a role are refused.
- Archive: the role round-trips. A grown meadow with hunters founds a meadow of exactly its brains, grazers first. A bad role and the old version are refused.
- CLI: a census with 48 grazers and 5 hunters, an unknown hunter school, and `--hunter-count` without `--hunters`.
- Graphics: a hunter's ring is in its tribe's color, and its core is dark.
- Re-recorded Evo's own world fingerprint, because the genome length changes every random brain. No recording or golden outside `labs/evo` changes.

## Measurements

Grazers caught over 600 s, summed over seeds 1 to 3, with all three grazer schools. The mean number of living hunters is in brackets:

| Hunters' school | Meadow | Maze |
| --- | ---: | ---: |
| Demo | 5,441 (15.0) | 4,486 (13.4) |
| Dotio | 4,241 (13.5) | 3,260 (10.3) |
| i4sim | 4,555 (14.0) | 3,408 (11.8) |
| None (random brain) | 2,856 (10.5) | 1,515 (6.4) |

Every school catches more than a random hunter does. Demo's pupils make the best hunters. Dotio's rank third, which answers the README's open question: no.

The new random draws also showed that `a pupil of i4sim's movers reduces its error on an unseen showcase` relied on seed 1. Over seeds 1 to 8, four pupils beat predicting zero on the unseen hall and four did not. All eight beat zero by 10 to 20 % on the floors they were taught. The test now asserts the latter and still asserts the 25 % drop on the unseen hall. The README says this plainly.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev -R '^kinetra_evo'`: 74 passed.
- `graphics` preset with offscreen SDL and software Mesa: `kinetra_evo_graphics:*`, `kinetra_smoke:evo`, `kinetra_smoke:evo-record` and the Evo CLI tests passed (21).
- clang-format 23.1.5, `tools/tidy/tidy_changed.py --base origin/main` (12 runs clean), `check_math.py --base origin/main`, `check_docs.py`, `check_test_input.py labs/evo/tests` and `git diff --check` passed.

## Review notes

Own review: the catch loop marks prey in `caught_`. A grazer caught earlier in a tick does not move, eat or breed. The compaction keeps order, and children are appended after `parents`, so they are never dropped. `founder_creature` picks the n-th founder of a role in turn. `loaded()` sets grazer and hunter counts from the file. A file with only hunters switches grazer rescue off so it does not throw. The README's school comparison table predates this change and says so. Evo's README clips are now out of date in their details: rock placement and random brains changed. They will be refreshed with a hunters clip in a follow-up docs PR.

Part of #263.

---
_Generated by [Claude Code](https://claude.ai/code)_
