## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_config_persistence`. Verify with `git branch --show-current`.
- [ ] 1.2 Add failing host cases for each reproduced finding. Verify that each fails for the documented reason.

## 2. Reading and names

- [ ] 2.1 Add track-name encoding, decoding, and compatibility lookup. Verify round trips for generated names containing `[`, `]`, `;`, `=`, `%`, spaces, and accents.
- [ ] 2.2 Normalize the byte order mark and final newline before parsing. Verify both cases with each line-ending style.
- [ ] 2.3 Normalize the playlist folder and compute relative names. Verify `Music`, `Music/`, `Music\`, and `Music\Rock`.

## 3. Writing and recovery

- [ ] 3.1 Move migrations and runtime saves to one serializer. Verify that `playlist = Music\Rock` survives two version changes.
- [ ] 3.2 Write through a sibling temporary file and replace the INI in one step. Verify that a simulated failure keeps the previous file.
- [ ] 3.3 Stop deleting an unreadable INI and mark persistence unavailable for that session. Verify with an exclusively locked file.
- [ ] 3.4 Report failed saves in the log and in existing overlay feedback where available. Verify with a read-only file.

## 4. Routing and volume

- [ ] 4.1 Keep `FE` and `IG` orphans and skip cleanup when the folder was not read. Verify the folder-change and missing-folder scenarios.
- [ ] 4.2 Add the backup and one-time damage repair. Verify with an INI produced by v0.6.1-alpha, and verify that a second start changes nothing.
- [ ] 4.3 Load routing through a map. Verify results against the previous implementation and record timings for 1,000 and 4,000 tracks.
- [ ] 4.4 Apply volume while dragging and save on release. Verify one write per adjustment, including keyboard input in the control.

## 5. Documentation and changelog

- [ ] 5.1 Document encoded names, kept entries, backup, and playlist separators in `CONFIGURATION.MD` and `docs/application-context.md`. Verify against actual files.
- [ ] 5.2 Add the planned `### Fixed` and `### Changed` entries to `CHANGELOG.md`. Verify their classification against `main`.

## 6. Validation

- [ ] 6.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 6.2 Upgrade a copy of a real v0.6.1-alpha configuration and restart three times. Verify all settings and routing, and that the file size is stable.
- [ ] 6.3 Run `openspec validate "harden-config-persistence" --type change --strict` and `git diff --check`. Verify that both pass.
