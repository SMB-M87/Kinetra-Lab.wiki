# feat(shared): saved settings (#475 step 4)

*Pull request [SMB-M87/Kinetra-Lab#909](https://github.com/SMB-M87/Kinetra-Lab/pull/909), merged 2026-12-12 from `feat/475-step-4-saved-settings`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| O3 Which settings are saved | **Decided by the user on 2026-12-12, as advised:** CALM MODE, SOUND (on and volume), each lab's tour seen and hints gone, and Dotio's last difficulty. Not saved: VSync, STATISTICS, DEBUG MODE, FRAME TIMES, the debug menu's overlay rows and cheats | A restart keeps what a person chose for comfort and progress, and stays a clean start for debugging |
| Switch point | One `SavedSet`, `kinetra_lab::saved_settings`; every function that reads or writes a saved setting takes the set as a parameter with that list as its default | One place for the answer, and a test can leave each setting out (review round 1) |
| Two runs over one data folder | A write merges the guides already in the file (`kinetra_lab::merged`: a tour seen in either is seen, the hints gone are joined); CALM MODE and SOUND are the last writer's | Progress only moves forward, so a merge never loses another run's; settings have no merge, the newest choice wins |
| `kinetra_evo` alone | Its windowed run reads and saves the run's settings, as the other labs do; `--record` keeps no memory | The plan's "each lab started alone"; a recording never depends on a person's data. The windowed `kinetra_evo` now starts its tour by itself the first time, as the launcher does |

## What and why

Part of #475, step 4 of the plan in #894 ("Step 4: saved settings"): a run now keeps CALM MODE, SOUND, each lab's tour seen and hints gone, and Dotio's last difficulty for the next run, so a person who turned SOUND off or saw the tour need not do it again.

- **One list, one switch point.** `kinetra_lab::saved_settings` in `labs/shared/include/kinetra_lab/saved_settings.h` names what is saved, built on O3's advice: `calm_mode`, `sound` (on and volume), `tour_seen`, `hints_gone`, `dotio_difficulty`. A setting left out of the list is neither read nor written: it is a `SavedSet`, and every function that reads or writes takes it as a parameter with this list as its default. Not saved: VSync, STATISTICS, DEBUG MODE, FRAME TIMES, the debug menu's overlay rows and cheats. O3 was decided by the user as advised (Decisions).
- **The file.** `settings.json` in the run's store, format `kinetra-lab.settings` version 1: `calm_mode`, `sound {on, volume}`, `guides {<lab>: {tour_seen, hints_gone}}`, a lab at its defaults left out. Headless (no Kinetra types), in `kinetra_lab_storage`; broken files are set aside, a newer build's is kept, as `Document` does.
- **Read once, written on a change.** `kinetra_lab::RunSettings` (in `guide.h`, because it fills `GuideMemory`) reads the file at the run's start and holds the run's one accessibility and one sound value. `launcher::applications()` gives each lab `lab_memory(settings, "<lab>")`; a lab started alone uses `guide_memory(store, "<lab>")`. `Guide::frame` ends with `RunSettings::keep(memory)`, which compares in place (no allocation on an unchanged frame) and writes only when CALM MODE or SOUND differs or the lab has progress the file lacks: one write per change, whatever row, tour or hint made it. A write merges the guides already in the file, so two runs over one data folder keep each other's tours and hints. A refused write (newer file, full web storage) counts as kept, so it is not retried every frame.
- **The launcher.** `kinetra` reads the settings into the new `launcher::Options::settings` before the window opens, and applies the saved SOUND to `runtime.audio()` so the menu's clicks are silent when SOUND was off.
- **Dotio's last difficulty.** `dotio/settings.json` (format `dotio.settings`), `labs/dotio/{include/dotio,src}/presentation/settings_file.*`; `create_session(seed, difficulty, guide)` saves it (two lines in `session.cpp`, only for a memory with run settings), and `kinetra` and `kinetra_dotio` start at it when no `--difficulty` is given. A balance file (`--scene`) saves nothing; `--inspect` traces ignore it.
- **Step 2's carried note:** `run_store(data)` now runs before the `Runtime` in all four lab mains, so a refused `--data ""` opens no window. `kinetra_evo` with a window now gives its first session the run's memory (and `Options::guide`); `--record` keeps none.

## Release video

- **Title card** Settings that stay
- **Plain narration** Turn calm mode on and the sound off, close the launcher and open it again: both are still set, and the tour you already saw does not start again.
- **Programmer narration** One list in `saved_settings.h` names what is saved; the guide hands its memory to `RunSettings::keep()` after every frame, which writes `settings.json` only when a saved value changed, through the run's store.
- **What to film**: `kinetra --data <tmp> --seed 42`, open Demo, CALM MODE on and SOUND off in the settings panel, close the window; start the same command again and open Demo's settings panel: both still set.

## Verification

On `e08753d` (review round 1's fixes in `bed1aee`, then `origin/main` at 60c3330 merged in, one conflict in `labs/dotio/CMakeLists.txt`'s source list):

- Dev (`lab`), the impact table's targets from `verify_impact.py`: `cmake --build --preset dev --target …` and `ctest --preset dev-fast -R '<regex>'`: **441/441 passed**.
- Graphics: the impact table's graphics targets, then `ctest --preset graphics -L graphics -R '…|^kinetra_graphics:|^kinetra_smoke:'`: **131/131 passed**, including `kinetra_smoke:launcher-restart` and the evo smokes.
- **`kinetra_smoke:launcher-data-memory` proven** (step 2's ask, on `0b55ceb`): with `--data memory` removed from `memory_smoke.cmake`, it fails with "kinetra --data memory made the data folder"; restored, it passes.
- clang-format 23.1.5 `--dry-run --Werror` on every changed `*.h`/`*.cpp`; `cmake --preset tidy` and `tidy_changed.py --base origin/main`: 14 runs clean.
- `check_math.py --base origin/main` (nothing new), `check_docs.py` (all links resolve), `check_copies.py --base origin/main` (0 places), `python3 -B -m unittest discover -s tools/verify/tests` (OK).

New tests:

| Goal | Check |
| --- | --- |
| What is saved, and each setting left out is neither read nor written | `kinetra_lab_saved_settings`, `kinetra_lab_guide`, `kinetra_dotio_settings_file` |
| Round trip, defaults left out, missing values | `kinetra_lab_saved_settings` |
| Broken and newer files | `kinetra_lab_saved_settings`, `kinetra_lab_guide`, `kinetra_dotio_settings_file` (non-object data included) |
| A change of CALM MODE writes the file once (and SOUND, a hint gone, the tour) | `kinetra_lab_guide`: "the guide writes the settings file once per change" |
| Two runs over one store keep each other's progress | `kinetra_lab_guide` |
| A memory without run settings writes nothing, Dotio's difficulty included | `kinetra_lab_guide`, `kinetra_dotio_settings_file` |
| Restart through files | `kinetra_menu`: two runs of `applications()` over one `FolderStore`; `kinetra_smoke:launcher-restart`: `kinetra` twice over one `--data` folder |

## Review notes

- Review round 1 (agent review, Fix first): the four should-fix points and both nits are done in `bed1aee` (`SavedSet` parameter, Evo alone, Dotio's non-object data, Dotio's test table; `writes()` counts only accepted writes, Dotio saves only with run settings), and the question is answered by merging on write. Its point about the reviewer's effort level is the orchestrator's.
- Look at: `RunSettings::keep` and the call at the end of `Guide::frame` (`labs/shared/include/kinetra_lab/guide.h`); the `memory` lambda in `launcher/src/applications.cpp`; `launcher/src/main.cpp`.
- `RunSettings` lives in `guide.h`, not in `saved_settings.h`, because `kinetra_lab_storage` builds headless (no Runtime) while the run's values are Kinetra's `Accessibility` and `SoundSettings`; `saved_settings.h` holds plain values, and the defaults come from Kinetra's structs in one place.
- `guide_memory(store, lab)` and `lab_memory(settings, lab)` have different names on purpose: one overload set made `guide_memory(nullptr, …)` ambiguous.
- A volume change writes once per frame while it changes; today SOUND has no volume control, so it writes once per toggle.
- `kinetra_smoke:launcher-restart` checks only Dotio's file in the real binary (a smoke run cannot click CALM MODE); CALM MODE and SOUND across a restart are checked through real files by `kinetra_menu`'s restart case.

### For the next worker

- **The switch point** is `kinetra_lab::saved_settings`; a new saved setting gets a `SavedSetting` value, a field in `Settings` (or its own file, as Dotio's difficulty), and a `which.has(...)` check where it is read and written, with a test that leaves it out.
- **Where the run's settings are made:** `launcher/src/main.cpp` (`options.settings`), `applications()` when `options.settings` is null (captures and tests: over their `MemoryStore`), `kinetra_lab::guide_memory(store, lab)` in the Demo, Dotio and i4sim mains.
- **Step 5 (export and import):** the entries are `settings.json` and `dotio/settings.json` next to `dotio/record.json`; an import must replace the run's `RunSettings` values too, or the next `keep()` writes the old ones back.
- #502 also touches `labs/dotio/src/main.cpp` and `session.cpp`: here only the `run_store` move with the saved difficulty, and two lines in `create_session(seed, difficulty, guide)`. Merging main at 60c3330 conflicted only in `labs/dotio/CMakeLists.txt` (the minimap's `map.cpp` beside `settings_file.cpp`).
- A dev build of the impact targets plus the graphics build took about 35 minutes on 4 cores; tidy about 5.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnA2pAjLAFbY2KeNjH) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 173.6k tokens written (≈ 267 pages) · 50.1M read · $19.59 at 2026-12 prices, 07:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnA2pAjLAFbY2KeNjH","role":"worker","written":173638,"read":50123513,"usd":19.58900366,"at":"2026-12-12T07:57:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
