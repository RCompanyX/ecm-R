## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_startup_failure_fallback`. Verify with `git branch --show-current`.
- [ ] 1.2 Record the current in-game result without `bass.dll` and with `volume = "alto"`. Verify that both leave the game silent, and note any difference from `design.md`.

## 2. Tolerant input

- [ ] 2.1 Add the exception-free integer helper and use it for `volume`, `frontend_volume`, and `ingame_volume`. Verify `alto`, an empty value, `50abc`, `-5`, `500`, and `99999999999`.
- [ ] 2.2 Mark repaired values so the existing rewrite path persists them. Verify that the INI contains valid numbers after one start.
- [ ] 2.3 Use error-code enumeration with skipped permission errors in `fs::get_all_files`. Verify with a subfolder whose access is denied.

## 3. Failure containment and game music

- [ ] 3.1 Contain exceptions around the settings stage and log the stage and reason. Verify by forcing a local-only exception, then remove it.
- [ ] 3.2 Save the original FE and IG values before muting, and skip muting when shutdown is already set. Verify through one debug log line.
- [ ] 3.3 Restore the saved values once from the main-loop hook when shutdown is set. Verify that a healthy session never logs a restore.
- [ ] 3.4 Open BASS error messages outside the render callback. Verify that frames continue while the message is open.

## 4. Documentation and changelog

- [ ] 4.1 Update the lifecycle, hook-map, and BASS-failure sections of `docs/application-context.md`, plus the failure notes in `README.md` and `CONFIGURATION.MD`. Verify against the code.
- [ ] 4.2 Add the planned `### Fixed` entry under `## [Unreleased]` in `CHANGELOG.md`. Verify its classification against `main`.

## 5. Validation

- [ ] 5.1 Run `.\generate.bat` and the Release | Win-x86 `msbuild` command. Verify the expected output layout.
- [ ] 5.2 Run the six starts listed in `design.md`. Verify that game music is audible in every failure case, both in the frontend and in a race.
- [ ] 5.3 Run a healthy regression pass: frontend, loading, racing, pause, overlay, and movie muting. Verify that game music stays muted.
- [ ] 5.4 Run `openspec validate "fix-startup-failure-fallback" --type change --strict` and `git diff --check`. Verify that both pass.
