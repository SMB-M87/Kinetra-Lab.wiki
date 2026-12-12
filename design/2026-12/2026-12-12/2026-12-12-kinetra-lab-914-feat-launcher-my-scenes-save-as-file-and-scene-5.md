# feat(launcher): MY SCENES, SAVE AS FILE and --scene (#502 step 5)

*Pull request [SMB-M87/Kinetra-Lab#914](https://github.com/SMB-M87/Kinetra-Lab/pull/914), merged 2026-12-12 from `feat/502-step-5-launcher-my-scenes`.*

## Decisions

Within O4 as the user decided on 2026-12-12 (#699: SAVE AS FILE, MY SCENES and `--scene`, no mockup round) and O3 (a person's round counts for no record):

| Decision | Choice | Why |
| --- | --- | --- |
| Where the rows are | Demo: a BUILD section (MY SCENES, SAVE AS FILE) after LEARN and PLAY (`DemoPage::build`, `demo_page_rows` 3). Dotio: MY SCENES and SAVE AS FILE after its three difficulties (`dotio_page_rows` 5) | Kinetra's sections already name BUILD for "your own"; Dotio keeps one click to a difficulty |
| A broken scene | A row that informs (no configuration): its card says it cannot start, names the file and lists at most five problems, then "and n more" | Kinetra's informing row is "listed, cannot start" without an engine change |
| What SAVE AS FILE does | A configuration per built-in whose factory writes the file under `free_scene_entry()` (the label, then `label 2`, `label 3`… until the entry is free) and returns a small `Notice` session naming the file; Enter, Space, Escape or a click goes back to the page | A factory must return a session, and one that throws ends the program; never overwriting is decided by the entry, so `Maze #1` and `Maze 1` (one slug) never share a file |
| When a saved scene is listed | When the launcher starts again; the notice says so | The menu's rows are fixed for a run (`LaunchMenu` takes its choices once); refreshing them needs a Kinetra change, out of this plan |
| A file that changed after listing | Read again at its start; broken by then, it shows a CANNOT START notice with its problems | The person edits files while the launcher runs |
| `--scene` on `kinetra` | Starts the lab the file's `format` names, as a configuration no row lists (`scene_selection()`); a broken file prints every problem and exits with 2, as `kinetra_demo` and `kinetra_dotio` do; excludes `--variant`, `--scenario`, `--difficulty` | One rule for every program |
| A data folder that fails | A store that throws (read-only or vanished folder, full disk) never ends the launcher: SAVE AS FILE shows NOT SAVED, a start CANNOT START with the error, a listing that fails makes MY SCENES a row that informs (from the review) | A factory that throws ends the program |
| The web page | `Options::scene_files` false under `__EMSCRIPTEN__`: no BUILD section for Demo, no MY SCENES / SAVE AS FILE for Dotio, until step 6 uploads and downloads a file (from the review) | Browser storage is no file a text editor opens |
| The restart check | A `kinetra_menu` case over two `FolderStore`s on one folder (save in run 1, listed and started in run 2), not a window smoke | A smoke cannot press SAVE AS FILE; the unit case runs the same registrations on real files |

## What and why

Part of #502, step 5 of the plan in #901: a person changes a built-in scene in a text editor and runs it without a build. The launcher lists a person's scene files of Demo and Dotio under MY SCENES, writes a built-in as a file with SAVE AS FILE, and `kinetra --scene FILE` runs one. `docs/scenes.md` is the person's guide.

- `launcher/src/applications.cpp`: `scene_rows()` builds the MY SCENES and SAVE AS FILE rows from `kinetra_lab::user_scenes()`; the Demo and Dotio factories start a person's scene from its file (`own_scene` for Dotio, O3), save a built-in, or start the `--scene` file.
- `launcher/include/launcher/notice.h`, `src/notice.cpp`: the `Notice` session.
- `launcher/src/main.cpp`: `--scene`.
- `tools/capture/src/tour/tour_script.cpp`: the tour's Dotio page has `launcher::dotio_page_rows` rows now.
- Docs: `docs/scenes.md` (new, linked from `docs/README.md` and `labs/README.md`), `launcher/README.md`, and the launcher pages in `labs/demo/README.md` and `labs/dotio/README.md`.

## Release video

- **Title card** Your own scene, no build.
- **Plain narration** In the launcher, DEMO, BUILD, SAVE AS FILE, CORRIDOR: the notice names the file. The file opened in a text editor: the agents doubled and the corridor narrowed. The launcher started again: the scene under MY SCENES runs (seed 1). Then a typo in the file: after a restart its row's card names the line and column. Why: the built-ins are data a person can change, and a wrong file explains itself.
- **Programmer narration** The same file runs with `kinetra --scene corridor.json`; a broken one prints every problem with its JSON pointer and exits with 2.

## Verification

`lab` block, on bc5f965 (the review's fixes; `origin/main` cace9f8 merged in):

- `cmake --build --preset dev --target kinetra kinetra_menu_tests kinetra_demo kinetra_dotio kinetra_i4sim kinetra_evo kinetra_capture_tests kinetra_capture` and `ctest --preset dev -R '(^kinetra_launcher:)|(^kinetra_menu:)|(^kinetra_capture)'`: 95 of 95 passed (9 new `kinetra_menu` cases, among them a store whose list, read and write throw; 7 new `kinetra_launcher:scene-*` checks).
- `cmake --build --preset graphics --target …` (verify_impact's list) and `ctest --preset graphics -L graphics -R …`: 33 of 33 passed on 194ea01, among them the new smokes `launcher-scene-demo` and `launcher-scene-dotio`; 27 of 27 (`kinetra_graphics`, the launcher smokes, the capture smoke) on bc5f965.
- clang-format 23.1.5 `--dry-run --Werror` clean; Clang `-fsyntax-only -Werror` with the warning set clean on every changed `.cpp`; `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean.

Test plan rows of step 5: the launcher's lists (`MY SCENES lists…`, `SAVE AS FILE writes…`, `names that share a slug…`), a scene survives a restart (`a scene saved in one run is listed in the next`, on files), captures never see a person's scene (`a run on a memory store, as a capture's…`; the capture tool's `capture_options()` holds a `MemoryStore`).

## Review notes

- Look at `scene_rows()` and the two factories in `applications.cpp`: the configuration indices after the built-ins are one per playable scene, then one per SAVE AS FILE row, then the `--scene` file.
- `scene_place()` names a `FolderStore`'s file path, a `MemoryStore`'s "in this run's memory", and otherwise (the web's `WebStore`) "in the browser's storage"; step 6 may want its own words there.
- For the user, after the merge: `docs/media/launcher-difficulty.png` and `launcher-demo-scenarios.png` show Dotio's and Demo's pages without the new rows.

### For the next worker

- The lists read the store once, in `applications()`; a factory reads the entry again at its start. A saved scene shows after a restart, since `LaunchMenu`'s rows are fixed for a run: listing it at once needs a Kinetra way to replace a menu's choices.
- SAVE AS FILE's entries: `demo/scenes/<slug>.json` and `dotio/scenes/<slug>.json` of the built-in's label (`corridor.json`, `hard.json`), then `corridor-2.json` with the name `CORRIDOR 2`; `free_scene_entry()` decides.
- The `kinetra_capture` tour clicks Dotio's page with `launcher::dotio_page_rows`; a new row on Demo's or Dotio's page changes the tour's layout through `demo_page_rows` / `dotio_page_rows`.
- Step 6 turns `Options::scene_files` on for the web (`main.cpp`, `__EMSCRIPTEN__`) once a page can upload and download a file.
- A `FolderStore` throws for every failure but "no room"; catch `std::runtime_error` wherever a factory reads or writes a person's data.
- Lab's `kinetra_lab::Store` reads and writes through `read()` / `write()`; `load()` / `save()` are private.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpWonHZ3L9WxVyBMa3) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 131k tokens written (≈ 202 pages) · 39.4M read · $13.49 at 2026-12 prices, 08:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpWonHZ3L9WxVyBMa3","role":"worker","written":131321,"read":39425073,"usd":13.48581246,"at":"2026-12-12T08:33:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
