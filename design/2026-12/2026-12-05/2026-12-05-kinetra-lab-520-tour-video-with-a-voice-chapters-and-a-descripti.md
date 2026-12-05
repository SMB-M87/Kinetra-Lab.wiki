# Tour video with a voice, chapters and a description (#259 step 1)

*Pull request [SMB-M87/Kinetra-Lab#520](https://github.com/SMB-M87/Kinetra-Lab/pull/520), merged 2026-12-05 from `feat/tour-voice`.*

Step 1 for [#259](https://github.com/SMB-M87/Kinetra-Lab/issues/259): the tour itself, with its voice, chapters and description. Step 2 (#534) renders it in GitHub Actions, attaches it to a release for download, and writes down what a version is. A third step adds Evo to the tour: the user asked for it on 2026-12-05, after this step was built.

## Problem

The tour video of 2026-11 is silent, has no chapters and stops at what existed then: Demo's Terrain, Dotio and one i4sim floor. #259 asks for the full tour as the start of the YouTube series, and its decisions of 2026-12-05 set the form: one video for programmers and for viewers who are not, English text and a generated voice, a description with chapters and timestamps, a chapter on how the project is made, plain language first and a marked part for programmers, and every term explained on first use in voice and picture.

Nothing in the capture tool can carry that. `tour_script.cpp` knows what it clicks, but not what a viewer should hear, where a chapter starts, or who a chapter is for; the upload text would be written by hand after each render and drift from the picture.

**Goals**

1. The tour says what it shows: chapters, each for everyone or for programmers, and spoken lines, at the frames of the picture.
2. One command gives the video with its voice, its title and its description; the description's chapter list is one the platform shows.
3. The tour covers the current state: Demo's eleven other scenarios, the inspector and aids, i4sim's showcase scenes and decision views, and how the project is made.
4. One part of the tour can be tried in minutes.

**Non-goals.** Uploading (by hand for now; the design for an automatic upload is in #487). Evo, which the launcher does not start (#532, the third step). The workflow that renders the video for download and the first version: step 2 (#534).

## Decisions

Settled with the user on 2026-12-05, in addition to the decisions in #259:

| Decision | Choice | Why |
| --- | --- | --- |
| Voice | Kokoro (`kokoro-onnx` 0.6.1, model v1.0, voice `af_heart`), run locally | The user's choice from four samples, confirmed after the first render ("af_heart is het best"). Apache-2.0, no account or key, runs on a CPU in about a third of real time, so the workflow of step 2 can make the same video |
| Upload | By hand, from a download that works on a phone | The user's choice; an automatic upload needs an OAuth project whose uploads stay private until an audit (#487) |
| Download | A workflow renders the tour and attaches it to a GitHub release | The user's choice: a phone downloads it there. Step 2 (#534) |
| Versions | The tour marks the first version, `v0.1.0`; the user watches the preview and tags its commit, never an agent | The user's choice. Step 2 (#534) |

How it works:

| Decision | Choice | Why |
| --- | --- | --- |
| Where the text lives | In the tour's scene code (`tour_script.cpp`), next to the action it describes: `tour.chapter(title, summary, audience)`, `tour.say(text)`, `tour.term(text)` | A line and its click change together; the script stays one readable function per part |
| Timing | The tour keeps frames free for each line from its length (15 characters a second plus a breath, as slow as the slowest lines of the chosen voice), and the next line waits for them. The voice tool then checks that every recording fits its time, speaks a line up to 1.15 times as fast when it does not, and fails beyond that | The frames do not depend on the voice engine, so two renders stay the same frames and a voice can be replaced without a new picture; one pass instead of speaking first and rendering to measured lengths |
| Interface to the tools | `kinetra_capture --tour ... --transcript FILE` writes the tour's transcript: the chapters and lines with their frames and seconds, as JSON; `tour_text.py` and `tour_voice.py` read it | Description, voice and picture have one source for every time |
| One video, two audiences | A chapter for programmers is its own chapter: marked in the chapter list, and in the lower right corner while it plays | #259: plain language first, the technical part marked so it can be skipped |
| Terms | First use: the voice explains it and an amber line under the caption repeats it (`tour.term`) | #259 |
| Chapter list | A whole tour must make a list the platform shows: first chapter at frame 0, at least three, none under ten seconds (`Narration::finish`); the description must stay under 5000 characters without angle brackets (`tour_text.py`) | YouTube drops a list that breaks a rule without saying so; found at render time instead of after the upload |
| Parts | The tour is six parts (`opening demo scenarios dotio i4sim closing`), each from the launcher's menu and back; `--tour - demo` plays one | A whole render takes over twenty minutes; a part takes a few |
| Model files | `setup_voice.sh` downloads them into the ignored `.docs/voice` with pinned SHA-256 checksums | 350 MB; a changed download would change the voice unnoticed |
| A video without voice | `capture_tour.sh --silent`, a trial; without it a missing voice stops the run before the render | A silent video is no longer something to publish |

```mermaid
flowchart LR
    Script[tour_script.cpp: parts, chapters, lines] --> Tour
    Tour -->|frames| Encoder[ffmpeg: H.264]
    Tour -->|Narration| Json[transcript.json]
    Json --> Text[tour_text.py: title, description]
    Json --> Voice[tour_voice.py: Kokoro, WAV]
    Encoder --> Mux[ffmpeg: picture + voice]
    Voice --> Mux
    Mux --> Video[kinetra-lab-tour.mp4]
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A line keeps its frames and the voice is free after them; a line while the voice speaks is refused | `kinetra_capture` cases on `Narration` and `speech_seconds` | Targeted |
| Text a voice or the bitmap font cannot handle, and chapters out of order, are refused | `kinetra_capture` case on `begin_chapter` and `speak` | Targeted |
| A whole tour makes a chapter list (three chapters, from frame 0, ten seconds each, voice ends in the video) | `kinetra_capture` case on `Narration::finish` | Targeted |
| The transcript has the fields and times the tools read | `kinetra_capture` case on `to_json` (exact text); `kinetra_capture_tour_tools` loads the same shape | Targeted |
| Part names; an unknown one is refused before a window opens | `kinetra_capture` case on `tour_parts` and `require_tour_parts` | Targeted |
| The description's chapter list has the transcript's times and marks programmer chapters; lists and texts the platform refuses are rejected | `kinetra_capture_tour_tools` (`tour_text.py`) | Targeted |
| Every line lands at its second; a line that runs over is spoken faster, one that cannot fit is named; the track is as long as the video | `kinetra_capture_tour_tools` (`tour_voice.py`, with a stand-in voice) | Targeted |
| The tour plays to its end, every click finds its row, and voice and picture agree | A full render with the voice, looked at chapter by chapter | By eye |

## What and why

The tour video gets what #259 decided: a generated voice, chapters for two audiences, a description with the chapter list, and the current state of the three applications. Part of #259; the issue closes when the README links the new video.

- **Narration in the tour.** `Narration` collects chapters and spoken lines with the frames they start at. `tour.chapter`, `tour.say`, `tour.listen`, `tour.term` and `tour.slide` put the text next to the clicks it describes, and `kinetra_capture --tour ... --transcript FILE` writes the result as JSON.
- **The tour itself.** Six parts and fourteen chapters, 12 minutes: the launcher; Demo's Terrain with the inspector and the aids, a programmers' chapter and the crowd; the eleven other scenarios; Dotio with its states and a programmers' chapter; i4sim with two showcase scenes, a floor, a programmers' chapter and the operator's view; how the project is made; where to find it.
- **Voice and texts.** `tour_voice.py` speaks each line with Kokoro at its second and checks that it fits; `tour_text.py` writes the title and the description and refuses what YouTube would; `capture_tour.sh` runs both and joins voice and picture; `setup_voice.sh` fetches the model with pinned checksums.
- **Parts and arguments.** `--tour - demo` plays one part; an unknown part or a bad frame limit stops before a window opens.

## Verification

On 3223bce, which holds `main` at 58d7db6 (Kinetra 69146b4):

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_capture_tests kinetra_capture`, `ctest --preset dev -R '^kinetra_capture'` | 47 of 47 pass: 24 doctest cases, the 19 Python cases as one test, 4 argument checks |
| `python3 external/Kinetra/tools/check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py ... tools/capture` | All pass |
| The pull request's checks (Linux build with the smoke runs, clang-tidy, Windows with GCC and Clang) | Green on afdacaa; 3223bce after it changes one line of the thumbnail script |
| The whole tour, `capture_tour.sh --version v0.1.0` | Plays to its end in 1670 s on four cores: 44,032 frames, 12:14, 161 MB, with title, description, transcript and thumbnail |
| Every chapter by eye: one frame per spoken line on nine contact sheets | Each scene matches its caption and its line; the findings are under *Review notes* |
| The voice | All 76 lines fit their time at the voice's own pace, none spoken faster; 521 s of voice in 734 s, the tightest line has 0.1 s to spare |
| The description | 4755 of 5000 characters, fourteen chapters from 0:00, four marked for programmers |

Not checked: how the voice sounds, by ear. The agent cannot listen; the user hears it in the preview of step 2, before anything is tagged. `kinetra_capture_smoke` was not run locally, CI's build runs it.

## Review notes

Found while trying the tour and reading the diff, and fixed on this branch:

- **A render stopped in Dotio** with "no row 'WANDER'". The scripted player shoots at the nearest enemy; with the debug menu open, an enemy behind the panel put the press on a section heading, which opened or closed it. The player now holds its fire while the pointer is on the panel. It showed only in a whole tour, because Dotio's game takes another course when a part plays alone (open point in the README).
- **Seven scenarios showed the wrong arena**: the list has two screens of six rows, and the click counted rows as if it had one. `click_listed_row` pages with NEXT and PREVIOUS first.
- **A click that should send Demo's player** selected an agent when one stood within a unit of the point. `demo_walk_click` clicks free ground until the session reports a walk.
- **Two measurements were quoted as today's** that are the baseline's (`docs/performance.md`): Demo's 1.3 ms and i4sim's 0.25 ms per tick. Voice, term line and summaries now say baseline, and what changed since.
- **The showcase scenes were cut** before their cycle ended; they now play one whole cycle, measured headless.
- **"Script" meant two things**, the scene code and the record of chapters and lines. The record is the transcript everywhere.
- `--frames 12s` printed `stol`; the frame limit now names the argument, and four argument checks run the executable.

Remaining limits:

- The tour runs only when someone renders it: no pull request plays it, so a change to an application can still break a click unnoticed until the next render. Step 2's workflow is where it runs.
- i4sim's view with Debug Mode off keeps the inspector of the mover that was picked: the engine gives a tool no point for the close button.
- How Kokoro says "Kinetra" and "Dotio" is for the user to judge.
- The README's thumbnail and link stay on the video of November until the new one is on YouTube; `tour_thumbnail.sh` already takes its four moments from the new tour.

Merge order: this pull request, then #534.

Sessions: https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

---
_Generated by [Claude Code](https://claude.ai/code)_
