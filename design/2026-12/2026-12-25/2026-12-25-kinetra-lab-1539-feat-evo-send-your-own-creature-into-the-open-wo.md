# feat(evo): send your own creature into the open world

*Pull request [SMB-M87/Kinetra-Lab#1539](https://github.com/SMB-M87/Kinetra-Lab/pull/1539), merged 2026-12-25 from `feat/615-evo-own-creature`.*

## Problem

Whoever watches Evo can feed and name a creature, but has nothing at stake in its question: *can they build something that outlives them?* #615 lets a viewer send a creature of their own into the release's open world and see whether its line lasts there.

The parts exist, but do not meet. A creature fits in a code (`--code`), and the open world is a stored world that goes on. But only `--duel` and `--tournament` read a code, a window cannot give one, no card of the launcher opens the open world, and that world cannot tell a newcomer from its own.

**Decided on 25 December: option A.** The orchestrator decided it on the user's leave of that day; the user has not looked at the pictures, so the way in stays easy to change ([decision](https://github.com/SMB-M87/Kinetra-Lab/issues/615)). The three sketches, in Dutch: [Je eigen wezen in de open wereld](https://claude.ai/artifact/Smo8LPbxPHFjwvCC45cGi3), and in `docs/sketches/615`.

| Option | How you send | For | Against |
| --- | --- | --- | --- |
| **A, chosen** | The end card gets a button, SEND YARA, which goes straight to the open world | The shortest way, at the moment you care | Only the line you just played; someone else's creature comes as a file |
| B | The open world asks *Who walks in?* and lists the creatures you kept | Choose from every run, a file beside it | A screen before you see anything |
| C | A fourth cell in your hand; you choose the place | The place is a real choice | Hard to discover; the row is full on a narrow phone |

The same in all three: the name over the creature, a color of its own, a small panel that counts the line and its time, and a fifth card OPEN WORLD, which falls on the launcher's second page because a page holds four.

## Decisions

Decided by the agent, as Evo's own rules ask; the user's feedback comes at the version.

| Decision | Choice | Why |
| --- | --- | --- |
| How does a player send a creature? (25 December, by the orchestrator on the user's leave) | Option A: SEND YARA on the end card goes straight to the open world | The shortest way, at the moment you care. Not seen by the user: the button, where it leads and the panel stay apart, so B or C can replace the way in without touching the rest |
| Fifth tribe or member of one? | A tribe of its own: the first free number from 4 | The census, camps, map and territory count by tribe. Inside an old tribe the line could not be followed, and would inherit its crafts |
| How many enter? | Eight: the creature and seven exact copies; the first carries the name | The probe. Each school also keeps eight in this world |
| Where? | Scattered over the world's first ground, outside every camp (step 1 measured it) | Together 10 of 16 runs lived five minutes, below the bar of 12; scattered 13, 16 and 14 |
| Is it a touched run? | Yes, with its own count, `newcomers` | A run you changed must not pass for a measurement |
| Rescue | None. The line never becomes a founder of the world | A line that is brought back cannot be said to last |
| When has it lasted? | After thirty minutes in the world. The end card tells it, or tells when the line died out; the world then goes on | The probe's lines differ most there. At x8 it takes under four minutes |
| Who may enter? | Grazers. A hunter's code is refused with a reason | Hunters are counted together, not by line, so nobody could see whether theirs lasted |
| How many lines in one world? | Four, tribes 4 to 7 | There are eight tribe colors |
| Which creature leaves a run? | The living grazer with the most children, as `--code` picks. If the line died out, the one with the most children it ever had | A lost run can still send someone |
| How does it travel? | A text file: a name, a space and the existing code. A bare code still works and gets a name from its checksum | Old codes stay valid, and `encode` and `decode` do not change |
| What a stranger's file can do | It is read up to 4 KB, the name keeps letters, digits, spaces and hyphens, and a creature with the largest weights a code allows must not break the world | The text comes from someone else |
| Network | The program fetches and sends nothing | No accounts, no moderation |
| Codes from a release discussion | No tournament of their own. `--tournament` already takes such codes; whether to hold one is a question for the version's text | It is an event, not a mechanism |
| Stored worlds | Keys `newcomers` and `newcomer_4` to `newcomer_7` (arrival and name) on the existing `hand` line, only when used | No new file version, so no clash with version 12 of #632. A world without newcomers keeps its text and fingerprint |
| Kinetra | No change. Files go through `kinetra_lab::FilePicker` and `hand_out` | Pasting a code needs a clipboard, which the engine lacks; a file works on the web too |
| Which open world does SEND go to? | The newest world of your own that the program can read, else the release's | An own world is kept only when `--save-world` ran. One that cannot be opened or read is passed over and never touched; when the store itself cannot be listed, the line goes to the release's world |
| Is the open world saved afterwards? | No. The stored world is only read, and the line lives as long as the window | No window saved a world before this; `--save-world` stays for runs without a window. A question for the version's text |
| What if the world refuses? | The send is tried on a copy first; the end card shows the reason above its buttons | A refusal changes nothing, and four lines are the most a world takes |
| When does the button show? | Only while the run has a creature to send, so only for one line | The open world itself has nobody to send. On a phone LOOK IN LAB shortens to LAB, and the name goes from the button only when it still does not fit |
| Does SEND have a key? | No; Space and Enter stay AGAIN | The buttons beside it have none either |
| Who carries the name when the first of the eight dies? | The one of the line that is there longest | A creature lives minutes and a line half an hour; else you would lose sight of it |
| Where does the panel stand? | The first free place from a short list; none when a sheet or LAB covers a phone | It never covers the map, the hand or the creature you follow. A press on a line follows the one with its name |
| How is the end told? | Once, on the end card, with KEEP WATCHING and LAUNCHER; the first of "thirty minutes" and "died out" counts | The world goes on under it. A world loaded after that moment tells nothing, because its stored text has no place for it and does not change |
| What does LASTED say after a stay in LAB? | The card waits while LAB is open and the world goes on. It takes the line as it is when the card is built: its time, most alive and living count. The title stays, because the line did last; if it has died out since, the card says so and when | The card and the panel beside it never tell two things |
| What does a press on a name do? | It follows the one that carries the name, at every zoom. Order: every panel, the hand and a sheet; then a creature whose body is right under the pointer; then the name; then the nearest creature within reach, as before. A finger gets the usual touch size around the name, a mouse the name as drawn | Zoomed out, a creature is a few pixels and its name is what you can hit |
| Under which name does the fifth card start? | OPEN WORLD, as `--habitat release-world` | `--habitat open-world` was a world of an earlier version and opens ONE LINE since; an old link or shortcut must keep opening that |
| Which world does the card open? | Always the release's, not your own stored one | The card shows the same to everybody. `--seed` does not change it |
| What does KEEP in LAB save? | The selected grazer as `evo-<name>.txt`, a line of text | Phones grey out unknown file types, and text can be opened and copied. A hunter has no button: the door would refuse it |
| How does someone else's creature get in? | LET ONE IN in the open world's settings, or a file dropped on the window | The smallest place: no new screen, a finger reaches it, and it stands apart from SEND. It walks into the running world; RESTART goes back to before it came |
| What if that file is no good? | A note with the reason, away after ten seconds, at the next press or when a later file is let in. A run of one line takes no file and says so | The file is read with the same limits as `--send` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A line enters as eight of one new tribe, together, outside camps; the first has the name | `newcomer_tests` on the stored open world | Targeted |
| Nothing changes without a newcomer | The existing fingerprints, unedited | Targeted |
| The same file, world and moment give the same run | Two runs, and store, restore and go on, compared by fingerprint | Targeted |
| A dead line stays dead | Run on past its end with rescue active | Targeted |
| No room, a fifth line, a hunter, a mind in a reflex world | Each refused with its reason, the world unchanged | Targeted |
| A damaged, oversized or hostile file | Refused by reason; the largest weights run for a minute with finite positions | Targeted |
| `--send` and what it goes with | `mode_options.cmake` | Full |
| A recorded `send` replays | The control session test | Full |
| Eight who enter together live | Two creatures at eight moments of entry, as in the probe | Measurement, step 1 |
| Send, follow and see the end, by mouse, finger and in a narrow window | `explain`, `end_screen` and launcher tests, graphics tests | Full, step 2 |
| SEND at the end of a run, from the launcher's card | A launcher test plays the run to its end, presses SEND and finds the line in the open world | Targeted |
| The fifth card, and old links | Launcher tests, a smoke run, and the web job's `evo-open-world` and `evo-old-link` | Full |
| A creature kept as a file, and let in again; each refusal | `creature_files_tests`, `destination_tests` | Targeted |

## What and why

Closes #615

At the end of a run, SEND YARA takes your creature straight into the open world. Eight of its kind walk in, the first carries its name, a small panel counts the line and its time, and the end card tells whether it lasted thirty minutes or died out. The launcher has a fifth Evo card, OPEN WORLD. In LAB, KEEP saves the selected creature as a small text file, and LET ONE IN in the open world's settings brings such a file, also a stranger's, into the world. All of it works by mouse, by finger and in a narrow window.

The way in, where it leads and the panel are apart in the code, so another choice than option A replaces the button without touching the rest. Pictures of what was built stand beside the sketches, as `docs/sketches/615/built-*.png`.

## Release video

- **Title card**: Send your own creature
- **Plain narration**: You raised a line from one creature. Now send it into a world where others already live. Eight walk in, and you follow the one with the name. Will its line still be there in thirty minutes?
- **Programmer narration**: The creature travels as one line of text: a name and the code of its brain. The world admits it as a tribe of its own, so the same file at the same moment gives the same run, and nothing goes over a network.

What to film: seed 1 of ONE LINE, untouched (`kinetra --habitat one-line --seed 1`). Yara's line lays out its first field at 9:11 and the end card comes. Press SEND YARA, follow the name, and show the panel; without a hand its line dies out after 4:37, which gives the second end card. For a line that holds out longer: seed 19, where Vera's run ends at 11:56 and her line lives 20:10. Then the launcher's second page with OPEN WORLD, and KEEP in LAB. The names and times were measured on this branch, without a window.

## Verification

Risk level: Full (verify_impact.py). On `9778e3e2`, before the tester's round:

| Check | Result |
| --- | --- |
| `python3 tools/verify/verify_impact.py --run --graphics`: documents, copies, comments, logic and test input | Passed |
| The same, dev suites | 1431 of 1432 passed; `kinetra_capture_release_stream` failed |
| The same, graphics suites (offscreen, software Mesa) | 196 of 196 passed |
| `python3 tools/tidy/tidy_changed.py --base origin/main` | 24 runs clean |
| `clang-format --dry-run --Werror` on the changed C++ files | Passed |
| `python3 tools/math_check/check_math.py --base origin/main` | Passed, nothing new |
| CI: Linux, both Windows builds, clang-tidy, CodeQL and the web job, which opens the fifth card in a browser | Passed |

`kinetra_capture_release_stream` fails the same way on `main` at `d3c0c345` without this branch (3 creatures near the rock, 5 asked): it is #1627, and CI leaves that label out.

New tests: a launcher test plays a run to its end, presses SEND and arrives in the open world with the line in it; others keep a creature in LAB and let it in from the settings, by mouse and by finger. The screens were looked at on the desktop and at 390 by 844: the end card, the line in the world, the fifth card, KEEP, its note, LET ONE IN and a refusal.

Tester's round, on `a6dcbe2a`: 11 tests, 1 finding, fixed in d3895569: a file that is let in now takes the note of an earlier refusal away; a refusal among the files dropped with it stays. One more test holds that. Run on the fix: `ctest --preset dev-fast` over `kinetra_evo`, `kinetra_evo_explain` and `kinetra_menu`, 1131 of 1131 passed; the graphics tests that `verify_impact.py` names, 100 of 100; clang-tidy, clang-format, `check_math.py` and `check_comments.py` passed.

Review round 1, on `83c33104`: `verify_impact.py --run --graphics` gives dev 1451 of 1452 (`kinetra_capture_release_stream` again, #1627) and graphics 196 of 196; `tidy_changed.py` 25 runs clean; clang-format, `check_math.py` and `check_comments.py` passed. Nine new tests: one on a store that throws, two on dropped files, three on the LASTED card, three on a press on a name. CI found one of them at 0.42 s, over the 0.4 s of a quick test; the commit after it makes that test two quicker ones with the same checks, and `kinetra_evo_explain_tests` passed again on it, 236 of 236. The LASTED card of a line that died out since was looked at at 390 by 844.

Trial checks, each part taken out and put back:

| Without | Fails |
| --- | --- |
| `take` marking the note as an earlier refusal, or `read` clearing it | *a file that walks in later takes the note of an earlier refusal away* and *a file that walks in leaves the refusal of one dropped with it, and the note of a kept creature* |
| the mark set only for a refusal (`take`), or asked before clearing (`read`) | *a file that walks in leaves the refusal of one dropped with it, and the note of a kept creature* |
| `tell` taking the mark away | No test did; now *after an earlier refusal, a file that walks in still leaves the refusal of one dropped with it* |
| the read inside the `try` | *a stored world that cannot be opened, or a store that cannot be listed, never stops SEND* |
| the line as it is now on the card | *a lasted card that waited in LAB counts the line as it is, alive in another number* and *a lasted card that waited in LAB says that the line died out since, and when* |
| the press on a name; the creature before the name | *a press on a line's name follows the one that carries it, at every zoom, by mouse and finger*; *a creature right under the pointer goes before a name around it* |

Not run: a build for the browser on this machine (no toolchain; CI's web job did it), and KEEP and LET ONE IN pressed in a real browser or on a real phone. Their tests use a stand-in for the page.

## Review notes

- The user has not seen option A at work: he judges it at the version.
- **A question for the version's text:** is thirty minutes too hard? I sent the creature of 20 untouched runs (seeds 1 to 4, 6 to 20 and 42) into the release's world as it is stored. None lasted; the longest held out 20 minutes, the shortest under two. In the probe the best creature after 15 minutes lasted in 4 of 8 moments of entry. Feeding was not tried. The choice stays as planned; the number is one constant.
- The simulation is untouched but for `newcomer.*`: no fingerprint and no stored text changed.
- Existing expectations that follow the fifth card, each stating the number or the list of Evo's cards:
  - `menu_tests`: the list of configurations has OPEN WORLD as its fifth; Evo's page has two pages with the four places on the first; each start's explain card, where the fifth shows the open world's; the place filled on the map, over the four places, because the open world has none.
  - `runtime_tests`: "a card aged by --after keeps its place" runs over the four places, for the same reason.
  - `launcher/CMakeLists.txt`: the message for an unknown habitat also names `release-world`.
- With several lines close together, their names can overlap in the world.

### Review round 1

| Point | Resolution | Commit |
| --- | --- | --- |
| SEND ends the program when a stored world cannot be opened | Such a world is passed over; a store that cannot be listed leads to the release's world. The other file calls of this branch (KEEP, LET ONE IN, dropped files) already give a refusal instead of throwing; a dropped folder and a file that is gone now have a test | 1003445d |
| The LASTED card can count dead creatures after a stay in LAB | It takes the line as it is when the card is built, and says that and when the line died out since; its explain card holds in both cases | 7215267c |
| A press on a name drops the selection when zoomed out | A name can be pressed, by mouse and finger, at every zoom | cc5d7129 |
| Three texts still say four cards | Changed, in the card of HABITATS and both READMEs. No other copy on this branch; the wiki's pages are the writer's after the merge | 537b556e |
| Nit: the title of `evo.end.refused` | *Not let in*, and its reason names the kind of brain too | 2987062a |
| Nit: which test holds each part of `earlier_refusal_` | Tried, see *Verification*; one part had no test and has one now | 83c33104 |
| Nit: "On the head" | Names the commit it ran on | description |

### For the next worker

- `walk_in`, `let_in` and `leaving_text` in `evo/destination.h` take and give the text of a creature; any new way in calls them. A world with arrivals is all that the panel, the name and the end need.
- A second way to choose a creature replaces the third entry of `end_buttons` and `EndChoice::send`.
- `admit_founders` counts its arrivals as rescued and throws without room, so it is not the way in for a newcomer.
- The debug census, the legend of the territories and the chronicle still say "Tribe 4": #632 works on names there.
- For a test that needs a line's early end: the hunters tool on its first creature in LAB ends it in five seconds, without a chosen seed.

<details>
<summary>The plan: the probe, the steps, and the overlap</summary>

### What a probe showed

Throwaway code, not in this branch: a newcomer line in the stored open world, scattered over it, eight moments of entry each. The cells count the runs in which the line still lived.

| Creature | Enter | After 5 minutes | After 10 | After 30 |
| --- | --- | --- | --- | --- |
| A graduate of the meadow's school | 1 | 1 of 8 | 0 | 0 |
| | 3 | 2 | 0 | 0 |
| | 8 | 7 | 5 | 1 |
| The best of ONE LINE, seed 1, after 15 minutes | 1 | 1 | 1 | 1 |
| | 3 | 3 | 3 | 3 |
| | 8 | 7 | 7 | 4 |

One newcomer nearly always dies at once, which tells a viewer nothing. With eight, the answer is open, and the creature raised in play did better here than the school's.

### Steps

Step 1 is on `main` (#1545, 23 December), and #481's train too. Step 2 is this pull request.

#### Step 1: a line walks in (headless, can start on the go)

- **Branch** `feat/615-newcomers`, from `main`. **Level** Full, because of `main.cpp`. Does not close the issue.
- **Files:** new `labs/evo/include/evo/newcomer.h`, `src/newcomer.cpp`, `tests/newcomer_tests.cpp` (read and write a creature's file, pick who leaves, follow a line's count, peak, generations and end); small additions in `world.h`, `world.cpp` (`admit_line` beside `admit_founders`), `world_state.cpp` (the keys), `control.h` (a command `send`), `main.cpp`, `tests/mode_options.cmake`, `CMakeLists.txt`.
- **What it brings:** `kinetra_evo --open-world --send yara.evo --seconds 1800` prints how the line fares and whether it lasted. `--send` also goes with `--load-world` and `--save-world`, and opens in a window with the line in it; the window itself gets nothing new.
- **For step 2:** the window calls the same `send` as the command, so a run sent from a window can be replayed.

#### Step 2: send it from the window

- **Branch** this one, after #481's train is on `main`. **Level** Full. Closes #615. The decision of 25 December stands in for *Seen by the user*.
- **Files:** `application.*`, `presentation/session.cpp`, `presentation/end_screen.*` (A), a new `presentation/newcomer_view.*` for the panel and the chosen way in, the name in LAB's creature panel, `docs/cards.md`, `launcher/src/applications.cpp` with its still and tests.
- **What it brings:** the chosen way in, the fifth card, the name and the panel, the end card, and a button in LAB to keep a creature as a file. On a phone and in the browser too.

### Overlap with running work

| Work | Shares | How it stays apart |
| --- | --- | --- |
| #632, `integration/632-evo-layers` | `world.h`, `world.cpp`, `world_state.cpp`, `main.cpp`, `CMakeLists.txt` | Step 1 adds beside existing lines and keeps its logic in new files. No tick system, no new version. Whoever lands second merges `main` in |
| #637, after #632 | `breed_and_die` in `world.cpp` | Not touched |
| #481, `integration/481-evo` | `application.*`, `session.cpp`, `presentation.*`, `cards.md` | Step 1 touches none of them; step 2 starts after it |

</details>

Sessions: [worker](https://claude.ai/code/session_01PNJvEprtmPoxqUii2MNZ2h) · [tester](https://claude.ai/code/session_01PNJvEnaaSUairiqzrNqLJ3) · [reviewer](https://claude.ai/code/session_01PNJvEkdRXFfK5eEvNmHkYy) · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: 288.7k tokens written (≈ 444 pages) · 51.0M read · $42.22 at 2026-12 prices, 21:16 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEo2bMjNRXgSUgVd7Hw","role":"manager","written":288708,"read":51018289,"usd":42.2213,"model":"opus","at":"2026-12-25T21:16:30Z"} -->

https://claude.ai/code/session_01PNJvEo2bMjNRXgSUgVd7Hw

---
_Generated by [Claude Code](https://claude.ai/code)_
