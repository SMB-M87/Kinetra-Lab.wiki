# fix(evo): a camp opens a mine with the two pieces of metal it costs

*Pull request [SMB-M87/Kinetra-Lab#816](https://github.com/SMB-M87/Kinetra-Lab/pull/816), merged 2026-12-11 from `fix/806-evo-seed1-mine`.*

## Problem

The v0.2.0 film opens on `kinetra_evo --seed 1 --settle`, whose tribe built a mine by minute 15. On `main` that run built no mine in an hour (#806). The run is deterministic, so a bisect between v0.2.0 (308edd3) and `main` finds what moved it.

**Bisect evidence** (headless Release build, `--settle --seconds 1800`, seeds 1 to 16; the first bisect hit the shallow clone's edge and was rerun on full history):

| Build | Mines within 30 min | First engine, median | Metal smelted per run |
| --- | --- | --- | --- |
| v0.2.0 (308edd3) | 7 of 16 | 687 s | 234 |
| dd258f1, bodies that part (#653) | 8 of 16 | 673 s | 259 |
| f893266, the curriculum of weighted subjects (#633) | 4 of 16 | 679 s | 145 |
| b052389, bodies by default (#718, for #713) | 5 of 16 | 920 s | 143 |
| `main` with `--movement glide` | 4 of 16 | 679 s | 145 |
| **this pull request** | **10 of 16** | 920 s | |

Three causes, none of them a bug:

1. **dd258f1** (bodies part after the moves) is the first commit that changes seed 1's course (fire at 78.7 s instead of 101.3 s, no mine), but not the population's: 8 of 16 seeds still mine.
2. **f893266** (#633's curriculum) changes the founders' brains: they gather a fifth less and the camps smelt 145 pieces of metal where they smelted 259. Mining asked for three pieces at an engine camp (two for the mine, one kept for the engine). Camps whose engines wear out metal seldom held three, so mines halved while the engine came as early as before. Found by a second bisect on the metal smelted.
3. **b052389** (#713, body as the default movement) puts every craft after the hut some four minutes later: the first engine moves from a median of 679 s to 920 s. `--movement glide` gives back the gliders' times exactly. Found by a bisect on the mean first-engine time.

On `main`, seed 1 lights its fire at 224 s, builds its engine at 1126 s and never holds three pieces of metal: its engine camps held 0 to 2 pieces in 65 of 66 samples.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Bug or rules | Rules: all three causes are intended changes (#653, #633, #713) | The bisects above; reported to the orchestrator, who put it to the user |
| What to fix | **A camp opens a mine once it holds the two pieces of metal it costs** (`camp.metal >= mine_metal`), keeping none back for its engine | The user's decision (option A, 2026-12-11), over picking another seed for the film. The mine's stone feeds the kiln, which makes the engine's metal again. Measured: 10 of 16 seeds mine within 30 minutes (5 before, 7 at v0.2.0), seed 1 at 1344 s |
| The guard | An experiment file, `tools/evo_observe/examples/settling-mines.json` (seeds 1 to 16, 1800 s), and no ctest | Seed 1's run to its mine takes 17 s in Release but more than 11 minutes in the dev build (0.5 s per simulated second), which is over the test time budget. The issue allows a slower experiment in `tools`. `crafts` measures 6.3 (5.5 to 7.1), where 7 is mining |
| Fingerprints | None move | The settling fingerprints run too short or with too few crafts to reach a mine. The only test that changed is the mine case's `CHECK(camp.metal > 0)`, which asserted the old spare piece; it is gone. A new case, "a camp opens a mine with the metal it costs and keeps none for its engine", caps `metal_limit` at `engine_metal` (2), so its camp opens a mine only under the new rule (review round 1) |
| The launcher's settlers card (#805) | Promises the mine again: "a mine by minute 23" | Seed 1's mine now comes at 1344 s |

## What and why

Closes #806

A camp with an engine now opens a mine with the two pieces of metal it costs, instead of waiting for a third to keep for its engine. Since #633's curriculum and #713's bodies, engine camps seldom held three, so the settling run of the v0.2.0 film (seed 1) never mined. Its mine now comes at minute 22, and over seeds 1 to 16 mines open more often than at v0.2.0. `findings.md` (Industry, "When a mine opens") and `decisions.md` record the bisect and the rule. The README's mining paragraph and the launcher's settlers card say the same.

## Release video

- **Title card** — seed 1 mines again: `kinetra_evo --seed 1 --settle`, the mine at 1344 s (minute 22), engine at 1126 s.
- **Plain narration** — "The tribe of the first film builds its mine again: it now digs as soon as it has the metal it needs."
- **Programmer narration** — "A camp opened a mine only with a piece of metal to spare for its engine. Since the new school and bodies, camps rarely had it. Dropping the spare piece doubles the seeds that mine within half an hour."

## Verification

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo` and `ctest --preset dev-fast -R '^kinetra_evo'` | 401 of 403 passed before the test fix: the mine case (expected, see Decisions) and `explain_tests_NOT_BUILT` (target not built). After: the mine case and `kinetra_evo_explain` pass |
| `ctest --preset dev -R '(^kinetra_menu:)\|(^kinetra_evo_observe_seeds$)'` | 15 of 15 passed |
| ddc6e45: `ctest --preset dev -R 'mine'`, then with `settling.cpp` set back to `>` | 4 of 4 pass; under `>` the new metal_limit case fails (1 of the 4 mine cases), so ctest guards the rule. `ctest --preset dev-fast -R '^kinetra_evo:\|^kinetra_menu:'`: 325 of 325; tidy clean |
| `cmake --build --preset graphics …` and `ctest --preset graphics -R '^kinetra_evo' -LE 'soak\|slow'` | All passed except `presentation_tests_NOT_BUILT`. After building it: presentation, `kinetra_graphics:(Evo starts\|.*alone)` and the smoke tests passed, 8 of 8 |
| clang-format `--dry-run --Werror` (settling.cpp, settling_tests.cpp, applications.cpp) | Clean |
| `tools/tidy/tidy_changed.py --base origin/main` | 3 files clean |
| `check_math.py`, `check_docs.py`, `check_copies.py`, `unittest discover -s tools/evo_observe/tests` | Clean |
| `experiments.py … settling-mines.json` (Release) | crafts 6.3 (5.5 to 7.1); 10 of 16 seeds reach mining |

## Review notes

- Look at `labs/evo/src/settling.cpp:280` (the one-line rule) and whether the mine case's new check still says what the case is about.
- The film's other timings: `tools/capture/releases/v0_2_0/` still names "101 simulated seconds" and "minute fifteen" for v0.2.0's own footage. That film is shot from v0.2.0, so I left it as it is.

**For the next worker**

- Settling runs are chaotic: any change to the random stream or to a brain moves one seed's course. Judge a rule by seeds 1 to 16 (`settling-mines.json`, or a 16-seed sweep at 1800 s in Release, about 2 minutes on 4 cores), not by seed 1.
- The clone is shallow (depth 50): `git fetch --unshallow` before a bisect, or it reports the graft as the first bad commit.
- `kinetra_evo` looks for `i4sim-blueprints` next to the binary. A copied binary needs that directory beside it, or its i4sim school fails.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkpH8ZF2fvJ7cLNoas) · [orchestrator](https://claude.ai/code/session_01PNJvEpNA8NQYbrEGctVdyK)

Effort: 62.1k tokens written (≈ 96 pages) · 26.6M read · $8.17 at 2026-12 prices, 11:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkpH8ZF2fvJ7cLNoas","role":"worker","written":62143,"read":26646531,"usd":8.17,"at":"2026-12-11T11:38:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
