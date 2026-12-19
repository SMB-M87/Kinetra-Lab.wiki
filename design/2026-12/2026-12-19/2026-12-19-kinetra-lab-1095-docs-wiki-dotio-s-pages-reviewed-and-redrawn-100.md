# docs(wiki): Dotio's pages reviewed and redrawn (#1003 step 4)

*Pull request [SMB-M87/Kinetra-Lab#1095](https://github.com/SMB-M87/Kinetra-Lab/pull/1095), merged 2026-12-19 from `docs/1003-step4-dotio`.*

## What and why

Part of SMB-M87/Kinetra-Lab#1003, step 4 (Dotio) of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1003#issuecomment-7868432133). Built on `wiki` after #1093.

- **Dotio**: the *Structure* diagram gains the pursuit planner (12 nodes) and names what `Application` holds (run clock, `GameTick`, explored map). New *Bodies and movement*: a state's force is a gain of speed per update, friction a fifth, so a push settles at four times its size; why `validate` keeps a top speed below half a cell (wall push-out through the nearest face); separation in pool order and the `Neighbors` broad phase; how a bolt's sweep avoids tunnelling. *AI states*: the attacker's order of checks, the kamikaze rule's three fuzzy classes as a table, Pursue's reload above six arrows, Recover's shelter trigger and the new fear (2 to 6 against 2 to 10). *Combat and difficulty*: the original game's numbers as a table (health, mana, bolt speed 6.1 to 16, kill and catch rewards, the bow). Streaming's trigger (cells 48 to 106), the crates' rooms and contact passes, the heading convention. *Concepts*: legacy pixels and world units as two rows (from the newcomer check).
- **One place per concept**: the suites' build commands only on `Dotio-tests#running`; the speed floor's test only in the suites table (Dotio keeps the floor and links it).
- **Dotio-tests**: the missing suites `control_tests.cpp` (`kinetra_dotio_control`), `hud_file_tests.cpp` (`kinetra_dotio_hud_file`) and `strength_speed.cpp`; the CMake row now lists the control session, the inspector traces, the non-ASCII data folder, LEGENDARY's smoke and every argument check. *Running* had built and run only two of the ten doctest suites: it now gives a first headless check, every suite, and the graphics workflow (from the newcomer check).
- **Raw covered** (not deleted, step 8): `raw/comments/lab/labs/dotio/**` (103 files: source, headers and CMake 1,065 blocks; tests 758). Test comments: only the suites' invariants went to *Tests*.

## Verification

From a Lab `main` checkout at `57d7ef02` with `external/Kinetra` at `a81821ee`, Kinetra's `wiki` (`4e995766`) archived to `<kinetra-wiki>`:

- `python3 -B external/Kinetra/tools/check_docs.py --wiki ../wt-1003-4 --other-pages <kinetra-wiki> .` → `All links resolve in 88 wiki pages`, exit 0
- `python3 -B external/Kinetra/tools/check_docs.py --pages ../wt-1003-4 --other-pages <kinetra-wiki> .` → `All links resolve in 19 Markdown files`, exit 0
- Diagrams: *Structure* against the members of `Simulation` (`simulation.h`: grid, crates, projectiles, `EnemyPassing`, `PursuitPlanner`, `Neighbors`) and `Application` (`application.h`: `RunClock`, `TimeControl`, `GameTick`, `ExploredMap`); *AI states* against every `enter<>` in `src/ai/state.cpp`; the fuzzy table against `src/ai/fuzzy.cpp`; the combat table against `player.h`, `weapon.h`, `src/entities/enemy.cpp` and `src/entities/projectiles.cpp`. No wrong edge found; the pursuit planner was missing.
- The commands of *Running* were checked against `labs/dotio/CMakeLists.txt`, the presets and `kinetra_add_doctest`'s `PREFIX:` names, not run.
- Newcomer check (a fresh session on this branch reading only the two pages, 4 turns, 1.2k tokens written, 0.38M read, $0.36): (1) Dotio is the survival game: a seeded endless maze, enemies in a five-state machine with a fuzzy kamikaze rule, ported onto Kinetra; (2) a run clock turns time into fixed 1/60 s updates, one `GameTick` each, decisions every third, one thread; `--seed N` or a printed random seed, same seed, difficulty and input give the same game; windowless by `--ticks`/`--inspect` or `--control-port`; (3) Dotio owns the maze, population, AI states, combat, difficulty, record, HUD and end screen; Kinetra route planning and following, physics and sweeps, passing, the tick order, the state machine, the run clock, the minimap kit and the hosting. Unclear: no single test command to try first, and the two units packed into one line; both fixed in the second commit.

Risk level: Docs (wiki branch only, no code)

## Review notes

### For the next worker

- `labs/dotio` raw read as two compacted files (source 180 kB, tests 108 kB); the tests were skimmed by their file-level comments and the CMake targets, which found the missing suites. Most source facts were on Dotio already; the gaps were the original game's numbers and the movement rules. Newcomer check by `create_session` on the pushed branch; its answer arrives by `send_message` to the parent session, so read it with `list_events` kinds `assistant`.
- Rename candidates: none; `Dotio-docs-cards` is a `main` page (`labs/dotio/docs/cards.md`). Missing pictures: no still of the end screen's card, the large map, or the pursuit group cutting the player off around a loop.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkwppE77hdegJrNnPo) · [orchestrator](https://claude.ai/code/session_01PNJvEmMS8jDYtFKgn3Knyj) · [newcomer](https://claude.ai/code/session_01PNJvEkKD9u5h5qNxEiTv5G)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
