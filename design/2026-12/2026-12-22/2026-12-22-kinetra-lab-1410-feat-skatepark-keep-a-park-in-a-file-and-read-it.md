# feat(skatepark): keep a park in a file and read it back

*Pull request [SMB-M87/Kinetra-Lab#1410](https://github.com/SMB-M87/Kinetra-Lab/pull/1410), merged 2026-12-22 from `ext/262-park-file`.*

## What and why

Part of #262: the file half of step L10 of the plan in #1295. A park (its parts, its start and its name) goes to a file and comes back bit for bit, so that L10b can add the screen with the player's parks. Nothing in the running lab uses it yet.

`skatepark/park_file.h`, in the new library `kinetra_skatepark_saves` on `kinetra_lab_storage` (no window; the logic library does not know it):

| Call | Does |
| --- | --- |
| `write_park`, `read_park` | A park to text and back, in the shared scene file, format `skatepark.park`, version 1 |
| `save_park`, `load_park`, `park_entry` | The same in a `Store` |

A file is input from a stranger, so every refusal gives one `message` for the player, and `problems` with the place in the file:

| File | Message |
| --- | --- |
| Newer version | "This park was made with a newer version of Skatepark: update Skatepark to open it" |
| Not a park, cut off, nested more than 64 deep | "This file is not a park, or it is damaged" |
| A wrong, missing or unknown value | The same, followed by its place and what is wrong |
| Reads well but fails `park_problems` | "This park cannot be ridden: platform and bowl take the same place (parts 3 and 4)" |
| A part whose sizes are allowed but give no solids | "This park cannot be ridden: square rail cannot be built in these sizes (part 2)" |
| More than 200 parts, or a start that is not above any part | "This park cannot be ridden: …" with that reason |
| More than 2 MB | "This file is too large to be a park" |

Writing refuses the same parks with the same words, so a file that was written can always be read. `save_park` does not replace a park of a newer version. `build_problem(part)`, new in `pieces.h`, says whether a part can be built at all.

**The budget: `most_parts = 200` stays.** Measured in a release build on this container, 199 of one kind on one ground, best of five:

| Park | File | Read | `park_problems` | Solids |
| --- | --- | --- | --- | --- |
| The reference park, 30 parts | 12 kB | 0.5 ms | 0.05 ms | 0.2 ms |
| 200 parts, most kinds | 54 to 79 kB | 4 to 16 ms | 1.4 to 2.2 ms | 0.5 to 21 ms |
| 200 parts, slowest to check: funboxes | 102 kB | 18 ms | 12 ms | 3 ms |
| 200 parts, slowest to build: stairs of 30 steps | 60 kB | 26 ms | 1.4 ms | 48 ms (5,971 solids) |
| One terrain of 256 by 256 lines | 1.6 MB | 23 ms | 0.1 ms | 0.3 ms |

Reading includes the check and building each part once. The check grows with the square of the number of parts (0.5, 2.1 and 8.4 ms for 100, 200 and 400 pads). 200 is almost seven times the reference park and stays below a tenth of a second everywhere. The cost of drawing or riding such a park is not measured. The 2 MB limit is what one largest terrain needs.

## Verification

Risk level: Full (`verify_impact.py`: `CMakeLists.txt` and `.gitattributes`; the plan says Targeted).

Run locally on 41368045d732df29bae67c7faff4a95cf0d00a0d, built in the same tree first:

- `ctest --preset dev -R '(^kinetra_skatepark(_holes|_park_file)?:|^kinetra_skatepark_arguments:parts$|^kinetra_skatepark_control_)|(^kinetra_verify_impact$)'`: 117 of 117 passed, the tester's 10 tests included.
- `kinetra_skatepark_park_file_tests` in the `asan` preset (AddressSanitizer and UndefinedBehaviorSanitizer): 28 of 28.
- `check_docs.py` (no `origin/wiki` here, so its wiki checks were skipped), `check_copies.py`, `check_comments.py`, `check_logic_io.py`, `check_math.py`, `clang-format`: clean.
- `tidy_changed.py --base origin/main`: 4 runs clean.
- Memory of the whole reading program on hostile files of 2 MB: at most 93 MB, measured on the second commit.

## Review notes

- **The smallest change needed in the shared scene file, not made here (#1412):** `decode_scene` crashes on a file whose `format` or `version` is a deeply nested list, because it prints that value with the recursive `dump()`. `{"format":[[[…` with a million brackets ends in a segmentation fault. `read_park` refuses deep nesting before it calls `decode_scene`; Demo's `read_scene` and `user_scenes` have no such guard. The change: print the value only when it is not a list or an object.
- The names of kinds, surfaces and sizes in `parts.cpp` are now words of the file format. `tests/records/every-part.park.json` holds a version 1 file, so renaming one fails a test and needs a migration.
- Numbers are written as the shortest text that gives the same float (the reviewer tried every float from 0 to 2000; only 7.038531e-26 comes back one step off), so size limits are compared after the conversion back to float.

### For the next worker

- L10b: do not list the parks with `user_scenes` before the crash above is fixed, because an imported file could reach it. `load_park` is safe.
- `park_entry` makes a file name from the park's name: "My park" and "my-park" share one, and a name without Latin letters or digits becomes `scene`. `save_park` replaces what is there, so the screen must look first.
- The start must be above a part. The builder can make a park that breaks this, and saving then says "its start is beside the park".
- `ext/262-builder` (#1409) adds the same `most_parts` line to `park.h`, and both branches change the first `skatepark` row of `tools/verify/impact.md`. Its builder should ask `build_problem`, because `park_problems` accepts some sizes that throw when the park is built. The reviewer checked that `every-part.park.json` also opens under its stricter rules.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCUBi6nVAkwRYUGd9G) · [tester](https://claude.ai/code/session_01X7aQDC18mnXAmX9KpbWR8s) · [reviewer](https://claude.ai/code/session_01X7aQDDYu111do1NXtnJq5n) · [manager](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 65.1k tokens written (≈ 100 pages) · 22.4M read · $7.80 at 2026-12 prices, 20:21 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCUBi6nVAkwRYUGd9G","role":"worker","written":65077,"read":22357332,"usd":7.8,"model":"opus","at":"2026-12-22T20:21:23Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
