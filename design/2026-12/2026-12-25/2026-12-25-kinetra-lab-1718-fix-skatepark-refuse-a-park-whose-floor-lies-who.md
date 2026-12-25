# fix(skatepark): refuse a park whose floor lies wholly under the grass of a hill

*Pull request [SMB-M87/Kinetra-Lab#1718](https://github.com/SMB-M87/Kinetra-Lab/pull/1718), merged 2026-12-25 from `ext/1615-floor-under-grass`.*

## Problem

`park_problems` accepts a park in which a floor lies wholly under the grass of a hill beside it, so the player sees grass where the floor is. The example of the issue (terrain of 30 by 30 m rising 1 m toward a floor of 9 by 9 m, 5.5 m away) returned no problem.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Refuse the floor, or keep the grass off it | Refuse, with "ground lies under the grass of the terrain" | Keeping the grass off needs a hole or dent in the land, which changes what riders roll on as well as the picture |
| Which floors | Only a floor with grass over it and of which no piece shows | The reference park's main floor has a strip under the grass, and the kept file of version 1 has hills through its floor; both stay valid |
| A park saved earlier with such a floor | It is refused with the reason; the file stays and is not repaired. The same for the kept copy of an unsaved park | BUILD cannot have made one (below), so it reaches only files written or changed outside the application |
| The reason in BUILD | It stays "the grass is higher here", for a floor half or wholly in the grass; the new sentence is for files and unsaved copies | The player saw that reason before, and [the wiki](https://github.com/SMB-M87/Kinetra-Lab/wiki/Skatepark-building#why-a-place-is-refused) promises it |

The first two were chosen by the step's worker. The last was decided by the manager after the check. The third was decided by the orchestrator on 25 December 2026, with the user's leave of that day to decide open questions. **The user can overrule it.**

**Why BUILD cannot have made such a park:** the land depends on the terrain alone, BUILD cannot pick up or place a terrain, and since the version that brought saving (#1544) it refuses every floor placed, moved or turned to where any grass is above it. A hidden floor always has grass above it.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The issue's example is a problem of the park, for every turn | `grass_tests.cpp` | Targeted |
| A floor of which a piece shows, and the reference park, stay valid | `grass_tests.cpp` | Targeted |
| A floor past the end of the land stays valid | `grass_tests.cpp` | Targeted |
| BUILD never yields a hidden floor: random floors placed, moved and turned on the reference park and beside a hill | `grass_tests.cpp` | Targeted |
| BUILD gives the reason it gave before, and marks no part as in the way | `grass_tests.cpp` | Targeted |
| A park file with such a floor is refused with the reason, and cannot be written | `park_file_tests.cpp` | Targeted |
| The kept copy of an unsaved park with such a floor: told with the reason, no park opened, kept until the player throws it away, then building works | `unsaved_park_tests.cpp`, `unsaved_offer_tests.cpp` | Targeted |

## What and why

Closes #1615

A park whose floor nobody can see is refused with a reason when a park file or an unsaved copy is read. BUILD already refused such a floor and keeps its own reason for it.

## Verification

Risk level: Targeted (`verify_impact.py --base origin/integration/262-skatepark-parks`)

Head e60ac44d, with the train (d52a40a4, which holds #1702) merged in.

| Command | Commit | Result |
| --- | --- | --- |
| `ctest --preset dev-fast -j2 -R '^kinetra_skatepark'` | e60ac44d | 745 of 745 |
| `cmake --build --preset graphics` (everything), `ctest --preset graphics -j2 -LE 'soak\|slow' -R 'kinetra_skatepark\|kinetra_smoke:skatepark'` | e60ac44d | 794 of 794, in two parts: 543 passed before a time limit of our own ended the run, the other 251 after it. `kinetra_smoke:skatepark-watch` timed out at 120 s in the first part, while three other builds and test runs filled the machine, and passed in 83 s in the second |
| 30,000 random attempts to place, move and turn, on the reference park and beside a hill, compared with the builder of `main` (d3c0c345) | e60ac44d | The same refusal, part in the way and heights each time; before the fix 1,256 differed |
| `tidy_changed.py`, clang-format, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_math`, `check_test_input` | e60ac44d | Clean |
| Second check: 2 tests added in 3bdef1c8f; `ctest --preset graphics -LE 'soak\|slow' -R '^kinetra_skatepark(_park_file\|_play)?:'` | 3bdef1c8f; and merged with the train at cc8708a9 | 642 of 642; 661 of 661 |
| CI with base `main`: Linux, both Windows builds, web, clang-tidy, CodeQL | 3bdef1c8f | Green, `bench` skipped |
| `ctest --preset dev` and `graphics` with `soak` and `slow` | 94586de9 | All passed (735 in `dev`, 25 in `graphics`); not repeated after the fix |

## Review notes

Check: Targeted, two checks, 1 finding (the first), none in [the second](https://github.com/SMB-M87/Kinetra-Lab/pull/1718#issuecomment-8074394630), 129k tokens (Agent total)

- **The check's finding, fixed:** BUILD told the new problem of the park before its own answer about the grass. A `ParkProblem` now says that it is about the grass (`under_the_grass`), and then the builder still asks its own question.
- **For the writer, after the merge:** [Parts and the grass](https://github.com/SMB-M87/Kinetra-Lab/wiki/Skatepark-building#parts-and-the-grass) says that `park_problems` allows a part under the grass; that no longer holds for a floor that is wholly hidden.
- **Found while checking the claim about BUILD:** the first version of the rule also refused a floor with no land under it at all, past the end of the land, which BUILD does allow in a park from a file whose terrain lies far to one side. Fixed; its test failed before the fix.
- `under_the_grass` now looks only at the cells of the land below the part. The first worker compared it with the old way for 64,000 random parts: the same answers. `park_problems` and a builder attempt took as long as before, within the noise of about 10%, measured before the fix above.
- **Known limits:** a floor that shows for a sliver stays valid. With two terrains, which only a file can hold, the rule looks at the first one, as `under_the_grass` already did.
- The base is `main` for one full CI run, which is green on 3bdef1c8f; the base is now the train.

### For the next worker

- `copy_with_a_hidden_floor` (`parks_helpers.h`) makes an unsaved copy that is refused when read.
- `ctest --preset dev` has no `jobs`; with `-j4` all Skatepark tests take 31 minutes.

Sessions: first worker: subagent of the [first manager](https://claude.ai/code/session_01X7aQDGZAxrkgZ8K6hbBM6a) · [first orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc) · [manager, whose step subagent finished it](https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ) · check: subagent of the manager · [manager 22](https://claude.ai/code/session_01PNJvEpSCTPv9ANZV2MFdJg)

Effort: 105k tokens written (≈ 162 pages) · 20.3M read · $15.48 at 2026-12 prices, 17:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnN5rc5voKPtg7zYwZ","role":"worker","model":"opus","step_model":"opus","written":105105,"read":20264056,"usd":15.48035094,"at":"2026-12-25T17:36:17Z"} -->

https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ


---
_Generated by [Claude Code](https://claude.ai/code)_
