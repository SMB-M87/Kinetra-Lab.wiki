# ci(release): attest the zip, group release notes by label, label pull requests

*Pull request [SMB-M87/Kinetra-Lab#870](https://github.com/SMB-M87/Kinetra-Lab/pull/870), merged 2026-12-11 from `ci/529-attestations-release-notes`.*

## Problem

A Windows zip of Kinetra-Lab could not be traced to the commit and run that built it, and the list of a version's pull requests that GitHub writes into its release came out as one flat list, because no pull request carried labels to group by.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Open question: generated notes for `main-build` too? | Only `v*` releases (previews included) | `main-build` no longer exists: the user ended it on 2026-12-05 (#558), so a push to `main` publishes nothing. `release.yml` already asks GitHub for the list of every `v*` release; `.github/release.yml` now groups it. |
| Open question: relation to #504 (release builds less often) | Independent; no change for #504 | #504 settled that a merge only cross-builds the zip as a check and a version is the only release. The attestation is a step of the `package` job, so it follows whatever trigger #504 or a later change gives that job. |
| Which zips are attested | Every zip `package` builds, a branch's artifact too | The issue asks for *every* zip to be traceable; a run's artifact is the way to try `main` between versions. Free for a public repository; one Sigstore entry per build. |
| Where the attestation runs | In `package`, right after `package_windows.sh`, before the upload | The publish job uploads exactly that artifact, so the release's zip is the attested one. The JS action runs in the `ubuntu:24.04` container as `upload-artifact` already does there. Job permissions: `contents: read`, `id-token: write`, `attestations: write`. |
| Announcement step of the issue | Nothing to do | `release.yml` already opens the version's discussion in *Announcements* with Kinetra's `discussion.py` (#585, #764). |
| Labeler trigger | `pull_request_target`, no checkout | As actions/labeler asks: a token that may label, also on a fork's pull request, with the rules read from the base branch; no code of the pull request runs. Consequence: this pull request is not labelled by its own labeler, and the first labelled pull requests are those opened or pushed after the merge. |
| Engine label | `with-kinetra` on a change of `external/Kinetra`, no new label | In Lab the engine arrives as a pointer move; the existing label already means "also Kinetra's work", and no label has to be created by hand. Kinetra's own areas (`area:runtime`, …) count as engine when set by hand. |
| Kind labels | `bug`, `enhancement`, `documentation` from the branch type `fix/`, `feat/`, `docs/` | Branches follow `<type>/<topic>` (Kinetra's workflow), so a fix is known without reading the pull request; existing labels, no new ones. |
| Order of the groups | New in the labs, Engine, Fixes, CI and tools, Documentation, Other changes; labs and engine exclude `bug` and `documentation`, CI excludes `documentation` | GitHub puts a pull request in the first group that takes it. The issue's order (labs, engine, fixes, documentation, CI) would put a `ci/` branch that also touches `docs/` under Documentation; with the excludes a fix in Evo is a fix, a `docs/` branch about Evo is documentation, and a CI change with its docs is CI. |
| `area:tools` | Any change under `tools/`, also capture and release | Labels are only added and a pull request lands in one group; excluding subfolders would need extglobs the labeler's matcher may not take. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The four YAML files parse | `yaml.safe_load` on each | Docs |
| Action inputs exist in the pinned majors | read `action.yml` of `actions/attest-build-provenance@v4` (`subject-path`) and `actions/labeler@v7` (config format `changed-files` / `head-branch`, rules read at `github.context.sha`) | Docs |
| Links and copies | `check_docs.py`, `check_copies.py --base origin/main` | Docs |
| The attestation is made on a real build | one `workflow_dispatch` of `release.yml` on this branch (no tag, publishes nothing): `package` attests the zip; the attestation read back by digest names the run, the workflow and the commit | Full, done before merge |
| The labeler labels | the first pull request opened after the merge gets its `area:` labels | after merge |
| Grouped notes | the next `v*` release's folded list is grouped; or before that, `gh api -X POST repos/SMB-M87/Kinetra-Lab/releases/generate-notes -f tag_name=v0.3.0 -f target_commitish=main` on labelled pull requests | after merge |

## What and why

Closes #529

The issue's *First step*:

- **Attestation**: `release.yml`'s `package` job attests `Kinetra-Lab-windows-x64.zip` with `actions/attest-build-provenance@v4`. Anyone checks a download with `gh attestation verify Kinetra-Lab-windows-x64.zip --repo SMB-M87/Kinetra-Lab` ([check a download](https://github.com/SMB-M87/Kinetra-Lab/blob/ci/529-attestations-release-notes/tools/release/README.md#check-a-download)); `SECURITY.md` points there.
- **Release notes**: `.github/release.yml` groups GitHub's generated list (which `release.yml` already folds below every version's text) into New in the labs, Engine, Fixes, CI and tools, Documentation, Other changes.
- **Labels**: the new `Labeler` workflow (`.github/workflows/labeler.yml`, rules in `.github/labeler.yml`) gives each pull request its `area:` labels from its paths, `with-kinetra` for the pointer, and its kind from its branch.
- **Announcement**: already there (decisions).
- Docs: `tools/release/README.md` (new *Check a download*, *Release notes*, the diagram and the publishing list), `.agents/README.md`'s index, `SECURITY.md`.

No tag, release or discussion was made by hand, and no release run was started.

## Verification

- Level: Full by `verify_impact.py` (`.github/` paths); no C++ or packaging script changed, so no local build. `release.yml` itself runs only after the merge or on a tag.
- `python3 -B external/Kinetra/tools/check_docs.py`: all links resolve in 60 files.
- `python3 -B external/Kinetra/tools/check_copies.py --base origin/main`: 0 places.
- [Run 48870600928](https://github.com/SMB-M87/Kinetra-Lab/actions/runs/48870600928), `workflow_dispatch` on this branch at 03f47152, input `tag` empty (the orchestrator's go): `package` succeeded, `publish` skipped. The attest step: "Attestation created for Kinetra-Lab-windows-x64.zip@sha256:a4e41b8e…d9fe", signed with the public Sigstore instance ([Rekor entry](https://search.sigstore.dev?logIndex=4352923876)), stored as [attestation 80018111](https://github.com/SMB-M87/Kinetra-Lab/attestations/80018111). `gh api repos/SMB-M87/Kinetra-Lab/attestations/sha256:a4e41b8e…` returns it, and its provenance predicate names the workflow `.github/workflows/release.yml` at `refs/heads/ci/529-attestations-release-notes`, the commit `03f471527c4f6e4fe712dd5bdd68436e2a802308` and the run's attempt 1. `gh attestation verify` on the zip itself was not run: this session's network refuses the artifact's download host, so the check of a downloaded file stays for the first person who downloads one.
- YAML parse of the four files: ok. actionlint could not be installed in this session, so CI and the first runs after the merge check the workflows' semantics.

## Review notes

- Look at: the `package` job's new `permissions` (job-level permissions replace the workflow's `contents: read`, so `contents: read` is repeated) and the attest step inside the container; the labeler's `pull_request_target` with no checkout; the group order and excludes in `.github/release.yml`.
- Pull requests merged before this have no labels and land in *Other changes* of v0.3.0's list unless labelled by hand.
- **Follow-up in Kinetra** (this session cannot write there): `docs/github.md`'s table still says of Releases "provenance and notes planned (SMB-M87/Kinetra-Lab#529)" (line 52); after this merges it should say the zip is attested and the notes are grouped by label, and the *Pull requests* row (line 49) can say that Lab's pull requests carry `area:` and kind labels from the labeler.
- The review's dispatch of `release.yml` on this branch ran once, after the orchestrator allowed it (Verification).
- **For the next worker:** this session's `gh api` could not read other repositories (actions/*), but `git ls-remote --tags` and a shallow `git clone` of a public action work to check its latest major and inputs. Installing tools with pip was refused by the permission check.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkNrSJF88ozdQB544H) · [orchestrator](https://claude.ai/code/session_01PNJvEm9djAxUXTaRV54rei)

Effort: 37.0k tokens written (≈ 57 pages) · 10.7M read · $3.77 at 2026-12 prices, 20:43 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkNrSJF88ozdQB544H","role":"worker","written":36996,"read":10671675,"usd":3.76715688,"at":"2026-12-11T20:43:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
