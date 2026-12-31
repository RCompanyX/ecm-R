## Why

The overlay never loads its Noto fonts. It searches for `ecm/fonts/`, the original project's path, and release packages do not contain the fonts. Track names with Cyrillic, Japanese, or `č` therefore show `?`. The code can also draw outside a Direct3D 9 scene when `Present` is the first callback, may process the overlay several times per frame when the game ends several scenes, and keeps using the first device if the game creates another.

The font defect is confirmed. The multiple-scene and device-replacement cases are risks that need in-game evidence.

Audit findings covered: M8, M9, L16, R4, R6, I9.

## What Changes

- Load overlay fonts from a plugin-relative folder and include them, with their license, in build outputs and packages.
- Draw the overlay in a valid scene and process it once per presented frame.
- Rebuild overlay resources when the game replaces its device.
- Add a search box to the Playlist menu and draw only visible rows.
- Balance ImGui window calls in every path.

Non-goals:
- Changing the song banner font, which belongs to the game.
- Blocking game input while the overlay is open. This needs a separate feasibility study of how the game reads input.
- Selecting tracks or editing routing from the Playlist menu.
- Color emoji, right-to-left shaping, or user-selectable fonts.
- Changes to renderer capture or its watchdog.

## Capabilities

### New Capabilities
- `overlay-rendering`: font coverage, frame processing, device changes, and playlist browsing in the overlay.

### Modified Capabilities
<!-- None: live capture and first-frame gating keep their current requirements. -->

## Impact

- Code: `src/app/menus/menus.cpp`, `src/app/hook/impl/d3d9_impl.cpp`, `src/app/localization/localization.cpp`, both translation bundles, `lua/windows.lua`, `.github/workflows/build.yml`, `.github/workflows/debug.yml`.
- Affected states: none by logic. The overlay is tested in the frontend, in a race, and across a device reset.
- Hooks: existing D3D9 `EndScene`, `Present`, `Reset`, and `CreateDevice`.
- Persisted settings: none.
- Packaging: adds `ecm-r/fonts/` with three fonts and `OFL.txt`, about 6 MB before compression. Existing file names do not change.
- Docs: `README.md`, `BUILDING.md`, `CONFIGURATION.MD` layout, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: `fix-non-ascii-install-paths` for font paths, and `refresh-build-and-docs` for the FreeType update before fonts ship.
- Risk: MEDIUM. Renderer wrappers behave differently.

## Changelog classification

- Base/target branch: `main`.
- `### Fixed`: missing overlay fonts, drawing outside a scene, and any confirmed repeated drawing or stale-device defect. Rationale: overlay rendering exists in `main`.
- `### Added`: Playlist search. Rationale: it is absent from `main`.
