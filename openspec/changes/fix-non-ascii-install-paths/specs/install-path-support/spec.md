## Purpose

Defines how ECM-R finds and writes its runtime files when the game is installed in a folder whose name contains characters outside ASCII.

## ADDED Requirements

### Requirement: Existing configuration is preserved in any install path
ECM-R SHALL read and update the existing INI beside the plugin regardless of the characters in the install path.

#### Scenario: Accented install path
- **WHEN** the plugin runs from `C:\Juegos\Año 2004\scripts` with saved volumes, hotkeys, and routing
- **THEN** all saved values are applied and remain after two restarts

#### Scenario: Characters outside the system code page
- **WHEN** the install path contains characters that the Windows ANSI code page cannot represent and the game can start there
- **THEN** ECM-R uses the INI in that same folder

#### Scenario: First start
- **WHEN** no INI exists in an accented install path
- **THEN** one default INI is created beside the plugin and reused on the next start

### Requirement: Music library is discovered in any install path
ECM-R SHALL discover, play, and store routing for tracks when the install path, the playlist folder, or the file name contains characters outside ASCII.

#### Scenario: Accented path, folder, and file
- **WHEN** the install path, playlist folder, and a track name all contain accented characters
- **THEN** the track is listed with its correct name, plays, and keeps its routing after a restart

### Requirement: Runtime files stay beside the plugin
ECM-R SHALL resolve the BASS library, translation bundles, log files, and crash dumps relative to the plugin in any supported install path.

#### Scenario: Startup files in an accented path
- **WHEN** ECM-R starts from an accented path with all runtime files present
- **THEN** BASS and the selected language load, and the log is written under `ecm-r/` in that folder

#### Scenario: BASS is missing in an accented path
- **WHEN** `bass.dll` is missing
- **THEN** the error message and the log show the complete readable path

### Requirement: Path failures never reset the configuration
ECM-R SHALL distinguish a file that does not exist from a path it cannot resolve, and SHALL NOT create or overwrite an INI when resolution fails.

#### Scenario: Plugin path cannot be resolved
- **WHEN** ECM-R cannot determine its complete plugin path
- **THEN** no INI is created or changed, and the failure is reported
