## Why

An install path with characters such as `ñ` or `á` breaks ECM-R. The module path is read in the Windows ANSI code page, but existence checks and playlist discovery decode it as UTF-8. The existing INI therefore appears to be missing and is overwritten with defaults on every start, and the music folder appears to contain no tracks. Paths such as `C:\Juegos\Año 2004` are common for this project's Spanish-speaking users.

Audit finding covered: A2.

## What Changes

- Resolve the plugin location and every derived path without losing characters.
- Read and write the INI, translations, logs, crash dumps, playlist, and BASS library through the same path rules.
- Keep UTF-8 for INI contents, stored track names, and displayed text.
- Never treat a path-conversion failure as a missing configuration.

Non-goals:
- Moving any runtime file or supporting a configurable data directory.
- Absolute playlist paths.
- Support for `\\?\` long paths beyond current Windows limits.
- Escaping `[trax]` names or changing INI write rules (`harden-config-persistence`).

## Capabilities

### New Capabilities
- `install-path-support`: correct operation from any install path that Windows and the game can open.

### Modified Capabilities
<!-- None. Runtime file locations stay as required by d3d9-renderer-startup-capture. -->

## Impact

- Code: `src/utils/fs/fs.hpp`, `src/utils/logger/logger.hpp`, `src/app/settings/settings.cpp`, `src/app/localization/localization.cpp`, `src/app/audio/bass_api.cpp`, `src/app/audio/audio.cpp`, `src/app/audio/player.cpp`, `src/app/main.cpp` (dump path).
- Affected states: startup only.
- Hooks and overlay flows: none, except that error messages show the correct path.
- Persisted settings: contents and keys are unchanged. Existing files are found instead of replaced.
- Docs: `docs/application-context.md`, `BUILDING.md` or `README.md` if they mention path limits, `CHANGELOG.md`.
- Dependencies: `add-host-regression-tests`. It provides the path and file layer used by `harden-config-persistence`.
- Risk: MEDIUM. It touches every startup file access.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: configuration resets and missing music when the install path contains non-ASCII characters. Rationale: path resolution already exists in `main`.
