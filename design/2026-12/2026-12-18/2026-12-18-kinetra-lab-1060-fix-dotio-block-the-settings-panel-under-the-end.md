# fix(dotio): block the settings panel under the end screen, add LAUNCHER

*Pull request [SMB-M87/Kinetra-Lab#1060](https://github.com/SMB-M87/Kinetra-Lab/pull/1060), merged 2026-12-18 from `fix/1056-dotio-end-screen-modal`.*

## Problem

While Dotio's end-of-game card showed, the settings panel still took the frame's input first: Ctrl or the SETTINGS button opened it over the card, and its rows (DIFFICULTY, EXIT) left the run from behind the card. The card itself had no way back to anything known: only PLAY AGAIN and NEW.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What blocks | While the card shows, the settings panel **and** the debug menu get only the pointer's place (`session.cpp`, `advance()`) | Both sit under the backdrop and both can change or leave the frozen run; one gate in Dotio's session, no change in `labs/shared` or the engine |
| The card's ways on | PLAY AGAIN (the card's action), NEW (as before), and a new **LAUNCHER** button | The user asked for "something known" from the death screen; the launcher's front page is where every application is chosen, so it is the one place everybody knows |
| Settings from the card | **Not** reachable from the card | Its rows act on a frozen run, and its ways out (DIFFICULTY, EXIT) are what the user wanted blocked; LAUNCHER covers leaving, PLAY AGAIN brings the panel back. One more button would also crowd the phone layout |
| Where LAUNCHER stands | In the action's row, left of PLAY AGAIN, inside the card's padding, as high as the action (`dotio::launcher_layout()`) | Same row as the other way on, reachable by thumb; no engine change: an existing `ui::button` drawn over the card, as the seed field and NEW already are. `ui::end_screen` stays one action, so no Kinetra pull request and no pointer move |
| Keyboard | **Escape** takes LAUNCHER, when the seed field is not being edited (there Escape ends the edit, as before) | Lab sessions never close the window on Escape (`close_on_escape()` false), so Escape is free on this screen, and it is the key people try first to get out of an overlay. The card's explain card names it |
| Lock | LAUNCHER and Escape act only after `end_lock_seconds`, as PLAY AGAIN | A player who dies while pressing keys does not leave unseen |
| Request | LAUNCHER sets `SessionRequest::menu` (the front page), not `configurations` (Dotio's difficulty page) | "Back to the launcher" as the issue says; the difficulty page is one tap away from there |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Ctrl and the debug chord open nothing under the card; the lock runs on | `presentation_tests`: "the settings panel stays closed under Dotio's end screen…" | graphics |
| LAUNCHER by click, by tap and by Escape: nothing during the lock, the menu after it, and no PLAY AGAIN with it | `presentation_tests`: "LAUNCHER on Dotio's end screen leaves by click, tap or Escape…" | graphics |
| Escape while typing a seed ends the edit, the next Escape leaves | `presentation_tests`: "Escape while the seed is being typed…" | graphics |
| LAUNCHER fits in the card, left of PLAY AGAIN, label wide, on desktop, phones upright and sideways, 320×568, 4K | `end_screen_tests`: "LAUNCHER stands left of PLAY AGAIN…" | dev |
| A click or tap on the dimmed SETTINGS button neither opens nor plays again | `presentation_tests`: "a click or tap on the dimmed SETTINGS button…" | graphics |
| The tester's cases (c57ef63): EXIT/DIFFICULTY probes, held keys, second card, fullest card on small windows | `presentation_tests`, `end_screen_tests` | graphics, dev |
| The old test that opened the panel over the card | Rewritten to the new rule; the `?` part kept | graphics |

## What and why

Closes #1056

The user's play test: the settings panel could still be used behind Dotio's end card to go back to the launcher; that should be blocked, but then the death screen needs its own way back to something known. Now the panel and the debug menu are inert while the card shows, and the card has LAUNCHER (also Escape) beside PLAY AGAIN. Docs: Dotio's README (key table, *The way out* in the end screen section), the end screen's explain card, and the shared `kinetra_lab/session.h` comment on how Lab applications leave.

## Release video

- **Title card** Dotio: the end card has its own way out
- **Plain narration** Die in Dotio (seed 42, Medium), wait for the card, press Ctrl: nothing opens. Tap LAUNCHER: back on the launcher's front page. On a phone, the button sits beside PLAY AGAIN.
- **Programmer narration** While `end_screen_` is set the session feeds the settings overlay an input with only the pointer's place; LAUNCHER is a `ui::button` over the card, covered before `ui::end_screen()` so the card's click-anywhere does not take it, and `request()` returns `SessionRequest::menu`.

## Verification

Risk level: Full (`tools/verify/verify_impact.py`: rows of more than one area, from `labs/shared/include/kinetra_lab/session.h`)

- `cmake --build --preset dev` and `ctest --preset dev` on the impact rows: 314 tests passed.
- `cmake --build --preset graphics --target kinetra_dotio_presentation_tests kinetra_dotio`; `ctest --preset graphics -L graphics -R '(kinetra_dotio_graphics|kinetra_smoke:dotio)'`: 58 passed.
- clang-format `--dry-run --Werror` clean; `tools/tidy/tidy_changed.py --base origin/main`: 6 runs clean.
- `check_math.py --base origin/main`: nothing new. `check_docs.py`, `check_copies.py`: clean. `make_cards.py` regenerated `labs/dotio/src/cards.h`.
- Not tried on a real phone or the web build here: the user will; the layout test covers the phone sizes.

## Review notes

- The engine's `ui::end_screen` was left as it is: one action. LAUNCHER is drawn by Dotio after the card, so the frame's `cover()` is set to its rectangle when the pointer is on it (as for the seed row).
- The SETTINGS toolbar still draws under the backdrop, dimmed; after the tester's UX note a press that starts on it is inert (it no longer plays again). Its test: "a click or tap on the dimmed SETTINGS button…".

### For the next worker

- The submodule pointer recorded by a stale checkout could not be fetched (`not our ref`); `git submodule update --init` after checking out `origin/main` fixed it.
- `labs/dotio/src/cards.h` is generated: after editing `docs/cards.md`, rerun `make_cards.py` (command in `labs/README.md`), and keep a card's line short enough for clang-format.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkPPS66CjrJqeoRg5k) · [tester](https://claude.ai/code/session_01PNJvEoDGK6KcvxWsYqgz8b) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 39.5k tokens written (≈ 61 pages) · 16.1M read · $5.06 at 2026-12 prices, 21:41 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkPPS66CjrJqeoRg5k","role":"worker","written":39479,"read":16069476,"usd":5.06355658,"model":"opus","at":"2026-12-18T21:41:08Z"} -->

https://claude.ai/code/session_01PNJvEkPPS66CjrJqeoRg5k

---
_Generated by [Claude Code](https://claude.ai/code)_
