# evo: body as the default movement, schools held again, release world founded anew (#713)

*Pull request [SMB-M87/Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/pull/718), merged 2026-12-10 from `evo/713-defaults`.*

## Status / resume point

**Done, ready to merge (head 66daa52).** All five steps, plus the stream shot picked again on review (66daa52), built, verified and pushed.

## Problem

The #644 batch decided v0.3.0's defaults (#693, rows at the end of `labs/evo/decisions.md`): reflex stays the brain, **body becomes the movement**, pieces stays the ecology, no reward, drifts off, `--school-cells` and `--school-boids` off. Of these only the movement is a change in code; the rest are today's defaults and stay. The stored schools (`labs/evo/schools/*.school`) are still those the v0.2.0 release held, before #633's curriculum; #674's plan holds them once, here. The release world (`worlds/open.world`) is founded from those graduates, so it is founded again after the holding, now as a world of bodies.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where `body` becomes the default | **In the program** (`kinetra_evo`): a world it *founds* (graduates, unschooled, a school's pupils, a duel, a generation, `--speed-table`) moves as bodies unless `--movement glide` is given. `WorldSettings{}.movement` stays `glide`, the engine-level rule | (1) The school's classes, the exams' forage and the trials build `WorldSettings{}` directly; #693 notes that a school "is taught as today and only the world runs under bodies" (`--hold-school` refuses `--movement`), so the school must stay glide, and keeping the struct's default is how it stays glide without touching the school. (2) A stored world keeps its own movement: a world of gliders (versions ≤ 6) reads as gliders, as `world_state.cpp` relies on `WorldSettings{}` for that. (3) Every test fingerprint built from `WorldSettings{}` (world, crowd, settling, mind, plants) keeps its value, so the only fingerprints that move are those of the stored schools and the stored world, each for a named reason. The alternative, flipping the struct, would move every fingerprint and force the school and the reader to pin glide explicitly |
| Where the default is applied | After `lives_on()` on the founding path only (`start.settings.movement = movement.value_or(body)`), and in `--speed-table`; not in `lives_on()`, which also adjusts stored worlds | `lives_on()` runs on `--from-world`/`--open-world` too, where a default would turn a stored glider world into bodies |
| `--tournament` | Stays glide (it refuses `--movement`); its test now calls the duels it compares against with `--movement glide` (b049515), and `reference.md` says so | Approved in the plan review; the batch decided nothing about it. Worth a look: a user's `--duel` of two codes now runs bodies while a `--tournament` of the same codes glides |
| Launcher, tour, capture | The launcher's habitats (MEADOW … MEADOW WITH CAMPS) found bodies too (`launcher/src/applications.cpp`), through one constant `evo::default_movement` (`world.h`) that `main.cpp` shares; OPEN WORLD keeps the stored world's movement, now bodies. The tour and every capture scene start Evo through the launcher, so they move as bodies; no scene was pinned to glide | Orchestrator's point 2: the user's decision is for everyone |
| What the program prints | Keeps `Movement: bodies` for a body world, as today, so it now shows on every founded run and on `--open-world`; `--movement glide` prints nothing extra | No new output; three argument checks and the duel check now expect the line |
| Holding | The `kinetra_evo_hold_schools` target's commands, but the four habitats run **in parallel** (the target runs them one after another): `build-release/kinetra_evo --habitat H --hold-school labs/evo/schools/H.school` for H in meadow, maze, rift, open. Reflex (the holding takes no `--brain-kind`), `--school-cells`/`--school-boids`/`--school-debug-layers` off (the defaults) | The batch's decisions; the target and the parallel commands give the same files (each habitat is one process, seeded by its own arguments) |
| Release world | `kinetra_evo_found_open_world` as it stands: `--graduates --habitat open --settle --seed 4 --seconds 600 --save-world worlds/open.world`, now founding bodies (world version 7) | Today's seed 4 kept; shard C's C4 picks the seed and says so |
| Batch reproducers | `tools/evo_observe/examples/v0_3_0/*` stay as they are; their README now names c0c4e76 as the build that reproduces them (d32d603). `examples/release.json` follows the new defaults | Pinning `--movement glide` would not make them reproduce anyway, since the schools change too |

## Test plan and order

1. **Code** (`src/main.cpp`; README option table, `reference.md` if it names the default; decision row 195 gets "done in #713"). Check: every fingerprint test passes **unchanged** at this commit (stored schools and world not yet touched), proving the flip reaches only founded program runs. New argument test: `kinetra_evo --unschooled --seconds 1` says `Movement: bodies`, and `--movement glide` does not; `--open-world` still loads the stored glider world as gliders (until step 4). `movement_tests`' `WorldSettings{}.movement == glide` stays.
2. **Hold** in `build-release` (GCC, Release), four processes at once. Timed on this machine by #693 (Release, 4 cores): maze 8 classes ≈ 210 s, four habitats ≈ 14 core-min, so **≈ 5–6 min wall** in parallel; the Release build itself ≈ 10–15 min. Commit the four `.school` files alone.
3. **Fingerprints of the schools**: rebuild dev, run `ctest --preset dev -LE 'soak|slow'` for `kinetra_evo*`; each failing fingerprint that reads the stored schools (graduates, open world, observatory, application, presentation, crowd tests that call `graduates_for`/stored schools) is recorded again, and **only** those. Any other fingerprint that moves stops the work and is explained in the PR. Commit.
4. **Found** the world (Release build, a few seconds). Commit `worlds/open.world` alone.
5. **Fingerprints of the world** (`open_world_tests`, `--open-world` argument tests), recorded again; docs (`findings.md`' sentence "the change of code and fingerprints is #651's last step", README "World of the release" row, school tables if they quote the held schools). Commit.

Proof that nothing else changed: step 1 alone passes every fingerprint as on `main`; steps 3 and 5 list each recorded value with the file it reads (schools or world) in the Verification table, old → new. GCC and Clang (dev) both pass every Evo fingerprint after step 5; CI covers the Windows compilers. The slow `kinetra_capture_release_stream`/`_energy` checks are run once and reported; their seeds are shard C's (C5), so a failure is reported, not fixed here.

Not in this PR: shard C's measurements, seed pick and scenes (#644); calibrating flow (v0.4.0); any default the batch did not decide.

## What and why

Closes #713. Refs #651, #644.

## Release video

The release world (launcher → Evo → OPEN WORLD, the stored seed 4) now opens on bodies: creatures carve arcs, coast and slip in turns, and round ones walk where they used to slide. Worth a shot in v0.3.0's video beside the brain panel, but which seed and which scene is shard C's (C4/C5), on the held world; nothing is filmed here.

## Verification

Machine: this cloud container, 4 cores. GCC dev and Release builds; Clang syntax checks.

| Check | Result |
| --- | --- |
| **Step 1 alone** (07eba4b + test fixes, the *old* schools and world in the tree): `ctest --preset dev -R '(^kinetra_evo)\|(^kinetra_menu:)\|(^kinetra_launcher:)' -LE 'soak\|slow'` | 406/408; every C++ fingerprint unchanged. The two failures were output checks, not fingerprints: `kinetra_evo_duel` (the new `Movement: bodies` line) and `kinetra_evo_arguments:tournament` (its duels now found bodies), both fixed in b049515 |
| Holding (`build-release/kinetra_evo --habitat H --hold-school labs/evo/schools/H.school`, four at once) | meadow 237 s, maze 287 s, rift 228 s, open 148 s: **under 5 min wall**. Exams: graduates beat their pupils 48/48, 47/48, 48/48, 38/48 |
| Same suite after the holding (310d000) | 406/408: `crowds keep the fingerprints…` (crowds founded by `graduate_founders(stored_schools())`) and `the stored open world is the settling world of the graduates…` (world not yet founded again). Nothing else moved |
| Fingerprints recorded again (9b88dc1) | `crowd_tests.cpp` hunted 18306565760926566742 → 16094800353887133752, settling 10338975934905811479 → 10239994818489273110; reason: the held schools' graduates |
| Founding (`kinetra_evo --graduates --habitat open --settle --seed 4 --seconds 600 --save-world labs/evo/worlds/open.world`, the target's command) | 3.0 s; world version 7 (bodies), tick 36000, 114 creatures: meadow 13, maze 11, rift 84, open 6 (all four tribes alive; before 51/6/29/21) |
| Same suite after founding + 73e31e2 | **408/408** |
| Graphics: `ctest --preset graphics -R '(kinetra_evo_graphics\|kinetra_smoke:evo)\|(^kinetra_graphics:Evo starts)\|(kinetra_graphics\|kinetra_smoke:launcher)\|kinetra_capture' -E 'release_stream\|release_energy'` | **100/100** (evo graphics 30, launcher/graphics 12, smoke 8, capture 44 + tour tools + capture smoke + arguments). No launcher or capture fingerprint moved |
| Slow release shots, at 73e31e2 | energy shot OK; stream shot failed ("0 not greater than or equal to 5": its 84 s and rock were picked on the old schools, which its live school's founders draw on) |
| Stream picked again (66daa52): seed 7 kept, `--movement body`, times 60–120 s in steps of 4 grown and stored, moving creatures within 3 units of each rock counted | best at **92 s: 17 creatures** past the rock at (0.07, −14.32) (88 s: 7, 96 s: 11); 40 s of compute. `shoot.sh` and the v0.3.0 capture README updated |
| `ctest --preset dev -R 'kinetra_capture_release_(stream\|energy)\|kinetra_capture_tour_tools'` | **3/3** (stream 63 s, energy 65 s); these two are the only soak/slow tests of Evo, capture, launcher or menu in the dev build, so main's slow job has nothing of this PR's left to fail |
| clang-format 23.1.5 `--dry-run --Werror` on the changed C++ | clean |
| Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` | `main.cpp`, `applications.cpp`, `crowd_tests.cpp` clean (`runtime_tests.cpp` has no dev compile command; tidy covered it) |
| `cmake --preset tidy`; `tidy_changed.py --base origin/main` | 5 runs clean |
| `check_math.py --base origin/main` | nothing new |
| `check_docs.py`, `check_copies.py --base origin/main` | all links resolve; 0 places |

## Review notes

- To look at: the program/launcher default with `WorldSettings{}` gliding (`world.h` `default_movement`, `main.cpp` founding path, `applications.cpp`), the tournament staying glide, and the stream shot picked again (`tools/capture/releases/v0_3_0/shoot.sh`).
- Stored-file diffs: the four `.school` files change only their eight `g` lines each; `open.world` is a new world (version 7), not an edit.
- For the next worker (shard C, #644): defaults now are **reflex, body, pieces, no reward, drifts off, no `--school-cells`/`--school-boids`**; the schools were held with reflex under #633's curriculum (310d000), and every `--graduates` run founds from them. `worlds/open.world` is founded on **seed 4 (kept from v0.2.0, not picked)**: C4 picks the seed and stores it with `cmake --build build-release --target kinetra_evo_found_open_world` after changing its `--seed`, then the argument check `kinetra_evo_arguments:open-world` (it names seed 4) and this PR's Verification numbers change. This PR picked the stream shot's time and rock again on its seed 7 (92 s, rock at (0.07, −14.32)) so that the slow check passes; **the rest of C5 (the stream's seed if wanted, the energy scene) and C4's seed pick stay shard C's**. The batch's reproducers in `tools/evo_observe/examples/v0_3_0/` reproduce only on c0c4e76 (their README says so); C's runs use the new defaults with no `--movement`. `findings.md`'s Bodies section now says #713 made the change.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFaQ6Kcy8zJdsLuhHf) · [orchestrator](https://claude.ai/code/session_01X7aQDEUfXsN9LhGmkBKrku)

Effort: 41.8k tokens written (≈ 64 pages) · 18.9M read · $5.80 at 2026-12 prices, 00:08 UTC (worker, counted by the orchestrator at the merge)
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFaQ6Kcy8zJdsLuhHf","role":"worker","written":41767,"read":18896401,"usd":5.8037,"at":"2026-12-10T00:08:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
