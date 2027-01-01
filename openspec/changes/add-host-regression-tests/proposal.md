## Why

ECM-R has no automated tests, so playback, settings, hotkey, and tag regressions are only found by playing the game. During the December 2026 audit, a host harness compiled the real sources with simulated Windows and BASS calls and reproduced 32 of 38 documented bugs without running NFSU2. The next changes rework INI persistence, where a regression can erase user data.

Audit finding covered: I1.

## What Changes

- Add a Win-x86 console test target to the Premake workspace.
- Compile the real audio, input, settings, localization, tag, and INI sources against controlled BASS and game-memory substitutes.
- Add one regression case for each completed remediation change, plus baseline cases for unchanged contracts.
- Run the tests in the build workflow and fail the job when a case fails.

Non-goals:
- Automating NFSU2, renderer hooks, MinHook, or the overlay appearance.
- Replacing the in-game validation required by AGENTS.md.
- Adding BASS binaries, SDK headers, CMake, or a new product configuration.
- Shipping any test file in the runtime package.

## Capabilities

### New Capabilities
<!-- None: tooling only. Specs are skipped with skip_specs: true. -->

### Modified Capabilities
<!-- None. -->

## Impact

- Code: new `tests/` directory, `lua/windows.lua`, `.github/workflows/build.yml`. Product sources change only if a minimal seam is unavoidable.
- Affected states, hooks, overlay flows, and persisted settings: none at runtime.
- Docs: `BUILDING.md`, `CONTRIBUTING.md`, `AGENTS.md` validation notes, `CHANGELOG.md`.
- Dependencies: written after the first three fixes so their scenarios become regression cases. It must land before `fix-non-ascii-install-paths` and `harden-config-persistence`.
- Risk: LOW for runtime, MODERATE for build maintenance.

## Changelog classification

- Base/target branch: `main`.
- `### Added`: host regression tests and their CI step. Rationale: `main` has no test target.
