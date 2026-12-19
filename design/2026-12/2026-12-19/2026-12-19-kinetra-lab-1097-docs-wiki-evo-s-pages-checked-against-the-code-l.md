# docs(wiki): Evo's pages checked against the code (Lab#1003 step 6)

*Pull request [SMB-M87/Kinetra-Lab#1097](https://github.com/SMB-M87/Kinetra-Lab/pull/1097), merged 2026-12-19 from `docs/1003-step6-evo`.*

## What and why

Part of SMB-M87/Kinetra-Lab#1003, step 6 (Evo) of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1003#issuecomment-7868432133). Built on `wiki` after #1096. Evo's pages were already written close to the code; this step checks their diagrams and claims against `labs/evo` as it is now (after #1048's night, #1050's names, #1053's touch), adds what the raw material and the code hold that no page did, and draws three algorithms that had only prose.

- **Evo**: the build diagram gains `kinetra_evo_saves` (the run's store, linked only by the program and the tests) and stays at 12 nodes; its file tables gain `configuration.h`, `ladder.h`, `hand.h`, `open_terrain.h`, `snapshot.h`, `school/boids_teacher.h` and `saves.h`. New paragraph *Evo's rules and Kinetra's* (from the newcomer check). The life diagram knows a night's hunter leaving at dawn; the *Order* invariant now matches `World::tick()` (the rift's gate, rescue, then nightfall or dawn). The application bullet says how the window draws between ticks and that lean, swing and gait are drawing only, and that the session logs `evo.world` `rift opened`. A run without a window whose tick throws leaves a snapshot. *Tests* points to `Evo-tests#commands` instead of repeating them.
- **Evo-habitats**: new section *Night and day* (`NightSettings`: the clock, the pack and its size, its hunters that pay nothing and leave, shelter, the moon, the chronicle's night events, what a world with nights excludes); the reference's `--night` row now links there instead of holding the rules.
- **Evo-reference**: the brain line of every stored file ends in the four attention slots and a mind holds 919 genes (the page said `0` and 639, the layout before attention); `lineage.jsonl`'s causes add `left`, `events.jsonl` the three night events; *One line* draws the night and its clock.
- **Evo-tests**: the missing suites `body_tests.cpp`, `night_tests.cpp`, `saves_tests.cpp`, `school_run_tests.cpp`, the shared `test_worlds.h`, and the CMake scripts `world.cmake`, `tournament.cmake`, `generations.cmake`, `duel.cmake` behind the program's cases; two rows of *Areas*.
- **Evo-minds**: a diagram of a mind's decision (senses, mood, own state and attention into the leaky units; a critic whose error moves the output weights).
- **Evo-settling**: a diagram of a grazer's turn at camp work (`World::settle()`); the chronicle's night events in *Concepts*.
- **Evo-bodies-and-ecology**: a diagram of where energy and grains flow under `--ecology flow`.
- **Evo-redesign**: which of its steps are built (#999, #1032, #1050, #1048).
- **Raw covered** (not deleted, step 8): `raw/comments/lab/labs/evo/**` (120 files: source, headers and CMake 1,873 compacted blocks; tests 848).

## Verification

From a Lab `main` checkout at `c63a123c` with `external/Kinetra` at `ace5a24f`, Kinetra's `wiki` (`4123a8f3`) archived to `<kinetra-wiki>`:

- `python3 -B external/Kinetra/tools/check_docs.py --wiki ../wt-1003-6 --other-pages <kinetra-wiki> .` → `All links resolve in 88 wiki pages`, exit 0 (no `.docs-baseline` line names a step-6 page)
- `python3 -B external/Kinetra/tools/check_docs.py --pages ../wt-1003-6 --other-pages <kinetra-wiki> .` → `All links resolve in 19 Markdown files`, exit 0
- Diagrams: the build diagram against `labs/evo/CMakeLists.txt` and `launcher/CMakeLists.txt` (`kinetra_evo_saves` was missing); *The layers of a world* against `World`'s members in `world.h`, unchanged; the life diagram and the *Order* invariant against `World::tick()` and `breed_and_die()` in `src/world.cpp`; the crafts ladder against `ladder` in `settling.h`, unchanged; the new mind diagram against `Brain::decide()`, `Brain::reinforce()` and `evo::mind` in `brain.h`/`src/brain.cpp`; the settle diagram against `World::settle()` and `use_camp()` in `src/settling.cpp`; the ecology diagram against `Ledger` and `FlowSettings` in `ecology.h`. Night values against `NightSettings`, gene counts against `gene_count` and `mind::count`, the brain line against `World::store()` and `archive.cpp`, the event names against `observatory.cpp`.
- Newcomer check (a fresh session on this branch reading only `evo/`, 4 turns, 1.0k tokens written, 0.35M read, $0.29): (1) an artificial-life lab whose creatures learn to move by imitating Demo, Dotio and i4sim, then live unscored, breed with mutation and die, and tribes climb seven crafts; (2) the launcher's ten worlds (most on the launcher's seed, OPEN WORLD the stored world, SETTLERS seed 1, schools at the first start on a seed), `kinetra_evo --seed N` in a window, `--seconds`/`--report` without one; same settings, seed and founders give the same world; (3) Evo owns the creatures' logic, Kinetra the random draws, math, movement, collision, snapshots. Unclear: where Evo's rules end and Kinetra's begin (fixed in the last commit); the page's density and that it gives no build steps (they are in *Run it*; not changed).

Risk level: Docs (wiki branch only, no code)

## Review notes

### For the next worker

- `labs/evo` raw read as compacted files (source 367 kB, tests 123 kB) by file, the large ones (`world.h`, `application.h`, `main.cpp`, `world.cpp`, `brain.h`, settling, school, saves, ladder, hand) in full and `presentation.cpp`/`ecology.h` by grep; the pages were mostly current, so most work was checking. The raw predates #1048 (night) in places: the night's rules, events and drawing came from the code.
- Evo's pages are large (`Evo.md` ~75 kB, `Evo-tests.md` ~58 kB); the newcomer called `Evo.md` dense. Step 7 (logs and tools) should not add to it.
- Rename candidates: none. Missing pictures: a night in ONE LINE (moonlit against dark, the clock under the ladder), the flows panel under `flow`, and the census rows' craft icons.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkwppE77hdegJrNnPo) · [orchestrator](https://claude.ai/code/session_01PNJvEmMS8jDYtFKgn3Knyj) · [newcomer](https://claude.ai/code/session_01PNJvEpSHfSDFAYMTTrjQGd)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
