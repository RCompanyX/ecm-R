## Why

Playback loses its place, volume, or routing when the game changes state. Leaving a race switches to the legacy `volume` value (100 by default), so music jumps to full volume while the track unloads. With shuffle off, each race restarts from the first track. With five tracks and three two-song races, the audit harness only ever played tracks 1 and 2. Toggling shuffle and then pausing also replaces the current song.

Audit findings covered: A1, A6, M1, M2, L1, L2, L3, L4, L14, L15, R9.

## What Changes

- Treat race and region unloading as in-game context, so volume and routing stay stable until the frontend loads.
- Continue sequential playback per context instead of restarting it.
- Stop a track that is not valid for the new context, including when loading-screen stop is disabled.
- Keep the current song when shuffle is toggled.
- Restart a finished playlist when repeat is enabled.
- Give Previous and Skip the same behavior while manually paused, and align the manual with it.
- Avoid an immediate repeat when a shuffled playlist wraps.
- Start playback without waiting for a package event when movie muting is disabled.
- Limit repeated song-banner requests.

Non-goals:
- New routing values, playlist editing, or per-track volume.
- Making Previous and Skip keep the paused state. v0.6.0-alpha introduced resuming to fix permanent silence, so the documentation is corrected instead.
- Treating `IG_PlayMovie.fng` as a mute trigger when movie muting is disabled.
- Changing which states stop music on loading screens.

## Capabilities

### New Capabilities
- `playback-context-continuity`: volume, order, routing, and pause behavior across game-state changes.

### Modified Capabilities
<!-- None: startup capture and its preserved behavior are unaffected. -->

## Impact

- Code: `src/app/audio/audio.cpp`, `src/app/main.cpp` (package hook), `src/app/hook/hook.hpp` (banner gating).
- Affected states: `UnloadingTrack` and `UnloadingRegion` change from All to In-game. All playable states are regression-tested.
- Hooks: package load (`0x00537980`) and main loop. No new addresses.
- Persisted settings: none.
- Docs: `docs/application-context.md` context table, `CONFIGURATION.MD` shuffle and behavior notes, `README.md`, `CHANGELOG.md`.
- Dependencies: none. Recommended after `fix-startup-failure-fallback`.
- Risk: MEDIUM. Playback state is shared by several modules.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: volume jump on race exit, repeated sequential tracks, invalid tracks surviving a context change, song replacement after toggling shuffle, repeat not resuming, inconsistent navigation while paused, and immediate shuffle repeats. Rationale: all of these behaviors exist in `main`.
- `### Documentation`: corrected the paused-navigation and shuffle-history descriptions.
