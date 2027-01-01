## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_hotkey_window_input`. Verify with `git branch --show-current`.
- [ ] 1.2 Record the current in-game result for restoring a minimized window and typing `ñ` in a profile name. Verify and note whether each defect is visible.

## 2. Stored bindings

- [ ] 2.1 Implement the two-pass load. Verify both saved-binding scenarios across two restarts.
- [ ] 2.2 Resolve invalid, missing, and duplicate entries in binding order. Verify the INI after repair and that the overlay always has a key.

## 3. Runtime input

- [ ] 3.1 Gate polling and message dispatch on the active game window. Verify F8 in another application and a key held while focus returns.
- [ ] 3.2 Handle F10 press and release from system-key messages. Verify capture, skip, and overlay toggle, with one action per press.
- [ ] 3.3 Cancel capture when the Hotkeys menu is not visible. Verify closing the menu, hiding the overlay, and changing language.

## 4. Window procedure

- [ ] 4.1 Use the `0xFFF0` mask. Verify that restore, screensaver, and monitor-power commands reach the game.
- [ ] 4.2 Match the A or W window functions. Verify the window title and accented text.

## 5. Startup lockout

- [ ] 5.1 Add the overlay-only exception for sessions without a playable track. Verify an empty library and an `IG`-only library in the frontend.
- [ ] 5.2 Keep overlay playback controls disabled while the first banner is pending. Verify that a normal session keeps the full lockout.

## 6. Documentation and changelog

- [ ] 6.1 Update hotkey rules and the lockout in `CONFIGURATION.MD` and `docs/application-context.md`. Verify against the code.
- [ ] 6.2 Add the planned `### Fixed` entry to `CHANGELOG.md`. Verify its classification against `main`.

## 7. Validation

- [ ] 7.1 Run `.\generate.bat` and the Release | Win-x86 `msbuild` command. Verify a clean build.
- [ ] 7.2 Test in full screen and windowed mode with native D3D9 and at least one supported wrapper. Verify all hotkeys, overlay use, and Alt+Tab.
- [ ] 7.3 Run `openspec validate "fix-hotkey-and-window-input" --type change --strict` and `git diff --check`. Verify that both pass.
