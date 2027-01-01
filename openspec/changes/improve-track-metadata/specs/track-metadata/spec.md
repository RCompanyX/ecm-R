## Purpose

Defines how ECM-R recognizes AIFF tracks, obtains artist and title information, and inspects the music library without interrupting the game.

## ADDED Requirements

### Requirement: Both AIFF file extensions are supported
ECM-R SHALL discover, play, route, and read tags from `.aiff` files in the same way as `.aif` files, ignoring letter case.

#### Scenario: AIFF library
- **WHEN** the playlist folder contains `One.aif` and `Two.AIFF`
- **THEN** both tracks are listed, routed, and playable

### Requirement: ID3v2 text is interpreted according to its version
ECM-R SHALL read title and artist from ID3v2.2, ID3v2.3, and ID3v2.4 tags, including valid extended headers and unsynchronized text.

#### Scenario: ID3v2.4 extended header
- **WHEN** a valid ID3v2.4 tag has an extended header before its title and artist
- **THEN** the title and artist are displayed

#### Scenario: Unsynchronized UTF-16 text
- **WHEN** a valid unsynchronized tag stores the artist as UTF-16
- **THEN** the artist is displayed without altered characters

#### Scenario: ID3v2.2 tag
- **WHEN** a file only has ID3v2.2 title and artist frames
- **THEN** both values are displayed

### Requirement: Multiple artists do not hide the title
ECM-R SHALL display every artist value in a multi-value tag, separated by a comma and a space, followed by the title.

#### Scenario: Two artists
- **WHEN** a tag contains the artists `Daft Punk` and `Pharrell` and the title `Get Lucky`
- **THEN** the track is displayed as `Daft Punk, Pharrell - Get Lucky`

### Requirement: Malformed tags are ignored safely
ECM-R SHALL ignore a malformed tag entry without reading outside the tag data and SHALL continue with later valid entries.

#### Scenario: Comment entry without a separator
- **WHEN** a comment list contains an entry without `=` followed by valid title and artist entries
- **THEN** the valid title and artist are displayed and the game remains stable

### Requirement: Filename fallback uses readable artist boundaries
For fields missing from tags, ECM-R SHALL use only the file name, SHALL split it at the first ` - `, and SHALL use the first `-` only when ` - ` is absent.

#### Scenario: Hyphenated artist
- **WHEN** an untagged file is named `Jay-Z - Numb.mp3`
- **THEN** the artist is `Jay-Z` and the title is `Numb`

#### Scenario: Track in a subfolder
- **WHEN** an untagged file is stored as `Rock\Muse - Hysteria.mp3`
- **THEN** the artist is `Muse` and the title is `Hysteria`

#### Scenario: Compact separator
- **WHEN** an untagged file is named `Muse-Hysteria.mp3`
- **THEN** the artist is `Muse` and the title is `Hysteria`

### Requirement: Library inspection does not interrupt the game
ECM-R SHALL inspect files and tags progressively, without waiting for the whole library before the first song or the Playlist menu is available.

#### Scenario: Large library at startup
- **WHEN** a library with 5,000 tracks starts loading
- **THEN** music can start before every file has been inspected and the game keeps rendering

#### Scenario: Playlist opened during inspection
- **WHEN** the player opens the Playlist menu before tags are ready
- **THEN** file-based names appear immediately and are replaced as tags are read

#### Scenario: Unplayable file
- **WHEN** inspection or playback finds a file that BASS cannot open
- **THEN** playback continues with another track and that file is excluded for the session while its routing is kept
