## Context

See `proposal.md` for motivation. Current order in `src/app/main.cpp` `init()`: MinHook, renderer arm, NFSU2 patches (including the `sys_init` jump), `settings::init()`, `MH_EnableHook`, watchdog. `sys_init_()` writes `0.0f` to `0x0083AA30` (FE) and `0x0083AA34` (IG) without checking `global::shutdown`.

`settings::update()` calls `std::stoi` three times on raw INI text. The exception is not caught in `init()`. It reaches the `__except` filter in `OnAttach`, which writes a dump and sets `global::shutdown`. The patches stay active, so the game is silent. The audit reproduced the exception on a host harness with the real sources. The silent-game consequence was derived from code and still needs in-game evidence.

`audio::init()` runs from the first renderer callback, and the BASS error paths open a `MessageBoxW` there.

GameFlowState mapping, playlist context, loading-screen stop, pause union, and chyron gating do not change.

## Goals / Non-Goals

**Goals:** survive bad input, keep the game audible after any ECM-R audio failure, and name the failed stage in the log.

**Non-Goals:** runtime recovery of ECM-R audio, and any change to patch addresses or bootstrap order.

## Decisions

### D1. Parse integers without exceptions
Add one settings helper that trims the text, parses it with `std::from_chars`, requires full consumption, clamps to 0-100, and reports whether repair is needed. An invalid value uses the documented fallback chain: context volume, then `volume`, then 100.
- Alternative: catch `std::stoi` exceptions at each call. Rejected: it still accepts trailing text such as `50abc`.

### D2. Use error codes for playlist enumeration
Use the `std::error_code` overloads and `directory_options::skip_permission_denied` in `fs::get_all_files`. Log one warning per skipped folder.

### D3. Capture, mute, and restore on the game thread
`sys_init_()` saves both original floats before writing zero, and does nothing when `global::shutdown` is already set. The main-loop hook checks once per tick whether shutdown is set while the game is muted, and restores the saved values once.
- Why: `global::shutdown` is set from the worker thread, the watchdog thread, and the render thread. A single restore point on the game thread covers every path without cross-thread writes to game memory.
- Alternative: restore at each site that sets shutdown. Rejected: easy to miss a site.
- Alternative: mute only after `audio::is_ready()`. Kept as a fallback if in-game tests show that restoring the values does not make the current game track audible. It risks a short burst of game music on healthy starts.

### D4. Contain the settings stage
Wrap `settings::init()` in a `try/catch` that logs `std::exception::what()` and sets `global::shutdown`. Leave `settings_ready` unset. `initialize_runtime()` already returns early when shutdown is set, so the existing gating contract holds.

### D5. Show BASS errors outside the render callback
Copy the localized text and open the message from a short-lived worker thread. The log entry is written first.

## Risks / Trade-offs

- [The saved floats may not be the player's configured volumes, because `0x00534535` skips save-loaded audio values] → verify in-game and document the result.
- [Game music may need a new track event before it becomes audible] → test in the frontend and in a race. Use the D3 alternative if needed.
- [A detached message thread can outlive shutdown] → it uses only copied strings.

## Validation

Release | Win-x86 build, then these starts: valid setup, missing `bass.dll`, wrong BASS version, no audio device, `volume = "alto"`, and a denied subfolder.

## Canonical files

`src/app/main.cpp`, `src/app/global.*`, `src/app/settings/settings.cpp`, `src/utils/fs/fs.hpp`, `src/app/audio/audio.cpp`, `src/app/audio/bass_api.cpp`.
