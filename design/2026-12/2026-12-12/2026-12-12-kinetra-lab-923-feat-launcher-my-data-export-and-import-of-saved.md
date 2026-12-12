# feat(launcher): MY DATA, export and import of saved data (#475 step 5)

*Pull request [SMB-M87/Kinetra-Lab#923](https://github.com/SMB-M87/Kinetra-Lab/pull/923), merged 2026-12-12 from `feat/475-step-5-export-import`.*

## Problem

Step 5 of the plan in #894: a person moves what Kinetra-Lab keeps (settings, Dotio's records, scene files) to another computer or browser. On the desktop those are files in the data folder; in the web build they are keys in `localStorage`, which a person cannot copy. Decision O5 was the look; the user picked option C.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| O5 Export and import's look | **C**, the user's pick (2026-12-12, 10:10 UTC) from [three mockups](https://claude.ai/artifact/26axiEDoCB4Jbt1R5GPyk8): on the desktop one DATA FOLDER row that names the folder; export and import only in the web build, a download (`Blob`) and an upload (`<input type="file">`) of the bundle `kinetra-lab-data.json`. Not A (rows in the settings panel), not B (a MY DATA page with an entry per saved file and a FORGET each) | The worker advised B. On the desktop the data folder already is the export, so C builds the least |
| Where the row lives | A fifth row of the launcher's list, MY DATA, after the labs, in the launcher's own look; on the desktop its page has DATA FOLDER, on the web EXPORT and IMPORT | As mockup C drew it. The settings panel can only hold check boxes, zoom and help rows, so a button row would need a Kinetra change |
| The bundle | Format `kinetra-lab.export` version 1: `{"data": {"entries": {<name>: <text>}}}`, each entry's text kept as a string, byte for byte. An export leaves out `kinetra-lab-data.json` itself, set-aside `.unreadable` copies, and text that is not UTF-8. An import replaces entries of the same name and keeps the others. A newer version, another format, or no entries is refused with a message and changes nothing; invalid names are left out, and an entry with no room is reported | Evo's text worlds and step 6's replays are not JSON. A refused bundle never loses a person's data |
| After an import | The page loads again (`PageFiles::restart`, `location.reload()`) when leaving the IMPORTED notice | Every lab reads its settings and records anew. `RunSettings` and Dotio's difficulty are read at the start, and a later `keep()` would otherwise write the old values back (#909's note) |
| How the page reaches files | `kinetra_lab::PageFiles` in `storage.h` (download, choose, chosen, restart), `page_files()` through `EM_JS` in `storage_web.cpp`; the launcher holds it in `Options::page_files` (null on the desktop, in captures and in tests) | One interface that tests replace with a fake; the same pattern as `PageStorage` |
| The file picker | Opened in the frame of the click or key on IMPORT; `ImportWait` shows a notice while the picker is open and goes back on Escape or when the picker closes without a file (its `cancel` event) | A browser opens a picker only shortly after a person's gesture |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Export and import | `storage_tests.cpp`: export then import into an empty store gives the same entries byte for byte, over memory, folder and web stores; replace same-named, keep others | Unit |
| Newer bundle refused | An import of version 2 (and of a version past int64) is refused with its message, nothing changes; broken JSON, another format, version 0, no entries refused too | Unit |
| What a bundle leaves out | Export skips the bundle file, `.unreadable` copies and non-UTF-8 text; import skips invalid names and reports entries without room | Unit |
| MY DATA on the desktop | `menu_tests.cpp`: one DATA FOLDER row that starts nothing and names the folder; a memory store says it keeps nothing | Unit |
| MY DATA on the web | `menu_tests.cpp` over a fake `PageFiles`: EXPORT downloads `kinetra-lab-data.json`; IMPORT of it in another store brings the entries back and restarts the page on leaving; a newer bundle, a closed picker and Escape go back without a restart; nothing to export and a refused download say so | Unit |
| The browser's download and picker | `tools/web/web_store.mjs`: the storage check's page exports two entries, Chromium downloads `kinetra-lab-data.json`, a later load takes it back through the file picker and finds both | Web check (CI's web job; run locally, passed) |

## What and why

Part of #475

Step 5 of the plan in #894: export and import, in the look the user picked (O5, option C).

- **`labs/shared`:** `export_bundle()` / `import_bundle()` and the `kinetra-lab.export` format; `valid_utf8()` moves from the web store into `storage.h`; `PageFiles` with the web build's download, file picker and reload.
- **`launcher`:** MY DATA (`my_data.h`), its DATA FOLDER row on the desktop, EXPORT and IMPORT with `ImportWait` on the web; `draw_notice()` is shared by `Notice` and `ImportWait`; the web page sets `Options::page_files`.
- **Captures and tour:** they count five rows in the launcher's list.
- **Docs:** [saved data](labs/README.md#saved-data), the launcher's [MY DATA](launcher/README.md#my-data), the [web store check](tools/web/README.md#web_storemjs).

## Release video

- **Title card** Take your data along
- **Plain narration** On the web page, MY DATA downloads everything Kinetra-Lab keeps as one file, and IMPORT brings it back in another browser; on the desktop the row names the folder to copy.
- **Programmer narration** One bundle, `kinetra-lab.export` version 1, holds every entry of the run's store byte for byte; a newer build's bundle is refused, and after an import the page starts again so every lab reads its settings anew.
- **What to film:** the web page, any seed: the launcher's list with MY DATA lit, its page with EXPORT, the EXPORTED notice, then IMPORT in a second browser profile and the IMPORTED notice.

## Verification

Level **Full** in CI; locally the `lab` block on ef2b686:

- `python3 tools/verify/verify_impact.py`, then `cmake --build --preset dev --target` its 14 targets and `ctest --preset dev -R …`: **274 of 274 passed** (the 5 new `kinetra_lab_storage` and 5 new `kinetra_menu` cases among them).
- `cmake --build --preset graphics --target kinetra_runtime_tests kinetra kinetra_demo kinetra_dotio kinetra_i4sim kinetra_evo kinetra_capture kinetra_capture_flash_tests` and `ctest --preset graphics -L graphics -R '…'`: **33 of 33 passed** (launcher smoke runs, capture smoke, flash check).
- Web: emsdk 7.0.3, `cmake --preset web`, `cmake --build build-web --target kinetra_lab_web_store_check`, `node tools/web/web_store.mjs build-web`: `PASS web store: written, read back after a reload, room for 4864 KiB more, exported and imported`. The launcher's own page is left to CI's web job (the SDL2 port cannot be downloaded here).
- clang-format 23.1.5 `--dry-run --Werror` on every changed `*.h` and `*.cpp`: clean. Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the six changed sources: clean.
- `cmake --preset tidy`, `python3 tools/tidy/tidy_changed.py --base origin/main`: 11 runs clean (after ef2b686 kept the check's page-only steps out of native builds).
- `python3 tools/math_check/check_math.py --base origin/main`: nothing new. `python3 external/Kinetra/tools/check_docs.py`: all links resolve. `python3 external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- Mockups for O5: real launcher screenshots with a throwaway patch, not in this branch.

## Review notes

- MY DATA has no preview still: the preview panel shows its description, as in the mockup. The test that every application has a still now covers the labs only.
- The launcher's web page cannot be built in a container (the SDL2 port's download is refused), so `main.cpp`'s `page_files()` line and the launcher's IMPORT in a real page are checked by CI's web job only; the `PageFiles` glue itself is checked locally by the storage check page.

### For the next worker

- **Step 6:** `export_bundle` leaves out text that is not UTF-8 (`ExportBundle::skipped`). Replays that are bytes need base64 in the bundle, which would be `kinetra-lab.export` version 2 with a migration.
- **Scene files on the web** (#502 step 6): `kinetra_lab::PageFiles` is the download and upload that `Options::scene_files` waited for; SAVE AS FILE could download one scene, and a row could upload one.
- **`launcher_rows`** is 5 in `tools/capture/src/scenes/ui_clips.cpp` and `tools/capture/src/tour/tour_script.cpp`; a sixth row changes both.
- Local web checks: emsdk 7.0.3 installs into the scratchpad in about 4 minutes (`git clone --depth 1 --branch 7.0.3 https://github.com/emscripten-core/emsdk.git`), then `cmake --preset web` and `cmake --build build-web --target kinetra_lab_web_store_check`. Playwright's `filechooser` and `download` events work in headless Chromium after a `page.mouse.click`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkTSkR39icLZQHnHis) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 40k tokens written (≈ 61 pages) · 10.3M read · $3.90 at 2026-12 prices, 10:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkTSkR39icLZQHnHis","role":"worker","written":39571,"read":10278626,"usd":3.90260958,"at":"2026-12-12T10:50:56Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
