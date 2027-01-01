## Context

See `proposal.md`. The parser faults were reproduced with the real `tags.cpp` and controlled tag data. AddressSanitizer reported an out-of-bounds read for a Vorbis entry without `=`. The RIFF INFO reader uses the same search pattern.

`probe_unplayable_files()` opens every track during `audio::init()`. `resolve_playlist_metadata()` opens every playable track when the Playlist menu first opens. Both run from renderer callbacks.

`CONFIGURATION.MD` documents splitting on the first `-`, so changing that rule is a deliberate behavior change. GameFlowState mapping, loading-screen stop, pause union, and banner conditions stay the same.

## Goals / Non-Goals

**Goals:** correct names, bounded parsing, and no long pause on the render thread.

**Non-Goals:** replacing the parser with a tag library.

## Decisions

### D1. Correct the existing parser
Use the tag version to select frame identifiers, sizes, and extended-header rules. In ID3v2.4, the extended-header size already includes its four size bytes; in ID3v2.3 it does not. Reverse unsynchronization in a bounded copy for v2.2 and v2.3 tags. In v2.4, apply it per frame. Replace embedded null separators with `, `.
- Alternative: add TagLib. Rejected: a new dependency for two text fields.

### D2. Find each entry's end first
For Vorbis Comments and RIFF INFO, locate the terminating null, then search for `=` only inside that range.

### D3. Define filename parsing in one helper
Start from the final path component, remove the extension, then try ` - ` and `-` in that order. The overlay, banner, and playlist use this helper.

### D4. Inspect in bounded steps
Build the initial order from all discovered files. Playback already skips a file that fails to open. Inspect remaining files on a worker thread with decode-only streams, and deliver results through a guarded queue consumed by `audio::update()`. Update playlist state only on the game thread.
- Alternative: inspect a few files per frame. Use this if the required BASS calls cannot run safely beside playback.
- Shutdown must stop the worker without waiting inside `DllMain`.

### D5. Resolve visible names first
The Playlist menu uses filename names immediately and requests tags for visible rows before the rest. Song banners continue to read tags when their stream opens, so they never depend on the queue.

## Risks / Trade-offs

- [BASS error state and device context are per thread] → read each error on the worker, and set the output device there before opening streams.
- [Track counts change while inspection continues] → accept gradual updates and never rebuild the order just because one unplayed file fails.
- [The new filename rule changes some displayed names] → record it under `### Changed`.

## Validation

Host tests with binary tag fixtures and AddressSanitizer or an equivalent bounds check where available, plus in-game starts with 5,000 tracks on a slow disk.

## Canonical files

`src/app/audio/tags.cpp`, `src/app/audio/player.cpp`, `src/app/audio/audio.cpp`, `src/app/audio/bass_api.cpp`, `src/app/menus/menus.cpp`.
