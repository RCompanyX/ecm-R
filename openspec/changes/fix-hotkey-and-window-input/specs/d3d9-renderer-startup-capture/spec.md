## MODIFIED Requirements

### Requirement: Existing runtime behavior is preserved after startup
The startup ordering change SHALL NOT alter playback, playlist, hotkey, overlay, persistence, or filename behavior once initialization completes.

#### Scenario: Playback and context behavior unchanged
- **WHEN** a session starts and transitions through frontend, loading, and racing states
- **THEN** playlist context selection, loading-screen music stop, manual/game pause handling, and chyron gating behave as before the change

#### Scenario: First-chyron hotkey lockout unchanged
- **WHEN** a session starts and a track can play
- **THEN** hotkeys remain locked until the first startup chyron has appeared and disappeared once

#### Scenario: Overlay toggle without a playable track
- **WHEN** a session starts, no track can play in the current context, and no startup chyron is loaded or pending
- **THEN** the overlay toggle is available while playback hotkeys remain locked

#### Scenario: Configuration and filenames unchanged
- **WHEN** the plugin starts with an existing `ecm-r.x86.ini`
- **THEN** the INI, translation bundles, log file, and `bass.dll` are read from and written to the same paths with the same keys as before
