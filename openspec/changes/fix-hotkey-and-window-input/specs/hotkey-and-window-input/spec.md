## Purpose

Defines how ECM-R restores, captures, and runs hotkeys, and which window messages it may intercept without affecting the game or other applications.

## ADDED Requirements

### Requirement: Stored hotkeys survive a restart
ECM-R SHALL restore every valid and unique stored binding exactly as saved, regardless of the default bindings of other actions.

#### Scenario: Two defaults are swapped
- **WHEN** the INI contains `pause_track = F9` and `previous_track = F8` and the game restarts
- **THEN** both bindings are active as saved and the INI keeps them

#### Scenario: Another action's default is reused
- **WHEN** the INI contains `toggle_overlay = F8` and `pause_track = F5`
- **THEN** F8 toggles the overlay and F5 pauses playback

### Requirement: Conflicting stored hotkeys are repaired predictably
When stored bindings repeat a key, ECM-R SHALL keep the first one in the documented key order. The other action SHALL use its default when that key is free and SHALL be unbound otherwise, except that the overlay toggle SHALL always remain bound.

#### Scenario: Duplicate key in the INI
- **WHEN** `pause_track` and `skip_track` are both stored as F6
- **THEN** pause uses F6, skip returns to F10 if it is free, and the INI is repaired

#### Scenario: Overlay toggle remains reachable
- **WHEN** a stored conflict would leave the overlay toggle without a key
- **THEN** the overlay toggle receives a usable key and the INI is repaired

### Requirement: Hotkeys require the active game window
ECM-R SHALL run hotkeys only while the game window is active.

#### Scenario: Another application is active
- **WHEN** the game keeps rendering in the background and the player presses F8 in another application
- **THEN** playback does not change

#### Scenario: Focus returns with a key held
- **WHEN** the game becomes active while a hotkey is already held down
- **THEN** the action does not run until the key is released and pressed again

### Requirement: F10 is a usable hotkey
ECM-R SHALL treat F10 like any other supported key for capture and for every action.

#### Scenario: F10 is captured
- **WHEN** F10 is free and the player presses it during capture
- **THEN** it is assigned and saved

#### Scenario: F10 toggles the overlay
- **WHEN** `toggle_overlay` is F10 and the player presses it once
- **THEN** the overlay toggles exactly once and the game window menu is not activated

### Requirement: Capture ends when its menu closes
ECM-R SHALL cancel an active hotkey capture when the Hotkeys menu is no longer visible.

#### Scenario: Menu closes during capture
- **WHEN** the player starts a capture, closes the menu, and presses the Up arrow
- **THEN** no binding changes and the game receives the key

#### Scenario: Language changes during capture
- **WHEN** the overlay language changes while the Hotkeys menu remains open
- **THEN** the capture stays active

### Requirement: Unrelated window messages reach the game
ECM-R SHALL intercept only the system command that opens the window menu from the keyboard, and SHALL forward text to the game without altering it.

#### Scenario: Window is restored
- **WHEN** Windows sends a restore, screensaver, or monitor-power command
- **THEN** the game receives it

#### Scenario: Accented text is typed
- **WHEN** the player types `ñ` in a game text field that accepts it
- **THEN** the result is the same as without ECM-R
