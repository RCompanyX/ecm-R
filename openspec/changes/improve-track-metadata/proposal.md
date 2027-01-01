## Why

Valid tags and common file names are shown incorrectly. ID3v2.4 tags with an extended header are ignored, multi-artist tags hide the song title, and `Jay-Z - Numb` without tags becomes artist `Jay` and title `Z - Numb`. The README recommends AIFF, but `.aiff` files are skipped. A malformed comment entry can also make the parser read past its buffer.

ECM-R opens every track at the first frame and again when the Playlist menu first opens, on the rendering thread. With 300 tracks, the audit harness counted 300 opens at the first frame and 299 more at the first menu opening.

Audit findings covered: L6, L7, L8, L9, L10, L11, I4, I12.

## What Changes

- Correct ID3v2.4 extended headers, multiple values, and unsynchronized tags, and read ID3v2.2 title and artist frames.
- Keep Vorbis Comment and RIFF INFO parsing inside each entry.
- Discover `.aiff` with the same behavior as `.aif`.
- Split untagged names on ` - ` first and ignore subfolder names.
- Probe files and read tags progressively without blocking rendering.

Non-goals:
- Album, cover art, lyrics, or tag editing.
- New BASS add-ons or audio formats.
- Correcting the game's ANSI limit in song banners.
- Persisting a metadata cache on disk.

## Capabilities

### New Capabilities
- `track-metadata`: supported AIFF names, tag interpretation, filename fallback, and non-blocking library inspection.

### Modified Capabilities
<!-- None. -->

## Impact

- Code: `src/app/audio/tags.cpp`, `src/app/audio/player.cpp`, `src/app/audio/audio.*`, `src/app/menus/menus.cpp`.
- Affected states: playlist construction at startup. Playback state rules do not change.
- Hooks: none.
- Persisted settings: `.aiff` files gain `[trax]` entries.
- Docs: `README.md`, `CONFIGURATION.MD` format and title notes, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: `add-host-regression-tests`. Recommended after `fix-playback-context-transitions` because both modify playlist order.
- Risk: LOW for parsing, MEDIUM for progressive probing.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: ID3v2.4, multiple artists, unsynchronized tags, out-of-bounds parsing, and `.aiff` discovery. Rationale: tag reading and documented AIFF support exist in `main`.
- `### Added`: ID3v2.2 title and artist. Rationale: absent from `main`.
- `### Changed`: filename splitting and progressive probing. Rationale: both alter documented behavior in `main`.
