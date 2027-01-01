## Context

See `proposal.md`. The product couples logic to three external surfaces:

- BASS, already behind `bass_api` and `GetProcAddress`.
- Game memory and functions at fixed addresses: `0x008654A4`, `0x0052CF60`, `0x004AC950`, and `0x005379A0`.
- Windows input, module-path, and filesystem calls.

The audit prototype ran on Linux. It mapped memory at the fixed addresses, installed small stubs there, and returned fake BASS exports. It is evidence that the approach works, not a drop-in implementation. The Windows filesystem and encoding layers were simulated in that prototype.

## Goals / Non-Goals

**Goals:** run the real logic on the CI Windows runner in seconds, with isolated files and deterministic results.

**Non-Goals:** claiming renderer, hook, or in-game coverage.

## Decisions

### D1. Use a Premake console target
Add a `HostTests` project to `lua/windows.lua` for Win-x86, built by a separate `/t:HostTests` call. The product target and output paths stay unchanged.
- Alternative: CMake or a third-party test framework. Rejected: AGENTS.md excludes CMake, and simple assertions avoid another dependency.

### D2. Reserve the fixed game addresses
Link the test executable at a base outside the game's address range with a fixed base, reserve the required pages with `VirtualAlloc`, and install stubs. Fail with a clear message if a page is unavailable.
- Alternative: abstract every game access in product code. Rejected for this change because it touches hook-sensitive code.

### D3. Load a test BASS library
Build a small `bass.dll` test double beside the test executable, exposing only the exports ECM-R resolves. It never enters `build/bin/Release-Win-x86/x86/`.

### D4. Isolate each case
Run each case in its own process and temporary directory. Static state in `audio`, `input`, and `settings` would otherwise leak between cases.

### D5. Name cases after spec scenarios
Each case names its capability and scenario so a failure points to the contract. Use fixed random seeds where possible, or check properties that hold for any order.

## Risks / Trade-offs

- [Fixed addresses can collide on some runners] → fail explicitly, and keep address reservation in one helper.
- [A test double can differ from real BASS] → keep in-game validation mandatory.
- [Tests may encode current bugs] → derive expected values from specs, not from existing output.

## Validation

The suite passes on `windows-latest`. Reverting one covered fix locally makes its case fail. Runtime artifact contents stay identical.

## Canonical files

`lua/windows.lua`, `.github/workflows/build.yml`, `src/app/audio/*`, `src/app/input/*`, `src/app/settings/*`, `src/app/localization/*`.
