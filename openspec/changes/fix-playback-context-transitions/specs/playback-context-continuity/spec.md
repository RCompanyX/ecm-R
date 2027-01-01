## Purpose

Defines how custom music keeps its volume, order, routing, and pause behavior while NFSU2 moves between the frontend, loading screens, and races.

## ADDED Requirements

### Requirement: Race exit keeps in-game volume and routing
ECM-R SHALL apply the in-game volume and in-game track routing from the start of a race until the frontend begins loading, including while the track and region unload.

#### Scenario: Volume while leaving a race
- **WHEN** `volume` is 100, `ingame_volume` is 20, and the player leaves a race
- **THEN** custom music stays at 20 while the track and region unload

#### Scenario: Track selected while unloading
- **WHEN** a song ends while the track or region is unloading
- **THEN** no frontend-only track is selected

### Requirement: Sequential playback continues per context
With shuffle disabled, ECM-R SHALL continue each context from the track after the last one played in that context, and SHALL start with the first valid track when nothing has been played there.

#### Scenario: Consecutive races
- **WHEN** five tracks are valid everywhere and the player completes three races that each play two songs
- **THEN** each race continues the in-game sequence and every track is eventually played

#### Scenario: First track of the session
- **WHEN** a session starts with shuffle disabled
- **THEN** the first song played is the first valid track

#### Scenario: Context with a finished playlist
- **WHEN** repeat is disabled, the playlist of a context has ended, and the player returns to that context
- **THEN** playback starts again from its first valid track

### Requirement: Tracks stop when they are not valid for the new context
ECM-R SHALL stop a playing track that is not valid for a newly entered context and SHALL continue with a valid one when available.

#### Scenario: Loading-screen stop is disabled
- **WHEN** `stop_music_on_loading_screens` is false and an `FE` track is playing as the game leaves the frontend
- **THEN** that track stops and a track valid in-game plays

#### Scenario: Track valid in both contexts
- **WHEN** `stop_music_on_loading_screens` is false and an `ALL` track is playing during the same transition
- **THEN** the track continues without interruption

### Requirement: Changing playback modes keeps the current song
ECM-R SHALL keep the current song playing or resumable when shuffle is toggled, and SHALL resume a finished playlist when repeat is enabled.

#### Scenario: Shuffle toggled before a pause
- **WHEN** the player toggles shuffle, pauses, and resumes in the same context
- **THEN** the same song resumes from where it was paused

#### Scenario: Repeat enabled after the playlist ended
- **WHEN** the playlist has ended with repeat disabled and the player enables repeat
- **THEN** playback starts again without another action

### Requirement: Navigation behaves consistently while manually paused
Previous and Skip SHALL both leave manual pause and play the requested track when the game itself allows playback.

#### Scenario: Skip without a loaded track
- **WHEN** playback is manually paused, no track is loaded, and the player presses Skip
- **THEN** the next valid track plays

#### Scenario: Game-owned pause is active
- **WHEN** a movie package requires silence and the player presses Previous or Skip
- **THEN** no custom music plays until the movie package is unloaded

### Requirement: Shuffle does not repeat a song immediately
ECM-R SHALL NOT play the same track twice in a row when a shuffled playlist wraps and at least two valid tracks exist.

#### Scenario: Shuffled playlist wraps
- **WHEN** the last song of a shuffled playlist ends with repeat enabled
- **THEN** the next song is a different track

#### Scenario: Only one valid track
- **WHEN** only one track is valid and repeat is enabled
- **THEN** that track plays again

### Requirement: Playback starts without movie muting enabled
With `ingame_movie_muting` disabled, ECM-R SHALL start playback once no recognized intro or movie package requires silence, without waiting for an additional package load.

#### Scenario: No further package loads
- **WHEN** ECM-R finishes initializing, no muted package is loaded, and no new package loads
- **THEN** custom music starts when the game state allows it

### Requirement: Song banner requests are bounded
ECM-R SHALL limit repeated requests for the same song banner and SHALL NOT request one while a track or region unloads.

#### Scenario: Banner package does not appear
- **WHEN** a banner is requested and its package is not loaded
- **THEN** requests are retried at a limited rate and stop after a bounded time

#### Scenario: Frontend UI becomes ready
- **WHEN** a song starts before the frontend interface is ready
- **THEN** the banner is shown once the interface is ready
