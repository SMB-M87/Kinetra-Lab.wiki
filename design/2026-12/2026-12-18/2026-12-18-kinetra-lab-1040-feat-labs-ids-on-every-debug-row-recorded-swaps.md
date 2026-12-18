# feat(labs): ids on every debug row, recorded swaps and the run log in windowed sessions (#424, step 3b)

*Pull request [SMB-M87/Kinetra-Lab#1040](https://github.com/SMB-M87/Kinetra-Lab/pull/1040), merged 2026-12-18 from `feat/424-entry-ids-lab`.*

## What and why

Closes SMB-M87/Kinetra#424

Lab's part of step 3 of the plan in SMB-M87/Kinetra#422: every row of the four labs' debug menus has a stable id, the SYSTEMS helpers are Kinetra's (SMB-M87/Kinetra#464), and every change made through a debug menu in a window is a `debug.swap` record at the tick it takes effect before. Also left by step 1 (#1010): the windowed sessions now set the run log's tick and write their events, as the headless runs do.

- `kinetra_lab::name_rows(rows, lab)` gives every row without an id one from its place: `<lab>.sections.<heading>`, `<lab>.commands.<label>` below the sections, `<lab>.<section>.<label>`, and a deeper row (a list's value, a layer's part) its parent's id plus its label. The four builders (`demo::debug_menu`, `dotio::debug_menu`, `i4sim::ControllerMenu::entries`, `evo::Application::debug_entries`) call it last; SYSTEMS rows get `<lab>.systems.<name>` from `kinetra::add_system_rows`.
- `kinetra_lab::SystemSwitch`, `add_system_rows`, `systems_off`, `enable_systems`, `systems_off_line`, `systems_section` and `SwitchablePipeline` are gone from `labs/shared/include/kinetra_lab/debug.h`; the three tables and every caller use the `kinetra::` ones. Their two tests in `shared_tests.cpp` are dropped (the engine has them).
- `kinetra_lab::Session` takes the run's log (`attach_log`), sets its time once per frame before the frame's input acts (`log_time`: ticks the session has run, and its frame count) and wraps the rows a click acts on with `kinetra::log_swaps` (`logged`). So RESET PARAMETERS, a layer, a list's pick and a system switched off each write a swap record.
- The launcher attaches the log to every lab session it starts and to the first session of a lab started alone (`launcher::attach_log`).
- Events in a window: i4sim writes `i4sim.events` after each frame, recording them only while that category is on; Evo writes `evo.world` `rift opened`.
- Commit `fa81fb97` moves `external/Kinetra` to af8767b (the same pointer as #1036).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the ids come from | Derived from the row's place and label by one pass (`name_rows`), an id set before stays | Every row of four labs gets one without a hand-kept list per row; Kinetra's decision already derives names from labels (`debug_id_part`) |
| Ids of a section heading and of rows outside sections | `<lab>.sections.<heading>`, `<lab>.commands.<label>`, `<lab>.menu.<label>` above every section (Evo's run rows) | Three parts are required, and a heading must not share an id with a row of its own section |
| Uniqueness test | `kinetra_lab::testing::menu_ids()` opens every section and list and clicks every check and choice once (never a button), then requires every id valid, no id twice in one menu, and no id on two labels across menus; one case per lab | The rows a setting shows (a layer's parts, a model's tuning) appear only after a click; buttons such as RESTART would change the run under the walk |
| The log's time in a window | Set once per frame, before the frame's input: the ticks the session has run (Demo and Dotio count them, i4sim and Evo read their simulation's), and the session's frame | A menu click applies before the frame's ticks, so its record carries the tick it takes effect before; the application's tick loop stays as it is. An i4sim event carries its own tick, and `log_events` sets the time to the last tick before writing |
| How the session gets the log | `kinetra_lab::Session::attach_log`, called by the launcher through `dynamic_cast` before MY DATA wraps the session | No lab factory changes its signature; the launcher already used `dynamic_cast` on stores |
| Difficulty | No row: a new difficulty starts a session, which `dotio.session` `started` already names | Dotio's difficulty is the launcher's configuration page, not a debug row |

## Verification

- `cmake --build --preset dev` for the impact targets; `ctest --preset dev-fast` over `kinetra_lab:`, `kinetra_menu:`, `kinetra_demo:`, `kinetra_dotio:`, `kinetra_evo:`, `kinetra_i4sim`, `kinetra_i4sim_controller`, `kinetra_i4sim_explain:`, `kinetra_dotio_explain:`: all pass on the head, with main (#1038) merged in.
- `ctest --preset graphics` over the four labs' graphics tests, smoke runs and the launcher before the merge of main: the only failures were the UI-sound cases #1038 changed.
- clang-format 23 `--dry-run --Werror` on the changed files; `tidy_changed.py`: 30 runs clean; `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- CI green on 3deeb15d.

## Review notes

- Tester (ff01dfa2): three tests; two findings fixed in 506a401d (Evo's schooled worlds now get the log through `SchoolWait::attach_log`; i4sim's window writes each event at its own tick). The disputed launcher case expects frame 3 for Evo, because `SchoolWait::finish()` runs the world's first frame (reviewer's judgement, 3deeb15d).
- i4sim's window clears the simulation's event log after writing it (`Simulation::clear_events`), so a long run keeps none in memory.
- The two reviewer nits from #1029 are **not taken**: this pull request touches neither `CMakeLists.txt` (the `kinetra_lab_smoke_log` comment order) nor `labs/evo/tests/observatory_tests.cpp` (Evo's seed set late).
- A row's id is only as stable as its label. No row's label changes with its state today; a row that gets one must set its own `id`.
- Demo and Dotio's log tick counts the session's ticks across a RESTART; i4sim and Evo's is their simulation's (`labs/README.md`, run log).

### For the next worker

- Ids: `<lab>.<section>.<name>` by `kinetra_lab::name_rows()`; headings `<lab>.sections.<x>`, RESET PARAMETERS `<lab>.commands.reset_parameters`, a list's value `<lab>.<section>.<list>.<value>`. `kinetra::find_debug_entry(rows, id)` over a builder's rows finds one.
- A program steering a lab (step 4) can take a session's rows from the builders above; a windowed session writes swaps only for rows passed through `Session::logged()`, so a channel that clicks rows should click those.
- `kinetra_lab::testing::menu_ids()` walks every section and list; reuse it for any check over all rows.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm1seCSYZGBdRdmihX) · [tester](https://claude.ai/code/session_01PNJvEpt7vhVoPUiwuUUE5z) · [manager](https://claude.ai/code/session_01PNJvEmy8DnLUr5PGMLsquy)

Effort: 77.9k tokens written (≈ 120 pages) · 44.9M read · $12.40 at 2026-12 prices, 17:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm1seCSYZGBdRdmihX","role":"worker","written":77877,"read":44946705,"usd":12.39834632,"model":"opus","at":"2026-12-18T17:00:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
