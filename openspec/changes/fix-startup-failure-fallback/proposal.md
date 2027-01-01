## Why

When ECM-R cannot provide audio, the player loses all music, not only custom music. The system-init hook always sets the frontend and in-game music volumes to zero, even if `bass.dll` is missing, the audio device cannot be opened, or renderer capture failed. A single bad value makes this easy to reach: `volume = "alto"` in `ecm-r.x86.ini` raises an uncaught exception during settings load, which ends the bootstrap after the memory patches are already active.

Audit findings covered: A4, A7, R7.

## What Changes

- Repair invalid, out-of-range, or overflowing volume values instead of aborting startup.
- Tolerate unreadable subfolders and other filesystem errors during playlist discovery.
- Contain settings-stage exceptions, log the stage that failed, and disable ECM-R audio in a controlled way.
- Restore the game's own frontend and in-game music when ECM-R audio is disabled for the session.
- Show BASS startup error messages without blocking the game's rendering thread.

Non-goals:
- Retrying BASS or renderer initialization later in the same session.
- Re-enabling the game's own audio sliders or save-loaded audio values after a failure.
- Changing the 30-second renderer watchdog, which is a contract of `d3d9-renderer-startup-capture`.
- Deletion of an INI that cannot be opened (`harden-config-persistence`) and non-ASCII paths (`fix-non-ascii-install-paths`).
- Any change to runtime filenames, INI keys, or BASS loading.

## Capabilities

### New Capabilities
- `startup-failure-fallback`: how ECM-R tolerates bad startup input and leaves the game audible when it cannot provide audio.

### Modified Capabilities
<!-- None. The watchdog still disables ECM-R audio as specified in d3d9-renderer-startup-capture. -->

## Impact

- Code: `src/app/main.cpp`, `src/app/settings/settings.cpp`, `src/utils/fs/fs.hpp`, `src/app/audio/audio.cpp`, `src/app/audio/bass_api.cpp`, `src/app/global.*`.
- Affected states: startup (`None`) and any state in which `global::shutdown` becomes true.
- Hooks: `sys_init` (`0x0057EDA3`), `NFSU2_MainLoop` (`0x005811E4`), volume values `0x0083AA30` and `0x0083AA34`. No new addresses.
- Persisted settings: invalid volume values are repaired in place. No keys change.
- Docs: `docs/application-context.md`, `README.md`, `CONFIGURATION.MD`, `CHANGELOG.md`.
- Dependencies: none. This is the first change in the remediation order.
- Risk: MEDIUM. The restored volume values must be confirmed in-game.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: game music is restored when ECM-R audio is unavailable, and invalid volume values or unreadable folders no longer abort startup. Rationale: the muting patch and settings loader already exist in `main`.
