## Context

See `proposal.md`. Relevant behavior today:

- `settings::update()` resets all bindings to defaults and then assigns stored keys one by one. `input::assign_hotkey()` compares each key with bindings that have not been read yet.
- `input::update()` polls `GetAsyncKeyState`, which reports system-wide key state. The overlay toggle is not polled and depends on `WM_KEYDOWN`.
- Windows sends F10 as `WM_SYSKEYDOWN`, and the window procedure only dispatches `WM_KEYDOWN`.
- `(wParam & 0xFF00) == SC_KEYMENU` also matches `SC_RESTORE`, `SC_SCREENSAVE`, and `SC_MONITORPOWER`.
- `docs/application-context.md` defines the first-chyron lockout as a stability rule: interrupting the first banner can break later banners.

The binding, F10, and command-mask fixes were prototyped on a host harness. Whether the mask prevents restoring a minimized game, and whether text is altered, are not yet confirmed in-game.

No GameFlowState mapping, playlist context, or loading behavior changes.

## Goals / Non-Goals

**Goals:** saved bindings are trustworthy, input affects ECM-R only when intended, and the overlay is reachable when there is nothing to play.

**Non-Goals:** weakening banner protection in sessions that have playable music.

## Decisions

### D1. Two-pass binding load
Set every action to unbound, assign valid unique stored keys in binding order, and then resolve missing, invalid, and conflicting entries. Defaults are used only when free. For `toggle_overlay`, fall back to the first free function key, starting with F11.
- Alternative: make duplicate checks optional in `assign_hotkey()`. Rejected: runtime capture needs the same rule.

### D2. Gate on the foreground root window
Compare `GetAncestor(GetForegroundWindow(), GA_ROOT)` with the root of `global::hwnd`. While inactive, synchronize latches without dispatching so a held key does not fire on return.

### D3. Dispatch F10 from system-key messages
Handle `VK_F10` in `WM_SYSKEYDOWN` and `WM_SYSKEYUP` through the existing callbacks. Existing latches prevent double execution with polling. Consume the resulting keyboard-menu command as today.

### D4. Tie capture to menu visibility
Cancel capture when the Hotkeys menu was not rendered in the current frame, including when the overlay is hidden. A language change renders the menu again on the next frame, so the existing capture contract holds.

### D5. Mask system commands with `0xFFF0`
This is the documented mask for the command identifier.

### D6. Match the window's character set
Choose the A or W form of both `SetWindowLong` and `CallWindowProc` from `IsWindowUnicode`. Confirm the defect first. Keep the change even without a visible symptom, because mixed forms are undefined for text messages.

### D7. Narrow lockout exception
Allow only `toggle_overlay` while no valid track exists for the current context, no stream is loaded, and no banner is seen or pending. Restore the lock if a track becomes playable before the first banner completes.
- Alternative: release all hotkeys after a timeout. Rejected: it can interrupt a slow first banner.
- Alternative: exempt the overlay always. Rejected: the overlay's Pause action can hide the first banner.

## Risks / Trade-offs

- [The lock returns while the overlay is already open] → keep the overlay toggle available until it is closed, and disable its playback controls until the banner completes.
- [Wrappers may use a different top-level window] → compare roots and test native D3D9, dgVoodoo2, and DXVK.

## Validation

Release | Win-x86 build, plus windowed and full-screen checks with an empty library, an `IG`-only library, and a normal library.

## Canonical files

`src/app/input/input.cpp`, `src/app/settings/settings.cpp`, `src/app/menus/menus.cpp`, `src/app/audio/audio.cpp`.
