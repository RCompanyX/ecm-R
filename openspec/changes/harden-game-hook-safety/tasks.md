## 1. Branch and evidence

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_game_hook_safety`. Verify with `git branch --show-current`.
- [ ] 1.2 Record the executable version, original site bytes, and page protection for each supported setup. Verify at least the original and commonly used executables available to the maintainer.
- [ ] 1.3 Run 20 cold starts with `log_level = debug`. Verify and record whether `game system init` is ever missing or earlier than patch installation.
- [ ] 1.4 Decide between enforcement and a log-only first release. Verify that the decision and evidence are recorded in this change before section 2 starts.

## 2. Verified patching

- [ ] 2.1 Describe every patch with its expected and replacement bytes. Verify against the hook map.
- [ ] 2.2 Check all sites before writing. Verify that a local-only wrong value leaves the game untouched and audible.
- [ ] 2.3 Apply and revert patches with protection changes and an instruction-cache flush. Verify with read-only and writable pages.

## 3. Late system init

- [ ] 3.1 Mute from the first healthy main-loop tick when system init was missed. Verify by disabling that hook in a local-only build.
- [ ] 3.2 Confirm that failure still restores the original volume values. Verify the `startup-failure-fallback` scenarios again.

## 4. Crash evidence

- [ ] 4.1 Install the process-level filter and preserve the previous one. Verify one dump for a forced exception during a race.
- [ ] 4.2 Prevent recursive or duplicate dumps. Verify startup and in-game failures separately, then remove the test code.

## 5. Documentation and changelog

- [ ] 5.1 Document the supported executable, patch checks, and crash-dump limits in `README.md` and `docs/application-context.md`. Verify against recorded evidence.
- [ ] 5.2 Add only the `CHANGELOG.md` entries supported by the evidence. Verify their classification against `main`.

## 6. Validation

- [ ] 6.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 6.2 Repeat 20 cold starts and a full frontend, race, and frontend cycle. Verify one music source, disabled game sliders, and no crash.
- [ ] 6.3 Run `openspec validate "harden-game-hook-safety" --type change --strict` and `git diff --check`. Verify that both pass.
