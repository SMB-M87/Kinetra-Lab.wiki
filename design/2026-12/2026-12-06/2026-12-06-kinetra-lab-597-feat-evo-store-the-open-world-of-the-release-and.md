# feat(evo): store the open world of the release and let OPEN WORLD go on from it

*Pull request [SMB-M87/Kinetra-Lab#597](https://github.com/SMB-M87/Kinetra-Lab/pull/597), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

#575: *the state of the world at a release is a file in the repository*, and *the world of `v0.2.0` is the first to be stored*. Since #596 a world can be stored whole and go on from its file, but no world is stored: the launcher's OPEN WORLD is still founded anew from the graduates at every start, so nothing in the repository is the world of the release, and the release after has nothing to carry on from. This pull request stores the first one and lets OPEN WORLD go on from it.

## Decisions

By the agent's free hand (#263), on #575's open questions.

| Decision | Why | Considered |
| --- | --- | --- |
| **The world of the release is `labs/evo/worlds/open.world`, compiled into Evo's logic library** like the stored schools | #575's choice of a file in the repository. Compiled in, the launcher and a moved executable have it without a file beside them, and the world's change from release to release is the diff of one file | A file in the zip beside the executable: one more thing a release can lose, and a path to find at run time |
| **It is stored after ten simulated minutes**, and the release after lets it live on ten more | #575: *each release … runs it for a fixed simulated time under its own rules*. Ten minutes is about thirteen generations, enough for a change to show, and for the first world it is the last moment the seed scan of #595 found all four tribes alive (51, 6, 29 and 21 grazers) | Thirty minutes: two tribes are left, so the release's world would show two of the four schools. The moment of founding: a stored world with no past, and nothing of settling to see |
| **Its size is accepted: 587 kB, 190 kB compressed** | #575's question *how large it may grow*. Most of it is the creatures' brains, whose number the population's limit bounds; a release replaces the file, so the repository grows by about 0.2 MB a release | Binary, or brains as codes: smaller, but no longer the exact state #596 tests |
| **Two targets store it**: `kinetra_evo_found_open_world` begins it from the graduates, `kinetra_evo_advance_open_world` lets the stored one live on | The first is this release's and the way out when a world cannot be read; the second is every later release's. No build runs either: a world that changed at every build would not be one world | A step of the release workflow: the world would differ per platform that builds it |
| **`kinetra_evo --open-world`** goes on with the compiled-in world, as `--load-world` does with a file | The launcher's row is again one line of options, a film of the release's world needs no file (#487), and the `advance` target is that line with `--save-world` | Only `--load-world labs/evo/worlds/open.world`: not there in a release's zip |
| **A session of a standing world restarts as that world stood**, not as a new world of its founders on the next seed | The world of a release is one world: RESTART in OPEN WORLD should give it back, not leave it. The same holds for `--load-world` in the window | Keeping the restart of #596: OPEN WORLD's RESTART would found the graduates' world of seed 5 |
| **A test reads the stored world under today's rules** and holds the file to what the restored world writes | #575's question *what happens when a version's rules cannot read the stored state*: the build of that version fails its tests, so a release cannot lose its world unnoticed. What to do then (teach the reader the old version, or found anew and say so) stays a choice per case, in the README's *Changing this module* | No test, as for the schools: a broken world would show first in the launcher |
| **No test holds the file to the run that made it** | That run is ten minutes of today's rules on the machine that stored it; the next change of a rule would fail it, and the world is meant to outlive the rules | — |
| **`.gitattributes` keeps the schools and the world at LF** | The file is compared byte for byte with what a world writes; a checkout that turns line ends would fail that on a developer's Windows machine (CI switches the conversion off) | — |

## Test plan

| Claim | Check |
| --- | --- |
| The stored world reads under today's rules; it is the open, settling world on the world's seed with the graduates as founders; a tribe of every school lives in it; the file is what the restored world writes | `kinetra_evo:the stored open world is the settling world of the graduates, where each school's tribe lives` |
| It lives on, under rules it is given, with its own shape | `kinetra_evo:the stored open world lives on, and takes the rules it is given` |
| `--open-world` goes on with it and counts per habitat's school; it is refused with `--seed` and with `--load-world` | `kinetra_evo_arguments:open-world`, `:open-world-and-seed`, `:open-world-and-load-world` |
| A session of a standing world restarts as that world stood | `kinetra_evo:an application of a restored world goes on from its tick, and restarts as that world stood` |
| The launcher's OPEN WORLD is the stored world going on: its seed, a tick past zero, four living tribes, and after five seconds the status of a session of `stored_open_world()`; the other rows are as they were | `kinetra_graphics:Evo starts each launcher configuration with its schooled tribes and its selected settings` |
| The targets work | Run by hand, below |

## What and why

- **`labs/evo/worlds/open.world`**: the graduates' open, settling world of seed 4 at tick 36,000. 107 creatures: of the meadow's, the maze's, the rift's and the open world's school 51, 6, 29 and 21, in generation 13 on average; 54 camps, three fires burning, three tribes that found fire, no hut yet.
- **`evo::stored_open_world()`** and `stored_open_world_text()` (`evo/open_world.h`), **`kinetra_evo --open-world`**, and the two targets.
- **The launcher's OPEN WORLD** goes on from it; RESTART gives it back.

**The targets, run by hand** in a Release build on 2026-12-06: `kinetra_evo_found_open_world` wrote byte for byte the file that is committed (2.5 s); `kinetra_evo_advance_open_world` stored the world at tick 72,000 with 117 creatures in 630 kB, after which the committed file was put back.

Part of #575

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_menu_tests kinetra` (warnings are errors, none), `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_menu:)|(^kinetra_launcher:)'`: 199 of 199 passed; after the two fixes for Windows Clang, `ctest --preset dev -R '^kinetra_evo'` 185 of 185.
- `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(kinetra_graphics|kinetra_smoke:launcher)'` after building their targets: 32 of 32 passed.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean. `clang-format --dry-run -Werror` on the changed C++ files: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new.
- `python3 external/Kinetra/tools/check_docs.py` and `check_copies.py --base origin/main`: clean.

## Review notes

- **OPEN WORLD looks different from this pull request on**: it opens ten minutes into the world, with camps and fires standing and tribes of unequal size, where it opened on 48 creatures at tick 0.
- **The world shows what #595 measured**: the maze's tribe has six grazers left when the world opens, and on this seed two tribes remain after half an hour. A release or two on, the stored world would be of one or two schools. What lets lines live side by side, or whether a release adds its new graduates, is the open question that is left in #575; the README's open points say so.
- **The world is compiled in as ten string literals of at most 60,000 characters**, joined at the first call. One literal of 587 kB failed the Windows Clang build (`-Woverlength-strings` under `-Wpedantic`: C++ compilers must take 65,536 characters); fixed in `7aa9d12`, and the generated source compiles with Clang and the CI's flags locally.
- **A stored world was not portable between standard libraries** (from #596): libstdc++ writes an `mt19937` as 625 numbers (its batch and its place in it), libc++ as the standard's 624, and the Windows Clang build (libc++) refused the release's world. Fixed in `5d45a4a`: streams are written as the standard's words on both, found on libstdc++ by undoing the batch's twist (`random_state.cpp`), and either form is read. The release's world was stored again with `kinetra_evo_found_open_world`: the same world, only its six stream lines differ, and the old file and the new one go on alike for 60 s. libc++ is not installed here, so the libc++ side is checked by the Windows Clang job; the cases hold every place in a batch to the same 2,000 draws after a round trip.
- **A generated source is not tidied**, as for the schools: `stored_open_world_text.cpp` is written into the build tree.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
