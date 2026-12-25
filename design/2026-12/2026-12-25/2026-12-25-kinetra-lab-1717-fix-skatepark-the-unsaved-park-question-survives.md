# fix(skatepark): the unsaved-park question survives a store that fails for a moment

*Pull request [SMB-M87/Kinetra-Lab#1717](https://github.com/SMB-M87/Kinetra-Lab/pull/1717), merged 2026-12-25 from `ext/1611-unsaved-question-store`.*

## Problem

Two faults in the question about the unsaved park, both when the store fails for a moment:

1. THROW IT AWAY could not remove the copy while a park file was dropped on the window. CLOSE then lets go of the file and says "Choose what happens to this park first", though nothing waits any more.
2. The saved park behind the copy cannot be read at the moment of GO ON WITH IT. The copy then becomes a new park, and SAVE no longer goes to the old one.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A saved park that could not be read | GO ON WITH IT refuses with a reason and the question stays | The player can try again and ends with one park, not two |
| A saved park that is gone, renamed or damaged | The copy becomes a new park, as before | There is nothing to save back to |
| How the two are told apart | `ParkFile::unread`, set by `load_park` when the store throws | Before, only the text of the message differed |
| A long name in the two refusals of GO ON WITH IT | Shortened to 28 bytes (28 Latin letters, about 8 Chinese or Japanese ones), and "could not be read: try again." as the sentence | On the smallest phone a name of 60 wide letters pushed the last words, which say what to do, off the panel |
| Where the saved park is looked up | The file itself, not the list | A list that failed when the question came made the park look gone |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| CLOSE after a failed THROW IT AWAY opens the dropped file, by every way of operating | `parks_sharing_tests.cpp` | Full |
| CLOSE then also tells why another dropped file was refused | `parks_sharing_tests.cpp` | Full |
| GO ON WITH IT waits while the saved park or the list cannot be read, then SAVE goes to that park | `unsaved_offer_tests.cpp`, `parks_sharing_tests.cpp` | Full |
| NOT NOW keeps the copy and THROW IT AWAY removes it after such a refusal | `unsaved_offer_tests.cpp` | Full |
| A copy of no saved park, or of a damaged one, still becomes a new park | `unsaved_offer_tests.cpp` | Full |
| Both refusals of GO ON WITH IT show their last words on the smallest phone, with every longest name | `unsaved_offer_tests.cpp` | Full |
| "Could not be read" is told apart from gone and damaged | `park_shelf_tests.cpp` | Targeted |

## What and why

Closes #1611

A dropped file opens on CLOSE when nothing waits any more, and an unsaved copy keeps belonging to its saved park when that park cannot be read for a moment.

## Verification

Risk level: Full (`verify_impact.py --base origin/integration/262-skatepark-parks`)

On f6990b9f, with the train at d52a40a4 (#1702) merged in:

| Command | Result |
| --- | --- |
| `ctest --preset dev-fast -R <the table's Skatepark row>` | 736 of 736 |
| `cmake --build --preset graphics` (everything), `ctest --preset graphics -LE 'soak\|slow' -R 'kinetra_skatepark\|kinetra_smoke:skatepark'` | 799 of 799, 49 of them drawn |
| `tidy_changed.py`, clang-format, `check_docs`, `check_copies`, `check_comments`, `check_logic_io`, `check_test_input`, `check_math` | Clean |

Only on c47f120d, before the tester and before #1702: the `soak` and `slow` Skatepark suites in `graphics` (25 of 25), `kinetra_i4sim_tests` (261 of 261), and the full CI with the Windows and web builds (green).

The tester added seven tests; its [comment](https://github.com/SMB-M87/Kinetra-Lab/pull/1717#issuecomment-8072427036) says what makes each one fail. The two tests on the last words of the refusals fail when the name is not shortened.

Do the first ten new tests fail without the fix?

| Taken out | Result |
| --- | --- |
| `parks_screen.cpp` as on `main` | 6 of the 8 new play tests fail, for both faults |
| `unread` never set, and `keeps` true for every entry | Both new shelf tests fail, and "A copy of no saved park goes on as a new park" too |

"A copy of a saved park that is damaged goes on as a new park" passes either way: it guards what was already right.

Not run: the `soak` and `slow` suites in `dev` (Debug), the other i4sim suites (its one changed test file comes from `main`), and a local compile for Windows or the web, which is left to CI.

## Review notes

- **Known limit:** a saved park that can *never* be read again keeps refusing GO ON WITH IT. NOT NOW and THROW IT AWAY work, but BUILD asks the question again, so building needs THROW IT AWAY, which loses the copy. Before this pull request the copy opened as a new park in that case. The way out is a choice for the user: #1741.
- **`go_back` and the messages about refused files (#1694):** `go_back` clears those messages only while a copy waits. The list, where files are refused, cannot be reached before the question is answered, so no reason is lost there. After a failed THROW IT AWAY nothing waits, and CLOSE goes to the list, which opens the good file and tells why another was refused. The new test "CLOSE keeps the reason of a refused file …" covers it.
- Only `labs/skatepark` changes. The i4sim test file in the diff comes with the merge of `main`, which is one pull request (#1729) ahead of the train.
- No new screen, panel or control.

### For the next worker

- `store_with_a_copy` (`parks_sharing_tests.cpp`) and `closed_with_a_copy` (`unsaved_offer_tests.cpp`) make an unsaved copy without playing a whole session.

Sessions: first worker: subagent of the [first manager](https://claude.ai/code/session_01X7aQDGZAxrkgZ8K6hbBM6a) · [first orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc) · [tester](https://claude.ai/code/session_01PNJvEkTAdsNg2rWisUtRSB) · [manager, whose step subagent finished it](https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ) · [reviewer](https://claude.ai/code/session_01PNJvEoQidodv9vwpnbk82x) · [manager 22](https://claude.ai/code/session_01PNJvEpSCTPv9ANZV2MFdJg)

Effort: 191k tokens written (≈ 294 pages) · 36.0M read · $26.43 at 2026-12 prices, 18:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnN5rc5voKPtg7zYwZ","role":"worker","model":"opus","step_model":"opus","written":190813,"read":35987536,"usd":26.4304583,"at":"2026-12-25T18:25:49Z"} -->

https://claude.ai/code/session_01PNJvEnN5rc5voKPtg7zYwZ


---
_Generated by [Claude Code](https://claude.ai/code)_
