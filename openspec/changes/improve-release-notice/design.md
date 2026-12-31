## Context

See `proposal.md`. `compare_versions()` parses three numbers and compares the whole prerelease text with `<`. The audit reproduced the wrong order for `alpha.10` and `alpha.9`, and for `rc10` and `rc9`.

`run_version_check_once()` stores a `std::async` result in a static `std::future`. Its destructor can wait for the task while the DLL is unloading, after Windows has stopped other threads. This is a code-level risk that needs a process-exit test.

The check starts after settings are ready and does not depend on GameFlowState, playlist context, audio, or chyron packages.

## Goals / Non-Goals

**Goals:** correct precedence, explicit user control, and prompt exit.

**Non-Goals:** a general JSON parser or an updater.

## Decisions

### D1. Compare prerelease identifiers separately
Split on dots. Compare numeric identifiers as numbers and text identifiers in ASCII order. A numeric identifier has lower precedence than text, and a shorter equal prefix comes first. Ignore build metadata. Invalid remote versions never produce a notice.
- `rc10` and `rc9` remain text under semantic versioning. Future numbered releases should use `rc.10`. Document this in the release workflow.

### D2. Add `[config] check_for_updates`
Default to `true` to preserve current behavior. Use strict boolean parsing so an invalid value repairs to `true`, unlike the general helper, which treats it as `false`. Expose the option in the About menu in both languages and describe the request in the README.
- Alternative: disable the check by default. Deferred to a product decision.

### D3. Use a detached worker with shared state
Give the worker shared ownership of its result and cancellation flag. The overlay reads completed results without waiting. No destructor joins or waits during DLL unload. Do not close WinHTTP handles from `DllMain`.

## Risks / Trade-offs

- [A detached worker may still be running at process exit] → it must not access static objects that are being destroyed.
- [Several releases may not be listed in version order] → keep the current first non-draft policy, and only announce it when its precedence is higher.

## Validation

Host comparison cases, network inspection with the option disabled, and process exit during a deliberately delayed response.

## Canonical files

`src/app/menus/menus.cpp`, `src/app/settings/settings.cpp`, `src/app/localization/localization.cpp`, `ecm-r/translations/*.ini`.
