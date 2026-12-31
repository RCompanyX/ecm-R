## Why

ECM-R writes to fixed `SPEED2.EXE` addresses without checking that the executable is the expected one. A different build could be corrupted or crash. The patches also run while the game is starting, so the system-init hook could be installed after the game has already passed it, leaving both music sources audible. Finally, the README promises a crash dump for unhandled exceptions, but only the bootstrap thread is covered.

These effects are risks found by reading the code. They have not been observed in-game, so this change begins by collecting evidence.

Audit findings covered: R1, R2, R3, M15.

## What Changes

- Verify the expected game code before applying any NFSU2 patch.
- Apply patches as a group, with correct memory protection, and leave the game untouched if a check fails.
- Mute the game's music even when the system-init hook was installed too late.
- Write a crash dump for unhandled exceptions during play as well as startup.
- Document the supported executable.

Non-goals:
- Supporting additional executables or searching for addresses dynamically.
- Moving renderer capture into `DllMain`, which an archived design deferred.
- Changing the 30-second renderer watchdog.
- Catching or hiding game crashes.

## Capabilities

### New Capabilities
- `game-hook-safety`: conditions under which ECM-R may modify the game, and the evidence it leaves when the process fails.

### Modified Capabilities
<!-- None: capture ordering and watchdog behavior stay as specified. -->

## Impact

- Code: `src/app/main.cpp`, `src/app/hook/hook.hpp`.
- Affected states: startup, with a regression pass in all states.
- Hooks: every direct NFSU2 patch in `init()`, plus the package-load hook. No new gameplay addresses.
- Persisted settings and overlay flows: none.
- Docs: `README.md`, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: `fix-startup-failure-fallback`, whose mute and restore logic this change extends.
- Risk: HIGH. An incomplete list of valid executables would disable ECM-R for users who can run it today.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: late system-init muting, if reproduced, and crash dumps during play. Rationale: both features exist in `main`.
- `### Changed`: unknown executables are left unmodified. Rationale: `main` patches them without a check.
