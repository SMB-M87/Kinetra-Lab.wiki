# feat(storage): the run's store at every composition root (#475 step 2)

*Pull request [SMB-M87/Kinetra-Lab#898](https://github.com/SMB-M87/Kinetra-Lab/pull/898), merged 2026-12-12 from `feat/475-step-2-run-store`.*

## What and why

Part of #475: step 2 of the plan in #894, "the run's store at every composition root". Step 1 (#895) built `kinetra_lab_storage`; this step gives every run one `Store` and decides, at each composition root, whether it is a person's data folder or memory (T5 to T7). Nothing writes to the store yet; steps 3 to 6 do.

- **The data folder** (T5): `kinetra_lab::data_folder()` in `kinetra_lab/storage.h`: `%APPDATA%\Kinetra-Lab` on Windows, else `$XDG_DATA_HOME/kinetra-lab` (absolute only, the XDG rule), else `$HOME/.local/share/kinetra-lab`; empty when no variable names one. A testable overload takes the platform and a variable lookup.
- **`--data DIR|memory`** in `kinetra`, `kinetra_demo`, `kinetra_dotio`, `kinetra_i4sim` and `kinetra_evo`, read into `kinetra_lab::run_store(data)` (an `std::optional<std::string>`): `memory` gives a `MemoryStore`, `DIR` a `FolderStore` there, no option the data folder (a `MemoryStore` without one, and on the web until step 3). An empty value (`--data "$UNSET"` in a script) is refused, so only a missing option reaches a person's data folder.
- **One store per run** (T7): `GuideMemory::store` (a `MemoryStore` by default, never null) with `store_of(memory)` beside `accessibility_of` and `sound_of`, and `guide_memory(store)` for the lab executables' one shared memory (a `MemoryStore` when given null). `launcher::Options::store` (a `MemoryStore` by default) is what `applications()` puts into each lab's fresh memory.
- **Who gets which** (T6): `kinetra` and the four lab executables call `run_store` once and put that store in `Options::store` (and, for Demo, Dotio and i4sim, in their one guide memory); the capture tool and its tour share one `capture::capture_options()` (was two copies, `capture_options` and `tour_options`) with an explicit `MemoryStore`; `kinetra_bench` and every test keep the defaults; every smoke run (`kinetra_lab_add_smoke`) now passes `--data memory`.
- **Linking:** `guide.h` now includes `storage.h`, so the four presentation libraries and the guide tests link `kinetra_lab_storage` (Dotio's already did). Logic targets still do not.
- The step 1 nit: `FolderStore`'s `///` on two writers at once now says the entry may hold bytes of both, which a `Document` read sets aside.

## Verification

Level `lab`:

- `cmake --build --preset dev` for the targets `verify_impact.py` names; `ctest --preset dev-fast -R <its regex>`: 1203/1203 passed.
- `cmake --build --preset graphics` and `ctest --preset graphics` for its targets plus every `kinetra_smoke:` and `kinetra_capture:` test: 179/179 passed (the new `launcher-data-memory` failed once on Mesa's shader cache under HOME; it now checks only the data folders).
- clang-format 23 `--dry-run --Werror` on the changed `*.h`/`*.cpp`: clean. Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on every changed `.cpp`: clean.
- `tidy_changed.py --base origin/main`: 14 runs clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean.

New tests: `kinetra_lab_storage` (the folder rule per platform with set variables, empty and relative ones; `run_store` for `memory`, a directory and none), `kinetra_lab_guide` (`GuideMemory::store`, `store_of`, `guide_memory`), `kinetra_capture` (`capture_options()` holds a `MemoryStore`), and `kinetra_smoke:launcher-data-memory` (launcher/tests/memory_smoke.cmake: `kinetra --data memory` under a fresh home folder, with HOME, XDG_DATA_HOME and APPDATA inside it, makes no data folder there). **It cannot fail yet:** no session writes to the store in this step, and a `FolderStore` makes its folder only at the first write, so a broken `--data memory` would pass too. Step 4, the first writer, records it failing with `--data memory` removed from `memory_smoke.cmake`.

## Review notes

- Docs: `docs/architecture.md` ("The run's store"), `labs/README.md` ("Saved data"), `.agents/README.md` (boundaries), the launcher's argument and test tables, and each lab's argument list.
- Review round 1 (agent review, Fix first): both should-fix points and all six nits done in c56b60c8; round 2: Ready to merge, its two nits are in *For the next worker*; the two points for the user (Evo's first session, `getenv` and non-ANSI `APPDATA` on Windows) stay for step 4 or 6.
- `kinetra_evo`'s first session is made without a guide memory (as before this step), so it holds a `MemoryStore` of its own; its later starts from HABITATS get the run's store through `Options::store`. Changing that would also start the tour by itself in the evo executable, so it is left for the step that first needs Evo's saved data (step 6).

### For the next worker

- **Where each root makes its store:** `launcher/src/main.cpp` (`options.store = run_store(data)`, before the window opens); `labs/{demo,dotio,i4sim}/src/main.cpp` (`.guide = guide_memory(run_store(data))`); `labs/evo/src/main.cpp` (`.store = run_store(data)` in `run_alone`'s options); `tools/capture/src/stage.cpp` (`capture_options()`, memory, which the tour uses too). A session reads it with `kinetra_lab::store_of(guide)`.
- **The flag** is `--data`, its memory value `kinetra_lab::memory_data` (`"memory"`).
- **The web (step 3):** `run_store` returns a `MemoryStore` under `__EMSCRIPTEN__` when no `--data` is given; that `#ifdef` in `labs/shared/src/storage.cpp` is the one place to return the `WebStore`.
- **Step 4 must prove `kinetra_smoke:launcher-data-memory`:** run it once with `--data memory` removed from `launcher/tests/memory_smoke.cmake` and record that it fails (the data folder appears); until something writes, it passes either way.
- **Settings (step 4):** the launcher's store is in `launcher::Options::store`; Demo, Dotio and i4sim alone have it in their guide memory (`options.guide->store`) and in `Options::store`; Evo alone only in `Options::store`.
- **Carried from review round 2:** in `labs/{demo,dotio,i4sim,evo}/src/main.cpp`, `run_store(data)` runs after `kinetra::Runtime` is made, so `--data ""` is refused only after the window opens (the launcher refuses it before). Move the call above the `Runtime` when step 4 touches these mains.
- A full dev build plus the impact-table tests took about 25 minutes on a 4-core container; build the graphics preset after the dev one, not beside it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEodVpwXMhY2ftoSoV7) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 98.5k tokens written (≈ 152 pages) · 29.2M read · $10.87 at 2026-12 prices, 03:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEodVpwXMhY2ftoSoV7","role":"worker","written":98505,"read":29230420,"usd":10.87017344,"at":"2026-12-12T03:52:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
