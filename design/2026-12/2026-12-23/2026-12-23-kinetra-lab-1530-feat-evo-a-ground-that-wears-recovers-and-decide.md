# feat(evo): a ground that wears, recovers and decides where food falls (#632, step 1)

*Pull request [SMB-M87/Kinetra-Lab#1530](https://github.com/SMB-M87/Kinetra-Lab/pull/1530), merged 2026-12-23 from `feat/632-ground`.*

## Problem

Food in Evo falls at one steady rate, whatever happened on that spot before, so a place cannot be used up. This is step 1 of the plan in #1519: a ground under the worlds whose food falls in pieces. It is off everywhere until a later step of the plan.

## Decisions

The plan's decisions hold. What it left open:

| Decision | Choice | Why |
| --- | --- | --- |
| How food picks its place | One draw picks one of three points in proportion to richness. If the three are poorer than 1 on average, the draw can also land on none | Fresh or fed ground loses nothing, and one draw is one statement for every compiler |
| Which stream draws the three points | The first comes from the world's own stream for places, the other two from the ground's | With one seed the founders of `on`, `watch` and `off` start at the same spots, so step 3 compares worlds that start alike |
| A point in a wall of the large world | It drops out of the three before the choice; with no point left the piece is lost, as today | A wall is not poor ground and does not count as food the ground refused. It is rare: the search for a place already avoids walls, so this matters only when all its tries fail |
| Patches | All three points lie in the patch, and a refused piece still counts toward the patch's 160 | A worn patch moves on instead of staying until it is healed |
| Recovery | A straight line: from bare to ordinary in 300 s, and from 1.5 back to 1 in 150 s | With it, `balance` is exactly the richness that even grazing holds; a test checks 0.5 and 0.8 |
| The live FOOD rule | The wear of a meal of wild food is divided by the live `food_share`. At a share of 0 no wild food grows, and eating what still lies there wears nothing. Food from a field or a rift's store wears as one ordinary meal at any share | `balance` is about the world's whole food supply, and the live share is part of it. So evenly grazed ground settles at the same richness for every share, and more food stays more food. A field and a rift's store give the same number of pieces at any share |
| Where a piece came from | The world keeps it for each piece, and version 12 stores it. All sources are in the table below | A place inside a field does not tell: wild food falls there too |
| A drought | Not counted: a meal wears as much as before it | Ground may rest during a drought |
| Which cells smoke wears | Every cell that its circle covers a part of, each by the full amount. At 8 units that is up to 9 cells, where it was 5 | Wear in proportion to the covered part needs the area of a circle within a square, so arcsines, which differ between compilers. The price: with wide cells, a little smoke wears a whole cell |
| Feet, ash, smoke | Each is a share of a second's recovery: 0.2 per creature in the cell, 1.5 for a burning fire, 1.5 for a working kiln | One unit for all three. Below 1 it only slows recovery, above 1 it changes rested ground. First guesses for step 3 |
| Fields | A field ripens at the pace of its cell's richness, so fed ground also ripens it faster | One rule for both directions |
| A stored world without a ground | `--ground` can give it one, which starts fresh; a stored ground keeps its mode | The release's open world can be measured with it. Changing the mode is refused, like `--ecology` |
| The system `WEAR GROUND` | Runs after `WORK CAMPS`, has no row in the SYSTEMS menu yet | Nothing new appears on the screen before step 4 brings the layer and its card |
| Numbers of the `layers` line | All required, each once, in any order | A file that misses one would silently go on with another program's number |

Every source of food in a world with a ground, and what one eaten piece wears:

| Source | Wear | In the file |
| --- | --- | --- |
| Wild: the food at the start, what grows each second, patches | A meal divided by the live FOOD share | 0 |
| The hand | Nothing | 1 |
| A camp's field | One ordinary meal | 2 |
| The store beyond a rift, laid once when it opens (rift and large world) | One ordinary meal | 2 |

The fruit of `--ecology flow` is the only other source, and that ecology takes no ground.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off changes nothing | Every fingerprint recorded before this change is unchanged; five worlds stored by a build without the ground are byte for byte the same | Local |
| `watch` changes nothing | Creatures, food and every stream equal `off`: in each of ten minutes in a meadow, and for 30 s in all six habitats, the rift opened | `ground_tests` |
| `on` in all six habitats | Food avoids bare ground and walls, fresh ground refuses none, and what bare ground refuses is counted | `ground_tests` |
| Founders start alike | The same spots with `off`, `watch` and `on` in all six habitats, with and without patches, and the same place stream after the start | `ground_tests` |
| Food from a field or a rift's store | One ordinary meal per piece: a field at shares of 1, 0.5, 0.1 and 0, also after storing; a rift's store at 0. A world without a ground stores no source 2 | `ground_tests` |
| Grazing wears, rest heals; food follows the ground | From below and above; shares per cell; fresh ground refuses none | `ground_tests` |
| Ash, smoke, feet, fields, the hand | One test each, with a twin world without it | `ground_tests` |
| Smoke at any cell size | The exact cells it wears, at 8 and 32 units | `ground_tests` |
| More food stays more food | A grazed meadow at a share of 1 and then 2: the same richness, about twice the meals. The wear of one meal at four shares, with and without a drought | `ground_tests` |
| A piece with every place in a wall is lost | A patch inside a wall of the maze, in all three modes | `ground_tests` |
| A restored world is the stored one | All six habitats, `watch` and `on`, the rift opened; each refusal of a bad line | `ground_tests`, `world.cmake` |
| The same on every compiler | A recorded open world with a ground | `kinetra_evo_world_check` |
| Watching changes nothing | An observed world with a ground equals the unobserved one | `observatory_tests` |

## What and why

`--ground on|watch|off`, for every world whose food comes in pieces. The ground is a map of cells of 8 units that holds only cells that differ from their place's own richness.

- **Wears it:** meals, feet, the smoke of a working kiln. **Feeds it:** the ash of a burning fire. Food from the hand wears nothing.
- **`on`:** food falls more on rich ground, and fails as far as the ground is poor; a worn field ripens more slowly. **`watch`:** the same wear, ignored by food and fields.
- **Stored worlds:** version 12, only with a ground: a line `layers`, one line per changed cell, and the ground's stream. A piece of food can then have source 2, from a field or a rift's store. Without one, the large world stays version 11.
- **Observatory:** `ground.jsonl`, each minute the mean richness under each tribe's grazers and at its camps (`null` without any), and for the world the worn and fed cells, the poorest cell and the pieces refused so far (`barren`).
- Refused with `--ecology flow`; schools, exams and tournaments do not take the option.

What a reader must learn: what the ground is, what wears and feeds it, and the difference between `watch` and `on`.

Part of #632

## Verification

Risk level: Full (`python3 tools/verify/verify_impact.py --base origin/integration/632-evo-layers`). CI runs only light checks on this base, so these local runs are the evidence. All are of `77b39e115`, unless a line says otherwise.

**Since then, `6515ef39c`:** one name changed in one test (`ground_tests.cpp`), because Clang on Windows refused it (`-Wshadow`, found by CI on #1567). At that commit: all 42 ground tests passed, and Clang with the full warnings, tidy and format are clean on that file. The other suites were not repeated.

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo_explain_tests kinetra_evo_control_tests kinetra_evo_record_tests kinetra_evo_bench_adapter_tests kinetra_evo_world_check kinetra_bench kinetra_evo` | Passed, no warnings |
| `ctest --preset dev -j3 -R '(^kinetra_evo\|^kinetra_bench_standard:evo)\|(^kinetra_capture_video_tools$)\|(^kinetra_evo_(arguments:\|generations$\|control_(session\|record_session\|observed)))'` | 943 of 943 passed |
| `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo` | Passed |
| `ctest --preset graphics -j2 -L graphics -R 'kinetra_evo_graphics\|kinetra_smoke:evo'` | 76 of 76 passed (software rendering) |
| `kinetra_evo_world_check`, GCC (`dev`) and Clang (release) | `native_layered_world` changed, because two of the three places now come from another stream. Both builds played the same new value, 10820624949314904405, before it was recorded; both checks pass with it. No other recorded value moved |
| `tools/tidy/tidy_changed.py --base integration/632-evo-layers` | 16 runs clean |
| `clang-format --dry-run --Werror` on the changed files | Clean |
| `check_math.py --base origin/main` | Clean, no new allowlist line |
| `check_logic_io.py`, `check_comments.py`, both `--base integration/632-evo-layers` | Clean |
| `check_copies.py --base integration/632-evo-layers` | No stale copy |
| `check_docs.py` | Clean |

**The new tests fail without their fix:** with every meal at the live share, the tests of the field and of the rift's store fail; with all three places from the world's stream, the test of the founders fails; with source 2 not stored, two tests fail. The tester's fixes were tried the same way before `920228112`.

**Without a ground against a build without this change** (`b123e1452`), both release: the open world and the large world for 600 s, and a maze with nights, a rift and a meadow of patches for 300 s. The five stored worlds are byte for byte the same. No field was laid in these runs; the test of a stored field covers that. The same comparison for `watch` through the program ran only before `920228112`; now `ground_tests` holds it for all six habitats.

**Cost**, measured before `920228112` and not repeated, `kinetra_evo --open-world --seconds 600`, release without a window, processor time, run alternately, best of five:

| Round | `off` | `watch` | Difference |
| --- | --- | --- | --- |
| 1, another build running beside it | 2.84 s | 3.22 s | +13.4% |
| 2, machine still in use | 2.83 s | 2.87 s | +1.4% |
| 3, quiet machine after a restart | 1.88 s | 1.91 s | +2.0% |

Round 1 is over the bar of 3%, but single runs there varied from 2.84 to 4.09 s for the same command. I count rounds 2 and 3. The large world (seed 2, 1800 s) gave 2.69 s and 2.72 s, +1.0%.

**Not run:** Windows, the web build, the sanitizers, and the graphics suites of the launcher.

## Review notes

- `rules_tests` counts one more system that cannot be switched off, and `systems_tests` one more name. Three tests that asked for an unknown version now ask for 13.
- No recorded fingerprint changed; `world_check` gains one.

### For the next worker

- **Fields may be worn out too fast in the large world (calculated, not measured).** This holds at every FOOD share. Food there is 2 pieces a second, so one meal wears 0.067 of a cell. A field in full use gives a piece every 3 s, and by that sum its cell settles near 0.15. Step 3 should look at this before tuning anything else.
- In four single runs of the large world (seeds 1 to 4, 1200 s), living under `watch` and `on` was 20 and 10, 16 and 19, 22 and 19, 22 and 0. Too few to conclude from, and from before the founders of `watch` and `on` started alike.
- Smoke now wears up to 9 cells instead of 5 at the default cell. Step 3 starts from that when it tunes `smoke`, and should know that smoke wears more ground when cells are wide.
- When the FOOD rule is turned down, wild food that already lies there wears at the new share, so for a short while each of those meals costs more ground. Food from a field or a rift's store does not change.
- The open world hardly wears: its poorest cell stayed above 0.98 at tick 72000.
- Step 2 fills in `ground_place(point)`; `Ground::enrich(point, amount)` is there for #637.
- `layers_of` requires a ground on every `layers` line. Seasons without a ground need that loosened.

Sessions: [manager until 04:06 UTC](https://claude.ai/code/session_01PNJvEoL9o8ErrJW8uGvfqw) · [manager](https://claude.ai/code/session_01PNJvEnkXyEYamLZdRMuMwy) · [tester](https://claude.ai/code/session_01PNJvEnpXaeq7L8HZRUX4jx) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 179.2k tokens written (≈ 276 pages) · 25.7M read · $26.29 at 2026-12 prices, 06:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnkXyEYamLZdRMuMwy","role":"manager","written":179152,"read":25709989,"usd":26.29242164,"model":"opus","step_model":"opus","at":"2026-12-23T06:59:38Z"} -->

https://claude.ai/code/session_01PNJvEoL9o8ErrJW8uGvfqw

---
_Generated by [Claude Code](https://claude.ai/code)_
