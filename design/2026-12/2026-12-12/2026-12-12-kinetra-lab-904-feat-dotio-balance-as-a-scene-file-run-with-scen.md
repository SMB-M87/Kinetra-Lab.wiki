# feat(dotio): balance as a scene file, run with --scene (#502 step 2)

*Pull request [SMB-M87/Kinetra-Lab#904](https://github.com/SMB-M87/Kinetra-Lab/pull/904), merged 2026-12-12 from `feat/502-step-2-dotio-balance-file`.*

## What and why

Part of #502, step 2 of the plan in #901: Dotio's balance as a file a person edits and runs without a build.

- **`dotio.balance`** ([balance_file.h](labs/dotio/include/dotio/presentation/balance_file.h), presentation, T4): the envelope of step 1 with `data` = `base` (`easy`/`medium`/`hard`), `settings` (every `DifficultySettings` value but its name, camelCase) and `tuning` (`wander`, `forces` as a bench variant's, `strength`; `paths` stays a bench switch). `balance_data`/`balance_file` write every field, each float as its shortest decimal (`0.85`, not `0.8500000238418579`); `read_balance` returns the balance and every problem; `check_balance` is the check `user_scenes` takes for step 5. A field left out takes the base preset's value (or the default tuning).
- **Limits (T7):** `dotio::validate`'s ranges, read through `SceneFields`, so every value out of range is a problem with its JSON pointer (`/data/settings/movementMultiplier: 9 is above 4`); `validate` still runs after as a guard against the two drifting apart.
- **The session:** `create_session(seed, const Balance &, bool own_scene, guide)` beside the index overload (which is unchanged), and `Session::own_scene()` for #476 to pass `counts = !own_scene` (O3's advice). `Application(seed, const Balance &)` applies the balance after the world is founded; nothing in `initialize` reads it.
- **`kinetra_dotio --scene FILE`:** reads the file, prints every problem as `<path><where>: <message>` and exits with 2 on any (also for a file that cannot be read); otherwise starts with its balance as the player's own. `--scene` and `--difficulty` exclude each other, since the file names its base. `--scene` also works with `--ticks … --inspect …`, which gives a window-free check of a good file.
- **Step 1's reviewer nits:** `decode_scene` checks that the data is still an object after the migrations (a problem at `/data`); `user_scenes` narrows its `try` to `store.read` and turns a throwing `check` into a problem at `/data`; `#include <optional>`.

## Decisions

As decided in #901 (T1–T7, O1, O5). The open ones, each with one switch point:

- **O2** (numbers only): what a file opens is `balance_of` in `balance_file.cpp`; more fields go there and in `balance_data`.
- **O3** (a person's round does not count): the session only carries `own_scene()`; #476 reads it.
- **O4** (`--scene` and the launcher's list): `--scene` is in `labs/dotio/src/main.cpp` only; the launcher and `kinetra --scene` are step 5's.

## Release video

- **Title card:** Dotio's balance in a file
- **Plain narration:** Open `swarm.json`, set `activeSpawnLimit` to 30 and `enemyHits` to 1, and run `kinetra_dotio --scene swarm.json --seed 42`: the same maze, a swarm of enemies that fall to one bolt. Then type 9 for `movementMultiplier`: the program lists the problem with its place and does not start.
- **Programmer narration:** The file is an envelope every lab shares; Dotio's reader checks each value against the ranges the simulation needs and lists every problem at once, so nothing out of range reaches the world.

## Verification

Block `lab`, on the merge with `origin/main` (e679540):

- `cmake --build --preset dev` of the impact targets and `ctest --preset dev -R …` (the impact regex plus `^kinetra_dotio_balance_file:`): 245 tests, all pass.
- `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|…'`: 28 pass, `kinetra_smoke:dotio-scene` included.
- Exit code by hand: `kinetra_dotio --scene labs/dotio/tests/data/broken.json` prints its three problems and exits 2; a missing file exits 2. (The argument checks match the output; CTest does not check the code.)
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; Clang `-fsyntax-only` on the changed `.cpp`; `tidy_changed.py --base origin/main` clean.
- `check_math.py`, `check_docs.py`, `check_copies.py --base origin/main`: clean.

## Review notes

- New: `kinetra_dotio_balance_file_tests` (impact row added), four `kinetra_dotio_arguments:scene-*` checks and the smoke `kinetra_smoke:dotio-scene`, with files in `labs/dotio/tests/data/`.
- The bench adapter's `parse_variant` stays: its variants are a different shape (paths, search, budget) and `read_balance` would not shrink it.
- The debug menu's reset returns to the base preset, not to the file's values (`Simulation::reset_tuning`); said in the README.
- The CMake change in `labs/dotio/CMakeLists.txt` is one source, one test target and the argument checks beside the existing ones; `presentation.h` is untouched (#883).

### For the next worker

- `create_session(seed, const dotio::Balance &, bool own_scene, guide)` throws `std::invalid_argument` when `validate` rejects the balance; `Session::own_scene()` is the flag. Step 5's list: `user_scenes(store, dotio::scene_lab, dotio::balance_format, dotio::balance_migrations(), dotio::check_balance)`, and `read_balance(text).balance` to start one.
- Field names: `data.base`, `data.settings.{activeSpawnLimit, spawnRateMultiplier, crowdLoadMultiplier, spawnSpacing, movementMultiplier, fireIntervalMultiplier, projectileSpeed, prediction, pursuitCycles, enemyHits}`, `data.tuning.{wander, forces.{wander, attack, pursue, recover, kamikaze}, strength}`.
- Write floats through a shortest-decimal step (`decimal()` in `balance_file.cpp`, `std::to_chars`), or a file shows `0.8500000238418579`; Demo's scene file will meet the same.
- An empty envelope name is `is empty`, an absent one `is missing`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnNxBo1w1j9GXDYQ1B) · [orchestrator](https://claude.ai/code/session_01PNJvEmqMepKwqVwUVtC1xT)

Effort: 41k tokens written (≈ 62 pages) · 12.4M read · $4.28 at 2026-12 prices, 05:02 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnNxBo1w1j9GXDYQ1B","role":"worker","written":40554,"read":12443615,"usd":4.27553012,"at":"2026-12-12T05:02:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
