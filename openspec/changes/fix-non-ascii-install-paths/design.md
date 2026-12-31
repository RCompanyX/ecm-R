## Context

See `proposal.md`. `fs::get_self_path()` uses `GetModuleFileNameA` and `GetFullPathNameA`. `fs::exists()` and `fs::get_all_files()` pass that text through a UTF-8 to wide conversion, where invalid bytes become U+FFFD. Other calls (`std::ofstream`, `ini_load`, `LoadLibraryA`, and the logger) interpret the same text as ANSI. Both conventions agree only for ASCII.

This finding was established by reading the code and the documented Windows conversion behavior. It has not been reproduced on Windows, so task 1.2 comes first.

`ini_rw` opens files with `fopen`, but `ini_create` accepts data already in memory. `ini_save` accepts only a narrow file name.

No GameFlowState, playlist context, chyron, or hook behavior changes. The renderer is still armed before settings I/O.

## Goals / Non-Goals

**Goals:** one path representation, one conversion boundary, and no silent configuration loss.

**Non-Goals:** relocating files or changing INI content rules.

## Decisions

### D1. Use `std::filesystem::path` for paths and UTF-8 for text
Resolve the module path with `GetModuleFileNameW` and a growing buffer. Return the module directory as `std::filesystem::path`. Convert to UTF-8 only for INI values, logs, messages, and stored track names.
- Alternative: convert the ANSI path to UTF-8 once. Rejected: characters outside the ANSI code page are already lost at that point.

### D2. Provide wide file helpers
Offer read, write, exists, remove, and enumerate helpers that accept a filesystem path and report errors separately from "not found". Move the logger, crash-dump, and BASS loader code to W functions.

### D3. Own the INI text output
Load INI data with the wide reader and `ini_create`. Replace `ini_save` with an ECM-R serializer that produces text for the wide writer. Keep the current output format so this change does not alter user files.
- Alternative: patch the `ini_rw` submodule. Rejected: it adds a fork to maintain.
- Alternative: use 8.3 short paths. Rejected: they can be disabled on the volume.

### D4. Make default creation conditional
Create a default INI only after a positive "not found" result. Any other error leaves the file untouched and is handled by the settings failure path of `startup-failure-fallback`.

## Risks / Trade-offs

- [A missed A call reintroduces the defect] → search for ANSI file APIs in `src/` as a completion check.
- [Serializer output differs from `ini_save`] → compare outputs for the same input in host tests.
- [The game or ASI loader may itself fail in unusual paths] → record the limit instead of claiming support.

## Validation

Host tests in temporary folders with accented and non-ANSI names, then in-game starts from an ASCII and an accented path.

## Canonical files

`src/utils/fs/fs.hpp`, `src/utils/logger/logger.hpp`, `src/app/settings/settings.cpp`, `src/app/localization/localization.cpp`, `src/app/audio/bass_api.cpp`, `src/app/main.cpp`.
