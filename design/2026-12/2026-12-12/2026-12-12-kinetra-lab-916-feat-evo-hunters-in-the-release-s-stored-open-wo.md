# feat(evo): HUNTERS in the release's stored open world

*Pull request [SMB-M87/Kinetra-Lab#916](https://github.com/SMB-M87/Kinetra-Lab/pull/916), merged 2026-12-12 from `feat/910-hunters-release-world`.*

## Problem

The release's stored open world goes to no school at its start, so its hand had no hunter founder and HUNTERS was dimmed there (#899, plan #884). Schooling a pupil at the start would undo the stored world's instant start.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the hunter is stored | Beside the world, as a creature code in `labs/evo/worlds/open.hunter`, compiled in like `open.world` (`stored_open_world_hunter()`); `open.world` and its format do not change | A founder in the world's `founders()` would switch on the hunter rescue (T6 of #884), and a new key in the stored world would be a format change. A code is the format the lab already has for one creature; it keeps the brain within half a scale step per gene, which is fine for a founder the hand mutates anyway |
| Which hunter | The hunters' pupil of Demo for `open_world_seed` (4), of reflex brains, in Demo's tribe: what the launcher's hand gets for any seed | The same pupil the other habitats use; no wait at the start |
| How it is stored again | `kinetra_evo --hold-hunter FILE [--seed N]` and the target `kinetra_evo_hold_open_hunter` (seed 4), as `--hold-school` and `kinetra_evo_hold_schools` do for the schools | A release reproduces it when Demo's school changes; about 35 s in a dev build |
| The dimmed state | Removed for the release's world: the launcher and `kinetra_evo --open-world` give the stored hunter. The card `evo.hand.hunters_absent` stays for a stored world without a hunter founder (`--load-world`) | That world still has no hunter to release, and the card says so |
| Line endings | `labs/evo/worlds/*.hunter text eol=lf` in `.gitattributes` | The test compares the file byte for byte with its code, as for `.world` and `.school` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The stored hunter is a hunter, its file is its code, and a pack of it lands in the release's world without becoming a founder | `open_world_tests.cpp` (#910 case) | Targeted |
| The launcher's OPEN WORLD offers HUNTERS with the stored hunter | `kinetra_graphics:Evo starts each launcher configuration` | Targeted (graphics) |
| A stored world without a hunter founder stays dimmed with its card; the release's world as the launcher opens it shows HUNTERS | `explain_tests.cpp` | Targeted (graphics) |
| `kinetra_evo --open-world` gives the hand the stored hunter; `--load-world` of the same file gives none | `kinetra_smoke:evo-open-world-hunter`, `kinetra_smoke:evo-load-world-no-hunter` | Targeted (graphics) |
| `--hold-hunter` takes only `--seed` | `kinetra_evo_arguments:hold-hunter-and-world` | Targeted |
| The other worlds' fingerprints do not move | every `kinetra_evo:` test; no rule changed | Targeted |

## What and why

Closes #910

The hand's HUNTERS now works in the release's stored open world, as in any launcher habitat, without a wait at the start: a hunter founder is stored with the release beside the world and given to the hand by the launcher and by `kinetra_evo --open-world`.

## Release video

- **Title card**: "Hunters in the world of the release"
- **Plain narration**: In the open world that ships with the release, the hand can now let loose a pack of hunters too. Near a camp's fire the grazers are safe; out in the open they run.
- **Programmer narration**: The release stores a hunter beside its world, a creature code compiled in like the world itself, so the world starts at once and stays byte for byte as stored. Film the launcher's OPEN WORLD, press 5, release a pack once beside a lit camp and once among wanderers far from any camp, and follow the census's hunters row.

## Verification

Lab block, on `8250429e` and the format commit:

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_menu_tests` and `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_(arguments:|generations$))|(^kinetra_menu:)'`: all passed (444 tests; the only "failure" is the graphics-only `kinetra_evo_explain_tests` placeholder, not built in `dev`). After clang-format, the 17 touched tests again: passed.
- `cmake --build --preset graphics` for the impact targets and `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(Evo starts|.*alone)|^kinetra_smoke:(demo|dotio|i4sim|evo)$)'`: 52 of 52 passed, `Evo starts each launcher configuration` among them. `kinetra_evo_explain_tests`: 27 of 27 cases passed.
- `kinetra_evo --seed 4 --hold-hunter labs/evo/worlds/open.hunter`: 81,294 lessons from Demo, error 0.2696 → 0.1512, 35 s in `build-dev`. `--hold-hunter x --open-world` is refused.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `main.cpp`, `open_world.cpp`, `applications.cpp`, `open_world_tests.cpp`: clean. `tidy_changed.py --base origin/main`: 7 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- After the review, on `870c7b5f`: `kinetra_smoke:evo-open-world-hunter` and `kinetra_smoke:evo-load-world-no-hunter` passed, as did the #910 case of `open_world_tests.cpp`; tidy 7 runs clean; `check_docs.py`, `check_copies.py` and `check_math.py` clean. CI green on `870c7b5f`, both Windows jobs (CLANG64, UCRT64) among it.

## Review notes

- `stored_open_world_hunter()` lives in the logic library and sets Demo's tribe (0) itself, as a code keeps no tribe; the school library's `demo_tribe` is not reachable from there.
- `hand_hunter()` in `main.cpp` now takes an `Origin` (founded, release, stored) instead of a `bool stored`.
- For the next worker: a creature stored beside the release goes in `labs/evo/worlds/`, read in `labs/evo/CMakeLists.txt` with a `CMAKE_CONFIGURE_DEPENDS`, and needs an `eol=lf` line in `.gitattributes` when a test compares it byte for byte. A fresh `cmake --preset dev` plus `kinetra_evo` takes about 20 minutes in this container.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpNcuKWfefkPcZR4Lj) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 69.6k tokens written (≈ 107 pages) · 23.9M read · $9.01 at 2026-12 prices, 09:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpNcuKWfefkPcZR4Lj","role":"worker","written":69580,"read":23946515,"usd":9.0086143,"at":"2026-12-12T09:06:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
