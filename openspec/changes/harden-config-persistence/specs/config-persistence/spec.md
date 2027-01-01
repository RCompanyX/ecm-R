## Purpose

Defines how ECM-R reads, repairs, and writes its configuration so that file names, manual edits, and interrupted saves do not lose user settings.

## ADDED Requirements

### Requirement: Track routing supports any Windows file name
ECM-R SHALL store and restore routing for every supported track name that Windows allows, without altering other entries.

#### Scenario: Name starts with a bracket
- **WHEN** `[NCS] Artist - Song.mp3` is routed to `FE` and the game starts three times
- **THEN** its routing and the routing of every other track are unchanged, and the INI does not grow

#### Scenario: Name contains other INI characters
- **WHEN** track names contain `=`, start with `;`, or contain `%`
- **THEN** each keeps its own routing after a restart

#### Scenario: Ordinary existing names
- **WHEN** an existing INI contains track names that need no encoding
- **THEN** their entries keep the same text

### Requirement: Every write preserves configured values
ECM-R SHALL apply the same escaping to every configuration write, including migrations.

#### Scenario: Playlist subfolder survives an update
- **WHEN** `playlist = Music\Rock` is configured and a new ECM-R version migrates the INI
- **THEN** the same folder is used on this start and on later starts

### Requirement: Common text variations are accepted
ECM-R SHALL read an INI correctly when it has a UTF-8 byte order mark, has no final newline, or uses Windows or Unix line endings.

#### Scenario: Byte order mark
- **WHEN** the player saves the INI with a UTF-8 byte order mark
- **THEN** volumes, playlist, and all other settings are kept

#### Scenario: Missing final newline
- **WHEN** the last line of the INI is `language = es` without a newline and ECM-R adds a section
- **THEN** the language remains Spanish

### Requirement: Playlist folder separators do not alter track names
ECM-R SHALL treat a playlist folder with or without trailing separators as the same folder.

#### Scenario: Trailing separator
- **WHEN** `playlist = Music/` and the folder contains `Artist - Song.mp3`
- **THEN** the track is stored and displayed with its complete name

### Requirement: Unreadable configuration is never deleted
ECM-R SHALL leave an INI unchanged when it exists but cannot be opened or read.

#### Scenario: INI is locked
- **WHEN** another program prevents ECM-R from opening the INI at startup
- **THEN** ECM-R uses defaults for the session, logs the reason, and leaves the file unchanged

#### Scenario: Setting changed while unreadable
- **WHEN** the player changes a setting in that session
- **THEN** ECM-R does not overwrite the INI with defaults and reports that the change was not saved

### Requirement: Custom routing survives temporarily missing tracks
ECM-R SHALL keep `FE` and `IG` entries whose files are not currently available. It SHALL remove an orphaned entry only when its routing is the default `ALL` and the playlist folder was read successfully.

#### Scenario: Playlist folder is changed and restored
- **WHEN** the player selects another folder and later returns to the original one
- **THEN** the `FE` and `IG` routing of the original tracks is unchanged

#### Scenario: Playlist folder is unavailable
- **WHEN** the configured folder is missing at startup
- **THEN** no `[trax]` entry is removed

### Requirement: Interrupted saves keep a valid configuration
ECM-R SHALL replace the INI only after the new contents are completely written, and SHALL report a failed save.

#### Scenario: Save fails before completion
- **WHEN** a save cannot be completed
- **THEN** the previous INI remains complete and the log records the failure

#### Scenario: Volume is dragged
- **WHEN** the player drags a volume control across several values
- **THEN** the volume changes immediately and the INI is saved once when the adjustment ends

### Requirement: Known routing damage is repaired once
ECM-R SHALL detect the damage caused by unencoded bracketed names, back up the original INI, and restore a valid `[trax]` section.

#### Scenario: Damaged INI
- **WHEN** an INI contains duplicated lines created by a bracketed track name
- **THEN** a backup is kept beside it, valid entries are preserved, unrecoverable routing becomes `ALL`, and later starts make no further repair
