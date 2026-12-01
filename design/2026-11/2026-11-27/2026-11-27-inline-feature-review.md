# Author review in the feature cycle

*Moved from [`docs/design/2026-11-27-inline-feature-review.md`](https://github.com/SMB-M87/Kinetra-Lab/blob/053389ea082922c5bf76d7cd47861bcb477f57f9/docs/design/2026-11-27-inline-feature-review.md) at commit 053389e.*

Status: implemented · Branch: `docs/inline-feature-review`

The [shared workflow](https://github.com/SMB-M87/Kinetra/blob/a312a547240437d026234d1756538aaa651368ee/docs/workflow.md) has the implementing session plan the affected scenarios, test critical regressions and review the complete change before pushing. The user can request an independent review.

## Lab adoption

Update the Lab guide, contributor README and pointer instructions to match the shared rules. The warning for a Lab PR that points to a Kinetra branch explains the existing merge order and full CI. Its condition and exit status are the same.

Merge the shared Kinetra workflow first. Lab adopts it through the regular pointer update after open changes to the pointer have merged.

## Verification

`python3 external/Kinetra/tools/check_docs.py` and `git diff --check` passed. The CI workflow matched its base with the warning and its comment removed. The shell step passed `bash -n`. Full verification runs on the pull request.
