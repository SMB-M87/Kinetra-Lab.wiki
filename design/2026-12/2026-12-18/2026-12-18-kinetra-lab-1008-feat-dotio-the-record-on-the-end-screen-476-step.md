# feat(dotio): the record on the end screen (#476 step 3)

*Pull request [SMB-M87/Kinetra-Lab#1008](https://github.com/SMB-M87/Kinetra-Lab/pull/1008), merged 2026-12-18 from `feat/476-step-3-record`.*

## What and why

Part of #476: step 3 of the plan in #976, the record. A round now meets the record of its difficulty on the end screen.

- **Where the round finishes.** `DotioSession::keep_record()` runs once per round, when the card is built in `follow_round_end()`. It reads the record as it was and offers the round with `RecordBook::offer(numbers, counts, iso_date(now))`. When the book changed, it saves it with `save_records(store, book)`. The session reads the book from the run's store when it starts. This is the one place a round's end reaches the record, so #477 can save the round's replay here.
- **What counts (D6).** `dotio::counts(end, time)` is `RoundEnd::counts()` (INVULNERABLE, the balance preset) combined with the session's `RoundTime`: no slower speed and no single step. A round that does not count leaves the book alone, and the card gives the reasons, as step 2b already did.
- **The card.** `end_screen_of(end, time, RecordShown)` compares each figure except the difficulty with the record as it was: `39 s short of 4:21` (worse), `ties 4:21` at the same whole second, `+11 s` (better), `record 61`, `record 9.5`. A new record gets the `NEW RECORD` badge. When a changed book cannot be saved (no room, a newer build's book, a store that throws), the card shows `The new record could not be saved.` and the round ends normally.
- **Per difficulty (D7).** The comparison uses only the round's own difficulty's record.
- **Whose book.** A capture's or the tour's memory, which reads no saved settings, gets its own store in memory. Its rounds never touch a person's record. Its first round shows NEW RECORD.
- **Docs.** The Dotio README's "The end screen" and "The record" sections, and the explain card `dotio.hud.end_screen` (with `cards.h` regenerated).

## Release video

- **Title card** NEW RECORD on Dotio's end screen.
- **Plain narration** Survive longer than ever on a difficulty and the end screen says so. Every number is compared with your best, and the best is still there after a restart, in the browser too.
- **Programmer narration** The session offers each round once to a per-difficulty `RecordBook` in the run's store. Cheats, debug tuning and slow time keep a round out. Film `dotio-end-screen-clip` (D9): a capture's book starts empty, so its round shows the badge.

## Verification

Block `lab`, run on 6707f2b:

- `cmake --build --preset dev` for the impact targets plus `kinetra_dotio_record_file_tests` and `kinetra_dotio_record_tests`, then `ctest --preset dev-fast -R '^kinetra_dotio_'`: every built test passes. The `kinetra_dotio` program's tests outside the impact were not built.
- Graphics preset: `kinetra_dotio_presentation_tests kinetra_dotio kinetra_runtime_tests kinetra_sessions`, then `ctest --preset graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)|…'`: 46/46 pass.
- clang-format 23.1.5 `--dry-run --Werror`: clean. `tidy_changed.py --base origin/main`: 6 runs clean. `check_math.py`, `check_docs.py`, `check_copies.py`: clean.
- **T11** `end_screen_tests.cpp`: the comparisons, the badge, the failed-save note, and `counts()`. `presentation_tests.cpp`: "a Dotio round that beats the record is saved, shown after a restart, per difficulty". It runs over a MemoryStore and a FolderStore and covers:
  - the first round is NEW RECORD and saved;
  - a new session on the same store compares a shorter round with the saved record;
  - an INVULNERABLE round shows the note and leaves the book alone;
  - a capture's memory leaves the book alone;
  - EASY gets its own record.
- **T12** `web_scenes_check.cpp` gets the steps `record` and `best`, which `tools/web/web_store.mjs` runs after the scenes check. `best` is a new page load. The native syntax check passes; the browser run is CI's "Browser storage check".
- **Phone width.** Rendered `dotio-end-screen-clip` at 390×844 (a temporary local change, not committed): NEW RECORD sits next to ROUND OVER without overlap, so Kinetra's nit (the title is not clipped under a badge) does not show at this width.

## Review notes

- `keep_record()` dates a record with `system_clock::now()`. Tests check only the date's shape.
- The time comparison works in whole seconds, as the value shows. A new record with the same whole second (more kills) therefore reads `ties m:ss` next to the badge.

### For the next worker

- **#477:** offer and save live only in `DotioSession::keep_record()` (session.cpp). Save the replay there when `shown.new_record`.
- The browser half of T12 runs only in CI (no emsdk here). Its lines start with `scenes check:`.
- To see the card at a phone's width, change the `dotio-end-screen-clip` size in `tools/capture/src/scenes/scenes.cpp` to 390, 844, build `kinetra_capture` (graphics preset) and run `kinetra_capture <dir> dotio-end-screen-clip`. Revert the change afterwards.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn55ucSU1jQvicyUHt) · [manager](https://claude.ai/code/session_01PNJvEn7gRvZdbmDPNQoUMQ)

Effort: 36.7k tokens written (≈ 57 pages) · 13.1M read · $4.29 at 2026-12 prices, 12:17 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn55ucSU1jQvicyUHt","role":"worker","written":36729,"read":13065801,"usd":4.29479722,"at":"2026-12-18T12:17:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
