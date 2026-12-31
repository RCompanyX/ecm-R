## Context

See `proposal.md`. `settings.cpp` writes the INI through two paths: `ini_save`, which escapes values, and `build_config_text()`, which does not. Neither encodes keys, and `ini_rw` treats a line starting with `[` as a section and one starting with `;` as a comment.

`sync_trax_entries()` removes every entry whose file is missing. `settings::update()` interprets a null `ini_load` result as a parse failure and deletes the file, although `ini_load` only returns null when opening, reading, or allocation fails.

The audit reproduced the bracket, `=`, `;`, backslash, trailing-separator, byte order mark, newline, and folder-change cases with the real sources. Deletion of an unreadable INI was established by reading the code.

Existing contracts to preserve: INI keys and defaults, language and `log_level` repair, movie-muting migration, volume inheritance, and routing normalization. Playback states and hooks are unaffected.

## Goals / Non-Goals

**Goals:** lossless round trips, one writer, and no destructive recovery.

**Non-Goals:** a general-purpose INI library or comment preservation.

## Decisions

### D1. Encode only what the parser would misread
Percent-encode a leading `[` or `;`, every `=`, and any `%` followed by two hexadecimal digits. Decode only those sequences. Look up the encoded name first and the original text second, so existing entries remain readable.
- Alternative: encode every special character. Rejected: it rewrites ordinary entries and makes manual editing harder.
- Alternative: quote keys. Rejected: `ini_rw` does not support quoted keys.

### D2. Use one configuration writer
Extend the serializer introduced by `fix-non-ascii-install-paths` and remove `build_config_text()` and direct value writes. Migrations and overlay saves update the same in-memory document.

### D3. Normalize text before parsing
Remove a UTF-8 byte order mark and add a final newline in memory before calling `ini_create`.

### D4. Compute relative names from normalized paths
Trim trailing separators from `playlist` and derive track names with a relative-path operation instead of subtracting lengths. Keep backslashes in stored subfolder names, as today.

### D5. Track whether the INI is writable for the session
If an existing INI cannot be read after short retries, use defaults in memory and mark persistence as unavailable. Saves return failure instead of writing defaults over the user's file.

### D6. Keep non-default orphans
`ALL` is the default, so removing its orphaned entries loses nothing. `FE` and `IG` represent a user choice and are kept.
- Alternative: one section per playlist folder. Rejected: it adds a section naming contract and migration for little extra value.

### D7. Replace through a sibling temporary file
Write and flush `ecm-r.x86.ini.tmp`, then use `ReplaceFileW`, or `MoveFileExW` when no INI exists. Remove a stale temporary file on the next successful save.

### D8. Repair with a backup
Before the first repair, copy the INI to `ecm-r.x86.ini.bak`. Never overwrite an existing backup. Detect damage by section fragments such as `Name.mp3]` and repeated `ALL =` or `FE =` keys inside the affected region.

### D9. Reduce repeated work
Build one routing map per load. In the audit harness, loading grew from 36 ms for 1,000 tracks to 455 ms for 4,000. Volume is applied while dragging and saved on release. A single save took under 1 ms there, so this mainly avoids unnecessary writes.

## Risks / Trade-offs

- [Older ECM-R versions do not decode encoded names] → those names were already unreliable. Mention it in the release notes.
- [Kept orphans accumulate after files are deleted] → only customized entries remain, and they can be removed manually.
- [Damage detection could misread a valid name] → require several damage signs and always keep the backup.
- [Security software may block replacement] → report the failure and keep the original file.

## Validation

Host tests for every spec scenario, a round-trip test with generated file names, and in-game overlay saves with `ALL`, `FE`, and `IG` tracks.

## Canonical files

`src/app/settings/settings.cpp`, `src/app/audio/audio.cpp`, `src/app/menus/menus.cpp`, `src/utils/fs/fs.hpp`, `deps/ini_rw/src/ini_rw.c` (reference only).
