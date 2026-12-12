# feat(lab-storage): the shared scene envelope and strict fields (#502 step 1)

*Pull request [SMB-M87/Kinetra-Lab#902](https://github.com/SMB-M87/Kinetra-Lab/pull/902), merged 2026-12-12 from `feat/502-step-1-scene-envelope`.*

## Decisions

Step 1 of the plan in #901 (T1 to T3, T5). Choices made within the plan's step:

| Decision | Choice | Why |
| --- | --- | --- |
| A reader per value | `SceneValue` reads one value (`number`, `integer`, `boolean`, `text`, `choice`, `vec2`, `object`, `array`); `SceneFields` is the object reader whose named calls delegate to it, plus `field`, `has` and `finish` | An array's elements are points, numbers or objects (Demo's stops and agents): one reader serves fields and elements alike |
| Escape hatches | `SceneValue::raw()` and `SceneValue::problem()` are public | A lab's check that no reader covers (a wall inside the field, stops per script) still reports at the right pointer |
| The lab's check in the list | `user_scenes(store, lab, format, migrations = {}, check = {})` | The launcher (step 5) needs every problem of a file, not only the envelope's; without migrations a lab with a version 2 would read its own files as newer |
| A newer file | Reported `newer` with its name and summary, no data; its unknown top-level fields are not reported | A newer build may add envelope fields; the list can still show its name |
| Whole numbers | `3.0` reads as the integer 3; `2.5` is a problem | A person who writes `3.0` means 3 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The envelope | Valid file; another format; newer (left as it is, `newer`); older (migrated); failed migration; broken JSON with line and column; JSON that is no object; no format, version, data; none writes to the store | Unit, `kinetra_lab_scene_file_tests` |
| Every problem listed | A file with five wrong fields lists all five with their pointers; an unknown name is a problem; missing optional fields take their defaults; pointer escaping `~0`/`~1` | Unit |
| A person's scenes listed | `user_scenes(store, "demo", …)` lists `demo/scenes/*.json` by name with problems, with and without a lab check; other labs', `.unreadable`, nested and non-JSON entries are not listed | Unit |
| Slug and entry | `Big Maze #2` → `big-maze-2`, trimming, 40 characters, empty → `scene`; invalid lab names throw | Unit |

## What and why

Part of #502

The shared scene envelope and strict field readers (`labs/shared/include/kinetra_lab/scene_file.h`, `labs/shared/src/scene_file.cpp`, in `kinetra_lab_storage`): every lab's scene file is `{"format", "version", "name", "summary", "data"}`; `decode_scene` reads it purely, so a broken or newer file stays where the person keeps it; `SceneFields` reads a lab's data strictly and collects every problem with its JSON pointer; `encode_scene` writes one text per value; `scene_entry` and `user_scenes` name and list a person's scenes in the run's store. Nothing reads a scene yet: Dotio (step 2) and Demo (step 4) are the first users.

Docs: the [scene files](labs/README.md#scene-files) section with its diagram, the shared table, `docs/architecture.md`, and the impact row of the new test target.

## Verification

- `python3 tools/verify/verify_impact.py` targets built and run: `ctest --preset dev-fast` 134/134 passed (`kinetra_lab_scene_file` 16 cases).
- Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the new `.cpp` files: clean.
- clang-format `--dry-run --Werror` on the new files: clean. `tools/tidy/tidy_changed.py --base origin/main`: clean.
- `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- Graphics not run: no behaviour or drawing changes.

## Review notes

- `std::trunc` and `std::fmod` trip `check_math.py` (raster, wrap); the whole-number test casts to `int64` below 2^53 instead.
- nlohmann throws `out_of_range.406` (not `parse_error`) for `1e400`: `decode_scene` catches `nlohmann::json::exception`, so the parser never yields a non-finite number; `number` still rejects one that a migration makes.

### For the next worker

- Read a lab's data with `SceneFields fields(&decoded.data, "/data", decoded.problems)`, ask each field with its range and fallback, then `fields.finish()`; nested: `fields.object("x")` (call `finish()` on it too), arrays: `fields.array("agents", fewest, most)` gives `SceneValue`s at `/data/agents/<i>`.
- A problem's `where` is the object's pointer + `/` + the escaped name; `SceneValue::problem` adds one at a value for checks no reader covers.
- `decode_scene` never writes and never returns `fresh`; a scene plays only when `problems` is empty after the lab's reader ran.
- The slug: `a-z0-9`, other runs one `-`, trimmed, at most 40 characters, `scene` when empty; `scene_entry` throws for a lab that is not one valid segment.
- `user_scenes` takes the lab's migrations and an optional `check(data, problems)`; pass both from the lab so the launcher lists every problem.
- #900 changes `Store::write` to return bool; these tests ignore its result, so a `[[nodiscard]]` there would need `(void)` in `scene_file_tests.cpp`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnDiopD3XyLEJa8owk) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 76.7k tokens written (≈ 118 pages) · 12.5M read · $5.92 at 2026-12 prices, 04:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnDiopD3XyLEJa8owk","role":"worker","written":76727,"read":12484986,"usd":5.92352358,"at":"2026-12-12T04:49:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
