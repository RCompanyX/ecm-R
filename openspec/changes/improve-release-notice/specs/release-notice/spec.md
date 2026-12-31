## Purpose

Defines when ECM-R checks for a newer release, how it compares versions, and how the player controls that network request.

## ADDED Requirements

### Requirement: Releases are compared by version precedence
ECM-R SHALL compare release numbers and prerelease identifiers using semantic-version precedence, with numeric identifiers compared as numbers.

#### Scenario: Numbered prerelease
- **WHEN** version `v0.7.0-alpha.9` is running and `v0.7.0-alpha.10` is available
- **THEN** the newer version is announced

#### Scenario: Final release after a prerelease
- **WHEN** version `v0.7.0-alpha` is running and `v0.7.0` is available
- **THEN** the final version is announced

#### Scenario: Older release is returned
- **WHEN** the selected release has lower precedence than the running version
- **THEN** no update is announced

### Requirement: Player controls the update check
ECM-R SHALL provide a persisted option for the update check, enabled by default, and SHALL make no update request while it is disabled.

#### Scenario: Check is disabled
- **WHEN** `check_for_updates = false` and the game starts
- **THEN** ECM-R makes no network request and shows no update notice

#### Scenario: Setting is missing or invalid
- **WHEN** the setting is missing or has an unsupported value
- **THEN** the check is enabled and the INI is repaired

#### Scenario: Option changes during a session
- **WHEN** the player disables the option in the overlay
- **THEN** the choice is saved, the notice disappears, and no later check starts

### Requirement: Update check does not delay the game
ECM-R SHALL keep the update check independent of rendering and process exit.

#### Scenario: Game closes during a slow check
- **WHEN** the player closes the game while the request is still waiting
- **THEN** the process exits without waiting for the network response

#### Scenario: Network is unavailable
- **WHEN** the request fails
- **THEN** startup, music, and the overlay continue without a notice
