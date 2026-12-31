## Purpose

Defines how the ECM-R overlay displays text, updates with the game's frames, survives device changes, and remains usable with large music libraries.

## ADDED Requirements

### Requirement: Overlay text covers supported scripts
With the packaged fonts present, the overlay SHALL display Latin, Latin Extended, Cyrillic, and Japanese track names.

#### Scenario: Mixed-language library
- **WHEN** the playlist contains names with `ñ`, `č`, Cyrillic, and Japanese characters
- **THEN** those characters are displayed without `?` replacements

#### Scenario: Fonts are missing
- **WHEN** the font files are absent or invalid
- **THEN** the overlay opens with its built-in font and one warning is logged

### Requirement: Release packages contain the overlay fonts
Every runtime package produced by the build SHALL contain the overlay fonts and their license in the location used by the plugin.

#### Scenario: Clean installation
- **WHEN** a player extracts a package into a clean game folder
- **THEN** the overlay fonts load without manual copying

### Requirement: Overlay is processed once per presented frame
ECM-R SHALL process and draw the overlay once for each frame shown to the player, regardless of which supported renderer callback arrives first.

#### Scenario: Several scenes in one frame
- **WHEN** the game completes several scenes before presenting a frame
- **THEN** the overlay appears only on the final image and one click causes one action

#### Scenario: Present arrives first
- **WHEN** the first observed frame callback is the presentation of a frame
- **THEN** the overlay is visible when opened

### Requirement: Overlay survives device changes
ECM-R SHALL keep the overlay usable after the game resets or replaces its rendering device, without preventing that change.

#### Scenario: Resolution changes
- **WHEN** the player changes the resolution or switches between windowed and full-screen mode
- **THEN** the change succeeds and the overlay opens correctly afterward

#### Scenario: Device is replaced
- **WHEN** the game creates a new device and stops using the previous one
- **THEN** the overlay uses the new device and audio continues

### Requirement: Playlist remains usable with large libraries
The Playlist menu SHALL let the player filter tracks by artist, title, or file name, and SHALL remain responsive with 5,000 tracks.

#### Scenario: Search by text
- **WHEN** the player types part of an artist, title, or file name
- **THEN** only matching playable tracks are listed, ignoring ASCII letter case

#### Scenario: Large library
- **WHEN** a library with 5,000 tracks is scrolled
- **THEN** only the visible rows are drawn
