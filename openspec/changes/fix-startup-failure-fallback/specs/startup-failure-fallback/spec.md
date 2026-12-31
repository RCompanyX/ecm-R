## Purpose

Defines how ECM-R behaves when startup input is invalid or custom audio cannot be provided, so that a recoverable problem does not disable the mod and an unrecoverable one never leaves the game without music.

## ADDED Requirements

### Requirement: Invalid volume values do not abort startup
ECM-R SHALL replace a volume value that is not a whole number with a valid fallback, SHALL limit numeric values to the 0-100 range, and SHALL continue startup.

#### Scenario: Volume is not a number
- **WHEN** ECM-R starts with `volume = "alto"`
- **THEN** startup completes, the value 100 is used, a warning is logged, and the INI is repaired

#### Scenario: Context volume is invalid
- **WHEN** `ingame_volume` is invalid and `volume` is valid
- **THEN** the in-game volume uses the value of `volume`

#### Scenario: Volume is out of range
- **WHEN** a volume value is above 100, below 0, or too large to represent
- **THEN** a value inside the 0-100 range is used and startup completes

### Requirement: Unreadable library content does not abort startup
ECM-R SHALL skip folders and files it cannot read while discovering the playlist and SHALL keep every track it can read.

#### Scenario: Subfolder without permission
- **WHEN** the playlist folder contains a subfolder that Windows denies access to
- **THEN** the remaining tracks are discovered, a warning names the skipped folder, and startup completes

### Requirement: Game music remains audible when ECM-R audio is unavailable
ECM-R SHALL NOT leave the game's frontend or in-game music muted once ECM-R audio is disabled for the session, regardless of which startup stage failed.

#### Scenario: BASS library is missing
- **WHEN** the game starts without `bass.dll`
- **THEN** the game's own music is audible in the frontend and while racing

#### Scenario: Failure is detected before the game's system init
- **WHEN** ECM-R audio is disabled before the game completes its system init
- **THEN** ECM-R does not mute the game's music

#### Scenario: Failure is detected after the game's system init
- **WHEN** ECM-R audio is disabled after the game's music was muted
- **THEN** the original volume values are restored on a later game tick

#### Scenario: Healthy session
- **WHEN** ECM-R audio initializes correctly
- **THEN** the game's own music stays muted for the whole session

### Requirement: Startup stage failures are contained and diagnosable
ECM-R SHALL contain an unexpected error raised while loading settings, log the failed stage and reason, and disable only its own audio while the game keeps running.

#### Scenario: Unexpected settings error
- **WHEN** settings loading raises an unexpected error
- **THEN** the log names the stage and the reason, the game continues, and its own music is audible

### Requirement: Startup error messages do not block rendering
ECM-R SHALL report BASS startup errors without suspending the game's frame rendering while the message is open.

#### Scenario: Message shown in full screen
- **WHEN** the game starts in exclusive full screen without a valid `bass.dll`
- **THEN** the game keeps rendering and responding, and the same error is present in the log
