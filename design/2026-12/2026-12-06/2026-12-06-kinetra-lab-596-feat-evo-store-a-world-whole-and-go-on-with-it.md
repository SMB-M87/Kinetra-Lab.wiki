# feat(evo): store a world whole and go on with it

*Pull request [SMB-M87/Kinetra-Lab#596](https://github.com/SMB-M87/Kinetra-Lab/pull/596), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

The open world of a release is to *carry on from the stored brains, tools, know-how and diligence of the release before* (#575). Since #595 the launcher's OPEN WORLD is one world for everyone, founded from the graduates of the four habitats' schools on its own seed, but it is founded anew at every start: nothing a world came to (its lines, its camps, what its tribes learned to make) outlives the program. A stored generation (`--save`) keeps brains only, for a fresh meadow. This pull request is #575's next step, *store a settling open world and found it again*: a world can be written to a file whole and go on from it.

## Decisions

By the agent's free hand (#263), on #575's open questions.

| Decision | Why | Considered |
| --- | --- | --- |
| **A stored world is the whole state**: creatures, founders, food, patches, material, camps, chronicle, tally, rocks, walls, the rift's state, the revealed squares of open terrain and the state of the six random streams | #575's question *what a stored world holds*. Only the whole state goes on as the world would have, and only that can be tested: restored and run on, it must equal the world that was never stored, tick for tick. Brains, tools, know-how and diligence are in it with everything else | The creatures and camps alone, in a newly made world: a different world from the first tick, with no way to tell a fault from a difference. Brains alone (a generation): the camps, know-how and diligence are lost |
| **The settings are not in the file: they are the reader's rules**, except the world's own shape (habitat, the extents it began with, settling, tools, its patches) | #575 wants the world to live on under the rules of the release after. A file that fixed the rules would freeze a release's world in that release | All settings in the file: a stored world could never get new rules. None in the file: a rift's state could be read into a meadow |
| **Text, format `evo-world 1`**, floats as the hexadecimal digits of their bits, times as those of a double, a random stream as the standard prescribes for `mt19937` | The schools and generations are text too, so a stored world of the release reads as a diff in the repository; the bits make it exact and the same on every platform | Binary: about a third of the size, unreadable in review, and a byte order to choose |
| **A creature's learned brain is written as `=` when it equals the brain it was born with** | Without `--experience` the two are always equal, and a brain is most of a creature's line: the file is well over a third smaller | Always both: 959 kB for the release's world of 107 creatures instead of 587 kB |
| **The reader and writer take every structure apart by name** (structured bindings, and a list of all 27 counts of the tally) | A member added to a creature, a camp or the tally without a place in the file fails to compile, instead of being lost in silence at the first restore | A hand-written field list: the next field is forgotten once |
| **`--save-world FILE` ends a run without a window; `--load-world FILE` starts any run**: `--seconds`, the window or a film | The same shape as `--save` and `--load` of a generation. A second run can store again, so a world can go on in steps | Storing from the window: needs a key and a place to write, which belongs with the hand in the open world (#576) |
| **`--load-world` takes none of the options that found or shape a world**, and `--save-world` not a duel or a `--load` start | The stored world has its own seed, habitat, founders and shape; a duel and a loaded generation live by rules of their own that the file does not hold | Letting the options through in silence: `--seed 7 --load-world` would look like a world of seed 7 |

## Test plan

| Claim | Check |
| --- | --- |
| A restored world writes the same file again, and after running on equals the world that ran on, in every habitat and with every mechanism | `kinetra_evo:a stored meadow with hunters…`, `…stored maze, with imitation and experience…`, `…stored meadow of patches, with a deaf line…`, `…stored settling world keeps its camps, its know-how and its chronicle…`, `…stored rift … closed and open, with tools`, `…stored open world keeps the terrain it revealed…` |
| A restored world takes the reader's rules and keeps its own shape | `kinetra_evo:a restored world lives on under the rules it is given, and keeps its own shape` |
| A damaged or foreign file is refused with what is wrong (fourteen kinds) | `kinetra_evo:restored refuses what is no stored world, and says why` |
| Through the program: 20 s stored, loaded and run 10 s more gives byte for byte the file of one 30 s run; a broken file and `--seed` with `--load-world` are refused | `kinetra_evo_arguments:world`, `:save-world-without-seconds`, `:save-world-of-a-duel`, `:load-world-missing` |
| An application and a session of a restored world go on from its tick; RESTART founds anew from its founders | `kinetra_evo:an application of a restored world…`, `kinetra_evo_graphics:a session of a restored world draws that world where it stands` |
| The world of the release itself goes on exactly | Measured below |
| Stored generations read and write as before (their floats moved to a shared helper) | the archive cases and `kinetra_evo_generations`, unchanged |

## What and why

- **`World::store()` and `World::restored()`** (`src/world_state.cpp`), with `World::seed()` and `World::founders()`; `OpenTerrain` gives and takes its revealed cells, `WedgeMemory` its two values.
- **`kinetra_evo --save-world FILE` and `--load-world FILE`**; `Application(World)` and `create_session(World)` for a world that already stands.
- A refactor commit first: the hexadecimal floats of a record are shared between the generations' archive and the world's file.

**The world of the release, stored and resumed**, measured on 2026-12-06 in a Release build: `--graduates --habitat open --settle --seed 4 --seconds 600 --save-world open.world` stores 107 creatures in 587 kB; `--load-world open.world --seconds 300` ends with 97 creatures, tribes of 20, 0, 33 and 44 grazers and 1470 births, which is to the number what one run of 900 seconds ends with.

Part of #575

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` (warnings are errors, none), `ctest --preset dev -R '^kinetra_evo'`: 177 of 177 passed. The eight new cases take at most 3.4 s each in the debug build.
- The same in a Release build: 177 of 177 passed.
- `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo|^kinetra_graphics:Evo starts'`: 15 of 15 passed.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: clean. `clang-format --dry-run -Werror` on the changed C++ files: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py --base origin/main`: clean.

## Review notes

- **Nothing a viewer sees changes yet.** The launcher's OPEN WORLD is still founded at every start; storing the release's world in the repository and letting OPEN WORLD go on from it is the next pull request, with the choice of the moment it is stored at (the four tribes live together for about ten minutes, #595).
- **A new member of `World` itself is not caught by the compiler**, only by the cases that run a restored world on; the README's *Changing this module* says so.
- **A world stored under `--crafts`, `--diligence` or `--drift` goes on under the lab's own rules**, because `--load-world` does not take those options yet (README, open points).
- **`World` keeps its seed** for the file and for the program's census of a loaded world; the open terrain is made again from it.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
