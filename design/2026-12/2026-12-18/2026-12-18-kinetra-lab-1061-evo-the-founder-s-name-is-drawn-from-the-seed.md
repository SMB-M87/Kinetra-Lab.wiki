# Evo: the founder's name is drawn from the seed

*Pull request [SMB-M87/Kinetra-Lab#1061](https://github.com/SMB-M87/Kinetra-Lab/pull/1061), merged 2026-12-18 from `feat/1050-evo-seed-bound-name`.*

## Problem

The founder of Evo's one-line world is always "ADA". The user's wish (form, 2026-12-18): "De naam van wie je volgt is altijd anders en random gebonden aan de seed, zo krijgt elke seed zijn eigen diepgang."

## Plan

1. **The name** — `labs/evo/include/evo/names.h` + `labs/evo/src/names.cpp` (logic, headless): `std::string_view evo::line_name(std::uint32_t seed)`, one `kinetra::uniform_index` draw from its own `std::mt19937(seed + name_stream)` over a list of 48 short names (A–Z, 2–5 letters, includes ADA, excludes TOLA KAI MIRA ODE SAGE IVO LUMA REN and BO). The world's streams are untouched, so every fingerprint stays.
2. **The window** — `Application::take_up_line` names the founder `line_name(seed_)`; a new `Application::line_name()` for texts; restart with the next seed names the next founder, a restart of the same world keeps it.
3. **The label** — `configuration.cpp` and the launcher's habitat table: "ONE LINE"; `--habitat one-line`, with `ada-s-line` still accepted; the preview still `launcher/previews/evo-ada-s-line.png` is renamed by `git mv` (image unchanged, no refresh).
4. **The texts** — the card in `cards.h` and `docs/cards.md` neutral ("One line", "One grazer, named by its seed, ... its family"); comments in `application.h`, `configuration.h`, `presentation.cpp`, `launcher/src/applications.cpp`, `launcher/include/launcher/applications.h`.
5. **Tests** — new cases in `ladder_tests.cpp`: fixed seeds give fixed names (seed 1 YARA, 2 DARA, 3 LENA, 7 VERA, 20 ADA), seeds 1–20 give at least 15 distinct names (18 today), no name collides with the hand-over list; `ladder_tests` and `explain_tests` read the seed's name instead of "ADA"; `menu_tests` for "ONE LINE", `one-line` and the old `ada-s-line`; a grep test (or `ladder_tests` case) that no "ADA" literal remains outside the list.
6. **Docs** — `labs/evo/README.md`, `reference.md`, `docs/redesign.md`, `tests/README.md`, `launcher/README.md`, `tools/web/README.md`: "the founder" or "the seed's name", one worked example with a named seed.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The world's label | **ONE LINE**, `--habitat one-line`, old `ada-s-line` still accepted | The menu shows the world before a seed names anyone; the name appears in the window once the line is taken up |
| The name list | 48 short names in Evo's own code, ADA kept as one of them | Two seeds share a name about once in 48; few enough to read through for collisions; capitals at the label size |
| The draw | One draw from a stream of its own (`seed + name_stream`) | The simulation's streams do not move: existing seeds keep runs and fingerprints |
| "Her" | Neutral texts ("its family", "the founder") | A seed's name can read as any gender, and a creature splits without a sex |

Recorded in `labs/evo/decisions.md` (Window and explain).

**Questions for the version's text** (for the orchestrator to carry into v0.3.0): should the menu show the launcher's seed's name instead of ONE LINE? Should the hand-over names (TOLA, KAI, ...) and BO also come from the seed? The preview still may show "ADA" on the ring until the user asks for a refresh.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Same seed, same name, every platform | Fixed seeds → expected names (CI on Linux and Windows) | Unit |
| Seeds differ | 64 seeds give ≥ 10 distinct names | Unit |
| Runs unchanged | Existing Evo suites and fingerprints pass unchanged | Suite |
| Window uses the name | Ladder test: the followed founder's name is `line_name(seed)`; explain test: a drawn frame shows the founder's name and the chronicle | Unit |
| Label and `--habitat` | Menu tests for ONE LINE, `one-line`, `ada-s-line` | Unit |
| No ADA literal left | grep check outside the list | Check |

### As built (after "go")

- `evo::line_name(seed)`, `evo::line_names` and `evo::written_name()` live in `configuration.h/.cpp` (no new file); `Application::line_name()` holds the name once the line is taken up.
- **The name is seen at once** (the orchestrator's point): from the first frame the founder's large name above its ring reads `YARA` on seed 1, and every chronicle line of the line is told of it: `Yara's line died out in the night` (`feed_origin()`, the night text of #1049). The habitat's title is not drawn in a world of one line (the ladder takes the top row), so it stays the label; putting the name there would be a new placement (review round 1).
- A restart without a stored start founds the next seed, so the next founder has that seed's name.
- The run-unchanged test compares a session of seed 1 with a bare world of seed 1, creature by creature, after 600 ticks; the existing Evo suites and fingerprints pass unchanged.
- The card text lives in `labs/evo/docs/cards.md` and `cards.h` is regenerated by `make_cards.py`.

## What and why

Closes #1050

The founder of Evo's one-line world takes its name from the seed (one draw from 48 names in a stream of its own), and the window shows whose line it is from the first frame: the name above the founder and the chronicle. The world is ONE LINE in the menu and `--habitat one-line`; `ada-s-line` still works.

## Release video

- **Title card**: Every seed, its own line.
- **Plain narration**: Start Evo on seed 1 and you follow Yara; restart on seed 2 and it is Dara's line. The name rides above the founder, and when the family dies out in the night the chronicle says so by name.
- **Programmer narration**: The name is one draw from a generator of its own, seeded from the world's seed with a fixed offset, so no stream of the simulation moves and every recorded fingerprint stays.
- **What to film**: `kinetra --variant evo --seed 1` for the first ten seconds (YARA above the ring), then RESTART to seed 2 (DARA).

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area, evo and launcher)

- `cmake --build --preset dev --target kinetra_evo_tests kinetra_evo kinetra_evo_explain_tests`; `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_evo_explain:)'`: 510/510 passed (400/400 of `kinetra_evo:` and the explain cases again after merging `origin/main`).
- `cmake --build --preset graphics` for `kinetra_evo_presentation_tests kinetra_evo kinetra_runtime_tests kinetra_menu_tests kinetra kinetra_capture`; `ctest --preset graphics -R '(kinetra_evo_graphics|kinetra_smoke:evo)|(^kinetra_graphics:(settings pause toggle|SCENARIOS in demo))|kinetra_menu|kinetra_runtime|launcher'`: all passed.
- clang-format `--dry-run --Werror` on the changed C++: clean. `tools/tidy/tidy_changed.py --base origin/main`: 11 runs clean.
- `tools/math_check/check_math.py --base origin/main`: nothing new. Kinetra's `check_docs.py`: all links resolve; `check_copies.py --base origin/main`: 0 places.
- `make_cards.py ... --check` equivalent: `cards.h` regenerated from `labs/evo/docs/cards.md`.
- `grep` for `Ada`/`ADA`/`ada-s-line` in `labs/evo/src`, `labs/evo/include`, `launcher/src`, `launcher/include`: only the name list (ADA is one of the 48) and the `ada-s-line` alias with its comment.
- The submodule pointer is unchanged; `origin/main` (99f6170) merged in.

## Review notes

Round 1: the title branch was never drawn (blocking): removed, the name is tested through a drawn frame (`explain_tests`); README pronouns made neutral.

### For the next worker

- The launcher's preview still is renamed (`launcher/previews/evo-one-line.png`) but not refreshed: it still shows ADA on the ring until the user asks for a refresh.
- `evo::written_name()` gives the sentence form ("Yara") for texts still to come in `docs/redesign.md` ("Yara's line lasted 9 generations").
- The `kinetra_capture_launcher_cards` test needs the `kinetra_capture` target built first, or it fails with "No such file or directory".

Sessions: [worker](https://claude.ai/code/session_01PNJvEq2fsffuTZTyaNqhLc) · [tester](https://claude.ai/code/session_01PNJvEmrNveBupxwCV4zB6e) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 60.4k tokens written (≈ 93 pages) · 27.3M read · $8.12 at 2026-12 prices, 22:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEq2fsffuTZTyaNqhLc","role":"worker","written":60425,"read":27343108,"usd":8.12,"model":"opus","at":"2026-12-18T22:58:45Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
