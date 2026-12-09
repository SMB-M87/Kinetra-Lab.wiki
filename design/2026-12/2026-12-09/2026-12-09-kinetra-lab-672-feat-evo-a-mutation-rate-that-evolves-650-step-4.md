# feat(evo): a mutation rate that evolves (#650 step 4)

*Pull request [SMB-M87/Kinetra-Lab#672](https://github.com/SMB-M87/Kinetra-Lab/pull/672), merged 2026-12-09 from `evo/650-mutation`.*

## What and why

Closes #650 (step 4 of 4, the last; plan in #669). **A mutation rate that evolves.**

- `genes.h`: `Mutation { chance, strength }`, factors of the world's `mutation_chance` and `mutation_strength`, 1/8 to 8, default 1, on `Founder` and `Creature`. They append to the one gene list after sociability (`line_gene_count` 9); `genes_of()` leaves them out while they are 1 and writes the temperament's three before them whenever they are not, so positions hold. No format version bump: files and codes of steps 1–3 read with factors of 1 and are written byte for byte.
- `adapted()`: Schwefel's self-adaptation, each factor times `exp(tau * N(0,1))` (`kinetra::exp`, `kinetra::standard_normal`), clamped to the range; with `tau = 0` it returns its input and draws nothing.
- `--evolve-mutation` sets `WorldSettings::mutation_adaptation` to 0.2. At birth a child's factors adapt first, from `genome_`, before its body and temperament; its brain then mutates with `setting * factor`, and its body and temperament drift by `drift * strength factor`. A founder's brain mutates with its founder's factors.
- Census: two new last columns, `mut rate` and `mut step` (the living's mean factors). Observatory: `tribes.jsonl` lines gain `mutation_chance` and `mutation_strength`; `run.json` gains `evolve_mutation` and `mutation_adaptation`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Genes as factors, not rates | Two factors of the world's settings, 1/8 to 8, default 1, appended to the one list | Every world (school courses, duels with mutation 0) keeps its own settings as its lines' default, so the trimmed list means the same everywhere and no version is bumped. 8 × 0.08 > 0.5 reaches "every gene changes at every birth"; 1/8 nearly freezes a line; beyond that a line keeps nothing of its parent |
| The step | `exp(0.2 N(0,1))` with public `kinetra::exp(float)` (no Kinetra PR; agreed with the orchestrator) | Log-normal keeps a factor positive and halving as likely as doubling, so unselected it walks without a trend. 0.2 is the usual learning rate of one global step size (≈ 1/sqrt(n) for a few hundred genes): about a fifth per generation, so selection, not one birth, sets the rate |
| Order of the draws | Factors are drawn **before** the body's and temperament's genes on `genome_` (the steer said after) | Schwefel's order: the child's rates change first and everything it inherits then changes by its own rates, so a line's rate is judged by the children it makes. Off, nothing is drawn, so every existing drift fingerprint holds either way |
| Body and temperament drift scale with the strength factor | Kept, as the plan said | At factor 1, `drift * 1.0f` is the drift exactly; every fingerprint holds |
| Census columns | Always shown, after `calling` | A viewer of any run sees the column; 1.00 without the option |

The rows that set rules for later changes are in `labs/evo/decisions.md`.

## Release video

- **Title card:** How fast a line changes.
- **Plain narration:** Every line now also inherits how fast it changes: how often its children's brains differ from its own, and by how much. A line that changes fast finds new ways when the world changes, and loses what works when it does not. Watch the census's new column, the mean mutation rate: in a settled meadow it sinks, and after a crash, when the hunters have thinned the grazers out, it climbs again.
- **Programmer narration:** Each line carries two mutation factors beside its brain, adapted at birth by the self-adaptation of evolution strategies: a log-normal step from the genome's own random stream, bounded to 1/8–8. The child's brain then mutates with the world's chance and strength times its own factors. With the option off nothing is drawn and the factors are exactly 1, so every recorded world, fingerprint and file holds bit for bit.

## Verification

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo`; `ctest --preset dev -R '^kinetra_evo' -LE 'soak|slow' -j8`: 257/257 passed. Every recorded fingerprint unchanged (option off).
- Old files: the stored open world, the stored schools, and the step 1–3 round trips (`EVO1-`/`EVO2-` codes, world 5, generation 4) still read and write byte for byte; a world line of seven genes reads with factors of 1.
- New: factors round trip through codes (`EVO2-` with nine genes, with and without a temperament), stored worlds (version 5, goes on bit for bit) and generations; out-of-range factors refused; `adapted()` draws nothing at 0, walks 20,000 generations to both bounds and never past them, step log has mean 0 and sd 0.2; two lines of one brain with factors 4 and 1/8 have children whose brains (>100×) and hues (>10×) change by their own rates; without adaptation every creature keeps its founder's factors.
- New fingerprint with `mutation_adaptation = 0.2` (`world_tests.cpp`, "mutation factors adapt at birth…"): meadow `7048460367099910354`, factors `12776084173819407660`, 101 creatures, recorded with GCC on Linux; CI holds it on the Windows compilers.
- `kinetra_evo_arguments:evolve-mutation` (census columns), `evolve-mutation-school`, `evolve-mutation-tournament`; `hunters` and `handicap` regexes extended for the two columns.
- `cmake --build --preset graphics --target kinetra_evo_presentation_tests kinetra_evo`; `ctest --preset graphics -R 'kinetra_evo_graphics|kinetra_smoke:evo'`: 22/22.
- clang-format 23.1.5 clean; `tidy_changed.py --base origin/main` 15 clean; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on every changed source and test; `check_math.py` nothing new; `check_docs.py`, `check_copies.py`, `verify_impact.py` clean.
- An illustration, not a measurement: `--unschooled --hunters random --evolve-mutation --seconds 1200` shows `mut rate` going 1.00 → 1.09 → 0.71 → 1.03 → 0.89.
- **Deferred to #644:** whether evolvability is selected: the rates after two hours, on eight seeds, with and without hunters.

## Review notes

- Stacked on #671 (merged); `origin/main` merged in, no conflicts.
- Look at: `genes.cpp` (`genes_of()` trimming with mutation, `adapted()`), `world.cpp` `breed_and_die()` (the order: factors, then brain/body/temperament) and `make_founder_creature()`, `world_state.cpp` `plain`, `code.cpp`/`archive.cpp` conditions.
- The census gained two columns in every run. Nothing reads it by column count; `tools/capture/shorts/shoot.py` reads it by header name and now joins the two-word headers `mut rate` and `mut step` as it did `mean gen` (checked against a run with the option).

**For the next worker**

- Kinetra has a public deterministic `kinetra::exp(float)` in `simulation/math.h` (and `sin`, `cos`, `atan2`, `asin`); no need for `detail::portable_exp` from Lab.
- `wanderers(seed)` in `world_tests.cpp` returns **one** founder (tribe 3); for two lines build `{{chaser(), 0}, {chaser(), 1}}`, which reliably breeds (random brains often leave a line childless).
- A census column change breaks argument tests whose regex anchors at the line's end (`hunters`, `handicap` in `labs/evo/CMakeLists.txt`).
- Clang syntax check of changed files: take each file's command from `build-dev/compile_commands.json`, drop `-c`/`-o X`, swap in `clang++ -fsyntax-only -Werror ...`.
- The gene list is now full for #650 (9 genes). A new gene appends after `strength`, and `genes_of()` must write every gene before it whenever it is not default.

Sessions: https://claude.ai/code/session_01X7aQDGLJJz2Uez8cUhrhYL


---
_Generated by [Claude Code](https://claude.ai/code)_
