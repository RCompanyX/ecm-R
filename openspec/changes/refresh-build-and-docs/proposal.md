## Why

The repository bundles FreeType 2.12.1, which is in the range affected by CVE-2025-27363. Exposure is low because ECM-R only opens local fonts, but the update should happen before `fix-overlay-rendering-and-fonts` starts loading them. The product project also compiles with warnings disabled, build tools and workflow actions are not pinned or verified, unused code remains in the source tree, and some documents disagree with the runtime.

Audit findings covered: I7, I13, I14, I15, I16.

## What Changes

- Update FreeType to a maintained version outside the affected range.
- Enable compiler warnings for ECM-R code and prevent new ones.
- Pin workflow actions by commit and verify the bundled Premake executable.
- Remove code confirmed to be unused.
- Correct existing documentation errors that other changes do not cover.

Non-goals:
- Runtime behavior changes or a version bump.
- Updating ImGui, MinHook, Kiero, BASS, or the compiler.
- Removing the `Win-x64` configuration, the renderer fallbacks, or `game_t::UNIVERSAL` without separate approval.
- Restructuring the audio state.

## Capabilities

### New Capabilities
<!-- None: maintenance only. Specs are skipped with skip_specs: true. -->

### Modified Capabilities
<!-- None. -->

## Impact

- Code: `deps/freetype-*`, `lua/windows.lua`, `.github/workflows/*`, `generate.bat`, unused declarations in `src/`.
- Affected states, audio transitions, hooks, overlay flows, and persisted settings: no intended change.
- Docs: `README.md`, `BUILDING.md`, `CONFIGURATION.MD`, `docs/application-context.md`, `CHANGELOG.md`.
- Dependencies: none. It can run in parallel, and its FreeType part must land before `fix-overlay-rendering-and-fonts`.
- Risk: LOW to MEDIUM because of the dependency update.

## Changelog classification

- Base/target branch: `main`.
- `### Changed`: FreeType update and build checks. Rationale: both already exist in `main` in another form.
- `### Documentation`: corrected runtime layout, crash-dump scope, and package instructions.
