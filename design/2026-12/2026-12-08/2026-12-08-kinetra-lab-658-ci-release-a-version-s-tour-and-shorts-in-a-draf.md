# ci(release): a version's tour and shorts in a draft Video release

*Pull request [SMB-M87/Kinetra-Lab#658](https://github.com/SMB-M87/Kinetra-Lab/pull/658), merged 2026-12-08 from `ccr-0a1a47df-wwn4zb`.*

## What and why

A version's videos leave the public's sight. The public release holds the zip and the text. A draft release *Video vX.Y.Z* holds the tour and the version's shorts, written in the release's pull request (ten or more when there is that much to show). The user posts from it at their own pace. Asked by the user on 2026-12-08, after the shorts of #657.

Kinetra: SMB-M87/Kinetra#248 (the release-review skill), which merges first.

## Problem

A version's release on GitHub holds its zip and also its tour video, and the video waits for approval in the public pre-release `tour-preview`. Everyone who follows the repository sees the MP4s, and the shorts of a version have no place of their own beside the draft *Shorts week 1*. The user wants the public release to hold only the files to try. The tour and the version's shorts should go to a hidden place, so the user can post them at their own pace. Every version should come with shorts, about ten or more, written in the release's pull request.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a version's videos go | A **draft** release *Video vX.Y.Z* per version (tag name `video-vX.Y.Z`, never created): the tour, its texts and thumbnail, and every short with its cover and subtitles | A draft is seen only by people with push access, has no tag and notifies no one. The user downloads from it on a phone (the user's choice of 2026-12-08) |
| The public release | Only the zip and the text; `release.yml` already writes both and opens the discussion, so `tour.yml` no longer touches it | Fewer MP4s for the public (the user's wish) |
| The preview | `tour.yml` by hand renders into the version's draft instead of the pre-release `tour-preview`, and removes that pre-release and its tag once | `tour-preview` becomes a draft (the user's choice) |
| v0.2.0 | Its tour stays public in release v0.2.0 and is **copied** into *Video v0.2.0*, with the ten shorts. A dispatch for a version whose published release already holds the tour copies those files instead of rendering | A released version's video is the one that was approved, and links to it keep working (the user's choice) |
| The draft's text | One body with a section per workflow (`<!-- tour -->`, `<!-- shorts -->`), each replaced only by its own workflow; `tools/release/video_draft.py` splices it | Two workflows write one draft without overwriting each other |
| Finding the draft | By its title, the oldest first | A draft is not found by its tag, and the list may give its tag as `untagged-...` (the bug fixed in #657) |
| Shorts per version | `tools/capture/shorts/<v0_2_0>/` holds a version's `catalog.py` and `shortNN.py`; the pipeline (`cut.py`, `shoot.py`, `voice.py`, `film.sh`) stays shared. The release's pull request writes the next version's folder, aiming at ten or more shorts and fewer when there is less to show (the user's choice) | Like `tools/capture/releases/v0_2_0`: one version's story, one folder |
| The shorts at a tag | `shorts.yml` also runs on a tag `v*` and renders all of that version's shorts into its draft; a version without a folder gets none, with a notice | Two renders of a commit give the same frames, so rendering again costs only runner time and the shorts are always of the tagged commit |
| The old *Shorts week 1* drafts | Left for the user to delete by hand | An agent session may not delete releases |

## Test plan

| Goal | Check |
| --- | --- |
| The shorts still render after the move | `film.sh build-graphics … v0.2.0 02` locally: the same checks pass and the MP4 is produced |
| The draft's sections | `video_draft.py` on an empty body, a body with the other section, and a body with the same section: each keeps the other section |
| *Video v0.2.0* | Dispatch *Tour* with v0.2.0 on this branch: the tour is copied from release v0.2.0, not rendered. Dispatch *Shorts* with v0.2.0 and all: ten shorts in the same draft. Both sections in the body, 5 + 30 files |
| The public preview is gone | After the *Tour* dispatch, `tour-preview` has no release and no tag |
| The tag path | Read through, not run: a tag would publish a version. The steps that a tag runs use the same helper as the dispatches |
| Docs | `check_docs.py`, `check_copies.py`; the release README's steps, diagram and rules match the workflows |

## Verification

| Check | Result | Note |
| --- | --- | --- |
| `film.sh build-graphics … v0.2.0 02` locally, from the new folder | passed | Same checks, the same 31.8 s; the patches came off again |
| `video_draft.py` splice | passed | Empty body, the other section present, the same section again, a body without markers: the other section kept each time, the commit read back per section |
| `python3 tools/capture/shorts/v0_2_0/catalog.py`, pyflakes, `bash -n`, the workflows parse as YAML | passed | |
| `check_docs.py`, `check_copies.py --base origin/main` | passed | `tour-preview` stays named once, in the release README's history sentence |
| *Shorts* on this branch, v0.2.0, all | pending | |
| *Tour* on this branch, v0.2.0 (copy, removes `tour-preview`) | waits for the user | It deletes the public pre-release `tour-preview` and its tag, so it waits for the user's go |
| CI gate | pending | |

## Review notes

- The tag path is read through, not run: a tag publishes a version.
- On a tag the shorts render again, even when the draft holds this commit's; two renders of a commit give the same frames, so only runner time is spent.
- The two drafts *Shorts week 1* from #657 stay until the user deletes them; this session may not delete releases.

Sessions: https://claude.ai/code/session_01X7aQDFvHBer3KZnWVLyuA9

https://claude.ai/code/session_01X7aQDFvHBer3KZnWVLyuA9

---
_Generated by [Claude Code](https://claude.ai/code)_
