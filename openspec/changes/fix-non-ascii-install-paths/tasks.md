## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_non_ascii_install_paths`. Verify with `git branch --show-current`.
- [ ] 1.2 Reproduce the reset and the empty playlist from an accented path. Verify with the INI before and after and the startup log. Stop and update this change if the result differs from `design.md`.

## 2. Path layer

- [ ] 2.1 Add wide module-path resolution and wide file helpers with distinct error results. Verify ASCII, accented, and non-ANSI temporary paths in host tests.
- [ ] 2.2 Move playlist discovery and track opening to the new layer. Verify names, playback, and routing for accented files in subfolders.

## 3. Consumers

- [ ] 3.1 Load the INI through the wide reader and write it through the ECM-R serializer. Verify equality with the previous output for a representative INI.
- [ ] 3.2 Create defaults only when the INI is confirmed missing. Verify missing, denied, and unresolvable cases.
- [ ] 3.3 Move the BASS loader, translations, logger, and crash-dump path to the new layer. Verify each file location from an accented path.
- [ ] 3.4 Search `src/` for ANSI file and module functions. Verify that every remaining use is justified in the PR notes.

## 4. Documentation and changelog

- [ ] 4.1 Document path and text encoding rules in `docs/application-context.md`. Verify against the code.
- [ ] 4.2 Add the planned `### Fixed` entry to `CHANGELOG.md`. Verify its classification against `main`.

## 5. Validation

- [ ] 5.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 5.2 Start the game three times from an ASCII path and three times from an accented path. Verify settings, music, language, log location, and renderer-arm order.
- [ ] 5.3 Run `openspec validate "fix-non-ascii-install-paths" --type change --strict` and `git diff --check`. Verify that both pass.
