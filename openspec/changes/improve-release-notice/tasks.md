## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_release_notice`. Verify with `git branch --show-current`.
- [ ] 1.2 Close the game during a delayed update request. Verify and record whether the process remains running.

## 2. Version comparison

- [ ] 2.1 Implement prerelease precedence. Verify numeric, text, mixed, final, equal, invalid, and build-metadata cases in host tests.

## 3. User control and lifecycle

- [ ] 3.1 Add and repair `[config] check_for_updates`. Verify missing, invalid, enabled, and disabled values.
- [ ] 3.2 Add the overlay option and its English, Spanish, and compiled texts. Verify immediate persistence and language switching.
- [ ] 3.3 Skip all update-network work when disabled. Verify with network monitoring.
- [ ] 3.4 Replace the static future with an independent worker state. Verify exit before, during, and after a delayed request.

## 4. Documentation and changelog

- [ ] 4.1 Document the request, option, and default in `README.md`, `CONFIGURATION.MD`, and `docs/application-context.md`. Verify against the implementation.
- [ ] 4.2 Document dotted numeric prerelease names in `.opencode/agents/ecmr-release.md`. Verify against the comparison tests.
- [ ] 4.3 Add the planned `CHANGELOG.md` entries. Verify their classification against `main`.

## 5. Validation

- [ ] 5.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 5.2 Start online, offline, and with the check disabled. Verify the notice, music, and overlay.
- [ ] 5.3 Run `openspec validate "improve-release-notice" --type change --strict` and `git diff --check`. Verify that both pass.
