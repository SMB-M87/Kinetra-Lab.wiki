# feat(launcher): show Evo's founders at school while the schools run on a thread

*Pull request [SMB-M87/Kinetra-Lab#808](https://github.com/SMB-M87/Kinetra-Lab/pull/808), merged 2026-12-11 from `claude/636-school-wait`.*

## Problem

Starting an Evo world for a seed the first time sends its founders to school inside the session factory: about 2 s in a Release build and half a minute in a Debug build while the window stands still on the clicked page (#550, folded into #636). The graduates of #574 found only the stored open world, so every other row still waits.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the wait is drawn | A Lab session, `launcher::SchoolWait`, that the factory returns at once; it draws AT SCHOOL until the founders are ready, then hands over to the world's session | The step plan's smallest option: no Kinetra hook (SessionHost already draws a session's frames) |
| Where the schools run | `evo::school::SchoolRun`: the job on a `std::thread`, an atomic count of graduations from the `Graduated` callback | Progress comes free from the existing callback; the founders are a pure function of the seed, so the thread changes nothing |
| What it shows | Title AT SCHOOL with "at most N s" (the build's bound before the first pupil, 5 s Release / 60 s Debug; then the pace so far for those left), who teaches, a bar per pupil, "k of n pupils graduated" | The issue asks to show that they are at school and for how long at most; theme colors and roles only, no animated text |
| Leaving | Escape during the wait asks for the configurations page; the run stops at its next graduation, and the destructor joins, so leaving waits at most for the one pupil at its lessons (a fraction of a second in Release, several seconds in Debug) | Accepted: the alternatives (a stop inside `teach()`, or a detached thread that outlives the launcher's registrations) cost more than one pupil's wait in a Debug build; the full Debug half minute no longer traps anyone |
| Founders kept | The registration's map is now held by `shared_ptr` in the wait too, and filled on the window's thread when the wait hands over | No data shared across threads but the atomics; the map cannot dangle |
| Callers that film or cast | `launcher::schooled()` (finish the wait without drawing it, return the world) and `launcher::shown()` (the world inside a wait); the capture tool's `Stage::start` and `Tour` use them | Captures show the world, never AT SCHOOL frames, so they stay deterministic; casts to `kinetra_lab::Session`/`evo::Session` keep working |
| The wait's bound | Grows (doubles) once the first pupil outlasts it; `graduated()` is clamped to `pupils()` | The wait never promises "at most 1 s" it cannot keep; the bar never overfills |
| `kinetra_evo` | Unchanged: it still schools in `main` before the window opens | Out of this step's scope (the plan names `start_evo`) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Same graduates for the same seed, however threads run | `kinetra_evo:founders at school on threads are the founders of the seed, however the threads run` (two runs at once vs. the direct call, genomes equal) | unit |
| Errors and misuse | `kinetra_evo:a school run gives what its job threw, and its founders once` | unit |
| Leaving early does not hang | `kinetra_evo:a school run that is left stops at its next graduation` | unit |
| Wait draws, title Evo, Escape back to the page, seconds left | `kinetra_graphics:the founders' school wait draws while they learn, and Escape goes back to the page` | graphics |
| `finish()`, `shown()`, `schooled()`, the growing bound | same graphics case | graphics |
| Capture tool films Evo's world, deterministically | `kinetra_capture … evo-preview evo-explain-brain evo-explain-camp study-evo study-evo-debug` twice, PNGs byte-equal; `kinetra_capture_smoke` | graphics (slow) |
| Which rows wait, and the world after the wait is the same | `kinetra_graphics:Evo starts each launcher configuration…` (first start per seed is a `SchoolWait`, rest direct; statuses equal the hand-built worlds) | graphics |

## What and why

Closes #636

Step 2 of the [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/636#issuecomment-7614366508): starting Evo no longer freezes the window while the founders go to school. Also fixes the #805 review nit: `labs/evo/README.md` said `kinetra_evo` closes the window on HABITATS; since #777 it opens Evo's own page.

## Release video

- **Title card** The founders go to school
- **Plain narration** Click MEADOW on a fresh seed (e.g. `kinetra --seed 7`, EVO → PLAY → MEADOW): the window shows AT SCHOOL, a bar fills as Demo's, Dotio's and i4sim's pupils graduate, then the meadow opens with their tribes.
- **Programmer narration** The schools run on a thread (`evo::school::SchoolRun`); the result is a pure function of the seed, so the meadow is the same as before, only the wait is visible now.

## Verification

- `cmake --build --preset dev` (verify_impact targets), `ctest --preset dev-fast -R '(^kinetra_evo)|(^kinetra_launcher:)|(^kinetra_menu:)'`: green (only `kinetra_evo_explain_tests_NOT_BUILT`, a graphics target outside the dev list).
- `cmake --build --preset graphics …`, `ctest --preset graphics -L graphics -R '(kinetra_graphics|kinetra_smoke:launcher)|^kinetra_smoke:(demo|dotio|i4sim|evo)$'`: 26/26.
- Graphics: `kinetra_capture_tests` and `kinetra_capture_smoke` (55/55, smoke 29 s); the Evo scenes `evo-preview`, `evo-explain-brain`, `evo-explain-camp`, `study-evo`, `study-evo-debug` rendered in two processes, `evo-preview`, `study-evo` and `study-evo-debug` byte-equal, `study-evo` shows the meadow with camps at 90 s.
- clang-format on changed files; `tidy_changed.py --base origin/main`: clean.
- `check_math.py`, Kinetra's `check_docs.py`, `check_copies.py`: clean.

## Review notes

- Look at `launcher/src/applications.cpp` `start_evo`: which rows school (grazers once per seed, the hunter once per seed) and the hand-over lambda that fills `kept`.
- `SchoolRun` stops by throwing from the `Graduated` callback; `grazer_founders` catches nothing, so it unwinds out of the job.
- Escape during the wait returns `SessionRequest::configurations`; the destructor joins the thread, so leaving waits at most for the pupil at its lessons.

For the next worker:
- A change to what a launcher registration returns must adapt every caller that casts the session (`git grep -n 'dynamic_cast<.*Session'` over `launcher/`, `tools/capture/`, the labs) and run `kinetra_capture_smoke`, which CI runs only on main.
- Launcher graphics tests cast sessions to `evo::Session`/`kinetra_lab::Session`; Evo's first start per seed is now a `SchoolWait`, so tests and the capture tool take its world with `launcher::schooled()`.
- `kinetra_evo` still schools before its window; the same `SchoolWait` could serve it if a later issue wants that.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn6oLo15qPUFoLF527) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 71.1k tokens written (≈ 109 pages) · 28.0M read · $8.81 at 2026-12 prices, 09:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn6oLo15qPUFoLF527","role":"worker","written":71130,"read":28025891,"usd":8.81,"at":"2026-12-11T09:30:29Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
