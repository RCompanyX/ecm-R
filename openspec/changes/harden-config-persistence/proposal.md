## Why

Ordinary files and edits can damage `ecm-r.x86.ini`. A track named `[NCS] Artist - Song.mp3` is read as a new section, which drops the routing of later tracks and adds lines on every start. A playlist in a subfolder stops working after an update because the backslash is not escaped. Saving the file with a byte order mark resets volumes, and an INI that cannot be opened is deleted.

Audit findings covered: A3, M10, M11, M12, M13, M14, L5, L12, I2, I5, I6.

## What Changes

- Store any valid Windows file name in `[trax]` without changing the INI structure.
- Use one escaping rule for every INI write.
- Accept a byte order mark, a missing final newline, and trailing separators in `playlist`.
- Never delete an INI because it cannot be opened.
- Keep `FE` and `IG` routing when a track is temporarily unavailable.
- Replace the INI in one step so an interrupted save keeps the previous version.
- Save volume once per adjustment and index routing in memory.
- Repair the known `[trax]` damage once, after creating a backup.

Non-goals:
- A new configuration format, file name, section, or key.
- Preserving comments, which the current writer already discards.
- Separate routing for files with the same relative name in different playlist folders.
- Editing routing from the overlay.

## Capabilities

### New Capabilities
- `config-persistence`: safe reading, repair, and writing of the ECM-R configuration and track routing.

### Modified Capabilities
<!-- None: file location and key names stay the same. -->

## Impact

- Code: `src/app/settings/settings.cpp`, `src/app/audio/audio.cpp` (relative track names), `src/app/menus/menus.cpp` (volume controls), `src/utils/fs/fs.hpp`.
- Affected states: startup, plus any state in which an overlay setting is saved.
- Hooks: none.
- Persisted settings: file names that need it are stored encoded in `[trax]`. Other entries keep their text. Orphaned `FE` and `IG` entries are kept.
- Docs: `CONFIGURATION.MD`, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: `add-host-regression-tests` and `fix-non-ascii-install-paths`.
- Risk: HIGH for user data. Mitigated by a backup, one-step replacement, and host tests.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: damaged routing, subfolder playlists, byte order mark handling, and INI deletion. Rationale: INI persistence already exists in `main`.
- `### Changed`: orphaned `FE` and `IG` routing is kept, and volume is saved when an adjustment ends. Rationale: both alter documented behavior in `main`.
