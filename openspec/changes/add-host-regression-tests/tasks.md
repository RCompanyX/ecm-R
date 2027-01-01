## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_host_regression_tests`. Verify with `git branch --show-current`.
- [ ] 1.2 List which scenarios from completed changes can run without the game. Verify that every excluded scenario has a reason.

## 2. Test target

- [ ] 2.1 Add the `HostTests` project and the BASS test double to Premake. Verify that both build as Win-x86 and that the `Overlay` output is unchanged.
- [ ] 2.2 Add address reservation, game stubs, temporary directories, and per-case processes. Verify one passing and one deliberately failing sample case, then remove the sample failure.

## 3. Regression cases

- [ ] 3.1 Cover `startup-failure-fallback` input handling. Verify that restoring `std::stoi` makes the related case fail.
- [ ] 3.2 Cover `playback-context-continuity`: volume, order, routing, modes, and navigation. Verify all host-testable scenarios.
- [ ] 3.3 Cover `hotkey-and-window-input`: binding load, conflicts, focus, F10, and message forwarding. Verify all host-testable scenarios.
- [ ] 3.4 Cover existing contracts: language fallback, `log_level` repair, movie-muting migration, `[trax]` normalization, and unplayable files. Verify against `CONFIGURATION.MD`.

## 4. CI and documentation

- [ ] 4.1 Add the build and test steps to `build.yml`. Verify that a failing case fails the job and that uploaded runtime artifacts contain no test files.
- [ ] 4.2 Document the commands and limits in `BUILDING.md` and `CONTRIBUTING.md`, and reference them in AGENTS.md §8. Verify the commands from a clean checkout.
- [ ] 4.3 Add the planned `### Added` entry to `CHANGELOG.md`. Verify its classification against `main`.

## 5. Validation

- [ ] 5.1 Run `.\generate.bat`, build `Overlay` in Release | Win-x86, and run the full suite twice. Verify identical results.
- [ ] 5.2 Run `openspec validate "add-host-regression-tests" --type change --strict` and `git diff --check`. Verify that both pass and that `specs` is reported as skipped.
