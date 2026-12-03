# refactor(i4sim): the steering profiles as a std::variant that MoverSteering visits

*Pull request [SMB-M87/Kinetra-Lab#340](https://github.com/SMB-M87/Kinetra-Lab/pull/340), merged 2026-12-03 from `refactor/i4sim-steering-profiles`.*

## What and why

Refs #241 (it stays open for the adoption of SMB-M87/Kinetra#152, which waits for the user's approval). Step 4 of the i4sim lane, third and last part ([design, i4sim](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim), [cosmetic](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#cosmetic-proposed-and-accepted-by-silence), [design rule](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program)): the steering profiles as a `std::variant`. **No recorded result or capture changes.**

`MoverSteering::steer` (`mover_steering.cpp`, about 120 lines) chose the steering of a mover with five branches on `MotionSettings::profile`: Original's early return, the condition for priority steering's whole result, Original's encounter, Reciprocal's seek and avoidance, RVO's tangent steering, Improved's `steer`, and the limited count that only Reciprocal returns. The design rule of the refactor program says a closed set is a `std::variant`, also where its alternatives carry no data, with static polymorphism; the four profiles are such a set.

```mermaid
classDiagram
    class MoverSteering {
        steer(index, m, read)
        collision_force(call)
        constrain(call)
    }
    class ProfileSteering {
        <<std::variant>>
    }
    ProfileSteering <|-- ImprovedSteering
    ProfileSteering <|-- OriginalSteering
    ProfileSteering <|-- ExperimentalRvoSteering
    ProfileSteering <|-- ReciprocalSteering
    MoverSteering ..> ProfileSteering : std::visit, steer_as(alternative, call)
    MotionSettings ..> ProfileSteering : profile_steering(profile)
```

*Takeaway:* the steering of each profile is one function, `steer_as(alternative, call)`, and what three of them share is named: `collision_force` before and `constrain` (the collision override and the borders) after. Original keeps its own path without the border step.

Commits:

- **`refactor(i4sim): the steering profiles as a std::variant that MoverSteering visits`** (`6f64bab`). Replace Conditional with Polymorphism, statically: `ProfileSteering = std::variant<ImprovedSteering, OriginalSteering, ExperimentalRvoSteering, ReciprocalSteering>` in `detail/mover_steering.h`, chosen by `profile_steering(SteeringProfile)`. `steer` builds the call (priority steering's settings, the validated body, the aids) and visits; each `steer_as` overload holds its profile's branch with the same expressions in the same order. The `kinetra::steer` settings become a function, `steer_settings`, which Improved and Reciprocal call; the encounter lambda a function.
- **`docs(i4sim): the steering profiles' alternatives in the README`** (`0c9933c`).
- The merge of `origin/main` (`7dc6d88`), after #339 merged: it brings #339 itself and Demo's #337 (`labs/demo`, one allowlist line); no i4sim file.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What becomes the variant | The steering of each profile; `SteeringProfile` stays the setting | The enum is a data format (the scenario and sweep field `profile`), a menu value (`DebugFolds::choices` compares values), a sweep mode's name and set in about 150 places in the tests; a variant there would change none of their behavior. The behavior is what branched |
| Alternatives | Empty structs, one per profile, the work in `MoverSteering::steer_as` overloads | The steering needs `MoverSteering`'s record, validated bodies and neighbor buffer; overloads on the alternative keep that state private instead of handing it to four classes |
| Other readers of the profile | Unchanged: `NeighborQuery` (Reciprocal's agents), `supports_predictive_passing`, `supports_right_of_way`, the HUD, the menu | Each asks one yes-or-no question of the setting, not how to steer |

Nothing in Kinetra changes.

## Recording

Nothing recorded changes.

- **The 12 golden lines** and the pressure lines pass, files untouched; the contact soak (`kinetra_i4sim_contact`, every factory under every profile's defaults for 100,000 ticks) **9/9**.
- **Standard sweep** (Release, all four profiles): `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` ends with **`Every run equals the recording`**; `events/` and `recording.csv` byte-identical, `runs.csv` equal but for `elapsed_ms` and `ticks_per_second`.
- **Captures.** `xvfb-run -a kinetra_capture DIR` for all twelve i4sim scenes: identical to `main` (1778 files).
- **Per-frame hashes through the controller** (#336's harness, which also hashes every mover's forces and aids under the menu's profile changes): byte-identical to `main` (sha256 `50fd5cee22884673…`).
- **The net sees this code:** `stop_radius = 0.02f` instead of `0.01f` in `steer_settings` turns 10 of the 12 golden lines red.

## Verification

Ubuntu 24.04, GCC 13. Level: Full (i4sim logic).

- `cmake --build --preset graphics`: no warnings; `ctest --preset graphics -LE 'soak|graphics' -j3` **567/567**; `ctest --preset graphics -R kinetra_i4sim_contact` **9/9**; `xvfb-run -a ctest --preset graphics -L graphics -j2` **60/60**.
- `cmake --build --preset dev` (Debug, Lab and engine warnings on): no warnings; `ctest --preset dev -R '^kinetra_i4sim' -LE soak` **273/273**.
- `clang-format` 23.1.5 `--dry-run --Werror`: clean. `check_math.py --base origin/main`: nothing new, 66 lines (before the merge). `check_docs.py`: all links resolve.
- After the merge `7dc6d88`: `cmake --build --preset graphics`, no warnings; `ctest --preset graphics -LE 'soak|graphics' -j4` **567/567**; the i4sim captures again identical to `main`; `check_math.py` nothing new (60 lines after #337); `check_docs.py` clean. On the head `7dc6d88` again: the standard sweep (`Every run equals the recording`, `events/` and `recording.csv` byte-identical), the harness (identical), the goldens, pressure lines and contact soak **41/41**, and `xvfb-run -a ctest --preset graphics -L graphics -j2` **60/60**. The dev build ran before the merge, which differs from the head only in `labs/demo` and the allowlist.
- Not run locally: the Windows builds (CI).

## Review notes

- **Read it profile by profile.** Each `steer_as` is the old branch of its profile: Original is the old `priority_steer` path with its encounter and `return false`; Improved, RVO and Reciprocal each start with `collision_force` (the old `if (records_forces() || aids)` without the Original term, which is now its own function) and end with `constrain` (the old tail). Reciprocal returns the old expression with `avoidance_limited` spelled `!result.feasible`.
- **Order of floating-point work** is unchanged inside every profile; the `kinetra::steer` settings are now built only by the two profiles that read them, and building them computed nothing.

https://claude.ai/code/session_01PNJvEkxuJRcCA7e6bsYEyW

---
_Generated by [Claude Code](https://claude.ai/code)_
