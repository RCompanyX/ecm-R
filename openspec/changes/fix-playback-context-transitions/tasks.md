## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_playback_context_transitions`. Verify with `git branch --show-current`.
- [ ] 1.2 Capture a debug log of one race exit with `volume = 100` and `ingame_volume = 20`. Verify the volume jump and record how long unloading lasts.

## 2. Context, volume, and order

- [ ] 2.1 Map `UnloadingTrack` and `UnloadingRegion` to the in-game context. Verify that volume stays at 20 during race exit.
- [ ] 2.2 Track the last played entry per context and initialize the index before the first track. Verify the three-race and first-track scenarios.
- [ ] 2.3 Clear the stored position when a playlist ends with repeat disabled. Verify that returning to that context plays music again.
- [ ] 2.4 Stop tracks that are invalid after a context change. Verify `FE`, `IG`, and `ALL` tracks with loading-screen stop both on and off, and while paused.

## 3. Modes, navigation, and pause

- [ ] 3.1 Preserve the current entry when shuffle is toggled. Verify pause and resume, Previous, and Skip after toggling.
- [ ] 3.2 Clear the ended state when repeat is enabled. Verify that playback restarts.
- [ ] 3.3 Prevent an immediate repeat when the shuffled order wraps. Verify with one, two, and five valid tracks.
- [ ] 3.4 Route Skip and Previous through the same paused behavior. Verify with and without a loaded track, and during a movie pause.
- [ ] 3.5 Reconcile the initial game pause when movie muting is disabled. Verify that music starts and that career movies keep their legacy behavior.

## 4. Song banner

- [ ] 4.1 Count `SummonChyron` calls in-game in a local-only build. Verify and record whether repeated calls occur.
- [ ] 4.2 Bound retries and exclude unloading states. Verify the banner in the frontend, in a race, after resume, and on first start.

## 5. Documentation and changelog

- [ ] 5.1 Update the context table, pause model, and chyron rules in `docs/application-context.md`. Verify against the code.
- [ ] 5.2 Correct behavior note 4 and `shuffle_enabled` in `CONFIGURATION.MD`, and the related `README.md` text. Verify that both describe the implemented behavior.
- [ ] 5.3 Add the planned `CHANGELOG.md` entries under `## [Unreleased]`. Verify their classification against `main`.

## 6. Validation

- [ ] 6.1 Run `.\generate.bat` and the Release | Win-x86 `msbuild` command. Verify a clean build.
- [ ] 6.2 Test frontend, race, restart, race exit, and frontend again with every combination of shuffle, repeat, and loading-screen stop. Verify volume, order, and routing.
- [ ] 6.3 Run `openspec validate "fix-playback-context-transitions" --type change --strict` and `git diff --check`. Verify that both pass.
