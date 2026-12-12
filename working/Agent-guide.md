<!-- wiki_publish: .agents/README.md -->
# Agent guide for Kinetra-Lab

*Published from [`.agents/README.md`](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.agents/README.md). Edit it there: this page is rewritten after every merge to `main`.*

**[Kinetra's agent guide](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide) applies here in full**: the cycle, verification, git, the engineering rules, documentation and skills. This file adds only what is specific to Lab; the root `AGENTS.md` only points here, because agents look for it there. Explicit user instructions take precedence.

## Table of contents

- [Where to read what](#where-to-read-what)
- [Scope](#scope)
- [Lab boundaries](#lab-boundaries)
- [Verification in Lab](#verification-in-lab)
- [Git with the engine submodule](#git-with-the-engine-submodule)
- [Documentation in Lab](#documentation-in-lab)
- [Evo's own rules](#evos-own-rules)
- [Functionality index](#functionality-index)

[Project overview](Project-overview) · [Documentation index](Home)

## Where to read what

Kinetra's pages live in the `external/Kinetra` submodule; if it is empty, run `git submodule update --init --recursive`. Kinetra's [routing table](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide#where-to-read-what) applies, with its paths under `external/Kinetra/`, and so do its reading rules. Start from Lab's agent map, `docs/agent-map.md`, for Lab's own files, and from Kinetra's, `external/Kinetra/docs/agent-map.md`, for the engine. The session's start hook writes both with `tools/agent_maps.sh`, and neither is committed; else run that script from Lab's root ([tool](https://github.com/SMB-M87/Kinetra/wiki/Tools#agent_mappy)). Plus:

| Task | Read |
| --- | --- |
| Pick a verification level | [Verification in Lab](#verification-in-lab), and `python3 tools/verify/verify_impact.py` for the branch's targets ([tool](Tools-verify)) |
| Lab targets and session flow | [System architecture](Architecture) |
| Work on one application | Its README and architecture page ([functionality index](#functionality-index)) |
| Work on Evo | [Evo's own rules](#evos-own-rules), which relax some of the rules here for `labs/evo` |
| Planned work, or record an idea | The issues of both repositories, by Kinetra's [rule](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide#development-cycle) (`roadmap` skill) |

## Scope

- Lab owns the applications (Demo, Dotio, i4sim), the bundled launcher executable `kinetra`, the developer tools in `tools/`, and their tests and media.
- The engine stays in Kinetra, by Kinetra's [boundary rule](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide#architecture-boundaries): a mechanism without a game rule moves there with a design document, even with one user. What is no engine topic and is shared by applications lives in `labs/shared`.
- **No mathematics in Lab.** Geometry, interpolation, random draws and raster functions exist once, in Kinetra; an application calls them, and a function Kinetra lacks is added there first. `python3 tools/math_check/check_math.py` ([mathematics check](Tools-math_check)) fails CI on a new case in `labs/*/src` or `labs/*/include`. Its allowlist holds the cases from before the check and only shrinks; a case that has to stay in Lab is an `exception` line with its reason, which the review judges. Evo may start a mechanism or its mathematics in its own folder ([Evo's own rules](#evos-own-rules)).

## Lab boundaries

Each application follows the [layer rule](https://github.com/SMB-M87/Kinetra/wiki/Conventions#layers-and-dependencies):

| Layer | Targets | May depend on |
| --- | --- | --- |
| Logic: headless rules, state, window-free input mapping and debug-menu rows | `kinetra_demo_logic`, `kinetra_dotio_logic`, `kinetra_i4sim_logic`, `kinetra_evo_logic` | `Kinetra::Simulation`, and `kinetra_lab/input.h` and `kinetra_lab/debug.h` |
| Presentation: session, panels, drawing | `kinetra_demo_presentation`, `kinetra_dotio_presentation`, `kinetra_i4sim_presentation`, `kinetra_evo_presentation` | Its own logic, `Kinetra::Runtime`, shared Lab helpers, `Kinetra::Launcher` for its menu widgets |
| Composition roots | `kinetra`, `kinetra_demo`, `kinetra_dotio`, `kinetra_i4sim`, `kinetra_evo`, `kinetra_sessions`, `kinetra_capture`, `kinetra_bench` | Presentation libraries, `Kinetra::Launcher`; `kinetra_evo` and `kinetra_sessions` also `kinetra_evo_school`, for the founders of a run; the four lab executables also `kinetra_sessions`, which runs a lab started alone in the launcher's loop; `kinetra_capture` also `kinetra_sessions`, zlib and, for the tribes the tour points at, `kinetra_evo_school`; `kinetra_bench` only the labs' experiment adapters in their test helpers (`kinetra_i4sim_bench_adapter`, `kinetra_dotio_bench_adapter`, `kinetra_demo_bench_adapter`) and `Kinetra::Experiment` |

- Input mapping that needs no window and the rows of a debug menu (`kinetra::DebugEntry` values) belong in logic, where they are tested headless. From `kinetra_lab`, logic includes only `input.h` and `debug.h`; `settings.h` and `session.h` need the runtime.
- A presentation never depends on the bundled launcher in `launcher/`. Applications never include each other's headers, with one exception: Evo's school (`kinetra_evo_school`) reads the other labs' logic through their public headers, privately and without changing them ([Evo](Evo#invariants-and-contracts)); shared Lab code is application-neutral: [labs/shared](https://github.com/SMB-M87/Kinetra-Lab/tree/main/labs/shared/include/kinetra_lab) (`kinetra_lab`) and its test helpers (`kinetra_lab_testing`).
- Every module has one `include/<name>/` (`demo`, `dotio`, `i4sim`, `kinetra_lab`, `launcher`, `capture`, `bench`) and a `src/` that mirrors it, by the [directory layout](https://github.com/SMB-M87/Kinetra/wiki/Conventions#directory-layout). Include as `"i4sim/simulation/simulation.h"`, never `../`.
- Logic builds and tests with `-DKINETRA_LAB_BUILD_RUNTIME=OFF`.
- i4sim needs nlohmann JSON (3.11+). Its blueprints in `labs/i4sim/blueprints/` are a data format: changing their fields is a contract change. CMake copies them to `i4sim-blueprints/` next to each executable that opens them.

## Verification in Lab

| Level | In Lab |
| --- | --- |
| Docs | `python3 external/Kinetra/tools/check_docs.py` |
| Targeted | `cmake --build --preset dev --target <targets>` and `ctest --preset dev -R '<regex>'` (configure once with `cmake --preset dev`) |
| Full | The targeted builds and tests of every changed area, then the pull request's CI gate on Ubuntu and on Windows with Clang, and with GCC too under the label `windows` ([when](Windows#continuous-integration)). Run `ci`, `headless`, `graphics`, `asan`, `fuzz`, `coverage` or `windows` locally only to reproduce a CI failure |

- **Keep it fast.** Verify locally only the suites the change touches (the impact table's targets and regex), and leave the rest to CI's gate; no full-suite runs or series of experiments per pull request. Run an experiment or a measurement only where a decision needs its answer, and report it in a line or a short table.

- The targets and regex of every area are in [Lab's table](Tools-verify-impact); `python3 tools/verify/verify_impact.py` reads the changed paths and prints the level and commands, or runs them with `--run`. A path no row covers is Full. Add a row in the commit that adds a suite, an executable or an area.
- Targeted: an application's logic, `labs/shared/`, the launcher's registrations, `tools/capture/`, `tools/verify/` and `tools/math_check/`. Full: any `presentation/`, the launcher loop, every `main.cpp`, the Windows build (`cmake/toolchains/`, Windows presets, `#ifdef _WIN32`) and the `external/Kinetra` pointer. Only a change to the WSL cross build also needs `cmake --workflow --preset windows` ([Windows](Windows)).
- A change to `labs/*/src` or `labs/*/include` also runs `python3 tools/math_check/check_math.py --base origin/main`, at every level; it reads only and takes a second.
- **CI's gate and main's checks.** A pull request's gate is the build (the `headless` and `ci` presets, without the tests labelled `soak` or `slow`, four at a time), [clang-tidy](Tools-tidy) on the changed C++ files, where any finding fails, and the Windows build in MSYS2 with Clang (CLANG64); the label `windows` adds the one with GCC (UCRT64), which `main` always runs ([when to set it](Windows#continuous-integration), [the watch of `main`](Tools-ci)). A cheap slice of each lab's standard experiment against its recording keeps the recordings in the gate (`kinetra_bench_standard:<lab>`), and the `ci` preset adds the graphics and smoke tests with software OpenGL and treats engine and Lab warnings as errors. The required `checks` status follows the gate's jobs, or the lighter documentation check when `changes` proves the build inputs unaffected. A push to `main` and a manual run also run the `asan` preset (AddressSanitizer and UndefinedBehaviorSanitizer over the headless tests but the soak runs), the `fuzz` preset (libFuzzer on i4sim's blueprint loaders, 20 seconds), the `coverage` preset with its [report](Tools-coverage) in the run's summary, the standard experiments for the [experiment history](Tools-bench-history) (job `bench`, which never turns `main` red), and the soak and slow tests (`ci-slow`, `windows-native-slow`); a failure there turns `main` red and is fixed in the next pull request. Label a test `slow` when it takes tens of seconds in Release. A check of a release's chosen scene is labelled `release-shot` instead: no CI run has it, the release shoot runs it ([v0.3.0](Tools-capture-releases-v0_3_0#decisions)). Before pushing C++, run `python3 tools/tidy/tidy_changed.py --base origin/main` after `cmake --preset tidy`; a change to a blueprint loader also runs `cmake --workflow --preset fuzz`.
- Kinetra's [rules for tests](https://github.com/SMB-M87/Kinetra/wiki/Testing#rules-for-tests) hold in Lab: every `Input` comes from a `kinetra::SyntheticInput`, and a click on a panel row takes its point from the panel (`row_point`, `screen_point`). CI's `linux` job runs `python3 external/Kinetra/tools/check_test_input.py launcher/tests labs/demo/tests labs/dotio/tests labs/i4sim/tests labs/shared/tests tools/capture`, which a change to those paths also runs locally.
- `tools/release/` and `release.yml` are Docs, plus the local cross build and `package_windows.sh` ([release tool](Tools-release#build-the-zip-locally)). `tour.yml` runs only by hand or on a tag: after a change to it, run it on the branch and read the run.
- Suites register cases as `<suite>:<case>`: select one with `-R '^<suite>:'`, skip the long ones with `ctest --preset dev-fast` (the `dev` preset without the `graphics`, `soak`, `slow` and `release-shot` labels). Do not add `-LE` to a preset with its own exclude, such as `dev` or `release`: the preset's exclude wins and the labelled tests run anyway. For a quick targeted run of i4sim's large factories, use the `release` preset.
- **Docs-only pull requests** in Lab also cover a pointer whose Kinetra range holds only Markdown, `docs/`, `.agents/`, `.claude/`, `.codex/config.toml`, `.github/` or `tools/`. So do issue forms in `.github/ISSUE_TEMPLATE/`; the rest of `.github/` is Lab's CI and builds. CI's `changes` job (`tools/release/needs_build.sh`) then runs only the docs check, except when the change touches `README.md`, `docs/media/`, `labs/i4sim/blueprints/` or `labs/evo/docs/ui-study.md`, or the range changes Kinetra's `README.md` or `docs/media/`: tests read those, so they build in full.
- **Graphics tests and smoke runs.** `BUILD_TESTING` defaults to ON. `KINETRA_TEST_GRAPHICS=ON` adds the presentation and launcher tests that need a real OpenGL context, and a smoke run of every graphical executable: `kinetra_smoke:<name>` starts it with `--frames 120` and passes when it exits with 0 (`launcher`, `launcher-demo`, `launcher-dotio`, `launcher-i4sim`, `launcher-evo`, `launcher-seed`, `demo`, `dotio`, `i4sim`, `i4sim-run`, `evo`, `evo-record`), CTest label `graphics`. The `graphics` and `ci` presets turn it on and run with SDL offscreen and software Mesa, so CI runs them on every pull request; offscreen support depends on SDL and Mesa (a desktop or Xvfb also works), and software rendering says nothing about desktop feel or speed. `cmake --workflow --preset graphics` builds and tests everything into `build-graphics/`, and `ctest --preset graphics -R '^kinetra_smoke:'` runs only the smoke runs. The `headless` preset (`build-headless/`) builds with `KINETRA_LAB_BUILD_RUNTIME=OFF`, without the launcher and the graphical executables, and with the Lab warnings on, so code only it compiles is checked too. `KINETRA_LAB_FUZZ=ON`, which the `fuzz` preset sets with Clang, adds the libFuzzer targets and their fixed-time smoke runs, label `fuzz` ([blueprint fuzzing](I4sim-tests#blueprint-fuzzing)); other compilers skip them with a warning.
- **Sanitizers, coverage and clang-tidy locally:** `cmake --preset asan && cmake --build --preset asan && ctest --preset asan -LE 'soak|release-shot' -j 4`; `cmake --workflow --preset coverage && python3 tools/coverage/coverage_report.py --gcovr <gcovr>`; `cmake --preset tidy && python3 tools/tidy/tidy_changed.py --base origin/main`. `asan` builds the headless code at `-O1`; `tidy` only writes the compile commands.
- **Selecting tests.** `ctest --preset release -R '^kinetra_dotio:'`, `ctest --preset dev-fast -R '^kinetra_dotio:'`, or without a preset `ctest --test-dir build-release -LE '^(graphics|soak)$'`, where `graphics` goes into the `-LE` too. The suites are listed in [Dotio's](Dotio-tests#suites) test guide, the [Demo](Demo-tests) and [i4sim](I4sim-tests) test guides and the [launcher's guide](Launcher#tests).
- **`tools/build.sh`** builds and tests Kinetra and Lab from any working directory, and refreshes the generated CMake configuration when the checkout has moved. With the MinGW-w64 cross compiler, Ninja and ccache installed, it also builds the Windows executables in `build-windows/` without running their tests ([Windows](Windows#quick-start-from-wsl)); otherwise it says it skipped them. Build outputs are local: do not copy them between machines.
- **A cloud session sets itself up.** At its start, [.claude/settings.json](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.claude/settings.json) runs [tools/cloud_setup.sh](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/cloud_setup.sh), which loads the submodule when it is empty and installs the Debian and Ubuntu packages of the [Quick start](Project-overview#quick-start) and CI's clang-format ([Kinetra's tools](https://github.com/SMB-M87/Kinetra/wiki/Tools#cloud_setupsh)); then [tools/agent_maps.sh](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/agent_maps.sh) writes the agent maps of Lab and Kinetra, which are not committed. Its permission rules let a session attach Kinetra with push access and post an agent review without a prompt, so a review of a change across both repositories reaches both ([review access](https://github.com/SMB-M87/Kinetra/wiki/Workflow#review)).
- **Warnings.** `KINETRA_LAB_WARNINGS` (on in `dev`, `headless` and `ci`) compiles every Lab target (`labs/`, `launcher/`, `tools/capture/`, `tools/bench/`) with the shared set, and all of them are warning-free, so a warning is an error there, as an engine warning is in CI. Fix the cause; `-DKINETRA_LAB_WARNING_FREE_AS_ERRORS=OFF` only reports them, for a local look. A new directory with targets gets its `kinetra_directory_warnings(<directory> ${lab_warning_mode})` line in the root `CMakeLists.txt`.

## Git with the engine submodule

Kinetra's [rules across Kinetra and Lab](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide#git) apply; the commands are in [External dependencies](External).

- Before work on a local branch, pull it (`git pull --ff-only`) in Lab and in `external/Kinetra`: a local branch can lag behind its remote.
- Lab `main` records a commit on Kinetra `main`. A Lab pull request that records a Kinetra *branch* commit is not pointer-only: CI warns *Pointer not on Kinetra main* and runs in full, and it merges after its Kinetra pull request.
- For a pointer-only pull request, CI runs only the docs check when Kinetra's range between the two pointers holds only the docs-only paths above; any other Kinetra change runs the full CI.

## Documentation in Lab

- The module READMEs are `launcher/README.md` and `labs/<application>/README.md`. A navigation-only README in an `include/`, `src/` or `tests/` subdirectory is folded into its module README.
- A change's plan and its decisions go in its pull request; a decision that sets a rule for later changes also goes into the architecture, a module README or a contract page; and planned application, tool and build work in Lab's [issues](https://github.com/SMB-M87/Kinetra-Lab/issues). Everything for agents lives in `.agents/`: this guide here, the skills in Kinetra's.
- **Wiki.** Lab's [wiki](https://github.com/SMB-M87/Kinetra-Lab/wiki) shows all of this, published from the repository by the same workflow as Kinetra's ([rule](https://github.com/SMB-M87/Kinetra/wiki/Agent-guide#repository-documentation)); never edit it by hand.
- **Media.** Lab's screenshots and clips are in [docs/media](Media#which-captures-a-change-makes-stale); `tools/capture/capture_media.sh` ([capture tool](Tools-capture)) renders them and Kinetra's GIFs. Refresh them only when the user asks, and look at every refreshed file before committing it; a change does not refresh them on its own. A version is such a moment. The tour video is not in the repository: the *Tour* workflow renders it for publishing and attaches it to a release ([versions](Tools-release#versions)), and `tools/capture/capture_tour.sh` renders it into `.docs/` for a look while changing it, when the user asks for one, with its generated voice, its title and its description, and refreshes the thumbnail in `docs/media`; what the voice says is in `tour_script.cpp`, next to what it shows.

## Evo's own rules

Evo is the agent's playground (SMB-M87/Kinetra-Lab#263). On 2026-12-07 the user allowed it to deviate from the rules of the other labs to reach more in one increment (SMB-M87/Kinetra-Lab#648). For `labs/evo`, and for the school's reading of the other labs, these rules replace the ones they name; everything else in this guide and in Kinetra's holds.

| Rule elsewhere | In Evo | Why |
| --- | --- | --- |
| A stack of small pull requests | One pull request per playable step, which may hold several mechanisms; a stack only where review needs it | A step that a viewer can see is the unit the user judges at a version |
| A plan before the code for a design choice | The decision goes into [decisions.md](Evo-decisions) and the pull request's description; a plan before the code stays for a change outside `labs/evo` | Evo's design is the agent's ([#263](https://github.com/SMB-M87/Kinetra-Lab/issues/263)), and nobody waits on the plan |
| A mechanism moves to Kinetra even with one user; no mathematics in Lab | A mechanism, and its mathematics, may start in `labs/evo` and stays there until it settles or a second user appears; then it moves to Kinetra. Each case is an `exception` line in the [allowlist](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/math_check/allowlist.txt) that names this rule | A rule still being found changes daily; an engine API should not |
| Claims across seeds in each pull request | A pull request checks its claim on two or three seeds. The eight-seed measurements run in one batch before the version, and only then go into the [findings](Evo-findings) | One batch costs less than one per pull request, and the findings stay what holds across seeds |
| Clean code everywhere | An experiment behind a flag may be rough; it is cleaned up in the pull request that makes it the default | An experiment that fails is thrown away |

These hold without change, because they are what lets a next session, or someone else, take over: determinism and the recorded fingerprint on all three compilers; a headless test for every rule; warning-free code and clang-tidy; the CI gate before a merge; `///` contracts on Evo's public headers; a pull request description and a README that a newcomer can follow ([#643](https://github.com/SMB-M87/Kinetra-Lab/issues/643)); and no change to the other labs.

**Feedback comes at a version.** The user looks at what happened between two versions at the version, and reacts in its discussion. Between versions the agent cannot ask: it decides, records the decision in the issue or pull request, never makes the user an issue's assignee for a choice, and puts its questions into the version's text.

## Functionality index

| Application | Implementation | Tests | Documentation |
| --- | --- | --- | --- |
| Bundled launcher | [launcher/src](https://github.com/SMB-M87/Kinetra-Lab/tree/main/launcher/src), [registrations](https://github.com/SMB-M87/Kinetra-Lab/blob/main/launcher/include/launcher/applications.h) | [launcher/tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/launcher/tests) | [launcher](Launcher), [launcher and overlays](Launcher-overlays) |
| Demo | [labs/demo](Demo) | [labs/demo/tests](Demo-tests) | [Demo](Demo) |
| Dotio | [labs/dotio](Dotio) | [labs/dotio/tests](Dotio-tests) | [Dotio](Dotio) |
| Evo | [labs/evo](Evo) | [labs/evo/tests](Evo-tests) | [Evo](Evo) |
| i4sim | [labs/i4sim](I4sim) | [labs/i4sim/tests](I4sim-tests) | [i4sim](I4sim), [architecture](Factory-simulation-architecture) |
| Shared Lab policy | [labs/shared](https://github.com/SMB-M87/Kinetra-Lab/tree/main/labs/shared/include/kinetra_lab) | [shared tests](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/shared/tests/shared_tests.cpp) | [launcher and overlays](Launcher-overlays) |
| Build | [CMakeLists.txt](https://github.com/SMB-M87/Kinetra-Lab/blob/main/CMakeLists.txt), [tools/build.sh](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/build.sh) | `ctest --test-dir build` | [README](Project-overview#quick-start) |
| Windows release zip | [tools/release](Tools-release), [release.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/release.yml) | the workflow's DLL import check, its attestation | [release tool](Tools-release), [check a download](Tools-release#check-a-download) |
| Versions: when one is made, its text and its video | [docs/releases](Releases), [release_text.sh](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/release/release_text.sh), [release.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/release.yml), [tour.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/tour.yml), the notes' groups in [.github/release.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/release.yml) and [labeler.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/labeler.yml) | a run of the workflow on the branch | [the version process](Releases#the-version-process), [the release tool](Tools-release#versions) |
| Media capture | [tools/capture](Tools-capture), [tour.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/tour.yml) | [capture tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/capture/tests) | [capture tool](Tools-capture), [media guide](Media) |
| Experiment harness | [tools/bench](Tools-bench), adapters of [i4sim](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/i4sim/tests/include/i4sim/testing/bench_adapter.h), [Dotio](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/dotio/tests/include/dotio/testing/bench_adapter.h) and [Demo](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/demo/tests/include/demo/testing/bench_adapter.h), experiments of [i4sim](https://github.com/SMB-M87/Kinetra-Lab/tree/main/labs/i4sim/experiments), [Dotio](https://github.com/SMB-M87/Kinetra-Lab/tree/main/labs/dotio/experiments) and [Demo](https://github.com/SMB-M87/Kinetra-Lab/tree/main/labs/demo/experiments) | [bench tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/bench/tests), adapter tests of [i4sim](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/i4sim/tests/bench_adapter_tests.cpp), [Dotio](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/dotio/tests/bench_adapter_tests.cpp) and [Demo](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/demo/tests/bench_adapter_tests.cpp) | [harness](Tools-bench), [i4sim's experiments](I4sim-tests#experiments), [Dotio's](Dotio-tests#experiments), [Demo's](Demo-tests#experiments) |
| Verification by impact | [tools/verify](Tools-verify), [table](Tools-verify-impact) | [tool tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/verify/tests) | [verification tool](Tools-verify) |
| Mathematics check | [tools/math_check](Tools-math_check), [allowlist](https://github.com/SMB-M87/Kinetra-Lab/blob/main/tools/math_check/allowlist.txt) | [tool tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/math_check/tests) | [mathematics check](Tools-math_check) |
| clang-tidy on changed files | [tools/tidy](Tools-tidy), [.clang-tidy](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.clang-tidy) | [tool tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/tidy/tests) | [clang-tidy tool](Tools-tidy) |
| Experiment history on Pages | [tools/bench/history](Tools-bench-history), CI's `bench` job, [after-ci.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/after-ci.yml)'s `bench-data` job | [history tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/bench/history/tests) | [experiment history](Tools-bench-history) |
| Coverage report | [tools/coverage](Tools-coverage) | [tool tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/coverage/tests) | [coverage tool](Tools-coverage) |
| Windows runs of `main` | [tools/ci](Tools-ci), CI's `changes` and `windows` jobs, [after-ci.yml](https://github.com/SMB-M87/Kinetra-Lab/blob/main/.github/workflows/after-ci.yml)'s `windows-watch` job | [watch tests](https://github.com/SMB-M87/Kinetra-Lab/tree/main/tools/ci/tests) | [CI tools](Tools-ci) |
