# fix(storage): data folder with a non-ASCII APPDATA on Windows

*Pull request [SMB-M87/Kinetra-Lab#924](https://github.com/SMB-M87/Kinetra-Lab/pull/924), merged 2026-12-12 from `fix/920-windows-data-folder-non-ascii`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to read `APPDATA` | `_wgetenv`, converted to UTF-8 through `std::filesystem::path(wchar_t*).u8string()` | Needs no `<windows.h>` and no hand-written UTF-16 conversion; the narrow `getenv` loses what the code page lacks. |
| How a UTF-8 value becomes a path | A `char8_t` string (`utf8_path`), on every platform | A narrow string means the code page for libc++ (CLANG64) and UTF-8 for libstdc++ (UCRT64); `char8_t` means UTF-8 for both. On POSIX the bytes stay as they are. |
| Paths back to text | `generic_u8string()` in FolderStore's error messages and listing | `generic_string()` throws on Windows for a character the conversion cannot map, so an error about the folder would itself throw. |
| The launcher's MY DATA and MY SCENES | `data_place` and `scene_place` read the folder through `utf8_text(path.u8string())`, now public in `storage.h` | They used `path::string()`: on CLANG64 it throws for a name outside the code page, so with the store working these were the next thing such a user met (review). |
| `--data` and `--scene` | Unchanged; a follow-up | They come from the narrow `argv`, already in the code page before the storage code sees them; fixing that means reading the command line wide in every lab's `main`, which is not small: #925. |

## What and why

Closes #920

On Windows the storage code read `APPDATA` with the narrow `getenv`, which gives the value in the active code page. Since #909 the launcher writes its settings at every start, so a user name outside ASCII would show at the first start. It did fail, on both toolchains:

- **UCRT64 (GCC, libstdc++):** already `Zoë`, a name inside code page 1252, threw `Cannot convert character sequence: Illegal byte sequence`: libstdc++ reads a narrow path as UTF-8, and `getenv` gave code page 1252.
- **CLANG64 (Clang, libc++):** `Zoë` held (libc++ reads a narrow path in the code page, so the two agree); a name outside the code page (Greek, Japanese) came through as `Zo? ??? ??` and the first write failed with `The filename, directory name, or volume label syntax is incorrect`.

Evidence: the test-only commit d2905793a1d138506c6d85d09fa829b8df169f4b, red on both Windows jobs (see that commit's `windows (UCRT64)` and `windows (CLANG64)` checks).

The fix: `data_folder()` reads `_wgetenv` and passes UTF-8 on; `data_folder(windows, variable)` takes its values as UTF-8 and builds the path from `char8_t`; FolderStore's error messages and listing read paths back as UTF-8. The launcher shows the folder in MY DATA and MY SCENES as UTF-8 too.

**What holds for `--data DIR` and `--scene FILE`:** each lab's `main(argc, argv)` gets them narrow, in the code page. On CLANG64 a folder name inside the code page works and one outside it is already `?` in `argv`; on UCRT64 any character outside ASCII fails, as `APPDATA` did. This pull request leaves them as they were: the fix is to read the command line wide (`GetCommandLineW`, or a UTF-8 active code page in the executables' manifest), in every lab: follow-up #925.

## Verification

- Windows, label `windows`: the new case `on Windows a user name outside ASCII keeps its data folder, in the code page and outside it` sets `APPDATA` wide to `…\Zoë\AppData\Roaming` and to `…\Zoë Ζωή 東京\AppData\Roaming`, then writes, reads and lists through `run_store(std::nullopt)` and checks the file at the wide path. Red on UCRT64 and CLANG64 before the fix (d2905793), to be green on both after it.
- The new `kinetra_menu` case `a data folder outside ASCII shows as UTF-8 in MY DATA and MY SCENES` (portable, so it also runs on both Windows jobs) checks `data_place` and `scene_place` for a folder named `Zoë 東京`.
- Linux: the portable check that `data_folder(true, …)` keeps a UTF-8 `APPDATA` byte for byte; the impact targets (`verify_impact.py`, 19 targets, 220 tests) built and passed in the `dev` preset; clang-format 23 and clang-tidy clean on the changed files; Clang `-fsyntax-only` with the strict warnings; `check_math`, `check_docs`, `check_copies` clean.
- No cross compiler here, so the Windows-only code (`_wgetenv`, `_wputenv_s`) is checked by CI only.

## Review notes

- The test's helper `ScopedAppData` sets `APPDATA` with `_wputenv_s` and restores it, so the later case that calls `run_store(std::nullopt)` sees the runner's own folder.
- If a check on a path fails, doctest prints the path through `operator<<`, which itself throws for a character outside the code page; that is why the red run shows `THREW exception` on CLANG64. Harmless once the checks pass.

**For the next worker:**

- No MinGW cross compiler in the cloud container: Windows-only code compiles only in CI. My first test push failed to compile (`Store::list` is private, use `entries()`; GCC's `-Wrange-loop-construct` wants a reference loop) and cost a CI round.
- When a path outside ASCII reaches further, search every `path::string()` and `generic_string()` that turns it into text (the review caught the launcher's two). Show a path as text with `kinetra_lab::utf8_text(path.u8string())`.
- libstdc++ on Windows reads a narrow `std::string` path as UTF-8, libc++ in the code page: build paths from `char8_t` (`utf8_path`) and read them with `u8string()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpaPaMERPGrPNRubnA) · [orchestrator](https://claude.ai/code/session_01PNJvEp6cEtc9CkT9Z6Utkb)

Effort: 33.1k tokens written (≈ 51 pages) · 7.0M read · $2.70 at 2026-12 prices, 11:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpaPaMERPGrPNRubnA","role":"worker","written":33093,"read":6989671,"usd":2.69654392,"at":"2026-12-12T11:54:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
