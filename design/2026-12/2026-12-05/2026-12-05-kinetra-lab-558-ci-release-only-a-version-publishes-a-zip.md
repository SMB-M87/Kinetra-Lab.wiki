# ci(release): only a version publishes a zip

*Pull request [SMB-M87/Kinetra-Lab#558](https://github.com/SMB-M87/Kinetra-Lab/pull/558), merged 2026-12-05 from `ci/release-only-versions`.*

## Problem

Every merge to `main` that could change the Windows zip refreshed a pre-release `main-build`, next to the releases of versions. The releases page so held a download without a number, a text or a video, replaced several times a day, and the README sent readers to it. With the first version's tour on YouTube the user wants the page to show one thing only: versions, each with a new video and a new zip, so that the changes can be followed from one to the next.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What is released | A version only: its text, its video and its zip. The pre-release `main-build` ends | The user's decision of 2026-12-05: a release is a new video and a new zip. It answers the release half of #504 |
| What a version's video shows | From the second version on, only what differs from the video before | The user's decision of the same day; it was the rule already, now with its reason. Making such a video from the scenes of the changes is #487, not built |
| A push to `main` | Still cross-builds the zip when the push can change it, as a check, and publishes nothing | Without it a break of the MinGW cross build first shows at a version's tag, after the user approved the video of that commit |
| What the push is compared with | `main` as it was before the push (`github.event.before`) | The commit of the `main-build` tag was the base, and that tag goes |
| Runs that wait for each other | Only the runs of one tag. A run for a branch stands alone, by its commit | Of the runs in one group GitHub keeps one waiting and drops it when another arrives. With the push before as the base, a dropped run would leave its push unbuilt |
| `tour-preview` | Stays, as the one pre-release | The user watches a version's video there before the tag |
| The README's download | `releases/latest/download/Kinetra-Lab-windows-x64.zip` | A fixed link that follows the newest version |
| The pre-release `main-build` that exists | Removed by hand after this merge | The workflow no longer touches it |
| The Windows jobs of CI, the other half of #504 | Unchanged | Not part of this decision |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A run for a branch builds the zip and publishes nothing | The *Release* workflow dispatched on this branch: `package` passes, `publish` is skipped as a job | CI run |
| The workflow is valid with the new concurrency group and conditions | GitHub accepts the dispatch and starts the run | CI run |
| A push is compared with `main` before it; an unknown commit before it builds | `needs_build.sh` by hand on four real pushes of today and on a base of zeros | By hand |
| A push to `main` runs the check and leaves the releases alone | This pull request's own merge: its run on `main`, and the releases page after it | CI run, after the merge |
| A version's tag publishes its zip | Not run: an agent sets no tag. The publish step is unchanged; only its condition moved from the step to the job | Not covered |

## What and why

Part of #504

- `.github/workflows/release.yml`: the `publish` job runs for a tag `v*` only, and the step that refreshed `main-build` is gone. The `changes` job compares the push with `main` before it. The concurrency group is the tag for a tag and the commit for a branch.
- `tools/release/README.md`: where to download, how the zip is published, when a version is made (a release is always a text, a video and a zip), and what `tour-preview` is.
- `README.md`: the download link is the newest version's zip.
- `docs/releases/README.md`: nothing is released between two versions, and a later version's video shows only what differs from the video before.

## Verification

- The *Release* workflow dispatched on this branch ([run 47556616294](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/47556616294)): GitHub accepted the workflow with its new concurrency group, `package` passed (the cross build, the import check, the zip as an artifact of the run), and `changes` and `publish` were skipped. The releases page after it holds `tour-preview` and `main-build` as before the run.
- `tools/release/needs_build.sh <main before the push> <the pushed commit>` by hand on merges of `main`: `true` for #556 (`README.md` and `docs/media/`), for #555 (a pointer move with Kinetra's `README.md` and a GIF) and for #551 (code); `false` for #535 (a pointer move over Kinetra documentation) and #525 (documentation). A base of forty zeros, as a push without a commit before it gives, prints `base ... is not a commit here` and `true`.
- `python3 external/Kinetra/tools/check_docs.py`: all links resolve in 32 Markdown files.
- This pull request's checks: `linux (build)`, `linux (clang-tidy)`, `windows (UCRT64)` and `windows (CLANG64)` passed.
- Still to see after the merge: its own run on `main`, which builds (it changes `README.md`) and must leave the releases as they are.

## Review notes

- The README's download link gives a 404 until the first version exists: `v0.1.0` waits for its tag, which the user sets on GitHub's page.
- `v0.1.0`'s tag runs the workflow of its own commit, `a0a76c3`, which is the one before this change. It publishes the version as before and does not touch `main-build`.
- A version's tag is the first real run of the publish job after this change.
- Kinetra's `docs/github.md` names `main-build` in its table of GitHub features; a pull request there follows.

Sessions: https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

https://claude.ai/code/session_01PNJvEkF4s1avyPiT2X6Rsb

---
_Generated by [Claude Code](https://claude.ai/code)_
