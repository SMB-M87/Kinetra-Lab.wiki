# fix(skatepark): parks that open again, GIF with a second finger, and fewer draws (train of seven steps)

*Pull request [SMB-M87/Kinetra-Lab#1752](https://github.com/SMB-M87/Kinetra-Lab/pull/1752), merged 2026-12-26 from `integration/262-skatepark-parks`.*

## What and why

Closes #1610

Closes #1611

Closes #1615

Closes #1540

Closes #1630

Closes #1631

Closes #1535

Part of #262. Seven repairs to Skatepark's parks, buttons and drawing, each tested and reviewed as a step of its own.

**For a player:**

- **A park you build can always be opened again.** The builder refuses a place where a part would make the park too large to open. A park saved over the limit before this change stays as it is: the file is kept, and opening it is still refused.
- **An unsaved park survives a storage that fails for a moment.** GO ON WITH IT says that the saved park could not be read, and the question stays, so you can try again and end with one park, not two.
- **A park file with a floor that lies wholly under the grass is refused** with that reason. BUILD could not make such a park, so this only reaches files changed outside the application.
- **GIF answers another finger while your thumb steers**, in the ride, WATCH, BUILD and YOUR PARKS.
- **FRAME TIMES no longer lies over the buttons** on a phone narrower than 372 pixels.

**For a developer:**

- The text and panels on the screen take 2 draws a frame in RIDE, WATCH and BUILD, where they took 19 to 55. The look does not change.
- The browser check now opens WATCH and fails when it stays blank, stands still or reports an error.

## Steps

| Step | Issue | Pull request |
| --- | --- | --- |
| What the builder allows can be opened afterwards | #1610 | #1702 |
| The question about an unsaved park survives a store that fails for a moment | #1611 | #1717 |
| A floor wholly under the grass is refused | #1615 | #1718 |
| The browser check opens WATCH | #1540 | #1699 |
| The buttons of RIDE stay off FRAME TIMES on a narrow phone | #1630 | #1720 |
| GIF answers another finger while the thumb steers | #1631 | #1709 |
| Text and panels in two draws | #1535 | #1704 |
| `main` at `45c41c46`, with the lit scene and Evo's own creature | | Merged in here, without a conflict |

## Decisions

Each step's description holds its decisions. These two reach furthest:

| Decision | Choice | Why |
| --- | --- | --- |
| A saved file whose floor lies wholly under the grass | Refused with a reason; the file stays and is not repaired | Keeping the grass off needs a dent in the land, which changes what riders roll on. The orchestrator decided this with the user's leave of 25 December 2026; **the user can overrule it** |
| Where the draws are saved | Lab draws all panels first and lets the words wait (`ScreenWords`) | It needs no change in Kinetra. SMB-M87/Kinetra#951 can make it unnecessary |

## For the user to look at

1. **GIF with a second finger.** *To see it:* on a phone, hold the stick in the ride or in WATCH and tap GIF with your other hand.
2. **How much faster a phone draws is not measured.** The number of draws is; the milliseconds need a run on your phone, with FRAME TIMES on.
3. **#1741 needs a choice:** what happens when the saved park stays unreadable. Now GO ON WITH IT keeps refusing, and you can only build again after THROW IT AWAY, which deletes a copy that can still be read. Before this change that copy opened as a new park. Advice: after a second refusal the copy opens as a new park again.

## Verification

Risk level: Full (`verify_impact.py`)

CI builds and tests the head in full: Linux, Windows and web. The local runs below are at `bb0dc2c2`, with `main` at `45c41c46`; after it only the tester's four tests were added (`a8918ab5`).

| Check | Result |
| --- | --- |
| Full CI run at `bb0dc2c2` and at `a8918ab5` | Green |
| [Tester](https://github.com/SMB-M87/Kinetra-Lab/pull/1752#issuecomment-8079569728) | No findings; 4 tests on the steps together, each seen to fail with its code broken |
| [Reviewer](https://github.com/SMB-M87/Kinetra-Lab/pull/1752#pullrequestreview-6511298481) at `a8918ab5` | Ready to merge; four optional nits, three carried out in this description |
| `cmake --build` of `dev`, `graphics` and `web` | No warnings from the code |
| `ctest --preset dev-fast` | 4784 of 4784, in three parts |
| `ctest --preset graphics -LE '^(soak\|slow)$' -j 4` | 5434 of 5435, see below |
| `ctest --preset graphics -L '^(soak\|slow)$' -j 4` (Release) | 52 of 52: Skatepark 25, the rest 27 |
| `ctest --preset dev -R <the skatepark rows>`, `soak` and `slow` included | 969 of 969 |
| `web_smoke.mjs --site`, `web_store.mjs` | Passed. The new check of WATCH sees 4808 colors with the lit scene and wants 1500. It takes 8 s locally and 34.9 s in CI |
| clang-format, `tidy_changed.py`, `check_math.py`, `check_comments.py` and the other checks of `verify_impact.py` | Clean |

**One local test fails, and it fails on `main` too.** `kinetra_capture_release_stream` checks v0.3.0's film shot `stream`: it finds 3 moving creatures near the rock and needs 5. It fails the same way in a Release build of `main` at `45c41c46`. Nothing here touches Evo or the captures, and CI does not run this test. #1627 describes it, and #1749 repairs that shot for its own train.

## Review notes

Filed, not repaired here: #1740 and #1741, SMB-M87/Kinetra#951 and SMB-M87/Kinetra#952.

### For the next worker

- `tools/verify/impact.md` also changes in the train of #1749; whichever lands second merges `main` in again.
- The counts of draws in `screen_draws_tests.cpp` are exact for the screen, so one extra draw there fails them. The draws of the 3D scene are only checked to be more than 0.
- After the merge one writer brings the wiki up to date for all seven steps. Wrong or incomplete by then: `Skatepark-build.md` line 109, `Skatepark-look.md` line 53, `Skatepark-parks.md` lines 81 and 120, and `Skatepark-building.md` line 65.
- In `tools/web/web_smoke.mjs` a picture takes about 8 s in CI and Playwright stops it at 30 s, which would end the script before the later checks. `timeout: 60000` in `page.screenshot` would give it room; left for the next change there.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkuqkQVzJWCe6Whmk7) · [tester](https://claude.ai/code/session_01PNJvEoRJcQhu4kaYZXBHbf) · [reviewer](https://claude.ai/code/session_01PNJvEpPzFeAzUkFZNBT4HB) · [previous manager](https://claude.ai/code/session_01PNJvEmEgq4KSvkKSi7rj9c) · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW)

Effort: 39.2k tokens written (≈ 60 pages) · 10.9M read · $8.47 at 2026-12 prices, 00:44 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkuqkQVzJWCe6Whmk7","role":"manager","written":39191,"read":10886883,"usd":8.47,"model":"opus","at":"2026-12-26T00:44:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
