## Why

Valid hotkey choices are lost on restart. If a saved key matches another action's default, the loader rejects it as a duplicate and rewrites the INI, so swapping F8 and F9 only lasts one session. Hotkeys also react while another application has focus, F10 cannot be captured, and an abandoned capture assigns the next driving key. The window hook also intercepts restore, screensaver, and monitor-power commands by mistake.

Audit findings covered: A5, M3, M4, M5, M6, M7, R8.

## What Changes

- Load all stored bindings together before checking duplicates.
- Run hotkeys only while the game window is active.
- Accept F10 for capture, for playback actions, and for the overlay toggle.
- Cancel capture when the Hotkeys menu closes.
- Block only the keyboard-menu system command.
- Preserve window text when messages are forwarded to the game.
- Allow the overlay toggle when no track can play and no startup banner is pending.

Non-goals:
- Removing the first-chyron lockout from playback hotkeys, or releasing it on a timer.
- Blocking game input while the overlay is open.
- Mouse, controller, or modifier-key bindings.
- New INI keys or changed default bindings.

## Capabilities

### New Capabilities
- `hotkey-and-window-input`: persistence, focus, capture, and window-message behavior for ECM-R input.

### Modified Capabilities
- `d3d9-renderer-startup-capture`: its preserved-behavior requirement states that all hotkeys stay locked until the first chyron completes. It gains a narrow exception for the overlay toggle when no track can play.

## Impact

- Code: `src/app/input/input.cpp`, `src/app/menus/menus.cpp`, `src/app/settings/settings.cpp`, `src/app/audio/audio.*` (lockout query).
- Affected states: startup lockout in `None` and `InFrontend`. Hotkeys are regression-tested in all playable states.
- Hooks: the window procedure. No game addresses.
- Persisted settings: existing `[keys]` entries are kept instead of being reset.
- Docs: `CONFIGURATION.MD`, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: recommended after `fix-playback-context-transitions`, which bounds the banner behavior the lockout depends on.
- Risk: MEDIUM. The lockout protects first-banner stability.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: lost hotkey swaps, background hotkeys, F10 handling, abandoned capture, blocked window commands, and an unreachable overlay when no track can play. Rationale: hotkeys, capture, and the lockout already exist in `main`.
