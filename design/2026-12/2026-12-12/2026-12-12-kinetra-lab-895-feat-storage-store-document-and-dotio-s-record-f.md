# feat(storage): Store, Document and Dotio's record file (#475 step 1)

*Pull request [SMB-M87/Kinetra-Lab#895](https://github.com/SMB-M87/Kinetra-Lab/pull/895), merged 2026-12-12 from `feat/475-step-1-store`.*

## What and why

Part of #475: step 1 of the plan in #894, "Store, Document, and Dotio's record file". The storage layer (T1 to T4) and Dotio's record (T9), with O1 and O2 as decided; nothing is wired into a session or the launcher yet (step 2 gives a run its store, #476 step 3 shows the record).

- **`kinetra_lab_storage`** (new static library, `labs/shared/include/kinetra_lab/storage.h`, `labs/shared/src/storage.cpp`), linking `kinetra_lab` and nlohmann JSON publicly:
  - `Store`: named entries of text, `read` / `write` / `remove` / `entries()` (with sizes, sorted). Every name is checked first (`valid_entry_name`: relative, segments of `[a-z0-9._-]`, no empty, `.` or `..` segment, not ending in `.tmp`); a bad name throws `std::invalid_argument` before anything is touched. The public calls check, the private virtuals implement, so step 3's `WebStore` gets the check for free.
  - `MemoryStore`; `FolderStore(root)`, which writes `<name>.tmp`, flushes and renames over `<name>` (falls back to remove-then-rename where a platform's rename does not replace), and never reads or lists a `.tmp`.
  - `Document(format, migrations)`: `{"format", "version", "data"}`, current version = migrations + 1. `read(store, name, fallback)` returns the data and a `Document::Read` status: `fresh`, `read`, `migrated` (written back in the current version only at the next `write`), `newer` (fallback; the entry is kept), `unreadable` (not JSON, no header or data, another format, version below 1, or a failing migration: renamed to `<name>.unreadable`, replacing an earlier one). `write` refuses (returns false) over an entry of the same format in a newer version, so a newer build's file is never overwritten. `Document::set_aside` is public for a caller whose data does not decode.
  - `iso_date(time_point)`: the UTC day as `YYYY-MM-DD`, for dating a record.
- **Dotio's record**: `dotio/record.h` + `src/record.cpp` in `kinetra_dotio_logic` (no JSON, no storage): `RoundNumbers` (difficulty, seconds survived, kills, highest bolt speed), `Record`, `RecordBook` with `best(difficulty)`, `set` and `offer(round, counts, date)`. `dotio/presentation/record_file.h` + `src/presentation/record_file.cpp` in `kinetra_dotio_presentation`: entry `dotio/record.json`, format `dotio.record` version 1, `load_records` / `save_records`, and `record_data` / `record_book` for the JSON mapping.
- **Docs:** `docs/architecture.md` (the target, its graph edge and who may link it), the Lab boundaries table and a rule in `.agents/README.md`, `labs/dotio/README.md` (structure, "The record", two invariants), `labs/dotio/tests/README.md`, and two rows in `tools/verify/impact.md`.

## Decisions

Small choices inside the plan's T1 to T9:

| Decision | Choice | Why |
| --- | --- | --- |
| The record's date | `offer` takes the day as a parameter; the presentation passes `kinetra_lab::iso_date(system_clock::now())` | Logic has no clock and stays deterministic |
| `.tmp` names | Refused as entry names | A user entry `x.tmp` would collide with `x`'s write in progress |
| Record data that does not decode | `load_records` sets it aside (`Document::set_aside`) and returns `unreadable` with an empty book | Same rule as T3 for the header: keep the evidence, never crash, and the next save does not destroy it |
| Record test targets | The rule in `kinetra_dotio_record_tests` (`record_tests.cpp`, on `kinetra_dotio_logic`, headless); the file in `kinetra_dotio_record_file_tests` (`record_file_tests.cpp`, on the presentation, built with the runtime) | Logic builds and tests with the runtime off, so the headless and asan presets run the rule (review point 3) |
| A failed write | `FolderStore::save` removes only its `.tmp` and throws; no remove-then-rename fallback | `std::filesystem::rename` replaces an existing file on every target here; a fallback could lose both copies (review point 1) |
| A stat error on read | Throws `std::runtime_error`, unless the entry or its folder is missing | Reading it as no entry would let the next write overwrite a real record (review point 2) |
| An equal round | Keeps the old record and its date | "Beats" means strictly better: longer, or equal time with more kills |

## Verification

Level `lab`, on `66de6d9` (after merging `origin/main` with #888, and the review fixes):

- `cmake --build --preset dev` of the targets `verify_impact.py` names; `ctest --preset dev-fast` over its regex: 248/248 passed (the storage, record and record-file suites among them; the self-linked file case of the read errors runs here).
- clang-format `--dry-run --Werror` on the new files (formatted with `-i`); Clang `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on each new `.cpp`: clean; `tidy_changed.py --base origin/main`: 6 runs clean.
- `check_math.py --base origin/main`: nothing new; `check_docs.py`: all links resolve; `check_copies.py --base origin/main`: clean; `tools/verify/tests`: OK.
- Not run: the `graphics` preset; nothing drawn or session behaviour changes (presentation only gains `record_file.cpp`).

## Review notes

- The Test plan rows of step 1 map to: `storage_tests.cpp` (names, every store, the folder's `.tmp`, a failed write, read errors, round-trip, older, newer incl. a version past int64, unreadable incl. a failing migration and a write without a read, date), `record_tests.cpp` (replace per difficulty, tie on kills, `counts = false`, impossible numbers) and `record_file_tests.cpp` (file round-trip, fields of the wrong kind, undecodable and newer files).
- `Store` is non-copyable; step 2 holds it as `std::shared_ptr<Store>` (T7).
- Review round 1 (all four should-fix points, and the nits on field kinds, a huge version, `write` without `read`, `skip_permission_denied` and unique temporary folders) in `66de6d9`. Not taken: a per-process `.tmp` suffix; two programs writing one entry at once is now stated in `FolderStore`'s contract (last rename wins), and a per-process name would leave stray `.tmp` files after a crash that nothing cleans.

### For the next worker

- **The `Store` interface:** subclass and override the private `load` / `save` / `erase` / `list`; the base's public `read` / `write` / `remove` already check the name (`valid_entry_name`). Throw `std::runtime_error` on an I/O failure.
- **A format's migrations:** `Document("fmt", {v1_to_v2, v2_to_v3})` is version 3; a migration takes and returns the `data` JSON and may throw (the entry is then set aside).
- **Statuses:** `Document::Read::{fresh, read, migrated, newer, unreadable}`; after `newer`, `write` returns false and leaves the entry, so a caller need not track it.
- Merging `origin/main` after #888 conflicted only in `labs/dotio/README.md` (its "Sound" section next to "The record").
- Review round 2's open nit, for step 2 or 3: `FolderStore`'s `///` says two writers at once mean "the last rename wins"; in fact both write the one `.tmp`, so the entry may hold bytes of both, which a `Document` read then sets aside. Reword it when touching `storage.h`.
- #883 (open) also touches `labs/dotio/CMakeLists.txt`; whichever merges second merges `origin/main` in.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo1CX4BhR4cTgfpaMB) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 73.0k tokens written (≈ 112 pages), this post +33.1k · 13.2M read · $5.97 at 2026-12 prices, 03:08 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo1CX4BhR4cTgfpaMB","role":"worker","written":72994,"read":13235096,"usd":5.96881542,"at":"2026-12-12T03:08:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
