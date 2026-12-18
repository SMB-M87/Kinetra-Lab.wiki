# feat(dotio): pick a difficulty and play, a fourth LEGENDARY, no balance files

*Pull request [SMB-M87/Kinetra-Lab#984](https://github.com/SMB-M87/Kinetra-Lab/pull/984), merged 2026-12-18 from `feat/941-dotio-difficulties`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What goes | Dotio's balance file entirely: `dotio/presentation/balance_file.h` and `.cpp`, its tests and test data, `kinetra_dotio --scene`, Dotio in `kinetra --scene`, in MY SCENES, SAVE AS FILE and IMPORT, `Options::dotio_file`, `Session::own_scene()` and the `create_session(seed, Balance, own_scene)` overload | The issue: Dotio is pick a difficulty and play, and nothing in it mentions scenes or files. `own_scene` only existed for balance files, so nothing reads it any more |
| What stays | Demo's scene path, the shared envelope (`kinetra_lab/scene_file.h`), `Options::scene_files` | Out of scope; #919 then covers Demo's scenes only |
| An old `dotio.balance` file given to `kinetra --scene` or IMPORT | A file of another format: `/format: is not demo.scene`, exit 2; IMPORT refuses it | No migration path is needed for a feature that never shipped behind a card (it was off since #937); a person gets a clear problem, never a silent start |
| LEGENDARY's values | 24 enemies at once, spawn rate 2.5, crowd load 0.4, spacing 250, movement 1.2, fire interval 0.65, arrow speed 17, prediction 1, pursuit cycles 22, 4 hits | HARD's steps continued: the limit grows by about a third as from MEDIUM to HARD (12 → 18 → 24); rate, crowd load, spacing, movement, fire interval and arrow speed take one more step of the same size; prediction is already a full lead at HARD; pursuit cycles 16 → 22 is HARD's step from MEDIUM (+6), not a doubling, to keep the slowest decision near HARD's |
| How it was tuned | `kinetra_bench`, Release, 12 seeds of 300 s, the walker and the mixed player on all four. Deaths per 10 min, walker: 0 · 16.0 · 32.7 · **54.5**; mixed: 2.0 · 18.2 · 35.8 · **55.3**. Damage to the player per minute: 53 · 295 · 460 · **662**; arrows per enemy-minute: 0.7 · 4.5 · 8.5 · **12.8**. Slowest tick 20 ms (`legendary:mixed`) against 9–15 ms elsewhere | One run, accepted as is: each step is about as large as HARD's over MEDIUM (×1.7 deaths against ×2.0), a clear fourth level and no wall; the scripted players die about every 11 s, a person who dodges lasts much longer. The 20 ms tick is one decision of the pursuit search in a crowd of 24, the same order as HARD's |
| LEGENDARY's still | `capture_stills.sh` at 14 s for this card only (`tools/capture/src/stills.cpp`) | At 20 s on seed 42 the player has just died and starts again where HARD's does: the two stills were the same bytes. At 14 s two enemies close in |
| Experiments | `legendary` in the bench's scenarios; `smoke.json`, `soak.json` and `standard.json` play it; 12 rows appended to `standard.recording.csv` | "Every difficulty" stays true; the recording guards LEGENDARY's games on every platform. The existing 36 rows are unchanged ("Every run equals the recording") |

## What and why

Closes #941

The user: Dotio is a game where you only pick a difficulty and play. After DOTIO's card the launcher now shows EASY, MEDIUM, HARD and LEGENDARY as cards, and a pick starts the game: two picks from the launcher to playing. Dotio's scenes and files are gone from the UI, the executables and the code; LEGENDARY is a fourth preset (`dotio::Difficulty::legendary`, `difficulty_count`), saved as the last difficulty and kept in the record book like the others.

## Release video

- **Title card** Dotio: four difficulties, then play
- **Plain narration** Open Dotio and you get one choice: how hard. The new fourth level, Legendary, sends more and faster enemies that fire sooner. Pick it, and you are in the maze. Film: launcher, DOTIO, rest on LEGENDARY (its overlay plays), click; seed 42.
- **Programmer narration** The difficulty page lists the presets alone; a balance file and its code path are removed. LEGENDARY continues HARD's steps, measured on the bench: about 55 deaths per 10 minutes for the scripted players against 33 on HARD.

## Verification

- `cmake --build --preset dev` on the impact table's targets, `ctest --preset dev-fast` on its regex: 274 of 274 passed; `kinetra_capture*` and `kinetra_verify_impact`: 57 of 57.
- `cmake --build --preset graphics`, `ctest --preset graphics -L graphics` on the regex, with the new smokes `kinetra_smoke:dotio-legendary` and `kinetra_smoke:launcher-dotio-legendary`: 62 of 62; the capture's graphics tests: 4 of 4.
- `kinetra_bench run labs/dotio/experiments/standard.json --events --recorded …` (Release): "Every run equals the recording".
- clang-format 23.1.5 `--dry-run --Werror` on the changed files; `tidy_changed.py --base origin/main`: 15 runs clean.
- `check_math.py`: nothing new; `check_docs.py`: all links resolve; `check_copies.py`: the names it lists (`--scene`, `<file><where>: <message>`, `dotio::validate`) are still Demo's or Dotio's own, released notes left as they were.
- Stills: `capture_stills.sh build-graphics dotio-legendary`; `docs/media/launcher-difficulty.png` by `capture_media.sh build-graphics launcher-difficulty`, now four cards.

## Review notes

- `launcher/tests/data/dotio-balance.json` is the old `swarm.json`, kept only to show that `kinetra --scene` refuses it as a file of another format.
- Tests that used a Dotio balance for MY SCENES, SAVE AS FILE and IMPORT now use a Demo scene, so the scene path keeps its coverage (removed file, failing write, the notice's key back to the page).
- The card line of HARD and LEGENDARY is cut with "…" in the card; HARD's was already.

### For the next worker

- The fourth difficulty touched every array sized 3 by hand: `record.h`, `record.cpp`, `record_file.cpp`, `settings_file.cpp`. They now use `dotio::difficulty_count`; Evo's school (`DotioDifficulty`) keeps its three on purpose.
- A still per card is taken at a lab-wide moment (`framing()`); two configurations can give the same frame, so look at a new still before committing it.
- `standard.recording.csv` holds only the older column set; append rows by projecting a new run's `recording.csv` onto its header.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmULc3Xi1FaFgxj2Dz) · [orchestrator](https://claude.ai/code/session_01PNJvEkofghqkiVNxw8cjFr)

Effort: 63.4k tokens written (≈ 98 pages) · 37.9M read · $10.76 at 2026-12 prices, 07:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmULc3Xi1FaFgxj2Dz","role":"worker","written":63409,"read":37898514,"usd":10.76185112,"at":"2026-12-18T07:15:55Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
