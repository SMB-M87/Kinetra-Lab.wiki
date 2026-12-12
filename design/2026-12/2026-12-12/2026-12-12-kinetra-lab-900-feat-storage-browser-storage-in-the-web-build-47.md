# feat(storage): browser storage in the web build (#475 step 3)

*Pull request [SMB-M87/Kinetra-Lab#900](https://github.com/SMB-M87/Kinetra-Lab/pull/900), merged 2026-12-12 from `feat/475-step-3-web-storage`.*

## Problem

The web build kept a `MemoryStore` (step 2's placeholder), so nothing a page saves survives a reload. Step 3 of the plan in #894: keep the run's store in the browser's `localStorage` (T8, O6).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A seam for the native test | `PageStorage` (get, set → bool, remove, keys) between `WebStore` and the browser. `WebStore` (key mapping, listing, sizes) is compiled on every platform in `storage_web.cpp`; only `local_storage()`, the `EM_JS` glue, is under `__EMSCRIPTEN__` | The plan asks for a native unit test of the key mapping against a fake, so the mapping cannot be web-only |
| A full storage | `Store::write` (and the private `save`) returns `bool`: false when the backend has no room, and the entry keeps its text. `MemoryStore` and `FolderStore` return true (an I/O error still throws). `Document::write` passes it on | The plan: "a full `localStorage` makes `write` return false, never throw". A full browser storage is an expected state, not an error a frame callback should catch |
| Setting aside without room | `Document::set_aside` returns `bool`; without room for `<name>.unreadable` the entry stays where it is, and `Document::write` then writes nothing (returns false) | T3's "keep the evidence": a write must not replace an unreadable entry that could not be copied aside |
| Only UTF-8 in a web store | `WebStore::save` refuses text that is not well-formed UTF-8 (`std::invalid_argument`, nothing changed); NULs cross with `UTF8ToString`'s `ignoreNul` | A JavaScript string keeps exactly well-formed UTF-8; a backend that reports success and returns other bytes hides the loss (review round 1). Binary entries (step 6) need an encoding first |
| Dotio's record without room to set aside | `save_records` writes nothing while an unreadable book could not be set aside and is still in its entry; `set_aside` is `[[nodiscard]]` | The decision above, for the one document that uses the store (review round 1) |
| Glue without JS-side `malloc` | Text crosses as a size call (`lengthBytesUTF8`, -1 for none) then a copy (`stringToUTF8`) into a C++ buffer | `stringToNewUTF8` needs `malloc` exported to JS, which the link refuses without extra flags |
| A refused storage | `local_storage()` returns null when `localStorage` is unreachable (switched off, sandboxed frame); `run_store` then keeps a `MemoryStore` | The page still runs, as it did before this step |
| The page check | A web-only page `kinetra_lab_web_store_check` (`labs/shared/tests/web_store_check.cpp`, in the `web` build preset, not in the packaged site) and `tools/web/web_store.mjs`, run by CI's `web` job on `build-web` | Nothing in the launcher writes the store yet (step 4 does), so the launcher's page has nothing to observe; the check page goes through the real `run_store` and glue |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Entry `a/b` is key `kinetra-lab/a/b`; other keys (another app's, `kinetra-lab` alone, `kinetra-labs/…`, invalid names, `.tmp`) are never listed, read or changed | `storage_tests.cpp`: "a web store keeps entry a/b as the page's key kinetra-lab/a/b and leaves other keys alone" | Unit |
| A full storage refuses a write without throwing; the old entry stays; a `Document` write says so; an unreadable entry without room to be set aside stays | "a full web store refuses a write without throwing and keeps the old entry" | Unit |
| A web store keeps a NUL and 2- to 4-byte characters, and refuses bytes that are not UTF-8 without changing the entry | "a web store keeps any UTF-8 text, NULs included, and refuses other bytes" | Unit |
| Dotio's unreadable record is kept when it cannot be set aside, and written over only after it is | `record_file_tests.cpp`: "a record file that cannot be set aside for want of room is kept, and never written over" | Unit |
| The generic store cases hold for a `WebStore` too | The existing "every store …" cases now run over a `WebStore` on a fake | Unit |
| The web keeps an entry across a reload | `tools/web/web_store.mjs`: write a document and raw text with a NUL, load the page again, read both back byte for byte; fill the storage until refused (no throw, entry unchanged); another script's key unchanged; no `kinetra-lab/` key left | Web check (CI `web` job) |

## What and why

Part of #475 (step 3 of the plan in #894). The web build's run store is now a `WebStore` over `localStorage`, so the record (#476) and the settings (step 4) will survive a reload of the page.

## Verification

- `python3 tools/verify/verify_impact.py` targets built (`dev`) and `ctest --preset dev-fast -R …` plus `kinetra_verify_impact`: 125 of 125 passed (after review round 1).
- Each round-1 fix is covered by a check that fails without it: the page check without `ignoreNul` ("the text did not come back byte for byte"), the record case without `save_records`' guard.
- `cmake --build build-web --target kinetra_lab_web_store_check` with emsdk 7.0.3, and `node tools/web/web_store.mjs build-web`: PASS, room for 4864 KiB more. Run once with the write step skipped: FAIL ("the document did not come back"), so the check can fail. The full `web` preset build could not run here (the SDL2 port download is refused by this container's proxy); CI's `web` job builds it.
- clang-format 23 `--dry-run --Werror` on the changed C++ files; Clang `-fsyntax-only` with the Lab warnings on `storage.cpp`, `storage_web.cpp`, `storage_tests.cpp`; `tools/tidy/tidy_changed.py --base origin/main`: 4 runs clean.
- `check_math.py`, Kinetra's `check_docs.py` and `check_copies.py --base origin/main`: clean.
- No drawing or behaviour of a native lab changes, so no graphics preset run.

## Review notes

- `Store::write` now returns `bool` (not `[[nodiscard]]`, so existing calls that ignore it still compile); `Document::set_aside` too.
- The plan said `storage_web.cpp` is "compiled only under EMSCRIPTEN"; it is compiled everywhere, with only the glue under `__EMSCRIPTEN__`, so the mapping test runs natively (see Decisions).
- Review round 1 (agent review, Fix first): both should-fix points done in 0bc478c and 640b50b, the three nits in 2404e66; 1ff36d1 added the check page to the impact table (`kinetra_verify_impact` asks a row for every executable).
- Round 2's nit of #895 (`FolderStore`'s `///` on two writers) was already reworded on main.

### For the next worker

- **Key prefix:** `kinetra-lab/` (`kinetra_lab::WebStore::key_prefix`); entry `settings.json` is the key `kinetra-lab/settings.json`.
- **Room:** headless Chromium 1.55 had room for 4864 KiB beside the check's document (about 5 MB per site, keys and values counted). Step 6's replays must fit in that, beside the records and settings.
- **A full storage:** `Store::write` and `Document::write` return false and keep the old entry; a caller (step 4's settings) only needs to not crash, maybe show nothing.
- **Only UTF-8 text** goes into a `WebStore`; other bytes throw `std::invalid_argument`. Step 6's replays need an encoding (base64) on the web if they are not UTF-8.
- **On GitHub Pages** every project page of the account shares one origin, so the ~5 MB is shared with the progress page and any other project page there.
- **Local web builds:** the SDL2 port download (github.com archive) is refused by the container's proxy, so only targets without SDL build locally: `cmake --build build-web --target kinetra_lab_web_store_check`. Run the `.mjs` checks from a folder with `node_modules/playwright` symlinked to `$(npm root -g)/playwright` (and `playwright-core`).
- In `EM_JS` bodies, use double quotes: `''` is an empty character constant to the C preprocessor and fails the build.

Sessions: [worker](https://claude.ai/code/session_01PNJvEntCLAKaSjunSc64j4) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 94.3k tokens written (≈ 145 pages) · 25.4M read · $9.98 at 2026-12 prices, 04:31 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEntCLAKaSjunSc64j4","role":"worker","written":94307,"read":25432659,"usd":9.97810652,"at":"2026-12-12T04:31:20Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
