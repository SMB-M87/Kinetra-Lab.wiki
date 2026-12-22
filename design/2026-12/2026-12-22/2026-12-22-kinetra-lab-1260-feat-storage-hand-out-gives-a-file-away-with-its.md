# feat(storage): hand_out gives a file away with its bytes and media type

*Pull request [SMB-M87/Kinetra-Lab#1260](https://github.com/SMB-M87/Kinetra-Lab/pull/1260), merged 2026-12-22 from `feat/475-step-2-hand-out`.*

## Decisions

The plan (#1225) decided T3, T4, T6, O1 and Q3. Decided here, in the building of it:

| Decision | Choice | Why |
| --- | --- | --- |
| The place | `HandoutPlace{page, folder, folder_name}`: with a page, its download; without one, a file in `folder`, which the refusal calls `folder_name`. `downloads_place(page)` makes the Downloads one | The caller names the place (T4); #498 passes the data folder's `gifs/` (O1), and then `trim`s with `budgets::gifs()`, sparing the file `HandedOut::path` names |
| The answer | `HandedOut{note, refused, path}` | Dotio shows the note as it is. EXPORT keeps its own notices, which name the file, and reads only `refused`; `path` is the file written, for a caller's `trim` to spare |
| A replay's media type | `text/plain` | A replay is a `.txt` in the run's text format; until now the page called every download `application/json` |
| A web store and bytes that are no UTF-8 | `write` returns false, where it threw | T3; the callers already handle false as *not kept* |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Bytes survive | `storage_tests.cpp`: a GIF-like text of all 256 values, NULs included, comes back equal from the memory and folder stores, and the export skips it; the web store refuses it and keeps the old value | Unit |
| `hand_out` on the desktop | `storage_tests.cpp`: into a non-ASCII folder, a new name, then `a-2.gif`, each note with the full path; a place it cannot make, and no place, give the refusal | Unit |
| `hand_out` on a page | `storage_tests.cpp` with a page in memory: name, bytes and media type as given, and the refusal's note | Unit |
| `hand_out` in a real browser | `web_store.mjs`: a file of all 256 bytes arrives equal, named and typed `image/gif`; EXPORT's bundle still downloads, typed `application/json` | Web check, CI's `web` job |
| Dotio's replay share | `presentation_tests.cpp`: DOWNLOAD in the studio and in the list hands the kept replay to the page, as `text/plain` | Graphics |
| EXPORT | `menu_tests.cpp`: the existing cases, plus the media type | Dev and graphics |
| Budget for GIFs | `storage_tests.cpp`: past 50 entries or 200 MB the oldest goes first, other entries stay | Unit |

## What and why

Part of #475: step 2 of the plan #1225.

- `kinetra_lab::hand_out` is the one place that decides between a page's download and a file on the desktop, so the blueprint editor (#492) and the GIF button (#498) add no copy of that choice. Dotio's replay share and the launcher's EXPORT use it, with the notes they had.
- `PageFiles::download` carries bytes and a media type (a `Uint8Array` `Blob`), so a file that is no text arrives whole.
- `WebStore` refuses bytes that are no UTF-8 text without throwing; `budgets::gifs()` is there for #498 and has no user yet.
- Ride-along: `tools/logic_io` links its own wiki page.

## Verification

Risk level: Full (`verify_impact.py`: rows of more than one area).

- `cmake --build --preset dev` and `cmake --build --preset graphics`: no warning.
- `ctest --preset dev -j2 -R '<the regex of verify_impact.py>'`: 990 of 990 passed. `ctest --preset graphics -L graphics -R '<its regex>'`: 120 of 120 passed.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_logic_io.py` and `check_math.py` with `--base origin/main`: clean. `tools/logic_io/tests`: 19 passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++; `tidy_changed.py --base origin/main`: 9 runs clean; Clang `-fsyntax-only` with Kinetra's strict warnings on every changed `.cpp` except `web_store_check.cpp`: clean.
- Not run here: the web build and `web_store.mjs` (no Emscripten in this container, only `node --check`), and Windows. CI ran both on c558e3e6, all checks green; its `web` job says *exported and imported, bytes handed out as a GIF*.

## Review notes

- Look first at `hand_out` and `downloads_place` in `labs/shared/src/storage.cpp`, then at the page's side in `storage_web.cpp`.
- `web_store.mjs` reads the media type from a wrapped `URL.createObjectURL`, because a finished download does not tell it.

### For the next worker

- Step 4's `take_in` still reads the chosen file as text (`file.text()`); only the way out carries bytes.
- A GIF's place (#498): `{page, store.root() / "gifs", "the data folder"}`, a name that starts with `time_stamp`, then `trim(store, budgets::gifs(), "gifs/" + saved.path.filename().string())`, so the GIF just saved stays; refuse a GIF over `gif_bytes` before handing it out. The trim removes by name order, the copies of one second (`-2`, `-10`) by their number.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnbqaqYG4bghuu53sw), the step by its subagent · [tester](https://claude.ai/code/session_01PNJvEmr5pAWZFXP6StcMZL) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 106.3k tokens written (≈ 164 pages) · 18.6M read · $13.55 at 2026-12 prices, 01:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnbqaqYG4bghuu53sw","role":"manager","written":106315,"read":18574417,"usd":13.55270336,"model":"opus","step_model":"opus","at":"2026-12-22T01:06:00Z"} -->

https://claude.ai/code/session_01PNJvEnbqaqYG4bghuu53sw

---
_Generated by [Claude Code](https://claude.ai/code)_
