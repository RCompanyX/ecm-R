# Audit Remediation Roadmap

This roadmap orders the OpenSpec changes that address the December 2026 audit of ECM-R `v0.6.1-alpha` (commit `8c7295d`). Each change under `openspec/changes/` owns its scope, requirements, design, and tasks. This file only owns the order and the finding map.

Status: planning artifacts only. Each implementation needs its own explicit `/opsx-apply <change>` request.

## Order

| Order | Change | Purpose | Requires | Risk |
| --- | --- | --- | --- | --- |
| 1 | `fix-startup-failure-fallback` | Keep the game audible when ECM-R fails | None | Medium |
| 2 | `fix-playback-context-transitions` | Correct volume, order, and routing across states | None | Medium |
| 3 | `fix-hotkey-and-window-input` | Preserve and safely run hotkeys | Recommended after 2 | Medium |
| 4 | `add-host-regression-tests` | Protect the first fixes and later file work | 1, 2, 3 | Low |
| 5 | `fix-non-ascii-install-paths` | Stop INI resets in accented paths | 4 | Medium |
| 6 | `harden-config-persistence` | Prevent INI damage and routing loss | 4, 5 | High |
| 7 | `harden-game-hook-safety` | Verify patches and improve crash evidence | 1 | High |
| 8 | `refresh-build-and-docs` | Update FreeType, build checks, and documents | None | Low to medium |
| 9 | `fix-overlay-rendering-and-fonts` | Load fonts and render once per frame | 5, 8 | Medium |
| 10 | `improve-track-metadata` | Correct names, tags, and library loading | 4, recommended after 2 | Medium |
| 11 | `improve-release-notice` | Correct comparison and add an opt-out | 6 | Low |

Work on one change at a time by default. `refresh-build-and-docs` can run in parallel with changes 1 to 7. The evidence tasks of `harden-game-hook-safety` can start earlier because they do not change product code.

## Suggested releases

| Release | Changes | Release condition |
| --- | --- | --- |
| Playback and input fixes | 1 to 3 | In-game checks pass in the frontend, loading screens, and races |
| Configuration reliability | 4 to 6 | A copied `v0.6.1-alpha` configuration upgrades without loss |
| Runtime safety and maintenance | 7 and 8 | Supported executables are recorded and 20 cold starts pass |
| Overlay and library | 9 to 11 | Packages contain fonts, and large-library checks pass |

Version numbers remain the responsibility of `ecmr-release`.

## Finding map

| Change | Findings |
| --- | --- |
| `fix-startup-failure-fallback` | A4, A7, R7 |
| `fix-playback-context-transitions` | A1, A6, M1, M2, L1, L2, L3, L4, L14, L15, R9 |
| `fix-hotkey-and-window-input` | A5, M3, M4, M5, M6, M7, R8 |
| `add-host-regression-tests` | I1 |
| `fix-non-ascii-install-paths` | A2 |
| `harden-config-persistence` | A3, M10, M11, M12, M13, M14, L5, L12, I2, I5, I6 |
| `harden-game-hook-safety` | R1, R2, R3, M15 |
| `refresh-build-and-docs` | I7, I13, I14, I15, I16 |
| `fix-overlay-rendering-and-fonts` | M8, M9, L16, R4, R6, I9 |
| `improve-track-metadata` | L6, L7, L8, L9, L10, L11, I4, I12 |
| `improve-release-notice` | L13, R10, I11 |

## Not planned yet

These items need feasibility work or a product decision through `/opsx-explore` first:

- **R5, renderer watchdog:** the archived `d3d9-renderer-startup-capture` spec requires audio to be disabled when no callback arrives. Extending that wait would change an accepted contract.
- **I3, audio state restructuring:** a broad internal refactor with no direct user benefit. Reconsider it after host tests exist.
- **I8, song selection and routing in the overlay:** a new feature that depends on reliable `[trax]` persistence.
- **I10, blocking game input under the overlay:** window messages alone may not be enough if the game reads input through DirectInput.

## Completion rules

1. Re-check the design and line references against current code before starting a change.
2. Record in-game evidence for every finding marked as unverified. Update the change when the evidence disagrees with the design.
3. Sync and archive each completed change before starting one that depends on it.
4. Update this roadmap when the order or scope changes, and remove it when all listed changes are archived or rejected.
