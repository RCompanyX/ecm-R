## 1. Branch and baseline

- [ ] 1.1 Log the active and target branch per AGENTS.md §10. If on `main`, create `dev_track_metadata`. Verify with `git branch --show-current`.
- [ ] 1.2 Add small generated tag fixtures and failing host cases for each scenario. Verify that no copyrighted audio is committed.

## 2. Parsing

- [ ] 2.1 Correct ID3v2.4 extended headers and multiple values. Verify plain and extended v2.3 and v2.4 tags.
- [ ] 2.2 Support unsynchronized tags and ID3v2.2 frames. Verify Latin-1, UTF-16, and UTF-8 text allowed by each version.
- [ ] 2.3 Bound every Vorbis Comment and RIFF INFO entry. Verify malformed, empty, and following valid entries with a bounds checker.
- [ ] 2.4 Use the shared filename helper. Verify hyphenated artists, subfolders, compact names, and names without a separator.

## 3. AIFF

- [ ] 3.1 Add `.aiff` to discovery and tag reading. Verify playback, routing, and mixed-case extensions with an original test tone.

## 4. Progressive inspection

- [ ] 4.1 Confirm BASS thread behavior with a worker and active playback. Verify and record whether D4 or its per-frame alternative is used.
- [ ] 4.2 Replace full startup probing with progressive inspection. Verify that the first song starts before a 5,000-track inspection ends.
- [ ] 4.3 Request tags for visible Playlist rows first. Verify immediate file names and later tag updates.
- [ ] 4.4 Stop inspection cleanly on shutdown and audio failure. Verify that closing the game during inspection leaves no process running.

## 5. Documentation and changelog

- [ ] 5.1 Update formats, tag support, title parsing, and startup probing in the canonical documents. Verify against the implementation.
- [ ] 5.2 Add the planned `CHANGELOG.md` entries. Verify their classification against `main`.

## 6. Validation

- [ ] 6.1 Run host tests, `.\generate.bat`, and the Release | Win-x86 `msbuild` command. Verify that all pass.
- [ ] 6.2 Test a mixed library in the frontend, during loading, and in a race. Verify names, banners, failed files, and playback order.
- [ ] 6.3 Run `openspec validate "improve-track-metadata" --type change --strict` and `git diff --check`. Verify that both pass.
