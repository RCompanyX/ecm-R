## 1. Branch and evidence

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_overlay_rendering_fonts`. Verify with `git branch --show-current`.
- [ ] 1.2 Count `EndScene` calls per `Present` in the frontend and in a race for each supported renderer path. Verify and record the results in this change.
- [ ] 1.3 Check whether changing resolution or window mode resets or replaces the device. Verify with callback logs.

## 2. Fonts and packaging

- [ ] 2.1 Load fonts from `ecm-r/fonts/` with corrected names and limited ranges. Verify the mixed-language scenario and the missing-font fallback.
- [ ] 2.2 Copy fonts and `OFL.txt` in post-build and both workflows. Verify the exact staged file list and a clean extraction.
- [ ] 2.3 Measure atlas size, memory, and first-frame time. Verify that the limits in `design.md` hold.

## 3. Rendering

- [ ] 3.1 Correct the `Present` path so drawing happens in a valid scene. Verify by forcing that path in a local-only build.
- [ ] 3.2 Apply the callback choice supported by task 1.2. Verify one overlay pass and one action per click.
- [ ] 3.3 Handle device replacement if task 1.3 shows it, or document that it was not reproduced. Verify reset, Alt+Tab, and mode changes.
- [ ] 3.4 Always pair ImGui begin and end calls. Verify with a minimized window.

## 4. Playlist menu

- [ ] 4.1 Add the filter and visible-row drawing. Verify with 10 and 5,000 tracks and with unplayable files.
- [ ] 4.2 Add the new text to English, Spanish, and compiled defaults. Verify language switching and missing-key fallback.

## 5. Documentation and changelog

- [ ] 5.1 Update layouts, packaging, and overlay behavior in the canonical documents and `THIRD_PARTY_NOTICES.md` as needed. Verify against the package.
- [ ] 5.2 Add only the `CHANGELOG.md` entries confirmed by the evidence. Verify their classification against `main`.

## 6. Validation

- [ ] 6.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 6.2 Test the overlay in the frontend, a race, pause, and after device changes. Verify hotkeys, chyron, and audio.
- [ ] 6.3 Run `openspec validate "fix-overlay-rendering-and-fonts" --type change --strict` and `git diff --check`. Verify that both pass.
