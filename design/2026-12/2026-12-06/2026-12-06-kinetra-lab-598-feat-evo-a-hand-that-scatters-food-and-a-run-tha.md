# feat(evo): a hand that scatters food, and a run that says it was touched

*Pull request [SMB-M87/Kinetra-Lab#598](https://github.com/SMB-M87/Kinetra-Lab/pull/598), merged 2026-12-06 from `ccr-0eb80a2e-vw0mkb`.*

## Problem

#576's first step: *the hand with one action, scattering food at a click, and a mark in the window that this run was touched.* Until now a user of Evo only watched: nothing they did changed the world. The open question that matters most for the lab is that *a measurement must not be confused with a touched run*.

## Decisions

By the agent's free hand (#263), on #576's open questions.

| Decision | Why | Considered |
| --- | --- | --- |
| **A right click scatters food** where the pointer is; the settings panel lists it as `RIGHT CLICK  SCATTER FOOD` | *How a user picks an action*: with one action a button is enough, and the left click already selects a creature. A row per action can come with the second action | A row in the settings panel to arm the hand: a step more for the one thing it can do |
| **The hand works in every habitat** | *Whether the hand works in every habitat or only in the open world*: it costs nothing, and a maze or the rift show best that food a creature cannot reach is not eaten | The open world only: one more rule to explain |
| **The hand exists only in the window; the tally counts what it did (`scattered`)**, the statistics line says `TOUCHED: FOOD N BY HAND`, and the status names it | The agent's reading in the issue: a run without a window is a measurement, and a touched run says so wherever its numbers show, a stored world's tally included | A chronicle event per scatter: the chronicle tells what the tribes did, and a count is enough to mark the run |
| **Twelve pieces within 2.5 units, above the food limit, on free ground, from the world's own random stream** | The food is the user's, so the meadow's limit does not take it away; a handful is visible at every zoom; the world's stream keeps a touched world deterministic (the same touches give the same world) | A stream of its own for the hand: one more stream in the stored world for nothing a test needs |
| **The stored world's format becomes version 2, and the release's world moves to it** (a zero count added) | The tally's new count must be in the file, as the bindings in `world_state.cpp` enforce. `v0.2.0` is not released yet, so no released world is lost: moving the file is what *Changing this module* asks for | Teaching the reader version 1: code for a file that never left the repository |

## Test plan

| Claim | Check |
| --- | --- |
| A scatter puts its food on free ground around the point and counts it; none outside a walled meadow or at a point that is no point | `kinetra_evo:a hand scatters food around a point, on free ground, and the tally says the world was touched` |
| It goes above the food limit, keeps off a maze's walls, and reaches open land not yet revealed | `kinetra_evo:a scatter goes above the food limit, keeps off the maze's walls, and reaches open land` |
| The same touches give the same world; a touched world goes on another way | `kinetra_evo:the same touches give the same world, and a touched world goes on another way` |
| The application scatters also while paused, and its status names the count | `kinetra_evo:the hand scatters food where it is asked, also while paused, and the status says so` |
| A right click in the window scatters under the pointer | `kinetra_evo_graphics:a right click in the window scatters food under the pointer, and the run says it was touched` |
| The stored worlds (format 2) and the release's world read and go on as before | the stored-world and open-world cases, `kinetra_evo_arguments:world`, `:open-world`, and the launcher's Evo case |

## What and why

- **`World::scatter_food()`**, `WorldSettings::hand_pieces` and `hand_radius`, and `Tally::scattered`; the stored world's format is version 2.
- **`Commands::scatter`** in the application, the right click in the session, `TOUCHED: FOOD N BY HAND` in the statistics.
- **`labs/evo/worlds/open.world`** moved to version 2, the same world.

Part of #576

## Verification

- `ctest --preset dev -R '(^kinetra_evo)|(^kinetra_menu:)|(^kinetra_launcher:)'` after building their targets (warnings are errors, none): 206 of 206 passed.
- `ctest --preset graphics -L graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(kinetra_graphics|kinetra_smoke:launcher)'`: 32 of 32 passed, and the new window case.
- `python3 tools/tidy/tidy_changed.py --base origin/main`: 10 runs clean. `clang-format --dry-run -Werror`: clean. `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_copies.py --base origin/main`: clean.

## Review notes

- **One action of the hand**, as the issue's first step says. Lighting a fire, releasing a hunter, naming and following a creature, and reading the calls stay in #576.
- **A touched world cannot be stored from the window yet**; the tally would carry the mark when it can.
- **Nothing in the tour or the films changes**: no scripted input right-clicks.
- *Sessions:* https://claude.ai/code/session_01X7aQDDG5DYnKtCCJ8fiAYY

---
_Generated by [Claude Code](https://claude.ai/code)_
