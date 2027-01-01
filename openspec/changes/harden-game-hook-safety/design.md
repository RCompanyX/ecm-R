## Context

See `proposal.md`. `init()` writes one byte at `0x00534535`, installs jumps at `0x004B6EDA`, `0x004C347B`, `0x0057EDA3`, and `0x005811E4`, and creates a MinHook at `0x00537980`. `hook::jump()` writes an opcode and an offset in two steps, without `VirtualProtect` or `FlushInstructionCache`. This runs on the worker thread while the game thread may be executing.

`sys_init_()` is the only place that mutes the FE and IG volume values. The archived startup-capture design records stage times for the renderer arm and `sys_init`, which makes a missed system init visible in debug logs.

The project works for current users, so their executables have writable code pages or an ASI loader that makes them writable. The set of executables in use is unknown.

GameFlowState mapping, playlist context, loading behavior, and chyron rules do not change.

## Goals / Non-Goals

**Goals:** never modify unknown code, make a missed hook harmless, and leave useful crash evidence.

**Non-Goals:** broadening game support.

## Decisions

### D1. Check exact bytes at each site
Define each patch with its address, original bytes, and replacement. Check all sites before writing any. Compare site bytes instead of hashing the executable, because widescreen fixes and other mods legitimately change unrelated bytes.
- Alternative: compare the PE timestamp or file hash. Useful in logs, but rejected as the gate.

### D2. Collect evidence before enforcing
Record the site bytes from every executable the maintainers support before writing the expected values. If that set cannot be confirmed, ship a log-only release first and keep enforcement tasks open.

### D3. Apply patches as a transaction
For each site, change protection, write all bytes, flush the instruction cache, and restore protection. If any site fails, revert the previous ones. Jumps are still installed from the worker thread.
- Alternative: suspend all other threads while patching. Consider only if evidence shows a torn write, because suspension can deadlock with the loader or heap.

### D4. Mute from the first game tick when needed
On the first main-loop tick of a healthy session, if `global::sys_init` is still false, save and mute the volume values through the same code used by `sys_init_()`. This runs on the game thread and works with the restore logic of `fix-startup-failure-fallback`.

### D5. Install a process-level exception filter
Register the filter after the bootstrap succeeds, keep the previous one, and call it after writing the dump. Guard against recursion and write only one dump. Keep the structured handler around the bootstrap.
- Alternative: a vectored handler. Rejected: it also sees exceptions that the game handles normally.
- Limit: another component can replace the process filter later.

## Risks / Trade-offs

- [Valid executables rejected] → D2 evidence gate and precise mismatch logs.
- [Two mods patch the same site] → keep the first modification and report the conflict.
- [Writing a dump in a damaged process can fail] → keep the handler minimal and allocation-free where possible.

## Validation

Release | Win-x86 build, 20 cold starts, a deliberately mismatched test value, a read-only page test, and a local-only forced exception during a race.

## Canonical files

`src/app/main.cpp`, `src/app/hook/hook.hpp`, `docs/application-context.md` hook map.
