# feat(capture): a tour chapter on Evo's camps, and the text and clips of v0.2.0

*Pull request [SMB-M87/Kinetra-Lab#566](https://github.com/SMB-M87/Kinetra-Lab/pull/566), merged 2026-12-05 from `ccr-6821ee78-sc1qfp`.*

## Problem

On 2026-12-05 the user asked for **a new version with a new video** once Evo's world builds (#263). Since `v0.1.0`, `main` gained the rift's tools (#554, #557), food in patches (#561), camps and fire (#562), huts, fields and carts (#563), diligence (#564) and the launcher's row for a meadow with camps (#565). None of it is in the tour, there is no text for the version, and the README shows a habitat page of four rows where there are seven.

Goals, the first two steps of [making a version](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/release/README.md#making-a-version):

1. The tour shows the settling meadow, so the version's video has something new to show.
2. `docs/releases/v0.2.0.md` and its row in the overview.
3. The README's captures show the state the version describes.

Non-goals: the tag (the user's, after watching the preview), the upload, and a video of only the differences (#487, not built: the workflow renders the full tour).

## Decisions

Made by the agent, as #263 leaves them to it.

| Decision | Choice | Why |
| --- | --- | --- |
| Where the chapter goes | At the end of the Evo part, after the maze with hunters, started from the launcher's row on the list's second page | The earlier chapters and the thumbnail's four moments keep their times, and the tour starts it as a viewer would |
| How seven minutes fit | UPS up four clicks, sixteen times as fast, during the two lines about fire and the crafts, then back for the pointer on a hut and a field | In the launcher's world (seed 42) the first fire burns after 68 s, the first hut stands after 280 s and the first cart is made after 438 s |
| What the script checks | It stops the render when no fire burns, no hut or field stands or no cart was made by the time the picture points at them | What the voice claims, the script checks, as for the tribe that takes over the first meadow |
| The description's limit | The opening and closing summaries lose what the description's introduction and links already say | With an eighteenth chapter the description was 5,146 characters and `tour_text.py` refuses over 5,000, so the *Tour* workflow would have failed. It is 4,979 now |
| A new README clip | `evo-camps-clip.gif`: the launcher's meadow with camps, eight simulated minutes in twelve seconds | A version is the moment captures are refreshed, and none of the four Evo clips shows a camp |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| The Evo part plays to its end with the new chapter and its guards | A trial render of the part, with frames looked at | Full (the tour itself) |
| The description fits the platform | `tour_text.py description` on the chapters of `v0.1.0` with the new one added | Targeted |
| The capture tool and the launcher still pass | `kinetra_capture*`, `kinetra_menu`, `kinetra_runtime` in the `graphics` preset | Targeted, then CI |
| The release text becomes a release body | `tools/release/release_text.sh v0.2.0` | Targeted |
| The docs hold | `check_docs.py` | Docs |

## What and why

- **Tour.** A chapter *Evo: camps, fire and a village*, about eighty seconds: wood and stone carried to camps, a fire found and what its light does, the crafts that follow, the pointer on a hut and a field, and a last line on diligence, the trait that evolves. The Evo part grows from 160 to 243 seconds.
- **Text.** `docs/releases/v0.2.0.md` says what is new in plain language, how to try it, what the measurements showed and, for programmers, how it is built. The overview's row says *Not tagged yet*.
- **Captures.** `launcher-evo-habitats.png` again, and the new `evo-camps-clip.gif` with its row in the README, its command in the media guide and the changes that make it stale.

Part of #263.

## Verification

Local, Ubuntu 24.04 with GCC 13:

- Trial render of the Evo part (`kinetra_capture --tour - --transcript … evo` into ffmpeg): 14,530 frames, 242 s, no guard stopped it; played again with the final wording, 14,582 frames, 243 s. Seven frames of the new chapter were looked at: the launcher's second page, the meadow at its start, five fires after 231 simulated seconds, and at the pointer's hut 6 fires, 18 huts, 6 fields and 11 carts. One fault was found that way and repaired: the voice said that no hunter comes into a fire's light, while the picture showed hunters in it. The rule is that none smells or catches a grazer there, and the line and the release text now say so.
- `tour_text.py description` on the chapters of `v0.1.0` plus the new one: 5,146 characters and refused before the summaries were shortened, 4,979 after.
- `ctest --preset graphics -R 'kinetra_capture|kinetra_menu|kinetra_runtime'` with offscreen SDL and software Mesa: 58 of 58 passed.
- `tools/release/release_text.sh v0.2.0` prints the body with its seven links pointed at the tag.
- The clip was recorded twice and came out byte for byte the same; its counts at 358 simulated seconds are those of the tour's launcher world at 359 (49 grazers of one tribe, 13 hunters, 1,157 births, 6 fires, 4 huts, 1 field), so it shows the launcher's row. Both refreshed captures were looked at.
- `tidy_changed.py --base origin/main`: 1 run clean. Pinned clang-format 23.1.5, `check_docs.py`, `check_math.py`, `check_copies.py`, `git diff --check`: clean.
- Pending: the pull request's CI gate, and after the merge the *Tour* workflow on `main` with `v0.2.0`, which renders the whole tour and writes the description for real.

## Review notes

Own review of the diff against `main`:

- The numbers in the release text are those of the README's tables (#563, #564); none is new here.
- The voice's "almost half as many grazers again" is 82 against 56, the eight-seed means with hunters.
- The description has 21 characters left. The capture tool's README now says so: the next chapter needs a short summary and room made in the others, until #487 gives a version a video of its own changes.
- The clip uses seed 42 where the other Evo clips use seed 1: with hunters, seed 1 stays at fire for ten minutes, and seed 42 is the world the launcher's row starts.
- Not rendered here: the whole tour with its voice (forty minutes; the workflow does it), so the chapter list of the full video is checked only by the sum above.
- `v0.1.0` was tagged today and the rule is one version a day at most, so the tag can come tomorrow at the earliest. The agent does not tag.

Sessions: https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

https://claude.ai/code/session_01PNJvEkK3jvn9cMCEmooDPi

---
_Generated by [Claude Code](https://claude.ai/code)_
