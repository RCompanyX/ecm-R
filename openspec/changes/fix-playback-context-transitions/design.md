## Context

See `proposal.md`. The affected logic is in `src/app/audio/audio.cpp`:

- `get_playlist_context()` maps `UnloadingTrack` and `UnloadingRegion` to All, and `current_context_volume()` returns the legacy `volume` there.
- `ensure_playlist_order_for_current_context()` rebuilds the order and resets `current_song_index` whenever the context changes.
- `set_shuffle_enabled()` sets `current_song_index` to -1, so `can_resume_current_song()` rejects the song that is playing.

| Game state | Current context | New context |
| --- | --- | --- |
| `LoadingFrontend`, `InFrontend` | Frontend | Frontend |
| `UnloadingFrontend`, `LoadingRegion`, `LoadingTrack`, `Racing` | In-game | In-game |
| `UnloadingTrack`, `UnloadingRegion` | All | In-game |
| `None`, `ExitDemoDisc` | All | All |

Loading-screen stop still applies only to `LoadingFrontend`, `LoadingRegion`, and `LoadingTrack`.

The context mapping, per-context position, and shuffle fixes were prototyped on a copy of the source with a host harness. Volume stayed at 20 on race exit, all five tracks played, and the song survived shuffle, pause, and resume. The remaining decisions have not been prototyped.

## Goals / Non-Goals

**Goals:** stable volume and order across transitions, and one consistent rule for navigation and resume.

**Non-Goals:** restructuring the static audio state, or changing chyron summon addresses.

## Decisions

### D1. Extend the in-game context to unloading states
Change only `get_playlist_context()`. Volume, filtering, counts, and overlay labels follow from it. `volume` remains the fallback for missing keys and for `None` and `ExitDemoDisc`.

### D2. Remember the last entry per context
Store the last successfully played playlist entry for each context. When the order is rebuilt with shuffle off, position the index on that entry so the next track advances. Initialize `current_song_index` to -1.

If the playlist ended with repeat disabled, clear the stored entry for that context. Without this, returning to the context would continue past the end and stay silent.
- Alternative: keep one global position. Rejected: `FE` and `IG` lists contain different tracks.

### D3. Validate the current track when the context changes
In `audio::update()`, when the context changes and a stream exists, rebuild the order while preserving the current entry. Stop the track if it is not part of the new order, then use the shared next-track path unless paused. The FE to IG change happens at `UnloadingFrontend`.

### D4. Preserve the playing entry when toggling shuffle
Capture the entry before rebuilding and synchronize the index afterward. When shuffle is enabled, move that entry to the front so the whole list is still heard once.

### D5. Keep resume-on-navigation
CHANGELOG v0.6.0-alpha records a fix for permanent silence after navigating while paused, and the code resumes deliberately. Keep that behavior, make Skip follow the same path as Previous, and correct the contrary text in `CONFIGURATION.MD`.
- Alternative: keep playback paused after navigation. This needs a separate product decision and a new change.

### D6. Reconcile game pause independently of the setting
Run the package reconciliation at initialization even when movie muting is disabled. `IG_PlayMovie.fng` stays outside the trigger list in that mode, and the package-hook behavior afterward is unchanged.

### D7. Bound banner retries
Retry a pending banner about once per second for up to 10 seconds, only while its state and package conditions allow it. Reset the timer when the song changes. Exclude `UnloadingTrack` and `UnloadingRegion` from summoning. The harness showed 202 requests in 200 ticks when the package never appears. Whether this happens in the game is unverified.

## Risks / Trade-offs

- [Banner timing also releases the first-chyron hotkey lock] → test first-start behavior with fast and slow loads.
- [Stopping an `FE` track at `UnloadingFrontend` is more audible than before] → this is the documented routing rule.
- [Toggling shuffle clears history] → keep the current entry as the first history item.

## Validation

Release | Win-x86 build, in-game transitions with `log_level = debug`, and the state matrix in `tasks.md`.

## Canonical files

`src/app/defs.hpp`, `src/app/audio/audio.cpp`, `src/app/audio/player.cpp`, `src/app/main.cpp`, `src/app/hook/hook.hpp`.
