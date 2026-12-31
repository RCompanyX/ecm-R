## Purpose

Defines when ECM-R may modify the running game, how it behaves with an unexpected executable, and what evidence it records after a crash.

## ADDED Requirements

### Requirement: Game code is verified before modification
ECM-R SHALL confirm that every game location it needs contains the expected code before modifying any of them.

#### Scenario: Supported executable
- **WHEN** ECM-R starts with a supported NFSU2 executable
- **THEN** all game modifications are applied and custom music works

#### Scenario: Unknown executable
- **WHEN** at least one location does not match
- **THEN** ECM-R modifies none of them, disables its audio, logs which check failed, and the game keeps its own music and controls

#### Scenario: Location already modified by another mod
- **WHEN** another mod changed a required location before ECM-R starts
- **THEN** ECM-R does not overwrite it and logs the conflict

### Requirement: Modifications respect memory protection
ECM-R SHALL apply its modifications successfully whether or not the game's code pages are initially writable, and SHALL leave their original protection in place.

#### Scenario: Read-only code page
- **WHEN** a required code page is not writable
- **THEN** the modification is applied without a crash and the page returns to its original protection

#### Scenario: Protection cannot be changed
- **WHEN** Windows refuses the protection change
- **THEN** already applied modifications are reverted, ECM-R disables its audio, and the game continues

### Requirement: Late startup never leaves two music sources
ECM-R SHALL mute the game's music in a healthy session even when the game completes its system init before ECM-R can observe it.

#### Scenario: System init was missed
- **WHEN** the game passes its system init before ECM-R installs that hook
- **THEN** only custom music is audible once it starts, and the late detection is logged once

### Requirement: Unhandled exceptions leave crash evidence
ECM-R SHALL write one crash dump beside the plugin when an unhandled exception ends the game process, during startup or play, and SHALL preserve crash handling installed by the game or other mods.

#### Scenario: Exception during play
- **WHEN** an unhandled exception occurs after startup and no debugger is attached
- **THEN** one timestamped dump is written and the previously installed handler still runs

#### Scenario: Handled exception
- **WHEN** the game or another mod handles an exception itself
- **THEN** ECM-R writes no dump
