# feat(skatepark): the park as data, seen from above

*Pull request [SMB-M87/Kinetra-Lab#1312](https://github.com/SMB-M87/Kinetra-Lab/pull/1312), merged 2026-12-22 from `ext/262-park-data`.*

## Problem

The plan of #262 (#1295) wants one description of the park that feeds drawing, collision and the builder. Until now nothing described a park, and the lab had no place in the repository. This is step L1: the park as data, and a first executable that shows it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Part kinds, **final in name after this step** | `ground`, `terrain`, `platform`, `bowl`, `bank`, `kicker`, `quarter`, `funbox`, `pad`, `ledge`, `down_ledge`, `stairs`, `square_rail`, `round_rail`, `down_rail`, `speed_bump` | One kind per thing a builder would pick. Coping, decks and posts belong to their part and are no parts of their own |
| Sizes | Named sizes (`Size`), and per kind a list with the smallest and largest value | One table checks a part, prints it, and can later fill the builder and the park file. A size the kind does not have is refused |
| Grass | One `terrain` part: heights on a grid whose lines lie at free distances | The reference's corner heights stay exact, with a table of 9 by 15 heights. A regular grid would blur them at the concrete |
| Under concrete and asphalt | The grass sinks 0.15 m below the floor there | Grass and floor never lie in the same plane |
| Turns | Eight steps of 45°, as a whole number | The builder's step, and the quarter turns are exact |
| Direction | A part's own x axis points down its slope; bank and quarter have their deck at the high end | One rule for every sloped part |
| Axes | x to the right, y to the north (the reference's z, reversed), z up, metres | Keeps left and right as in the reference |
| What may overlap | Anything may stand on or in ground and grass; a part may stand on a platform or a pad at its height; a down rail or down ledge may run along a bank or stairs with the same drop and in the same direction | Everything else in the same place is a problem with a text, which the builder (L9) can show |
| What runs down | Its run takes the place from its lower end up, its flat piece only from its own floor up; it may end on the ground, not under it, within the 1 cm that every height comparison allows | A down ledge starts on a platform and ends below it, so one height for the whole part is wrong at one of its ends |
| A part of several pieces | Each piece takes only its own place, at its own height: a funbox is its ramp, its ledge and its bench. A piece with a size of 0 is not there. The part's top is that of its highest piece | The ground beside a short bench is free, as the view from above draws it, and the collision shapes of L2 can follow the same pieces |
| Raised ground | Refused: `ground` and `terrain` have a `base` of 0 | One rule; what stands higher is a platform |
| The space under the first bank and the decks of the quarters | The platform reaches under them, 0.72 m further than in the reference | The reference is hollow there |

The 104 shapes of the reference became 30 parts: 1 grass, 3 ground, 1 bowl, 1 platform, 5 banks, 5 quarters, 1 kicker, 1 funbox, 2 pads, 4 ledges and 1 down ledge, 1 stairs, 3 rails, 1 speed bump.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every part within its size limits | Reference park has no problem; each limit of each kind refused on both sides and for a value that is no number | Full |
| No two parts overlap unless one stands on the other | Reference park has no problem; small parks for touching, standing, floating, turned and running down, in the bank's direction and against it; a funbox with each piece as the highest, and a ledge on the free ground beside its bench, in every turn | Full |
| Each row of the plan's table present | The count per kind, the surfaces of the ground, the meeting heights, the stairs | Full |
| The park from above | Pixels of grass, sand, asphalt, bowl, deck and rail; a funbox drawn only where a piece of it stands; every part in every turn; zoom and keys | Full |

## What and why

Part of #262.

`labs/skatepark` holds `kinetra_skatepark_logic` (parts, park, reference park), `kinetra_skatepark_presentation` (the view from above) and the executable `kinetra_skatepark`. The lab is not in the launcher and not in `release.yml`, so no published preview holds a lab that cannot be played.

**To try, and to see the park:** `cmake --build --preset graphics --target kinetra_skatepark`, then `build-graphics/kinetra_skatepark`. The wheel zooms; W A S D or the arrows move. `kinetra_skatepark --parts` prints every part without a window. There is no picture here: the repository offers no way to attach one without committing media.

## Verification

- Risk level: Full (`verify_impact.py`)
- After the review: all 44 skatepark cases in `dev-fast` and all 43 in `graphics` pass, and the checks below are clean again. The other areas' suites were left to CI.
- Before the review, `dev` build and the whole `dev-fast` run: 2200 of 2221 pass, all 37 skatepark cases of that time among them. The other 21, `kinetra_i4sim_pressure`, failed on a relative path from this machine's compiler cache setting; compiled without the cache, all 21 pass.
- `ctest --preset graphics -R 'skatepark'`: 43 of 43 pass. The shared guide's graphics cases passed before the tester's round and were not run again.
- `tidy_changed.py --base origin/main`, clang-format, `check_math.py` (allowlist unchanged), `check_logic_io.py`, `check_comments.py`, `check_docs.py`, `check_copies.py` and `check_test_input.py`: clean.
- The window was looked at on a virtual screen, whole park.
- Not run here: the web and Windows builds. CI's web build does not name this executable, so the browser first compiles the lab in L3.

## Review notes

- **Files other workstreams use**, each with the smallest change: `labs/CMakeLists.txt` (one line), `.github/labeler.yml` and `.github/release.yml` (label `area:skatepark`), `.github/workflows/ci.yml` (the folder in the test input check), `tools/coverage/coverage_report.py` (one module), `tools/verify/impact.md` (three rows). `CMakePresets.json` needed no change: only its web preset lists targets.
- **Read from the reference:** places and sizes only. No file and no code is copied.
- **Different from the reference:** the east side of the grass is a full rectangle, where the reference narrows to the south; its outer heights there continue the slope. The funbox stands exactly on the ground, where the reference sinks it 0.09 m. The stair rail is 2.34 m long, as the stairs are.
- `--data` is accepted because the shared smoke test passes it; the lab keeps nothing yet.

### For the next worker

- **For K1:** `Field` needs grid lines at free distances (`HeightGrid`: `across`, `along`, `heights` row by row), not one cell size.
- **For L2:** `extent()` gives a part's box in its own axes and `in_park()` places a point. `pieces()` gives the boxes a part really consists of, with their heights above its `base`: for a funbox the ramp first, then the ledge and the bench, as far as they are there; for what runs down, the run first. Along x a funbox is bench, ledge, deck, slope. A bowl's basin is shifted across by `basin_offset`. `height` of a down rail or down ledge is measured above its upper floor; it ends `drop` lower.
- **For L9:** a raised part counts as carried when it overlaps something at its height. Not refused yet: a part that hangs partly over an edge, and a down rail or down ledge that is shifted along its bank or longer than it. A down ledge's flat piece may then hang above the slope of its bank with no platform under it.
- A target that is not built shows up in CTest as `<name>_NOT_BUILT`; build it before reading that as a failure.

Sessions: [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT) · [tester](https://claude.ai/code/session_01X7aQDGf1wRZdxzJ2fAaz1E) · [reviewer](https://claude.ai/code/session_01X7aQDEox9bZ7wAKSQjwtcY) · [outside session](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 122k tokens written (≈ 188 pages) · 17.0M read · $15.48 at 2026-12 prices, 04:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCCJj5vJ3R7ycSZxPT","role":"manager","model":"opus","step_model":"opus","written":121881,"read":17039357,"usd":15.47865136,"at":"2026-12-22T04:18:34Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
