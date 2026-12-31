## Why

The startup release notice compares prerelease text alphabetically, so `alpha.10` is considered older than `alpha.9` and no update is reported. It also contacts GitHub on every start without an option to disable it. The request uses a static `std::future`, which may delay process exit if the player closes the game during a slow check. That last effect has not been reproduced.

Audit findings covered: L13, R10, I11.

## What Changes

- Compare versions using semantic-version precedence.
- Add an option to disable the network check.
- Ensure that a pending check does not delay game exit.

Non-goals:
- Downloading or installing updates.
- Changing the `latest_non_draft` policy or the GitHub endpoint.
- Sending telemetry, or repeating the check during a session.

## Capabilities

### New Capabilities
- `release-notice`: version comparison, user control, and lifecycle of the update check.

### Modified Capabilities
<!-- None. -->

## Impact

- Code: `src/app/menus/menus.cpp`, `src/app/settings/settings.*`, `src/app/localization/localization.cpp`, both translation bundles.
- Affected states and hooks: none.
- Overlay flows: startup notice and About menu.
- Persisted settings: new `[config] check_for_updates`, default `true`.
- Docs: `README.md`, `CONFIGURATION.MD`, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: `harden-config-persistence` for the new setting. The version comparison alone could ship earlier.
- Risk: LOW.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: numbered prerelease comparison, plus exit handling if the delay is confirmed. Rationale: the notice exists in `main`.
- `### Added`: update-check option. Rationale: absent from `main`.
