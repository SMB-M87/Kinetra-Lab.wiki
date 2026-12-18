# feat(dotio): the seed on the end screen, the same maze again (part 1 of #477)

*Pull request [SMB-M87/Kinetra-Lab#1018](https://github.com/SMB-M87/Kinetra-Lab/pull/1018), merged 2026-12-18 from `feat/477-seed-end-screen`.*

## Problem

A Dotio player who wants to play a maze again, or share it, cannot: the end screen (#476) does not say which seed the world grew from, and PLAY AGAIN goes on in the same world from a new spawn point, with every random stream where the last round left it. Part 1 of #477 (decided with the user on 2026-12-18): the seed on the end screen, the same maze again, and a seed typed when starting a run. The killcam and the replay are later parts.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the seed shows and is typed | Mockup A of [the mockups](https://claude.ai/artifact/SUb6KBAnV9dCiwgUoiMh1S), the user's pick (form, 2026-12-18 13:13 UTC): a SEED field on the end screen holding the run's seed, NEW beside it | One place, no extra step at the start of every run, and no Kinetra change: Kinetra's end screen has one action and the launcher's page has no text field. The first run takes the launcher's seed (`--seed`, random otherwise) |
| What PLAY AGAIN does | It now starts a **fresh world** on the field's seed (`Application::restart()`), no longer the same world from a new spawn point | "Same maze" has to mean the same start and the same draws, so the same play gives the same round. A new session on that seed and this restart give the same run (tested) |
| Empty field, NEW | Both start a random seed (`std::random_device`, as the launcher's); NEW starts at once | NEW is one click for a new maze; an empty field is the way a typed entry asks for one |
| Balance of the new run | The balance the session started with; debug tuning is dropped | A fresh world for the seed and difficulty, as the issue asks |
| The world's address | `restart()` builds the new `Simulation` in place (`destroy_at` and `construct_at`), so `simulation()` stays valid; `noexcept` | The application's contract is a world at a stable address: enemies, tests and tools keep a reference to it across frames |
| The viewer's settings across a restart | Debug flags, layers, UPS, speed and pause, and the systems switched off in the SYSTEMS rows stay; the selection, trails and explored map go | They are the viewer's, not the world's: the tester's point that the SYSTEMS rows came back on |
| A wrong entry | Refused on the card: the line under the field reads `Not a seed: a whole number from 0 to 4294967295.` until the next edit; nothing starts | The player sees why; letters, signs, spaces inside and more than ten digits are all refused by one rule (`parse_seed_entry()`) |
| How the field gets its press | The seed's row is covered while the pointer is on it, so `ui::end_screen()` leaves that press to the field and NEW, drawn after the card; elsewhere the guide's `?` is covered as before | `Frame::cover()` holds one rectangle; the pointer is in at most one of the two |
| The field's look | Drawn over the value of the card's SEED figure once the card has faded in, ten digits wide, NEW right after it | Before the fade ends the card's own figure shows the seed, so nothing pops in at full opacity over a fading card |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The same seed and difficulty give the same maze twice | `a world restarted on a seed runs as a new world of that seed and difficulty (#477)`: another seed played and ended, restarted on 42, hashes like a new world of 42 for 20 s of scripted play, at MEDIUM and at HARD from EASY | unit (`kinetra_dotio`) |
| The seed on the card is the run's, also after the same maze again | `Dotio's end screen shows the run's seed, and PLAY AGAIN plays that maze from its start (#477)`: seed 42 shown, Space, the run matches a new session on 42 for 90 frames, the next card shows 42 | graphics |
| A typed seed plays and shows | `a seed typed on Dotio's end screen plays that maze and shows on the next card (#477)`: 1234 typed, Enter, the start is a new session's on 1234; M typed opens no map | graphics |
| A wrong entry is refused, nothing crashes | `an entry on Dotio's end screen that is no seed is refused on the card and starts nothing (#477)`: `12a`, `4294967296`, eleven nines; Enter and a click start nothing; an edit takes the refusal back | graphics |
| NEW and an empty field | `NEW and an empty seed field ...`, `NEW on Dotio's end screen waits for the lock ...` | graphics |
| What reads as a seed; the card's seed figure | `a typed seed reads as that seed, empty as random, anything else is refused (#477)`, `Dotio's card shows the world's seed with its tip, and a refusal in its place (#477)` | unit (`kinetra_dotio_end_screen`) |
| The browser build | CI's `web` job builds it; the field reads SDL's text input, which the window starts on every platform. On a phone no keyboard opens, so there the field shows the seed and NEW works | CI |

## What and why

Part of #477

Dotio's end screen now shows the seed of the maze under the health graph, in a field with NEW beside it. Left as it is, PLAY AGAIN plays the same maze again from its start; a typed seed plays that maze; an empty field or NEW plays a random one. A wrong entry is refused on the card. PLAY AGAIN therefore now starts a fresh world, where it used to go on in the same world from a new spawn point.

## Release video

- **Title card** Same maze again
- **Plain narration** At the end of a round Dotio shows the seed of its maze. Play again and you start the same maze from the same spot; type a friend's seed to play theirs. Film: `kinetra --variant dotio --seed 3141592653`, die once, show the card with the seed, press Space, then type 42 into the field and press Enter.
- **Programmer narration** The world is a pure function of its seed: `Application::restart()` rebuilds the simulation in place, so the same seed and the same input give the same round, and the end screen's text field picks the seed of the next run.

## Verification

Lab block, on f5e16db:

- `cmake --build --preset dev --target <the 11 impact targets>`, `ctest --preset dev-fast -R <impact regex>`: 217 of 217 passed.
- `cmake --build --preset graphics --target kinetra_dotio_presentation_tests kinetra_dotio kinetra_runtime_tests`, `ctest --preset graphics -L graphics -R <impact regex>`: 56 of 56 passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. `cmake --preset tidy`, `tools/tidy/tidy_changed.py --base origin/main`: 7 runs clean. Strict Clang `-fsyntax-only` on each changed `.cpp`: clean.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`: all links resolve. `check_copies.py --base origin/main`: nothing.
- After the tester's round (8edba87, 1e52f3e) and the fix of its point (8d78aba), on b9a582c: `kinetra_dotio` and `kinetra_dotio_end_screen` 138 of 138, `kinetra_dotio_graphics` 53 of 53, `tidy_changed.py` 8 runs clean, `check_test_input.py` and clang-format clean.
- Looked at: `kinetra_capture <dir> dotio-end-screen-clip`, its last frame shows the SEED field (42) and NEW under the health graph, the tip under them.

## Review notes

- `PLAY AGAIN` now calls `start_run()` instead of `Simulation::continue_round()`; `continue_round()` stays in the simulation for its own callers. The #476 test that expected `reset_count() == resets + 1` after the continue now expects zero, with a comment.
- A tool that held a reference to an enemy or the player across PLAY AGAIN loses it (the world is rebuilt); one that holds `simulation()` keeps it.

### For the next worker

- `make_cards.py` writes each card field on one line, and CI's clang-format checks `cards.h`: keep a card's line under about 90 characters, or it fails twice (stale, then unformatted).
- `check_test_input.py` refuses a `kinetra::Input` made in a test, also an empty one for a `ui::Frame`: take it from `SyntheticInput::next_frame()`.

- `Frame::cover()` keeps one rectangle: to put your own widget on the end screen, cover it only while the pointer is on it, as `end_screen_frame()` does, and keep the guide's `?` covered otherwise.
- render()'s UI frame repeats advance()'s keys and typed text (`Guide::shown_input()`): draw a text field there from a copy of its state, or it types twice.
- A click at the window's top left lands on the guide's `?` and turns explain mode on; tests that click "anywhere" pick a point away from it.
- The killcam and the replay can start their run from `DotioSession::start_run(seed)`; `keep_record()` stays the one place a round's end reaches the record.

Sessions: [worker](https://claude.ai/code/session_01PNJvEputqE5Ea48nzVFr2o) · [tester](https://claude.ai/code/session_01PNJvEnbbDCuKAERUCBFUs5) · [orchestrator](https://claude.ai/code/session_01PNJvEoXuUP22qM9xfSfuf6)

Effort: 105.7k tokens written (≈ 163 pages) · 60.0M read · $16.33 at 2026-12 prices, 14:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEputqE5Ea48nzVFr2o","role":"worker","written":105744,"read":60047573,"usd":16.32888724,"model":"opus","at":"2026-12-18T14:35:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
