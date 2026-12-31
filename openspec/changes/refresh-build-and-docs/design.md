## Context

See `proposal.md`. Relevant facts:

- NVD lists FreeType 2.13.0 and earlier as affected by CVE-2025-27363. The repository vendors 2.12.1 as source.
- The workspace requests `warnings "extra"`, but the `Overlay` project overrides it with `warnings "off"`.
- `tools/premake5.exe` is committed without a documented origin or checksum. The audited copy has SHA-256 `6810a9d0c39d6d8361158da6bce9cb146267ba3405cb9eaea98dd0df36e991e0`.
- `src/app/window/` is not part of the Premake file list and refers to missing members.
- No runtime state, playlist context, loading behavior, or chyron rule is involved.

## Goals / Non-Goals

**Goals:** a safer and more verifiable build, with documents that match the runtime.

**Non-Goals:** product changes hidden inside maintenance work.

## Decisions

### D1. Replace the vendored FreeType source
Choose the current stable upstream release at implementation time, no older than 2.13.3. Verify the published archive checksum, update paths and the source list in `lua/windows.lua`, and preserve license files.
- Alternative: apply only the CVE patch. Rejected: it leaves an undocumented fork of an old version.

### D2. Introduce warnings in two steps
Enable warnings for ECM-R sources and record the first result. Fix real defects, then treat new warnings as errors for the product project only. Dependencies keep their own settings.

### D3. Verify inputs, not just outputs
Pin each action to a full commit SHA with its version in a comment. Compare `premake5.exe` with the matching upstream release before documenting its checksum. If it cannot be matched, replace it with a verified official build.

### D4. Remove only unreferenced code
Confirm each symbol with a repository-wide search and a Release build. Initial candidates: `src/app/window/`, `audio::req`, `audio::shuffle`, `audio::set_volume`, `update_config_version_only`, `game_bins`, and `hook::retn_value`. Skip any item that another active change has started to use.

### D5. Keep documentation ownership
Correct only errors present today: the `docs/application-context.md` tree places `ecm-r/` outside `scripts/` and `Music/` inside `ecm-r/`; the README describes a `scripts` folder that the package does not contain; the `CONFIGURATION.MD` introduction places the INI relative to itself. Behavior documentation stays with the change that owns the behavior.

## Risks / Trade-offs

- [FreeType changes glyph rendering or build options] → compare the overlay before and after, and keep the previous configuration file as reference.
- [Warnings reveal many existing issues] → do not mix large refactors into this change.
- [Removed code may be intended for later work] → list removals in the PR and require maintainer review.

## Validation

`openspec` validation, a clean Release and Debug Win-x86 build, artifact comparison, and a short in-game overlay and playback check because FreeType is linked into the plugin.

## Canonical files

`lua/windows.lua`, `generate.bat`, `.github/workflows/build.yml`, `.github/workflows/debug.yml`, `BUILDING.md`, `docs/application-context.md`.
