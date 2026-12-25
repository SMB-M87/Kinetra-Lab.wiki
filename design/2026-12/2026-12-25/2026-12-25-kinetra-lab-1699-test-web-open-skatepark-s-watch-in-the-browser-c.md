# test(web): open Skatepark's WATCH in the browser check

*Pull request [SMB-M87/Kinetra-Lab#1699](https://github.com/SMB-M87/Kinetra-Lab/pull/1699), merged 2026-12-25 from `ext/1540-web-check-watch`.*

## Problem

CI's web check opens Skatepark's ride and nothing else of Skatepark. A WATCH that does not start or does not draw in a browser passes unseen.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the check opens WATCH | It opens the ride and presses V, as a player does | #1540 asks for `--watch`, but the web page is the launcher, which has no such option. Only `kinetra_skatepark` has it. The launcher stays unchanged |
| Where it lives | A check of its own, `watch_check()`, beside the other checks that press keys | The list `runs` counts frames and browser errors. It would pass a blank WATCH, or a ride opened in its place |
| How it knows it is WATCH | The page title: `Skatepark: watch`, against `Skatepark` for the ride | The session sets it, so it is no guess from the picture |
| How a picture is taken | The page gets no new frame while the check takes a picture (`c4053b4f`) | The picture no longer competes with WATCH's own frames. The 5 frames between pictures, the limits and the 60 seconds per step are unchanged |
| What counts as drawn | At least 1500 colors beside the status strip, and three pictures, 5 frames apart, that each differ from the one before (the tester's `01c39666`) | The real picture has about 4800, a WATCH without its park at most 1009 and one without its scene 269. The strip is left out, because its numbers run on over a frozen scene |

The run that #1540 describes, on a real web build of `0c97bdcf`:

```
FAIL skatepark --watch (0 frames in 0.3 s, longest 0.00 s)
  error: Kinetra: Usage: kinetra [--variant demo|dotio|i4sim|evo|reversi|skatepark] ...
```

## Test plan

| Goal or scenario | Check | Result |
| --- | --- | --- |
| WATCH works | The web build as it is | Green |
| WATCH draws no scene | The scene's draw call taken out, in a local build | Red: 269 colors, and the picture stands still |
| WATCH does not open and the ride stays | V made to do nothing, in a local build | Red: the title stays `Skatepark` |

Both breaks were local and are undone.

## What and why

Closes #1540

The web check now turns red when, after V in the ride:

- the page does not become WATCH within 60 seconds;
- the middle of the picture is blank, or stands still;
- the browser reports an error.

The other runs and checks are unchanged.

**Added time:** 121.6 s in CI's first run of this check ([job 160193707685](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/51816572846/job/160193707685)), before `c4053b4f`. The ride's 30 frames took 14.4 s in the same run. On `c4053b4f` it took 38.1 s in CI (run 51823293806): load 0.6, ride 0.1, open 0.3, frames 6.5, pictures 29.8; the ride's 30 frames took 11.1 s there.

What the time goes to, on two cores of a cloud machine, with the same site and the old and the new check after each other:

| Part | Before | `c4053b4f` |
| --- | ---: | ---: |
| Loading the page until the ride's title | 2.2 s | 2.1 s |
| 5 frames of the ride | 0.8 s | 1.0 s |
| V until the title says WATCH | 1.3 s | 1.1 s |
| 20 frames of WATCH | 3.3 s | 3.3 s |
| 4 pictures | 3.8 s | 1.2 s |
| Whole check | 11.6 s | 9.1 s |

WATCH kept drawing while a picture was taken, and each picture waited through 7 to 9 more slow frames. The check now holds the frames back during a picture.

CI's 121.6 s was not reproduced here. A processor slowed to about half gave 22 s, in the same proportions. The pictures are the likely cause in CI too, because every other part grows in step with the ride's run, and the next run's line agrees: 29.8 of its 38.1 s went to the four pictures, about 7.5 s each, where Playwright allows 30 s.

When WATCH never opens, the check takes about a minute longer to say so.

**Rider-along, in its own commit:** the root README did not mention WATCH. Skatepark's section now says what you see there and how to open it: the WATCH button, V, or `kinetra_skatepark --watch`.

## Verification

Risk level: Full (`verify_impact.py`), because of `README.md`, which `kinetra_capture_tests` reads. `tools/web/web_smoke.mjs` alone is Docs.

On `c4053b4f`, with the base `origin/integration/262-skatepark-parks`. The site was built here from `1968911b` with Emscripten 7.0.3, CI's version (no C++ differs), because this machine may not download the run's artifact:

- `node web_smoke.mjs <site> --site`: 45 passed, 0 failed, in 1 min 24 s; the WATCH check took 7.8 s of it.
- `node web_store.mjs build-web`: passed.
- `check_docs.py`, `check_comments.py --root .` and `check_copies.py`, each from `external/Kinetra/tools`: passed.
- The tester's breaks, built again in a local copy of WATCH and run against the old and the new check. Both give the same red checks for each:

| Break | Result |
| --- | --- |
| None | Green |
| The scene stands still while the rider's numbers run on | Red: *the picture moves* |
| The riders stop | Red: *the picture moves* |
| WATCH's `advance` does nothing | Red: *the picture moves* |
| WATCH goes back to the ride after 3 frames | Red: *the picture moves* |
| The park is not drawn, the riders are | Red: 910 colors |
| Nothing of the scene is drawn | Red: 269 colors |
| V does nothing | Red: the title stays `Skatepark` |
| Drawing WATCH throws | Red: `CppException` |
| The browser stops asking for frames, during the ride | Red: the title stays `Skatepark` |

Not run again: "the title says WATCH, the ride is drawn".

Earlier, on `0c97bdcf` with the base `origin/integration/262-skatepark`: `ctest --preset dev -R '^kinetra_capture:'`, 35 of 35 passed; `check_logic_io.py`, `check_math.py` and `check_test_input.py` passed.

Did not run: the `graphics` preset, clang-format and clang-tidy, because no C++ changed. Browser here: Chromium with Playwright 1.63.0; CI uses 1.55.0.

## Review notes

- Known gap: a WATCH that draws the park without riders still passes this check; `watch_picture_tests.cpp` checks the drawn rider natively.
- `README.md` is shared: one paragraph changes, under *Skatepark*.
- The check waits up to 60 seconds for each step and has no fixed frame count, so a slow machine makes it slower. A step over 60 seconds, or a picture over Playwright's own 30, still turns it red.

### For the next worker

- `--watch` works only with `kinetra_skatepark`. On the web page, WATCH opens with V or its button.
- A cold build of the page takes about 7 minutes with `-j2`, and under a minute after one changed file.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEsPGbXoERtgVmvRuZ) · [tester](https://claude.ai/code/session_01X7aQDFNunpQ1hL1aQhrMmb) · [orchestrator](https://claude.ai/code/session_01X7aQDGWKJpN5LGYcuUrtDc)

Effort: 177.3k tokens written (≈ 273 pages) · 31.3M read · $22.18 at 2026-12 prices, 18:15 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnN5rc5voKPtg7zYwZ","role":"manager","written":177258,"read":31345703,"usd":22.18,"model":"opus","at":"2026-12-25T18:15:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
